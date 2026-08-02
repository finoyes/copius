# P2P Terminal Messenger — Production Architecture Guide

**Scope:** Local-first, pure peer-to-peer, terminal-based messaging application with media transfer, a background listener daemon, and OS-level notifications. Target platform: Linux-first design with portability notes for macOS/Windows.

---

## 1. Tech Stack Selection & Alternatives

### 1.1 Primary Recommendation (C++20)

| Concern | Library | Why |
|---|---|---|
| Async I/O / Networking | **standalone Asio** (or Boost.Asio if you already depend on Boost) | Mature proactor/reactor model, first-class TCP support, works well with coroutines (`asio::awaitable`), no need for full Boost. `libuv` is a solid alternative if you want a smaller C-style event loop, but Asio's C++20 coroutine integration is a better fit for this project's async handshake/transfer logic. |
| Terminal UI | **FTXUI** | Modern C++17/20, component-based (like React for the terminal), built-in support for scrollable panels, input boxes, and event loops. `ncurses` is lower-level and would mean hand-rolling layout/diffing — not worth it for a chat UI with multiple panes. |
| Local Database | **SQLite** via **SQLCipher** | SQLite gives you zero-config embedded storage; SQLCipher adds transparent AES-256 page-level encryption so the on-disk DB (messages, contacts, media metadata) is encrypted at rest with a passphrase-derived key. |
| E2E Crypto | **libsodium** | X25519 for key exchange, XChaCha20-Poly1305 for authenticated encryption, Ed25519 for identity signing. Simpler and harder-to-misuse API than raw OpenSSL for this use case. |
| Background Service / Notifications | Platform-specific: **libnotify** (Linux, via D-Bus `org.freedesktop.Notifications`), **UserNotifications / NSUserNotification bridging via Objective-C++** (macOS), **Win32 `Shell_NotifyIcon` / `ToastNotificationManager` (WinRT)** (Windows) | No cross-platform notification library is production-grade enough to trust blindly; wrap each in a common `INotifier` interface and compile the right backend per OS. |
| Serialization / Wire Protocol | **Protocol Buffers (protobuf)** for structured control messages, **raw length-prefixed binary framing (custom TLV)** for the media byte-stream itself | Protobuf gives you versioned, schema-checked messages (handshake, text chat, file metadata) with painless codegen. For actual file bytes you don't want protobuf's overhead/copies per chunk — use a simple `[4-byte length][opcode][payload]` frame for the data plane. |
| IPC (daemon ↔ TUI) | **Unix Domain Sockets** (Linux/macOS), **Named Pipes** (Windows) | Local-only, fast, permission-scoped to the user via filesystem socket permissions (0600). Avoids opening any local TCP port for IPC. |
| Build System | **CMake ≥ 3.25**, C++20 modules optional (stick to headers/units for portability) | Industry standard, works with FetchContent for vendoring Asio/FTXUI/libsodium/protobuf if not present on system. |

### 1.2 Alternative Stacks — Comparative Analysis

| Dimension | **C++20** (Asio/FTXUI/Sodium) | **Rust** (Tokio/Ratatui) | **Go** (Bubbletea/libp2p) |
|---|---|---|---|
| Raw performance | Highest ceiling; manual memory control, zero-cost abstractions | Near-identical to C++ for CPU-bound work; async runtime (Tokio) adds small overhead but negligible | Noticeably slower for CPU-bound crypto/parsing due to GC and less aggressive inlining; fine for I/O-bound chat traffic |
| Memory footprint | Lowest — no runtime, no GC, precise control over buffers (important for large media chunks) | Low — no GC, but async state machines can bloat binary size and stack usage | Higher — Go runtime + GC overhead, goroutine stacks; acceptable for a chat app but not "lightweight" in the strict sense |
| Memory safety | Weakest — manual lifetime management around sockets/buffers is the #1 source of bugs; mitigate with RAII, smart pointers, sanitizers in CI | Strongest — borrow checker eliminates most use-after-free/data races at compile time; ideal for a network-facing daemon | Strong — GC prevents use-after-free, but data races on channels are still a runtime risk (though `go vet -race` helps) |
| Build complexity | Moderate-high — CMake + vendoring native deps (protobuf codegen, SQLCipher, platform notification APIs) is real work | Moderate — Cargo handles deps trivially, but cross-compiling native notification bindings (Windows Toast, D-Bus) still needs `cc`/FFI glue | Low — `go build` static binaries, cgo needed for libp2p or native notification bindings (adds friction) |
| Ecosystem fit for this project | Good — all pieces exist but you assemble them yourself | Very good — Tokio + Ratatui + `notify-rust` + `rusqlite`/`sqlcipher` crate cover almost everything out of the box | Good — Bubbletea is an excellent TUI framework; libp2p is overkill (built for DHT/multi-transport swarms, not a 2-node direct-IP chat) unless you want built-in NAT traversal/relay for free |
| Recommended when | You want maximum control over binary size/latency and are comfortable with manual safety discipline | You want strong compile-time safety guarantees for a long-lived network daemon with less operational risk | You want fastest time-to-prototype and don't mind a larger, GC'd binary |

**Verdict:** C++20 is the right call if lightweight footprint and full control over the media byte-stream matter more than developer safety nets. If this were a team project shipping a daemon that runs 24/7 on user machines, Rust would be the pragmatic hedge against memory-safety CVEs. Since you've scoped this as a personal/production-grade C++ build, the guide below stays in C++.

---

## 2. System Architecture & Protocol Design

### 2.1 High-Level Topology

```
┌─────────────────────┐        Unix Domain Socket / Named Pipe        ┌──────────────────────┐
│   Background Daemon   │ <───────────────────────────────────────────> │   Foreground TUI App   │
│  (p2p-daemon)         │            (local IPC, JSON or protobuf)      │  (p2p-term)            │
│  - TCP listener        │                                              │  - FTXUI event loop     │
│  - Handshake acceptor  │                                              │  - Renders chat/contacts│
│  - Notification trigger│                                              │  - Sends outbound msgs  │
└──────────┬───────────┘                                                └──────────┬────────────┘
           │  TCP (direct IP:port, Tailscale IP, or LAN IP)                        │
           ▼                                                                       ▼
┌─────────────────────┐                                               ┌──────────────────────┐
│   Remote Peer Daemon │  <───────────  Encrypted TCP session  ──────> │   Shared SQLite/       │
│   (their machine)    │                                               │   SQLCipher DB (local) │
└─────────────────────┘                                               └──────────────────────┘
```

Both peers run the **same binary** in two modes: `p2p-daemon` (always-on background listener) and `p2p-term` (the interactive TUI, launched on demand). There is no central server — the daemon *is* the P2P node.

### 2.2 Connection Flow (Handshake)

1. **Discovery/Address exchange (out of band):** Since this is pure P2P without a rendezvous server, peers exchange their reachable `IP:port` manually (or via Tailscale, which gives each peer a stable 100.x.x.x address) ahead of time. This is stored as a "contact" record: `{peer_id, display_name, last_known_ip, port, public_key}`.
2. **TCP connect:** Initiating peer opens a raw TCP socket to `contact.ip:contact.port`.
3. **Protocol version + Hello:** First frame sent is a protobuf `HelloMessage { protocol_version, node_id (Ed25519 pubkey fingerprint), ephemeral_x25519_pubkey, nonce }`.
4. **Mutual key exchange:** Responder replies with its own `HelloMessage`. Both sides now have each other's ephemeral X25519 public keys.
5. **Shared secret derivation:** Each side computes `shared_secret = X25519(my_ephemeral_priv, their_ephemeral_pub)`, then runs it through **HKDF-SHA256** to derive a session key for XChaCha20-Poly1305 AEAD.
6. **Identity verification (trust-on-first-use / TOFU):** The long-term Ed25519 public key advertised in `HelloMessage` is compared against the stored contact record. If this is the first contact, the TUI prompts the user: *"New peer fingerprint: `ab12:cd34:...` — trust? (y/n)"*. If it's a known contact, the fingerprint must match exactly or the connection is rejected (protects against IP-spoofing/MITM on the LAN).
7. **Session established → `ConnectionReady` control frame sent both ways.** From this point all frames on the wire are AEAD-encrypted with the derived session key, and the daemon fires the "incoming chat" notification + IPC signal to spin up the TUI if not already attached.
8. **Rekeying:** every N messages or T minutes, a new ephemeral X25519 exchange runs over the already-authenticated channel (ratchet-lite) to bound the damage of a key compromise. This isn't a full Double Ratchet (Signal-style) implementation, but it gives forward secrecy in slices — documented as a defensible v1 tradeoff, with a note that a full Double Ratchet is the natural v2 upgrade.

### 2.3 Message & File Transport Protocol

All application-layer traffic, after the handshake, is wrapped in one consistent **frame**:

```
+----------------+----------------+----------------------+------------------+
| 4 bytes: length | 1 byte: opcode | N bytes: AEAD nonce  | ciphertext...    |
+----------------+----------------+----------------------+------------------+
```

- `length` = total frame size (so the reader knows how much to buffer before decrypting — this is the "custom TLV" layer).
- `opcode` distinguishes: `TEXT_MSG`, `FILE_META`, `FILE_CHUNK`, `FILE_ACK`, `TYPING_INDICATOR`, `PING`, `REKEY`.
- The decrypted payload for `TEXT_MSG` and `FILE_META` is a **protobuf** message (schema-checked, versionable). The decrypted payload for `FILE_CHUNK` is **raw bytes** (no protobuf overhead per chunk — this matters a lot at scale for video files).

**File transfer flow:**

1. Sender computes `sha256` of the full file, splits it into fixed-size chunks (e.g. 64 KB), and sends a `FILE_META` frame: `{file_id, filename, mime_type, total_size, chunk_count, sha256, chunk_size}`.
2. Receiver replies `FILE_ACK { file_id, accept: bool, resume_from_chunk }` — this makes resumable transfers possible if a connection drops mid-file (the receiver just remembers how many chunks of `file_id` it already has on disk in a `.partial` staging file).
3. Sender streams `FILE_CHUNK { file_id, chunk_index, bytes }` frames sequentially. Because each frame is independently AEAD-encrypted (nonce = a monotonically increasing counter, never reused per session), corruption or tampering in any single chunk is detected immediately without waiting for the whole file.
4. Receiver writes chunks to a temp file at `media_store/incoming/{file_id}.partial`, and on receiving the final chunk, verifies the running SHA-256 against the one declared in `FILE_META`. On success, it's moved (renamed) to `media_store/{peer_id}/{file_id}_{filename}` and a `media` row is inserted into SQLite.
5. Backpressure: Asio's async writes are queued; the sender throttles chunk emission based on socket write-buffer high-water marks so a large video doesn't block text messages indefinitely — text messages are prioritized by being interleaved from a higher-priority outbound queue (simple two-queue priority scheduler in `connection_manager`).
6. **CLI preview/triggering:** once media lands in `media_store`, `media_handler` shells out to the OS default opener (`xdg-open` on Linux, `open` on macOS, `start` on Windows) for pictures/videos, or prints an inline preview using terminal image protocols (**Sixel** / **iTerm2 inline images** / **Kitty graphics protocol**) when the terminal supports it, falling back to "press Enter to open `[filename]` externally."

### 2.4 Background Daemon ↔ TUI IPC

- The daemon owns the **only** TCP listen socket per machine (say, port `47321`, configurable). It never blocks on UI logic.
- On process start, the daemon creates a Unix Domain Socket at `~/.local/share/p2p-messenger/daemon.sock` (mode `0600`).
- The TUI app (`p2p-term`), when launched, connects to that UDS and performs a small IPC handshake (`ClientHello { pid, session_type: "interactive" }`).
- **IPC message types** (JSON-lines or protobuf-over-UDS, your call — JSON-lines is easier to debug with `socat`/`nc` during development):
  - Daemon → TUI: `IncomingConnection { peer_id }`, `NewMessage { peer_id, message }`, `TransferProgress { file_id, percent }`.
  - TUI → Daemon: `SendMessage { peer_id, text }`, `SendFile { peer_id, path }`, `ListContacts`, `Subscribe { peer_id }` (tell the daemon "I'm actively viewing this conversation, push me live updates").
- **Attach/launch behavior:** when a new inbound connection completes its handshake and *no* TUI is currently attached, the daemon fires an OS notification ("New message from Alice") and, if the user clicks it (or runs `p2p-term` manually), the TUI connects to the UDS, sends `Subscribe`, and the daemon replays the last N messages from SQLite plus streams anything new.
- This decouples lifecycle: the daemon can run forever (systemd unit / launchd agent / Windows service), while the TUI is ephemeral and only exists while you're actively chatting.

### 2.5 Threat Model Notes (be upfront with the user about this)

- TOFU key verification protects against passive MITM but not an attacker who intercepts the *very first* connection — recommend an out-of-band fingerprint comparison (read it aloud / compare over a second channel) for high-trust use.
- SQLCipher protects data at rest if the machine is lost/stolen, not against a compromised running process.
- No NAT traversal/hole-punching is implemented in v1 — direct IP requires the receiving peer to be reachable (LAN, static IP, port-forward, or a Tailscale/WireGuard overlay network). This should be stated as an explicit scope boundary, not silently assumed.

---

## 3. Complete Directory & File Structure

```
p2p-term-messenger/
├── CMakeLists.txt
├── cmake/
│   ├── CompilerWarnings.cmake
│   └── FetchDependencies.cmake
├── proto/
│   └── wire_messages.proto
├── daemon/
│   ├── CMakeLists.txt
│   ├── main.cpp
│   ├── daemon_service.hpp
│   ├── daemon_service.cpp
│   ├── connection_listener.hpp
│   ├── connection_listener.cpp
│   ├── ipc_server.hpp
│   ├── ipc_server.cpp
│   └── notifier/
│       ├── notifier.hpp
│       ├── notifier_linux.cpp
│       ├── notifier_macos.mm
│       └── notifier_windows.cpp
├── app/
│   ├── CMakeLists.txt
│   ├── main.cpp
│   ├── app_controller.hpp
│   ├── app_controller.cpp
│   ├── ipc_client.hpp
│   ├── ipc_client.cpp
│   └── ui/
│       ├── ui_root.hpp
│       ├── ui_root.cpp
│       ├── chat_view.hpp
│       ├── chat_view.cpp
│       ├── contact_list_view.hpp
│       ├── contact_list_view.cpp
│       ├── input_box.hpp
│       ├── input_box.cpp
│       ├── media_preview.hpp
│       ├── media_preview.cpp
│       └── theme.hpp
├── core/
│   ├── CMakeLists.txt
│   ├── net/
│   │   ├── tcp_session.hpp
│   │   ├── tcp_session.cpp
│   │   ├── connection_manager.hpp
│   │   ├── connection_manager.cpp
│   │   ├── handshake.hpp
│   │   ├── handshake.cpp
│   │   ├── frame_codec.hpp
│   │   └── frame_codec.cpp
│   ├── protocol/
│   │   ├── message_types.hpp
│   │   ├── serializer.hpp
│   │   ├── serializer.cpp
│   │   ├── file_transfer.hpp
│   │   └── file_transfer.cpp
│   ├── crypto/
│   │   ├── identity_keys.hpp
│   │   ├── identity_keys.cpp
│   │   ├── session_crypto.hpp
│   │   ├── session_crypto.cpp
│   │   └── secure_random.hpp
│   ├── db/
│   │   ├── database.hpp
│   │   ├── database.cpp
│   │   ├── schema.sql
│   │   ├── message_repository.hpp
│   │   ├── message_repository.cpp
│   │   ├── contact_repository.hpp
│   │   ├── contact_repository.cpp
│   │   ├── media_store.hpp
│   │   └── media_store.cpp
│   ├── media/
│   │   ├── media_handler.hpp
│   │   ├── media_handler.cpp
│   │   ├── chunked_transfer.hpp
│   │   ├── chunked_transfer.cpp
│   │   ├── preview_launcher.hpp
│   │   └── preview_launcher.cpp
│   ├── ipc/
│   │   ├── ipc_protocol.hpp
│   │   ├── uds_transport.hpp
│   │   └── uds_transport.cpp
│   └── util/
│       ├── logger.hpp
│       ├── logger.cpp
│       ├── config.hpp
│       ├── config.cpp
│       ├── paths.hpp
│       ├── paths.cpp
│       └── result.hpp
├── tests/
│   ├── CMakeLists.txt
│   ├── test_frame_codec.cpp
│   ├── test_handshake.cpp
│   ├── test_db_repository.cpp
│   └── test_media_chunking.cpp
└── scripts/
    ├── install_daemon_linux.sh
    ├── install_daemon_macos.sh
    └── install_daemon_windows.ps1
```

---

## 4. File-by-File Detailed Explanation

### 4.1 Root & Build Config

**`CMakeLists.txt`**
- *Purpose:* Root build orchestration — declares the project, C++20 standard, subdirectories (`core`, `daemon`, `app`, `tests`), and pulls in dependency resolution.
- *Key content:* `add_subdirectory(core)`, `add_subdirectory(daemon)`, `add_subdirectory(app)`, `enable_testing(); add_subdirectory(tests)`. Sets `CMAKE_CXX_STANDARD 20`, `CMAKE_CXX_STANDARD_REQUIRED ON`.
- *Dependencies:* Includes `cmake/FetchDependencies.cmake` and `cmake/CompilerWarnings.cmake`.
- *Logic:* Standard top-down CMake composition — no logic beyond wiring subprojects and toggles like `-DBUILD_TESTS=ON`.

**`cmake/CompilerWarnings.cmake`**
- *Purpose:* Centralizes strict warning flags (`-Wall -Wextra -Wpedantic -Werror` on GCC/Clang, `/W4` on MSVC) applied consistently across all targets.
- *Key content:* A function `set_project_warnings(target)` called from each subdirectory's `CMakeLists.txt`.
- *Logic:* Detects compiler ID, appends the matching flag set to the target's `target_compile_options`.

**`cmake/FetchDependencies.cmake`**
- *Purpose:* Declares `FetchContent` blocks for Asio, FTXUI, libsodium, protobuf, SQLCipher (or system `find_package` fallback) so the project builds without manual dependency installation.
- *Key content:* `FetchContent_Declare(asio ...)`, `FetchContent_Declare(ftxui ...)`, etc., followed by `FetchContent_MakeAvailable(...)`.
- *Logic:* Tries `find_package(unofficial-sodium CONFIG)` first (vcpkg-style), falls back to source fetch if not found — keeps builds reproducible on CI and dev machines alike.

**`proto/wire_messages.proto`**
- *Purpose:* Single source of truth for the protobuf schema used for control-plane messages (`HelloMessage`, `TextMessage`, `FileMeta`, `FileAck`, `TypingIndicator`).
- *Key content:* `message HelloMessage { uint32 protocol_version = 1; bytes node_id = 2; bytes ephemeral_pubkey = 3; bytes nonce = 4; }` and siblings for the other opcodes.
- *Dependencies:* Compiled via `protoc` at build time (CMake custom command) into `wire_messages.pb.h/.cc`, consumed by `core/protocol/serializer.cpp`.

### 4.2 `daemon/` — Background Listener Service

**`daemon/main.cpp`**
- *Purpose:* Entry point for the `p2p-daemon` binary. Parses CLI flags (`--port`, `--config`, `--foreground`), sets up logging, and starts the Asio `io_context` event loop.
- *Key functions:* `int main(int argc, char** argv)`.
- *Dependencies:* `daemon_service.hpp`, `util/config.hpp`, `util/logger.hpp`.
- *Logic:* (1) load config from `~/.config/p2p-messenger/daemon.toml`; (2) construct `DaemonService`; (3) install SIGINT/SIGTERM handlers via `asio::signal_set` for graceful shutdown (flush DB, close sockets); (4) call `io_context.run()`.

**`daemon/daemon_service.hpp` / `.cpp`**
- *Purpose:* Top-level composition root for the daemon — owns the `ConnectionListener`, `IpcServer`, and a reference to the shared `Database`.
- *Key classes:* `class DaemonService { public: void start(); private: ConnectionListener listener_; IpcServer ipc_; std::shared_ptr<Database> db_; };`
- *Dependencies:* `connection_listener.hpp`, `ipc_server.hpp`, `core/db/database.hpp`.
- *Logic:* Wires callbacks — e.g., when `ConnectionListener` completes a handshake, it invokes `DaemonService::on_peer_connected(peer_id)`, which (a) persists the message/contact to DB, (b) forwards an event to `IpcServer` for any attached TUI, and (c) triggers `Notifier::show("New chat from " + name)` if no TUI is attached.

**`daemon/connection_listener.hpp` / `.cpp`**
- *Purpose:* Owns the Asio `tcp::acceptor` bound to the configured listen port; accepts inbound connections and hands each off to a `TcpSession` for handshake + framing.
- *Key classes:* `class ConnectionListener { void async_accept_loop(); }`.
- *Dependencies:* `core/net/tcp_session.hpp`, `core/net/handshake.hpp`, Asio.
- *Logic:* Loop: `acceptor_.async_accept(...)` → on success, construct `TcpSession(std::move(socket))`, call `session->start_handshake(identity_keys_)`, keep the session alive in a `std::map<peer_id, shared_ptr<TcpSession>>` owned by `ConnectionManager` (see core/net).

**`daemon/ipc_server.hpp` / `.cpp`**
- *Purpose:* Hosts the Unix Domain Socket endpoint that the foreground TUI connects to; multiplexes daemon-side events out to any connected TUI client(s).
- *Key classes:* `class IpcServer { void broadcast(const IpcEvent&); void on_client_message(const IpcRequest&); }`.
- *Dependencies:* `core/ipc/uds_transport.hpp`, `core/ipc/ipc_protocol.hpp`.
- *Logic:* Accepts UDS connections, reads newline-delimited JSON (or length-prefixed protobuf) requests like `SendMessage`, routes them to `ConnectionManager::send_text(peer_id, text)`, and pushes `NewMessage`/`TransferProgress` events back down to the client as they occur.

**`daemon/notifier/notifier.hpp`**
- *Purpose:* Platform-agnostic interface: `class INotifier { virtual void show(std::string title, std::string body) = 0; };` plus a factory `create_platform_notifier()`.
- *Dependencies:* None directly — each `.cpp` implements it per-OS.

**`daemon/notifier/notifier_linux.cpp`**
- *Purpose:* Implements `INotifier` using D-Bus `org.freedesktop.Notifications.Notify` (via `libnotify` or raw D-Bus calls through `sd-bus`/`libdbus`).
- *Logic:* Opens a D-Bus session connection once at startup, calls `Notify(app_name, replaces_id, icon, summary, body, actions, hints, expire_timeout)` per notification.

**`daemon/notifier/notifier_macos.mm`**
- *Purpose:* Objective-C++ bridge implementing `INotifier` using `NSUserNotificationCenter` / `UNUserNotificationCenter`.
- *Logic:* Compiled only on Apple targets (`.mm` extension signals Obj-C++ to CMake); wraps `UNMutableNotificationContent` and schedules via `UNUserNotificationCenter.currentNotificationCenter`.

**`daemon/notifier/notifier_windows.cpp`**
- *Purpose:* Implements `INotifier` using the WinRT `ToastNotificationManager` API (or a simpler `Shell_NotifyIcon` balloon tip fallback for minimal dependency footprint).
- *Logic:* Builds a toast XML template, creates a `ToastNotification`, shows it via `ToastNotifier`.

### 4.3 `app/` — Foreground TUI

**`app/main.cpp`**
- *Purpose:* Entry point for `p2p-term`. Connects to the daemon's UDS; if the daemon isn't running, optionally spawns it (`fork+exec` on POSIX, `CreateProcess` on Windows) before proceeding.
- *Logic:* (1) resolve UDS path via `util/paths.hpp`; (2) attempt connect with retry/backoff; (3) construct `AppController`; (4) call `AppController::run()` which starts the FTXUI event loop.

**`app/app_controller.hpp` / `.cpp`**
- *Purpose:* Glue between IPC events (from the daemon) and the UI component tree; owns application state (current contact list, active conversation, message history buffer).
- *Key classes:* `class AppController { void on_ipc_event(const IpcEvent&); void send_message(std::string text); void send_file(std::string path); }`.
- *Dependencies:* `ipc_client.hpp`, `ui/ui_root.hpp`.
- *Logic:* Subscribes to `IpcClient`'s event stream; on `NewMessage`, appends to the in-memory chat buffer and triggers an FTXUI re-render; on user input events from `InputBox`, calls `IpcClient::send(SendMessage{...})`.

**`app/ipc_client.hpp` / `.cpp`**
- *Purpose:* Client-side counterpart to `daemon/ipc_server` — owns the UDS connection, serializes outbound requests, deserializes inbound events on a background read thread (or Asio strand) and posts them to the UI thread via a thread-safe queue.
- *Key classes:* `class IpcClient { void send(IpcRequest); std::function<void(IpcEvent)> on_event; }`.
- *Dependencies:* `core/ipc/uds_transport.hpp`, `core/ipc/ipc_protocol.hpp`.

**`app/ui/ui_root.hpp` / `.cpp`**
- *Purpose:* Top-level FTXUI component that composes `ContactListView` (left pane), `ChatView` (right pane, top), and `InputBox` (right pane, bottom) into a split-screen layout, and owns the main render loop (`ftxui::ScreenInteractive`).
- *Key classes:* `class UiRoot : public ftxui::ComponentBase`.
- *Logic:* Uses `ftxui::Container::Horizontal({contact_list, right_pane})` and `Renderer` wrapping to build the final layout; handles global key bindings (Ctrl+C to quit, Tab to switch panes).

**`app/ui/chat_view.hpp` / `.cpp`**
- *Purpose:* Renders the scrollable message history for the currently selected contact, including inline media thumbnails/placeholders.
- *Key classes:* `class ChatView : public ftxui::ComponentBase`.
- *Logic:* Iterates the `AppController`'s message buffer for the active `peer_id`, renders each as a bubble-style line (`[12:03] Alice: hello`), and for media messages renders `[📷 photo.jpg — press Enter to view]` calling into `MediaPreview` on activation.

**`app/ui/contact_list_view.hpp` / `.cpp`**
- *Purpose:* Renders the sidebar list of contacts with online/offline indicators (derived from whether `ConnectionManager` currently has an active session for that `peer_id`).
- *Key classes:* `class ContactListView : public ftxui::ComponentBase`.

**`app/ui/input_box.hpp` / `.cpp`**
- *Purpose:* Text input component for composing messages; also handles special commands (e.g., `/send path/to/file.jpg` to trigger a file transfer, `/connect ip:port` to add/dial a new peer).
- *Key classes:* `class InputBox : public ftxui::ComponentBase`.
- *Logic:* On Enter keypress, parses the buffer — if it starts with `/`, dispatches a command handler; otherwise calls `AppController::send_message(buffer)`.

**`app/ui/media_preview.hpp` / `.cpp`**
- *Purpose:* Handles in-terminal image rendering (Kitty graphics protocol / iTerm2 inline images / Sixel) with fallback to "open externally" messaging.
- *Logic:* Detects `$TERM`/`$TERM_PROGRAM` to pick a rendering strategy; for video/audio, always falls back to `preview_launcher` (external OS player) since terminal video playback isn't practical.

**`app/ui/theme.hpp`**
- *Purpose:* Central color/style constants (FTXUI `Color` values, box-drawing style) so the whole UI has a consistent look.

### 4.4 `core/net/` — Networking Primitives

**`core/net/tcp_session.hpp` / `.cpp`**
- *Purpose:* Wraps a single Asio `tcp::socket` plus its handshake state and session crypto context; represents one live connection to one peer.
- *Key classes:* `class TcpSession : public std::enable_shared_from_this<TcpSession>`.
- *Key functions:* `start_handshake()`, `async_send_frame(Frame)`, `async_read_loop()`.
- *Dependencies:* `frame_codec.hpp`, `handshake.hpp`, `crypto/session_crypto.hpp`, Asio.
- *Logic:* State machine: `Connecting → Handshaking → Established → Closed`. In `Established`, runs a continuous `async_read_some` loop that feeds bytes into `FrameCodec` which reassembles complete frames (handles TCP's stream/no-message-boundaries nature) and decrypts them before dispatching to registered handlers.

**`core/net/connection_manager.hpp` / `.cpp`**
- *Purpose:* Owns the collection of active `TcpSession`s keyed by `peer_id`; is the single point of truth other modules (`daemon_service`, `ipc_server`) call into to "send a message to peer X" without knowing socket-level details.
- *Key classes:* `class ConnectionManager { void send_text(peer_id, text); void send_file(peer_id, path); std::shared_ptr<TcpSession> get_or_dial(peer_id); }`.
- *Logic:* If no live session exists for a `peer_id`, looks up its last-known `ip:port` from `ContactRepository` and dials out (`tcp::resolver` + `async_connect`), then proceeds through the same handshake path as inbound.

**`core/net/handshake.hpp` / `.cpp`**
- *Purpose:* Implements the exact handshake sequence from §2.2 — Hello exchange, X25519 ECDH, HKDF key derivation, TOFU fingerprint check.
- *Key functions:* `HandshakeResult perform_handshake(TcpSession&, IdentityKeys&, ContactRepository&)`.
- *Dependencies:* `crypto/identity_keys.hpp`, `crypto/session_crypto.hpp`, `protocol/serializer.hpp`.
- *Logic:* Step-by-step per §2.2, returning either `Established{session_key, verified_peer_id}` or an error (`FingerprintMismatch`, `Timeout`, `ProtocolVersionMismatch`).

**`core/net/frame_codec.hpp` / `.cpp`**
- *Purpose:* Encodes/decodes the `[length][opcode][nonce][ciphertext]` wire frame described in §2.3; handles partial-read buffering since TCP delivers a byte stream, not discrete messages.
- *Key classes:* `class FrameCodec { std::optional<Frame> try_extract(std::vector<uint8_t>& buffer); std::vector<uint8_t> encode(const Frame&); }`.
- *Logic:* Maintains an internal `std::deque<uint8_t>` accumulator; on each socket read, appends bytes then loops extracting complete frames while `buffer.size() >= declared_length`.

### 4.5 `core/protocol/` — Message Schemas & File Transfer Logic

**`core/protocol/message_types.hpp`**
- *Purpose:* Plain C++ structs mirroring the protobuf-generated types but used internally in application logic (keeps protobuf-generated headers isolated to the serialization boundary).
- *Key types:* `struct TextMessage { std::string peer_id; std::string body; int64_t timestamp; };`, `struct FileMeta { ... };`.

**`core/protocol/serializer.hpp` / `.cpp`**
- *Purpose:* Converts between internal structs (`message_types.hpp`) and protobuf wire types (`wire_messages.pb.h`), and between protobuf and the `Frame` byte payload used by `frame_codec`.
- *Key functions:* `std::vector<uint8_t> serialize(const TextMessage&); TextMessage deserialize_text(const std::vector<uint8_t>&);`

**`core/protocol/file_transfer.hpp` / `.cpp`**
- *Purpose:* Orchestrates the multi-frame file transfer flow (§2.3 step 1-5) — chunking on send, reassembly + integrity check on receive, resumable state tracking.
- *Key classes:* `class FileSender { void start(path, peer_id); }`, `class FileReceiver { void on_meta(FileMeta); void on_chunk(chunk_index, bytes); }`.
- *Dependencies:* `media/chunked_transfer.hpp`, `db/media_store.hpp`, libsodium (for streaming SHA-256 via `crypto_hash_sha256_update`).
- *Logic:* `FileReceiver` keeps a `std::vector<bool> received_chunks` bitmap; on each chunk, writes to the `.partial` file at the correct offset (`pwrite`/`seekp`), updates the bitmap, and once all bits are set, verifies the hash and calls `MediaStore::commit(file_id)`.

### 4.6 `core/crypto/` — Cryptographic Primitives

**`core/crypto/identity_keys.hpp` / `.cpp`**
- *Purpose:* Manages the node's long-term Ed25519 identity keypair (generated once on first run, stored encrypted in the local config directory).
- *Key classes:* `class IdentityKeys { static IdentityKeys load_or_generate(path); std::array<uint8_t,32> public_key() const; }`.
- *Dependencies:* libsodium `crypto_sign_keypair`.

**`core/crypto/session_crypto.hpp` / `.cpp`**
- *Purpose:* Implements X25519 ECDH + HKDF key derivation + XChaCha20-Poly1305 encrypt/decrypt used per-session.
- *Key functions:* `SessionKey derive_session_key(priv, their_pub); std::vector<uint8_t> encrypt(SessionKey&, nonce, plaintext); std::vector<uint8_t> decrypt(...);`
- *Dependencies:* libsodium (`crypto_scalarmult`, `crypto_kdf_hkdf_sha256_extract/expand`, `crypto_aead_xchacha20poly1305_ietf_*`).

**`core/crypto/secure_random.hpp`**
- *Purpose:* Thin wrapper over `randombytes_buf` (libsodium's CSPRNG) for nonce/salt generation — centralizing this avoids anyone accidentally using `std::rand()` for crypto material.

### 4.7 `core/db/` — Persistence Layer

**`core/db/database.hpp` / `.cpp`**
- *Purpose:* Owns the single SQLCipher-backed SQLite connection, applies the `schema.sql` migration on first run, exposes a minimal prepared-statement helper (`exec`, `query`) used by the repository classes.
- *Key classes:* `class Database { sqlite3* handle(); void run_migrations(); }`.
- *Logic:* Opens with `PRAGMA key = '<derived-key>'` (key derived from a user passphrase via `libsodium`'s `crypto_pwhash`, never stored in plaintext), then `PRAGMA journal_mode=WAL` for concurrent read/write safety between the daemon and any short-lived CLI utility commands.

**`core/db/schema.sql`**
- *Purpose:* DDL defining `contacts(peer_id, display_name, public_key, last_ip, last_port, trusted_at)`, `messages(id, peer_id, direction, body, sent_at, delivered)`, `media(file_id, peer_id, filename, mime_type, size, sha256, local_path, received_at)`.

**`core/db/message_repository.hpp` / `.cpp`**
- *Purpose:* CRUD + query layer for the `messages` table (insert new message, fetch last N for a peer, mark delivered).
- *Key classes:* `class MessageRepository { void insert(TextMessage); std::vector<TextMessage> recent(peer_id, limit); }`.

**`core/db/contact_repository.hpp` / `.cpp`**
- *Purpose:* CRUD for `contacts` — used by `handshake.cpp` for TOFU lookups and by the TUI's `/connect` command to add new peers.

**`core/db/media_store.hpp` / `.cpp`**
- *Purpose:* Manages the on-disk media directory layout (`~/.local/share/p2p-messenger/media/{peer_id}/`) and the corresponding `media` table rows; provides `commit(file_id)` to move a verified `.partial` file into permanent storage.

### 4.8 `core/media/` — Media Handling Beyond Raw Transfer

**`core/media/media_handler.hpp` / `.cpp`**
- *Purpose:* High-level façade the TUI/daemon call for "send this file" / "a file just finished downloading" — coordinates `FileSender`/`FileReceiver` (protocol layer) with `MediaStore` (DB layer) and `PreviewLauncher` (UX layer).

**`core/media/chunked_transfer.hpp` / `.cpp`**
- *Purpose:* Low-level chunk iterator over a file on disk — `std::optional<Chunk> next()` — used by `FileSender` so the transfer logic doesn't need to know about buffered I/O details directly.

**`core/media/preview_launcher.hpp` / `.cpp`**
- *Purpose:* Cross-platform "open this file with the OS default handler" utility (`xdg-open`, `open`, `start`), invoked when the user selects a received media message they can't preview inline.

### 4.9 `core/ipc/` — Local IPC Transport

**`core/ipc/ipc_protocol.hpp`**
- *Purpose:* Defines the shared request/event vocabulary between daemon and TUI (`IpcRequest` variant: `SendMessage | SendFile | ListContacts | Subscribe`; `IpcEvent` variant: `NewMessage | IncomingConnection | TransferProgress | ContactList`).

**`core/ipc/uds_transport.hpp` / `.cpp`**
- *Purpose:* Thin cross-platform abstraction over Unix Domain Sockets (POSIX) / Named Pipes (Windows, behind `#ifdef _WIN32`), exposing a simple `Transport` interface (`connect`, `listen`, `async_read_line`, `async_write`).

### 4.10 `core/util/` — Cross-Cutting Concerns

**`core/util/logger.hpp` / `.cpp`**
- *Purpose:* Lightweight structured logging (level, timestamp, module tag) writing to `~/.local/state/p2p-messenger/daemon.log` with rotation; daemon logs here since it has no terminal attached most of the time.

**`core/util/config.hpp` / `.cpp`**
- *Purpose:* Loads/saves TOML config (`listen_port`, `data_dir`, `notification_enabled`, `chunk_size`).

**`core/util/paths.hpp` / `.cpp`**
- *Purpose:* Resolves platform-correct XDG/AppData paths for config, data, and the IPC socket/pipe name.

**`core/util/result.hpp`**
- *Purpose:* A small `Result<T, Error>` / `std::expected`-style helper (or actual `std::expected<T,E>` if targeting C++23-capable compilers) used throughout for explicit error handling instead of exceptions on hot network paths.

### 4.11 `tests/`

- **`test_frame_codec.cpp`** — round-trips encode/decode, feeds partial/fragmented buffers to verify the accumulator logic handles TCP-style partial reads.
- **`test_handshake.cpp`** — runs two in-process `TcpSession`s over a loopback pair (or a mocked transport) to verify key agreement produces matching session keys and that fingerprint mismatch is correctly rejected.
- **`test_db_repository.cpp`** — exercises `MessageRepository`/`ContactRepository` against an in-memory SQLite DB.
- **`test_media_chunking.cpp`** — verifies chunk/reassembly + SHA-256 integrity check against corrupted/reordered chunk scenarios.

### 4.12 `scripts/` — Service Installation

- **`install_daemon_linux.sh`** — installs a `systemd --user` unit (`p2p-daemon.service`) with `WantedBy=default.target`, enables + starts it.
- **`install_daemon_macos.sh`** — installs a `launchd` `.plist` into `~/Library/LaunchAgents/`, `launchctl load`s it.
- **`install_daemon_windows.ps1`** — registers the daemon as a Windows service (via `sc.exe create` or `New-Service`) or a Scheduled Task set to run at logon, whichever the user prefers (documented tradeoffs: services need admin rights, logon tasks don't).

---

## 5. Step-by-Step Development Roadmap

### Phase 1 — Socket & Framing Baseline
- Set up CMake skeleton, vendor Asio + FTXUI + libsodium via `FetchDependencies.cmake`.
- Implement `frame_codec` and a bare `tcp_session` that can send/receive **unencrypted** length-prefixed frames between two local processes on `127.0.0.1`.
- Test: two CLI processes exchange plaintext "ping"/"pong" frames over loopback. No UI, no crypto, no DB yet.

### Phase 2 — Handshake, Identity & Encryption
- Implement `identity_keys`, `session_crypto`, and the full `handshake.cpp` flow from §2.2.
- Add TOFU fingerprint storage using a temporary flat file (DB comes next phase).
- Test: two processes perform a real X25519 handshake, derive matching session keys, and exchange AEAD-encrypted frames; deliberately corrupt a frame in a test to confirm decryption fails safely.

### Phase 3 — Persistence & Text Messaging End-to-End
- Stand up `core/db` (SQLCipher schema, repositories).
- Wire `connection_manager` + `message_repository` so incoming/outgoing `TextMessage`s are persisted and can be replayed.
- Build a **minimal** `app/main.cpp` (even a plain `std::cin`/`std::cout` loop before FTXUI) to manually send/receive text between two machines/terminals.
- Test: full text chat working over LAN or Tailscale IP, message history surviving a process restart (read back from SQLite).

### Phase 4 — TUI, Daemon Split & IPC
- Build out the real FTXUI `ui/` components (`chat_view`, `contact_list_view`, `input_box`, `ui_root`).
- Split the single test binary into `p2p-daemon` (owns the TCP listener + DB) and `p2p-term` (TUI only), connected via `core/ipc` (UDS).
- Implement `notifier_*` for your primary OS first; stub the others.
- Test: daemon runs headless in a terminal tab; launching `p2p-term` attaches, shows contact list and history; closing `p2p-term` and reopening it re-attaches without losing daemon-side connections.

### Phase 5 — Media Transfer, Preview & Service Packaging
- Implement `file_transfer`, `chunked_transfer`, `media_store`, `preview_launcher`, and the inline preview logic in `media_preview` (Kitty/iTerm2/Sixel detection with graceful fallback).
- Add resumable transfer support (partial-file bitmap tracking) and test by killing a transfer mid-stream and resuming.
- Write the `scripts/install_daemon_*` service files and validate the daemon survives logout/reboot and correctly re-notifies on new connections.
- Final integration test: send a photo and a short video between two real machines over Tailscale, confirm SQLite `media` rows, on-disk files under `media_store`, and in-terminal preview all line up; run the `tests/` suite in CI (GitHub Actions matrix: Linux/macOS/Windows).

---

### Closing Notes on Scope Discipline

This is a substantial system even at "v1." The roadmap above is ordered so each phase produces something independently testable and demoable — resist the temptation to build the TUI or media pipeline before the raw encrypted socket layer is solid, since every later phase depends on `frame_codec`/`handshake` being correct. Full Double Ratchet forward secrecy, NAT hole-punching, and multi-device sync are reasonable v2+ items explicitly out of scope here.
