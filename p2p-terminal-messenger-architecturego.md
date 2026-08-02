# P2P Terminal Messaging Application — Production-Grade Architecture Guide
**Role:** Principal Systems Engineer & GoLang Software Architect  
**Stack:** Go 1.22+, Pure P2P, SQLite, TUI, Background Daemon  
**Last Updated:** 2026

---

## Table of Contents

1. [Tech Stack Selection & Alternatives](#1-tech-stack-selection--alternatives)
2. [System Architecture & Protocol Design](#2-system-architecture--protocol-design)
3. [Complete Directory & File Structure](#3-complete-directory--file-structure)
4. [File-by-File Detailed Explanation](#4-file-by-file-detailed-explanation)
5. [Step-by-Step Development Roadmap](#5-step-by-step-development-roadmap)

---

## 1. Tech Stack Selection & Alternatives

### 1.1 Primary Recommendation: GoLang

Go is the optimal choice for this project because:
- Goroutines make concurrent socket handling nearly trivial
- Single binary deployment with zero runtime dependency
- CGO interop for SQLCipher and libnotify
- Cross-platform compilation to Linux/macOS/Windows from one codebase
- Excellent standard library (`net`, `crypto/tls`, `os/exec`) covers 70% of requirements natively

#### Networking & Async I/O

| Library | Role | Rationale |
|---|---|---|
| `net` (stdlib) | Raw TCP/UDP sockets | Zero-dep, goroutine-per-conn model is clean and idiomatic |
| `golang.org/x/net` | Extended network primitives | IDNA, proxy detection, netutil helpers |
| `github.com/quic-go/quic-go` | QUIC transport (optional) | 0-RTT reconnect, multiplexed streams ideal for media + text on same conn |
| `golang.org/x/crypto` | TLS 1.3, X25519, ChaCha20 | Used for the E2EE handshake layer |

**Recommendation:** Start with raw `net.TCPConn` for the baseline. Optionally layer QUIC for media streams in Phase 4.

#### Terminal UI

| Library | Role | Rationale |
|---|---|---|
| `github.com/charmbracelet/bubbletea` | Primary TUI framework | Elm Architecture (Model-Update-View), composable, testable |
| `github.com/charmbracelet/lipgloss` | TUI styling/layout | Flexbox-like primitives for terminal; borders, colors, sizing |
| `github.com/charmbracelet/bubbles` | TUI component library | TextInput, Viewport, Spinner, Progress bar (file transfer) |
| `github.com/charmbracelet/glamour` | Markdown rendering | Optional: render formatted messages inline |
| `github.com/muesli/termenv` | Terminal capability detection | 256-color / TrueColor / basic fallback |

#### Local Database & Encryption

| Library | Role | Rationale |
|---|---|---|
| `github.com/mattn/go-sqlite3` | SQLite3 CGO driver | Battle-tested, full SQL support |
| `github.com/mutecomm/go-sqlcipher` | SQLCipher (encrypted SQLite) | AES-256-CBC on the entire DB file; no plaintext at rest |
| `golang.org/x/crypto/nacl/box` | X25519+XSalsa20+Poly1305 | NaCl box for E2EE message/file encryption |
| `golang.org/x/crypto/argon2` | Key derivation | Argon2id for deriving DB encryption key from user passphrase |
| `github.com/google/uuid` | UUID generation | Message/file IDs |

#### Background Service & Desktop Notifications

| Library | Role | Rationale |
|---|---|---|
| `github.com/gen2brain/beeep` | Cross-platform notifications | libnotify (Linux), osascript (macOS), Win32 (Windows) — single API |
| `github.com/kardianos/service` | OS service registration | Installs daemon as systemd/launchd/Windows Service |
| `github.com/nightlyone/lockfile` | PID file locking | Prevents multiple daemon instances |

#### Serialization & Protocol

| Library | Role | Rationale |
|---|---|---|
| `google.golang.org/protobuf` | Protocol Buffers v2 | Typed binary framing; versioned message schemas |
| `github.com/klauspost/compress/zstd` | Zstd compression | Compress media metadata and large text payloads |

**Why Protobuf over FlatBuffers/TLV?**  
Protobuf gives you schema evolution (adding fields without breaking old peers), code generation in Go, and widespread tooling. FlatBuffers has zero-copy deserialization advantage which matters for >100MB payloads — add it as an optimization for raw media chunks in Phase 4 if benchmarks warrant it. Custom TLV is only appropriate if you need to avoid all external dependencies entirely.

---

### 1.2 Alternative Stack Comparison

#### Rust (Tokio + Ratatui)

```
Networking:   tokio::net, tokio-rustls, quinn (QUIC)
TUI:          ratatui + crossterm
Database:     rusqlite + sqlcipher-sys
Crypto:       ring, rustls, sodiumoxide
Notifications: notify-rust
```

| Dimension | Go | Rust |
|---|---|---|
| **Performance** | ~95% of Rust for I/O-bound workloads; GC pauses <2ms | Marginally faster for CPU-bound; zero GC |
| **Memory Footprint** | 8–15 MB RSS for daemon | 3–6 MB RSS; no GC overhead |
| **Build Complexity** | `go build ./...` — single command, minutes | Cargo is excellent but compile times 3–5× slower; lifetimes add friction |
| **Async Model** | Goroutines (OS-thread M:N) — intuitive concurrency | async/await + Tokio — powerful but explicit; `.await` pollution |
| **FFI/CGO** | CGO for SQLCipher (1 flag) | bindgen for C libs — more setup but safer |
| **Verdict** | ✅ Best for this project | Better if sub-5MB binary or hard real-time is required |

#### C++ (Asio + FTXUI/ncurses)

```
Networking:   Asio (standalone), libuv
TUI:          FTXUI, ncurses/PDCurses
Database:     SQLiteCpp, sqlcipher
Crypto:       libsodium, OpenSSL
Notifications: libnotify, Win32
```

| Dimension | Go | C++ |
|---|---|---|
| **Performance** | Near-equivalent for networking | Potentially fastest; full control |
| **Memory Footprint** | Larger due to goroutine stacks | Smallest possible — manual control |
| **Build Complexity** | Trivial cross-compile | CMake + vcpkg/Conan + platform libs = high friction |
| **Safety** | Memory-safe by default | Manual memory management; UB risk |
| **Portability** | Single `GOARCH`/`GOOS` flag | Toolchain per platform |
| **Verdict** | ✅ Best for this project | Only if embedded/bare-metal target |

**Conclusion:** Go gives you 95% of Rust/C++ performance with 20% of the operational complexity. For a local P2P tool that will be maintained and extended by a small team, Go is unambiguously the right choice.

---

## 2. System Architecture & Protocol Design

### 2.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        NODE A (Local)                           │
│                                                                 │
│  ┌──────────────┐    IPC (Unix Socket)    ┌──────────────────┐  │
│  │  Background  │◄──────────────────────►│   TUI App (fg)   │  │
│  │   Daemon     │                         │  (bubbletea)     │  │
│  │  (listener)  │                         │                  │  │
│  └──────┬───────┘                         └────────┬─────────┘  │
│         │ TCP/QUIC                                 │            │
│         │                                          │            │
│  ┌──────▼───────┐                         ┌────────▼─────────┐  │
│  │  Net Layer   │                         │   SQLite (enc)   │  │
│  │  (Protocol)  │                         │  Messages/Files  │  │
│  └──────────────┘                         └──────────────────┘  │
└───────────────────────────────┬─────────────────────────────────┘
                                │  TCP 0.0.0.0:7337
                                │  (Static IP / LAN / Tailscale)
┌───────────────────────────────▼─────────────────────────────────┐
│                        NODE B (Remote)                           │
│                   (Mirror of Node A)                             │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 Connection Flow & Handshake Protocol

The handshake uses a **3-phase Noise_XX pattern** over a raw TCP connection:

```
Phase 1 — TCP Connect
─────────────────────
Node A                              Node B (daemon listening :7337)
  │                                     │
  │──── TCP SYN ───────────────────────►│
  │◄─── TCP SYN-ACK ────────────────────│
  │──── TCP ACK ───────────────────────►│
  
Phase 2 — Application Handshake (Binary Framing over TCP)
──────────────────────────────────────────────────────────
  │                                     │
  │── [HELLO frame] ───────────────────►│
  │   {version:1, ephemeral_pub_key}    │
  │                                     │
  │◄── [HELLO_ACK frame] ───────────────│
  │   {version:1, ephemeral_pub_key,    │
  │    static_pub_key_enc,              │
  │    identity_proof}                  │
  │                                     │
  │── [VERIFY frame] ──────────────────►│
  │   {static_pub_key_enc,              │
  │    identity_proof,                  │
  │    session_key_confirmation}        │
  │                                     │
  │◄── [READY frame] ───────────────────│
  │   {peer_alias, capabilities}        │
  
Phase 3 — Encrypted Session
───────────────────────────
All subsequent frames are encrypted with ChaCha20-Poly1305
using the negotiated shared session key (X25519 DH).
```

**Key Exchange Detail:**
1. Both nodes generate an ephemeral X25519 keypair per session
2. DH shared secret = `X25519(ephemeral_private, peer_ephemeral_public)`
3. Session key = `HKDF-SHA256(shared_secret, "p2pmsg-v1")`
4. Static identity keypairs (long-term) are stored encrypted in SQLite
5. Peer fingerprints (SHA256 of static public key) are persisted for TOFU (Trust On First Use) verification

### 2.3 Wire Protocol — Frame Format

Every frame on the wire follows this binary layout (big-endian):

```
┌──────────┬──────────┬──────────┬──────────────────────────┬──────────┐
│ Magic    │ Version  │ Frame    │ Payload Length           │ Payload  │
│ 2 bytes  │ 1 byte   │ Type     │ 4 bytes (uint32)         │ N bytes  │
│ 0xP2PM   │ 0x01     │ 1 byte   │                          │          │
└──────────┴──────────┴──────────┴──────────────────────────┴──────────┘
Total header: 8 bytes

Frame Types:
  0x01  HELLO          — Initiate handshake
  0x02  HELLO_ACK      — Respond to handshake
  0x03  VERIFY         — Complete handshake
  0x04  READY          — Session established
  0x05  TEXT_MSG       — Text message
  0x06  FILE_OFFER     — Announce incoming file transfer
  0x07  FILE_ACCEPT    — Accept file transfer
  0x08  FILE_REJECT    — Decline file transfer
  0x09  FILE_CHUNK     — Binary chunk of file data
  0x0A  FILE_COMPLETE  — All chunks sent, provide checksum
  0x0B  ACK            — Acknowledge receipt
  0x0C  PING           — Keepalive ping
  0x0D  PONG           — Keepalive pong
  0x0E  DISCONNECT     — Graceful disconnect notification
  0x0F  TYPING         — Typing indicator
```

**Payload Encoding:** Protobuf for all frame types except `FILE_CHUNK`, which uses raw bytes after an 8-byte chunk header to avoid serialization overhead on large binary data.

### 2.4 File Transfer Protocol

```
Sender                                    Receiver
  │                                           │
  │── FILE_OFFER ─────────────────────────►  │
  │   {file_id, name, size, mime,            │
  │    sha256_hash, chunk_size: 64KB}        │
  │                                           │
  │◄── FILE_ACCEPT ──────────────────────── │
  │   {file_id, resume_from_chunk: 0}        │  ← supports resume!
  │                                           │
  │── FILE_CHUNK (seq=0) ──────────────────► │
  │   [8-byte header][64KB raw bytes]         │
  │                                           │
  │◄── ACK(seq=0) ─────────────────────────  │
  │                                           │
  │── FILE_CHUNK (seq=1..N) ───────────────► │
  │   [windowed: up to 4 in-flight chunks]   │
  │                                           │
  │── FILE_COMPLETE ───────────────────────► │
  │   {file_id, total_chunks, sha256}        │
  │                                           │
  │◄── ACK(COMPLETE) ──────────────────────  │
  │   {verified: true}                        │

Chunk Header (8 bytes):
  [4 bytes: sequence number][4 bytes: chunk length]

Window Control:
  - Default window: 4 in-flight chunks
  - Adaptive: reduce window on repeated NACK, increase on clean ACK runs
  - Resume: receiver tracks last acked chunk in DB; FILE_ACCEPT.resume_from signals where to restart
```

### 2.5 Background Daemon Architecture

The daemon and TUI communicate via a **Unix Domain Socket** (Linux/macOS) or **Named Pipe** (Windows):

```
IPC Socket path: /tmp/p2pmsg-{uid}.sock   (Linux/macOS)
Named Pipe:      \\.\pipe\p2pmsg-{uid}     (Windows)

┌─────────────────────────────────────────────────────────────────┐
│                     Daemon Process                              │
│                                                                 │
│   ┌─────────────┐     ┌──────────────┐     ┌───────────────┐   │
│   │ TCP Listener│     │ IPC Server   │     │ Notification  │   │
│   │ :7337       │────►│ Unix Socket  │────►│ Manager       │   │
│   │             │     │              │     │ (beeep)       │   │
│   └─────────────┘     └──────┬───────┘     └───────────────┘   │
│                              │                                  │
│                        ┌─────▼──────┐                          │
│                        │ Event Bus  │                          │
│                        │ (channels) │                          │
│                        └────────────┘                          │
└──────────────────────────────────────────────────────────────────┘
                               │ IPC
┌──────────────────────────────▼───────────────────────────────────┐
│                      TUI Process                                 │
│                                                                  │
│   ┌─────────────┐     ┌──────────────┐     ┌───────────────┐    │
│   │ IPC Client  │────►│ bubbletea    │────►│ Render Engine │    │
│   │             │     │ Model        │     │               │    │
│   └─────────────┘     └──────────────┘     └───────────────┘    │
└──────────────────────────────────────────────────────────────────┘

IPC Message Format (JSON-Lines over socket):
{"type":"INCOMING_MSG","peer":"alice","preview":"Hey there!","ts":1712345678}
{"type":"FILE_OFFER","peer":"alice","filename":"photo.jpg","size":2048576}
{"type":"PEER_CONNECTED","peer":"alice","addr":"192.168.1.50:7337"}
{"type":"PEER_DISCONNECTED","peer":"alice"}
{"type":"LAUNCH_TUI","peer":"alice"}   ← daemon spawns/focuses TUI
```

**Daemon Startup Sequence:**
1. Attempt to acquire PID lockfile `/var/run/p2pmsg.pid`
2. If locked, signal existing daemon to print status and exit
3. Bind TCP `:7337` (configurable) for P2P connections
4. Bind IPC socket for TUI communication
5. Start keepalive ticker (30s PING to all connected peers)
6. Register with OS service manager if `--install` flag passed

---

## 3. Complete Directory & File Structure

```
p2pmsg/
├── cmd/
│   ├── p2pmsg/
│   │   └── main.go                    # TUI application entry point
│   └── p2pmsgd/
│       └── main.go                    # Background daemon entry point
│
├── internal/
│   ├── config/
│   │   ├── config.go                  # Config struct, defaults, validation
│   │   └── loader.go                  # Load/save from TOML file + env vars
│   │
│   ├── crypto/
│   │   ├── identity.go                # Long-term keypair generation & storage
│   │   ├── session.go                 # Per-session X25519 DH + HKDF
│   │   ├── encrypt.go                 # ChaCha20-Poly1305 encrypt/decrypt
│   │   └── fingerprint.go             # Public key fingerprint display (emoji/hex)
│   │
│   ├── protocol/
│   │   ├── frames.go                  # Frame type constants, header read/write
│   │   ├── handshake.go               # 3-phase handshake state machine
│   │   ├── codec.go                   # Protobuf encode/decode for all frame types
│   │   └── proto/
│   │       ├── messages.proto         # Protobuf schema definitions
│   │       └── messages.pb.go         # Generated Go code (committed)
│   │
│   ├── net/
│   │   ├── listener.go                # TCP accept loop, connection manager
│   │   ├── dialer.go                  # Outbound TCP connect with retry/backoff
│   │   ├── peer.go                    # Peer struct: conn, state, send channel
│   │   ├── registry.go                # Active peer registry (thread-safe map)
│   │   └── keepalive.go               # PING/PONG background ticker
│   │
│   ├── transfer/
│   │   ├── sender.go                  # File chunking, windowed send, progress
│   │   ├── receiver.go                # Chunk assembly, checksum verify, resume
│   │   ├── tracker.go                 # In-progress transfer state machine
│   │   └── mediatype.go               # MIME detection, media category enum
│   │
│   ├── store/
│   │   ├── db.go                      # SQLite open/close, migrations, WAL mode
│   │   ├── migrations/
│   │   │   ├── 001_initial.sql        # Messages, peers, files schema
│   │   │   ├── 002_transfers.sql      # File transfer tracking table
│   │   │   └── 003_settings.sql       # User settings KV table
│   │   ├── messages.go                # Message CRUD queries
│   │   ├── peers.go                   # Peer/contact CRUD, key trust store
│   │   ├── files.go                   # File metadata CRUD
│   │   └── settings.go                # App settings read/write
│   │
│   ├── ipc/
│   │   ├── server.go                  # Daemon-side IPC server (Unix socket)
│   │   ├── client.go                  # TUI-side IPC client
│   │   └── messages.go                # IPC message type definitions (JSON)
│   │
│   ├── notify/
│   │   ├── notifier.go                # Cross-platform notification dispatcher
│   │   └── icons/
│   │       └── icon.png               # Notification icon (embedded)
│   │
│   ├── tui/
│   │   ├── app.go                     # Root bubbletea Model, Init/Update/View
│   │   ├── screens/
│   │   │   ├── welcome.go             # First-run: alias + key generation
│   │   │   ├── contacts.go            # Contact list screen
│   │   │   ├── chat.go                # Main chat screen (viewport + input)
│   │   │   ├── filepicker.go          # File browser for sending media
│   │   │   └── settings.go            # Settings screen
│   │   ├── components/
│   │   │   ├── message_bubble.go      # Single message render component
│   │   │   ├── progress_bar.go        # File transfer progress component
│   │   │   ├── peer_status.go         # Online/offline indicator
│   │   │   ├── media_preview.go       # Inline sixel/kitty image or open-in-app
│   │   │   └── keybinds.go            # Global keybinding definitions
│   │   └── styles/
│   │       └── theme.go               # Lipgloss style definitions, color theme
│   │
│   └── daemon/
│       ├── service.go                 # kardianos/service lifecycle (Start/Stop)
│       ├── eventbus.go                # Internal event bus (channels + fanout)
│       └── supervisor.go              # TUI process spawn/attach logic
│
├── pkg/
│   └── ringbuf/
│       └── ringbuf.go                 # Generic lock-free ring buffer (for recv)
│
├── assets/
│   └── icon.png                       # Embedded app icon
│
├── scripts/
│   ├── install-linux.sh               # systemd unit install helper
│   ├── install-macos.sh               # launchd plist install helper
│   └── gen-proto.sh                   # protoc code generation script
│
├── docs/
│   ├── ARCHITECTURE.md                # This document (trimmed)
│   ├── PROTOCOL.md                    # Wire protocol specification
│   └── SETUP.md                       # Quick-start guide
│
├── go.mod
├── go.sum
├── Makefile
└── README.md
```

---

## 4. File-by-File Detailed Explanation

---

### `cmd/p2pmsg/main.go` — TUI Entry Point

**Purpose:** Bootstraps the foreground terminal UI application. Parses CLI flags, connects to the daemon via IPC, and hands control to the bubbletea event loop.

**Key Functions:**
- `main()` — flag parsing, config load, IPC connect, bubbletea start
- `connectOrWarn()` — attempts IPC connection to daemon; warns if daemon is not running but allows read-only mode

**Dependencies:** `internal/config`, `internal/ipc`, `internal/tui`, `internal/store`, `github.com/charmbracelet/bubbletea`

**Implementation Logic:**
```
1. Parse flags: --config, --peer (direct connect addr), --db-path
2. Load config from ~/.config/p2pmsg/config.toml
3. Open encrypted SQLite DB (prompt passphrase if first run)
4. Attempt IPC connect to daemon socket
   - If daemon not running: warn user, offer to start daemon or run in offline mode
5. Initialize root TUI model with db handle + ipc client
6. Start bubbletea program with WithAltScreen() + WithMouseCellMotion()
7. On exit: flush pending writes, close DB, send DETACH to daemon
```

---

### `cmd/p2pmsgd/main.go` — Daemon Entry Point

**Purpose:** Entry point for the background listener daemon. Handles `--install`, `--uninstall`, `--start`, `--stop`, `--status` subcommands for OS service management.

**Key Functions:**
- `main()` — subcommand routing
- `runDaemon()` — constructs all subsystems and starts the event loop

**Dependencies:** `internal/config`, `internal/daemon`, `internal/net`, `internal/ipc`, `internal/notify`, `github.com/kardianos/service`

**Implementation Logic:**
```
1. Parse subcommand: install | uninstall | start | stop | status | run
2. For install/uninstall/start/stop: delegate to kardianos/service
3. For run (normal execution):
   a. Acquire PID lockfile; exit if already running
   b. Load config
   c. Open SQLite DB (uses stored key or prompts once at install)
   d. Start TCP listener on config.ListenAddr (default :7337)
   e. Start IPC server on Unix socket
   f. Start event bus
   g. Start keepalive ticker
   h. Block on OS signal (SIGINT/SIGTERM) → graceful shutdown
4. On shutdown: close all peer connections, flush DB, release lockfile
```

---

### `internal/config/config.go` — Configuration Struct

**Purpose:** Central configuration definition. All tunable parameters live here with sane defaults.

**Key Structures:**
```go
type Config struct {
    // Identity
    Alias       string `toml:"alias"`
    ListenAddr  string `toml:"listen_addr"`   // default: "0.0.0.0:7337"
    
    // Storage
    DBPath      string `toml:"db_path"`        // default: ~/.local/share/p2pmsg/data.db
    MediaDir    string `toml:"media_dir"`       // default: ~/p2pmsg-media/
    
    // Network
    DialTimeout  time.Duration `toml:"dial_timeout"`   // default: 10s
    ChunkSize    int           `toml:"chunk_size"`      // default: 65536 (64KB)
    TransferWindow int         `toml:"transfer_window"` // default: 4 chunks
    
    // IPC
    IPCSocketPath string `toml:"ipc_socket_path"` // default: /tmp/p2pmsg-{uid}.sock
    
    // UI
    Theme        string `toml:"theme"`   // "dark" | "light" | "auto"
    TimeFormat   string `toml:"time_format"` // "12h" | "24h"
    
    // Notifications
    NotifyEnabled bool   `toml:"notify_enabled"`
    NotifySound   bool   `toml:"notify_sound"`
}
```

**Dependencies:** `github.com/BurntSushi/toml`

---

### `internal/config/loader.go` — Config Loader

**Purpose:** Reads config from TOML file, applies environment variable overrides, and validates all fields.

**Key Functions:**
- `Load(path string) (*Config, error)` — reads TOML, applies env overrides
- `Save(cfg *Config, path string) error` — writes updated config
- `Validate(cfg *Config) error` — checks addr format, paths writable, etc.
- `DefaultConfigPath() string` — OS-aware config file location

**Implementation Logic:**
```
1. Resolve path: if empty, use XDG_CONFIG_HOME/p2pmsg/config.toml
2. If file doesn't exist: write defaults, return defaults (first-run)
3. Decode TOML into Config struct
4. Override with env vars: P2PMSG_ALIAS, P2PMSG_LISTEN_ADDR, P2PMSG_DB_PATH
5. Call Validate(): fail fast on bad listen addr, unwritable paths
6. Return populated Config
```

---

### `internal/crypto/identity.go` — Long-Term Identity Keys

**Purpose:** Generates, stores, and loads the user's long-term Ed25519 signing keypair and X25519 encryption keypair. These represent the user's cryptographic identity.

**Key Functions:**
- `GenerateIdentity() (*Identity, error)` — generates fresh keypair pair
- `LoadIdentity(db *store.DB) (*Identity, error)` — loads from encrypted DB
- `SaveIdentity(id *Identity, db *store.DB) error` — persists to DB
- `ExportPublicKey(id *Identity) []byte` — serialized public key for sharing

**Key Structures:**
```go
type Identity struct {
    SignPrivKey  ed25519.PrivateKey
    SignPubKey   ed25519.PublicKey
    DHPrivKey    [32]byte   // X25519 private key
    DHPubKey     [32]byte   // X25519 public key
    Fingerprint  string     // SHA256(DHPubKey) hex
}
```

**Implementation Logic:**
```
1. GenerateIdentity:
   a. Generate Ed25519 keypair (for signing handshake messages)
   b. Generate random 32-byte scalar for X25519 private key
   c. Compute X25519 public key via curve25519.ScalarBaseMult
   d. Compute fingerprint = hex(SHA256(DHPubKey)[:16])
   
2. LoadIdentity:
   a. Query settings table for "identity" key
   b. Decrypt stored bytes with DB's master key
   c. Deserialize into Identity struct
   d. If not found: call GenerateIdentity, SaveIdentity, return
```

---

### `internal/crypto/session.go` — Session Key Derivation

**Purpose:** Performs the X25519 Diffie-Hellman exchange for each connection and derives symmetric session keys via HKDF.

**Key Functions:**
- `NewEphemeralKeypair() (*EphemeralKey, error)` — fresh X25519 keypair for one session
- `DeriveSessionKey(localPriv, remotePub [32]byte) (SessionKey, error)` — DH + HKDF
- `SessionKey.Seal(plaintext, aad []byte) []byte` — encrypt with ChaCha20-Poly1305
- `SessionKey.Open(ciphertext, aad []byte) ([]byte, error)` — decrypt

**Implementation Logic:**
```
1. NewEphemeralKeypair:
   - crypto/rand.Read(32 bytes) → private scalar
   - curve25519.ScalarBaseMult → public key
   
2. DeriveSessionKey:
   - sharedSecret = X25519(localPriv, remotePub)
   - prk = HKDF-SHA256.Extract(salt="p2pmsg-v1", ikm=sharedSecret)
   - sendKey = HKDF-SHA256.Expand(prk, "send", 32)
   - recvKey = HKDF-SHA256.Expand(prk, "recv", 32)
   - (keys are directional: A's sendKey == B's recvKey)
   
3. Seal/Open: wrapper around chacha20poly1305.New() with nonce counter
   - Nonce = 12-byte counter (monotonically increasing per direction)
   - AAD = frame header bytes (magic + version + type) for authenticated framing
```

---

### `internal/crypto/encrypt.go` — Symmetric Encryption

**Purpose:** Low-level ChaCha20-Poly1305 AEAD operations for encrypting frame payloads.

**Key Functions:**
- `Encrypt(key [32]byte, nonce [12]byte, plaintext, aad []byte) []byte`
- `Decrypt(key [32]byte, nonce [12]byte, ciphertext, aad []byte) ([]byte, error)`
- `NonceFromCounter(counter uint64) [12]byte` — deterministic nonce from sequence number

**Dependencies:** `golang.org/x/crypto/chacha20poly1305`

---

### `internal/crypto/fingerprint.go` — Key Fingerprints

**Purpose:** Converts raw public keys into human-readable fingerprints for TOFU verification display in the TUI.

**Key Functions:**
- `HexFingerprint(pubkey []byte) string` — "A1:B2:C3:..." format
- `EmojiFingerprint(pubkey []byte) string` — 8-emoji string for visual comparison
- `WordFingerprint(pubkey []byte) string` — 4-word mnemonic for voice verification

---

### `internal/protocol/frames.go` — Wire Frame I/O

**Purpose:** Defines the binary frame structure and provides read/write primitives for the TCP stream.

**Key Functions:**
- `WriteFrame(w io.Writer, ftype FrameType, payload []byte) error` — writes 8-byte header + payload
- `ReadFrame(r io.Reader) (*Frame, error)` — reads header, validates magic/version, reads payload
- `FrameType` constants: all 0x01-0x0F values
- `MaxPayloadSize = 4 * 1024 * 1024` — 4MB hard limit per frame (except streaming FILE_CHUNK)

**Implementation Logic:**
```
WriteFrame:
  1. Validate payload len < MaxPayloadSize
  2. Write [0x50, 0x32] (magic "P2")
  3. Write [0x01] (version)
  4. Write [ftype byte]
  5. Write uint32 payload length (big-endian)
  6. Write payload bytes

ReadFrame:
  1. io.ReadFull(header, 8 bytes)
  2. Check magic bytes; return ErrBadMagic if wrong
  3. Check version; return ErrUnsupportedVersion if unknown
  4. Read payload length (uint32); check < MaxPayloadSize
  5. io.ReadFull(payload, N bytes)
  6. Return &Frame{Type, Payload}
```

---

### `internal/protocol/handshake.go` — Handshake State Machine

**Purpose:** Implements the 3-phase Noise_XX-inspired handshake. Works for both initiator (dialing) and responder (accepting) roles.

**Key Functions:**
- `NewInitiatorHandshake(identity *Identity) *Handshake`
- `NewResponderHandshake(identity *Identity) *Handshake`
- `Handshake.Step(incoming *Frame) (*Frame, error)` — state machine step; returns frame to send
- `Handshake.IsComplete() bool`
- `Handshake.SessionKey() SessionKey` — only valid after IsComplete()

**States:** `stateInit → stateSentHello → stateVerified → stateReady`

**Implementation Logic:**
```
Initiator flow:
  Step 1 (stateInit → stateSentHello):
    - Generate ephemeral keypair
    - Build HELLO frame: {version, ephemeral_pub_key, timestamp}
    - Sign with static Ed25519 key
    - Return HELLO frame to send

  Step 2 (stateSentHello → stateVerified):
    - Receive HELLO_ACK
    - Extract peer ephemeral pub key
    - DeriveSessionKey(localEphemeralPriv, peerEphemeralPub)
    - Decrypt peer static pub key from HELLO_ACK payload
    - Verify Ed25519 signature on HELLO_ACK
    - Build VERIFY frame: {encrypted_static_pub_key, signature}
    - Encrypt with derived session key

  Step 3 (stateVerified → stateReady):
    - Receive READY frame
    - Decrypt with session key
    - Extract peer alias, capabilities
    - IsComplete() = true
```

---

### `internal/protocol/codec.go` — Protobuf Codec

**Purpose:** Marshals/unmarshals Go structs to/from protobuf bytes for all frame payload types.

**Key Functions:**
- `EncodeTextMsg(msg *TextMessage) ([]byte, error)`
- `DecodeTextMsg(b []byte) (*TextMessage, error)`
- `EncodeFileOffer(offer *FileOffer) ([]byte, error)`
- `DecodeFileOffer(b []byte) (*FileOffer, error)`
- *(one encode/decode pair per frame type)*

**Dependencies:** `google.golang.org/protobuf/proto`, `internal/protocol/proto`

---

### `internal/protocol/proto/messages.proto` — Protobuf Schema

**Purpose:** The authoritative schema for all wire-format message structures.

```protobuf
syntax = "proto3";
package p2pmsg;
option go_package = "github.com/yourname/p2pmsg/internal/protocol/proto";

message HelloFrame {
  uint32 version = 1;
  bytes ephemeral_pub_key = 2;
  int64 timestamp = 3;
  bytes signature = 4;
}

message TextMessage {
  string id = 1;
  string content = 2;
  int64 timestamp = 3;
  bool is_encrypted = 4;
  bytes nonce = 5;
}

message FileOffer {
  string file_id = 1;
  string filename = 2;
  int64 size_bytes = 3;
  string mime_type = 4;
  bytes sha256_hash = 5;
  int32 chunk_size = 6;
  int32 total_chunks = 7;
}

message FileAccept {
  string file_id = 1;
  int32 resume_from_chunk = 2;
}

message FileComplete {
  string file_id = 1;
  int32 total_chunks = 2;
  bytes sha256_hash = 3;
}

message Ack {
  string ref_id = 1;
  int32 seq = 2;
  bool success = 3;
  string error_msg = 4;
}

message ReadyFrame {
  string alias = 1;
  repeated string capabilities = 2;
}
```

---

### `internal/net/listener.go` — TCP Accept Loop

**Purpose:** Binds the TCP listen socket and accepts inbound connections. Performs handshake on new connections and registers them in the peer registry.

**Key Functions:**
- `NewListener(cfg *config.Config, identity *crypto.Identity, reg *Registry, bus *daemon.EventBus) *Listener`
- `Listener.Start() error` — binds socket, starts accept goroutine
- `Listener.Stop()` — closes listen socket, drains pending connections
- `acceptLoop()` — internal goroutine: `net.Accept()` → spawn `handleConn()`
- `handleConn(conn net.Conn)` — runs responder handshake, creates Peer, registers

**Implementation Logic:**
```
acceptLoop:
  for {
    conn, err = ln.Accept()
    if err: check if closed → break; else log and continue
    go handleConn(conn)
  }

handleConn(conn):
  1. Set deadline: conn.SetDeadline(30s) during handshake
  2. Run NewResponderHandshake(identity).Step() state machine
     - Read HELLO frame
     - Write HELLO_ACK frame
     - Read VERIFY frame
     - Write READY frame
  3. Clear deadline after handshake complete
  4. Create Peer{conn, sessionKey, alias, addr}
  5. Register peer in Registry
  6. Emit PEER_CONNECTED event to EventBus
  7. Start peer.readLoop() in goroutine
```

---

### `internal/net/dialer.go` — Outbound Connection

**Purpose:** Dials outbound TCP connections to remote peers with exponential backoff retry.

**Key Functions:**
- `Dial(addr string, identity *Identity, reg *Registry, bus *EventBus) (*Peer, error)`
- `dialWithRetry(addr string, maxAttempts int) (net.Conn, error)` — backoff: 1s, 2s, 4s, 8s...

**Implementation Logic:**
```
Dial:
  1. dialWithRetry: net.DialTimeout("tcp", addr, 10s); retry up to 3 times
  2. Run NewInitiatorHandshake(identity).Step() state machine
  3. Create Peer, register, emit event, start readLoop
```

---

### `internal/net/peer.go` — Peer Connection Struct

**Purpose:** Represents a single active peer connection. Owns the TCP conn, session key, send channel, and message dispatch loop.

**Key Structures:**
```go
type Peer struct {
    ID          string          // peer fingerprint
    Alias       string
    Addr        string
    conn        net.Conn
    sessionKey  crypto.SessionKey
    sendCh      chan []byte      // serialized encrypted frames
    bus         *daemon.EventBus
    db          *store.DB
    once        sync.Once       // ensures cleanup runs once
}
```

**Key Functions:**
- `Peer.Send(ftype FrameType, payload []byte) error` — enqueues encrypted frame
- `Peer.readLoop()` — decrypts and dispatches incoming frames
- `Peer.writeLoop()` — drains sendCh, writes to TCP conn
- `Peer.Close()` — graceful disconnect: send DISCONNECT frame, drain, close conn
- `Peer.dispatch(frame *Frame)` — routes frames to correct handler

**Implementation Logic:**
```
readLoop:
  for {
    frame = ReadFrame(conn)
    if err: handle disconnect
    decrypted = sessionKey.Open(frame.Payload, frame.Header)
    dispatch(decrypted frame)
  }

dispatch:
  switch frame.Type:
    TEXT_MSG    → decode protobuf → store in DB → emit to EventBus
    FILE_OFFER  → emit FILE_OFFER event → TUI/daemon handles accept/reject
    FILE_CHUNK  → forward to transfer.Receiver
    FILE_ACCEPT → start transfer.Sender
    ACK         → signal waiting goroutine via channel
    PING        → immediately send PONG
    TYPING      → emit TYPING event
    DISCONNECT  → close peer cleanly
```

---

### `internal/net/registry.go` — Active Peer Registry

**Purpose:** Thread-safe map of currently connected peers, keyed by peer fingerprint.

**Key Functions:**
- `Registry.Add(peer *Peer)`
- `Registry.Remove(id string)`
- `Registry.Get(id string) (*Peer, bool)`
- `Registry.All() []*Peer`
- `Registry.Count() int`

**Implementation:** `sync.RWMutex` protecting a `map[string]*Peer`. Provides `Broadcast(ftype, payload)` to send a frame to all connected peers.

---

### `internal/net/keepalive.go` — Connection Keepalive

**Purpose:** Sends periodic PING frames to all connected peers to detect dead connections.

**Key Functions:**
- `StartKeepalive(reg *Registry, interval time.Duration) func()` — starts ticker, returns stop func
- Internal: for each peer in registry, send PING; if no PONG within 10s, mark peer dead and close

**Implementation Logic:**
```
ticker := time.NewTicker(30s)
for range ticker.C:
    for _, peer := range reg.All():
        peer.pingDeadline = time.Now().Add(10s)
        peer.Send(PING, nil)
    
    time.AfterFunc(11s, func() {
        for _, peer := range reg.All():
            if peer.pingDeadline is exceeded:
                peer.Close()
    })
```

---

### `internal/transfer/sender.go` — File Chunk Sender

**Purpose:** Reads a local file, splits it into chunks, sends them through a Peer with windowed flow control, and tracks progress.

**Key Functions:**
- `NewSender(peer *Peer, filePath string, cfg *config.Config) (*Sender, error)`
- `Sender.Start(ctx context.Context) error` — runs the send state machine
- `Sender.Progress() (sent, total int64)` — for progress bar

**Implementation Logic:**
```
Start:
  1. Open file, stat for size
  2. Compute SHA256 hash of entire file (streaming)
  3. Send FILE_OFFER frame; wait for FILE_ACCEPT or FILE_REJECT
  4. If FILE_ACCEPT with resume_from > 0: seek file to chunk offset
  5. Windowed send loop:
     window := make(chan struct{}, cfg.TransferWindow)
     for each chunk:
       window <- struct{}{}        // block if window full
       read 64KB chunk from file
       encrypt chunk bytes
       send FILE_CHUNK frame
       go func() {
         wait for ACK(seq)
         <-window                  // release window slot
         update progress counter
       }()
  6. Send FILE_COMPLETE frame with hash
  7. Wait for final ACK
```

---

### `internal/transfer/receiver.go` — File Chunk Receiver

**Purpose:** Receives incoming file chunks, writes them to a temp file, verifies the final SHA256 checksum, and moves the file to the media directory.

**Key Functions:**
- `NewReceiver(fileOffer *proto.FileOffer, cfg *config.Config, db *store.DB) (*Receiver, error)`
- `Receiver.HandleChunk(seq int32, data []byte) error`
- `Receiver.Finalize(complete *proto.FileComplete) error`
- `Receiver.Resume() int32` — returns last confirmed chunk for resume

**Implementation Logic:**
```
NewReceiver:
  1. Check DB for existing partial transfer of file_id
  2. If found: open existing temp file, set resumeFrom
  3. If new: create temp file at {MediaDir}/{file_id}.part

HandleChunk:
  1. Validate seq == expected sequence
  2. Decrypt chunk bytes
  3. Write to temp file at correct offset (seq * chunkSize)
  4. Update DB transfer record (last_chunk = seq)
  5. Send ACK(seq) back to peer

Finalize:
  1. Flush and close temp file
  2. Compute SHA256 of temp file
  3. Compare with expected hash from FileOffer
  4. If match: rename .part → final filename (dedup with counter if exists)
  5. Store file metadata in DB
  6. If mismatch: delete temp, return ErrChecksumFail
```

---

### `internal/transfer/tracker.go` — Transfer State Machine

**Purpose:** Tracks all active and historical file transfers. Provides the data source for the TUI's transfer progress display.

**Key Structures:**
```go
type TransferState int
const (
    StateOffered TransferState = iota
    StateInProgress
    StatePaused
    StateCompleted
    StateFailed
    StateRejected
)

type Transfer struct {
    ID          string
    FileID      string
    PeerID      string
    Direction   Direction // Send | Receive
    State       TransferState
    BytesSent   int64
    TotalBytes  int64
    StartedAt   time.Time
    CompletedAt time.Time
}
```

**Key Functions:**
- `Tracker.Add(t *Transfer)`
- `Tracker.Update(fileID string, fn func(*Transfer))` — safe mutation
- `Tracker.GetActive() []*Transfer`
- `Tracker.Subscribe() <-chan *Transfer` — push updates to TUI

---

### `internal/transfer/mediatype.go` — Media Type Detection

**Purpose:** Detects file MIME type from magic bytes (not just extension) and categorizes files for preview handling.

**Key Functions:**
- `DetectMIME(path string) (string, error)` — reads first 512 bytes, uses `net/http.DetectContentType` + extended magic table
- `Category(mime string) MediaCategory` — returns `Image | Video | Audio | Document | Binary`
- `CanPreviewInline(mime string) bool` — true for common image types on terminals with sixel/kitty support

**Magic Byte Extensions beyond stdlib:**
- `\x00\x00\x00\x??ftyp` → video/mp4
- `\x1A\x45\xDF\xA3` → video/webm
- `ID3` / `\xFF\xFB` → audio/mpeg
- `fLaC` → audio/flac
- `OggS` → audio/ogg

---

### `internal/store/db.go` — Database Connection

**Purpose:** Opens the encrypted SQLite database, enables WAL mode, runs migrations, and provides the connection handle used by all store modules.

**Key Functions:**
- `Open(path, passphrase string) (*DB, error)` — opens SQLCipher DB, derives key from Argon2id(passphrase), runs migrations
- `DB.Close() error`
- `DB.Tx(fn func(*sql.Tx) error) error` — generic transaction wrapper with auto rollback

**Implementation Logic:**
```
Open:
  1. dsn = fmt.Sprintf("file:%s?_cipher=aes256cbc&_key=%s", path, hexKey)
     where hexKey = hex(Argon2id(passphrase, salt, 64MB, 3iter, 4threads, 32bytes))
  2. sql.Open("sqlite3", dsn)
  3. PRAGMA journal_mode=WAL
  4. PRAGMA foreign_keys=ON
  5. PRAGMA synchronous=NORMAL
  6. Run migrations in order
```

**Note on Salt:** The Argon2id salt is stored in the first 32 bytes of the SQLite file before encryption (a known offset that SQLCipher reserves). On first open, generate random salt and persist it.

---

### `internal/store/migrations/001_initial.sql`

```sql
CREATE TABLE IF NOT EXISTS peers (
    id           TEXT PRIMARY KEY,   -- fingerprint
    alias        TEXT NOT NULL,
    static_pub_key BLOB NOT NULL,
    addr         TEXT,
    trusted      INTEGER DEFAULT 0,
    first_seen   INTEGER NOT NULL,
    last_seen    INTEGER
);

CREATE TABLE IF NOT EXISTS messages (
    id           TEXT PRIMARY KEY,
    peer_id      TEXT NOT NULL REFERENCES peers(id),
    direction    TEXT CHECK(direction IN ('sent','recv')),
    content      BLOB,               -- encrypted if E2EE
    content_type TEXT DEFAULT 'text/plain',
    file_id      TEXT,               -- NULL for text messages
    status       TEXT DEFAULT 'sent',
    created_at   INTEGER NOT NULL
);

CREATE INDEX IF NOT EXISTS idx_messages_peer ON messages(peer_id, created_at);

CREATE TABLE IF NOT EXISTS files (
    id           TEXT PRIMARY KEY,
    peer_id      TEXT REFERENCES peers(id),
    filename     TEXT NOT NULL,
    mime_type    TEXT,
    size_bytes   INTEGER,
    local_path   TEXT,
    sha256_hash  BLOB,
    direction    TEXT CHECK(direction IN ('sent','recv')),
    created_at   INTEGER NOT NULL
);
```

---

### `internal/store/messages.go` — Message Queries

**Purpose:** All SQL operations for the messages table.

**Key Functions:**
- `Store.InsertMessage(msg *Message) error`
- `Store.GetMessages(peerID string, limit, offset int) ([]*Message, error)`
- `Store.GetMessagesSince(peerID string, since time.Time) ([]*Message, error)`
- `Store.UpdateMessageStatus(id, status string) error`
- `Store.SearchMessages(query string) ([]*Message, error)` — SQLite FTS5

---

### `internal/store/peers.go` — Peer/Contact Store

**Purpose:** CRUD for the peers table plus TOFU trust management.

**Key Functions:**
- `Store.UpsertPeer(peer *Peer) error` — insert or update on fingerprint match
- `Store.GetPeer(id string) (*Peer, error)`
- `Store.GetAllPeers() ([]*Peer, error)`
- `Store.TrustPeer(id string) error` — set trusted=1
- `Store.VerifyPeerKey(id string, pubKey []byte) (bool, error)` — TOFU check

**TOFU Logic:**
```
On first connection from peer X:
  1. Check peers table for peer X's fingerprint
  2. Not found: insert with trusted=0; prompt user in TUI to verify fingerprint
  3. Found with matching key: proceed (trusted or not)
  4. Found with DIFFERENT key: emit KEY_MISMATCH event; block connection;
     require explicit user approval (MITM warning)
```

---

### `internal/store/files.go` — File Metadata Store

**Purpose:** Tracks all transferred files — metadata only (the binary data lives on disk).

**Key Functions:**
- `Store.InsertFile(f *File) error`
- `Store.GetFile(id string) (*File, error)`
- `Store.GetFilesForPeer(peerID string) ([]*File, error)`
- `Store.MarkFileComplete(id string, localPath string) error`

---

### `internal/store/settings.go` — Settings KV Store

**Purpose:** Simple key-value settings storage in SQLite for app preferences and identity keys.

**Key Functions:**
- `Store.SetSetting(key, value string) error`
- `Store.GetSetting(key string) (string, error)`
- `Store.GetSettingBytes(key string) ([]byte, error)`
- `Store.SetSettingBytes(key string, value []byte) error`

---

### `internal/ipc/server.go` — IPC Server (Daemon Side)

**Purpose:** Listens on Unix Domain Socket for TUI client connections. Forwards events from the EventBus to connected TUI clients.

**Key Functions:**
- `NewServer(socketPath string, bus *daemon.EventBus) *Server`
- `Server.Start() error` — binds socket, accepts TUI connections
- `Server.Stop()`
- `handleClient(conn net.Conn)` — reads commands from TUI, writes events

**Implementation Logic:**
```
Start:
  os.Remove(socketPath)  // clean stale socket
  ln = net.Listen("unix", socketPath)
  os.Chmod(socketPath, 0600)  // owner-only
  for: conn = ln.Accept() → go handleClient(conn)

handleClient:
  sub = bus.Subscribe()
  defer bus.Unsubscribe(sub)
  
  // Send queued events to TUI
  go func() {
    for event := range sub:
      json.NewEncoder(conn).Encode(event)
  }()
  
  // Read commands from TUI
  dec = json.NewDecoder(conn)
  for:
    dec.Decode(&cmd)
    switch cmd.Type:
      "SEND_MSG"    → find peer in registry, peer.Send(TEXT_MSG, ...)
      "SEND_FILE"   → start transfer.Sender
      "ACCEPT_FILE" → send FILE_ACCEPT to peer
      "REJECT_FILE" → send FILE_REJECT to peer
      "CONNECT"     → net.Dial(cmd.Addr)
```

---

### `internal/ipc/client.go` — IPC Client (TUI Side)

**Purpose:** Connects to the daemon's IPC socket. Provides a clean Go API for the TUI to send commands and receive events.

**Key Functions:**
- `NewClient(socketPath string) (*Client, error)`
- `Client.SendMessage(peerID, content string) error`
- `Client.SendFile(peerID, filePath string) error`
- `Client.Connect(addr string) error`
- `Client.Events() <-chan *ipc.Event` — channel of incoming events
- `Client.Close()`

**Implementation Logic:**
```
NewClient:
  conn = net.Dial("unix", socketPath)
  start goroutine: json.Decode events → events channel
  return &Client{conn, eventsCh}
```

---

### `internal/ipc/messages.go` — IPC Message Types

**Purpose:** Shared type definitions for IPC communication between daemon and TUI.

```go
type EventType string
const (
    EventIncomingMsg    EventType = "INCOMING_MSG"
    EventFileOffer      EventType = "FILE_OFFER"
    EventFileProgress   EventType = "FILE_PROGRESS"
    EventFileComplete   EventType = "FILE_COMPLETE"
    EventPeerConnected  EventType = "PEER_CONNECTED"
    EventPeerDisconnected EventType = "PEER_DISCONNECTED"
    EventTyping         EventType = "TYPING"
    EventKeyMismatch    EventType = "KEY_MISMATCH"
)

type Event struct {
    Type      EventType       `json:"type"`
    PeerID    string          `json:"peer_id,omitempty"`
    PeerAlias string          `json:"peer_alias,omitempty"`
    Payload   json.RawMessage `json:"payload,omitempty"`
    Timestamp int64           `json:"ts"`
}

type Command struct {
    Type    string          `json:"type"`
    Payload json.RawMessage `json:"payload,omitempty"`
}
```

---

### `internal/notify/notifier.go` — Desktop Notifications

**Purpose:** Sends OS-native desktop notifications for incoming messages and file offers when the TUI is not focused.

**Key Functions:**
- `NewNotifier(cfg *config.Config) *Notifier`
- `Notifier.Message(alias, preview string)` — "New message from Alice: Hey the..."
- `Notifier.FileOffer(alias, filename string, sizeBytes int64)` — "Alice wants to send photo.jpg (2.1 MB)"
- `Notifier.PeerConnected(alias string)` — "Alice is online"

**Implementation Logic:**
```
Message:
  if !cfg.NotifyEnabled: return
  title = "New message from " + alias
  body = truncate(preview, 80)
  beeep.Notify(title, body, iconPath)

beeep internally:
  Linux:   exec notify-send
  macOS:   exec osascript -e 'display notification...'
  Windows: Win32 shell_notifyicon via CGO shim
```

---

### `internal/tui/app.go` — Root TUI Model

**Purpose:** The root bubbletea `Model`. Holds all screen state, routes `tea.Msg` to active screen, handles global keybindings, and manages screen transitions.

**Key Structures:**
```go
type Model struct {
    // Navigation
    activeScreen Screen
    screens      map[Screen]tea.Model
    
    // Data connections
    ipc    *ipc.Client
    db     *store.DB
    config *config.Config
    
    // Global state
    peers      []*store.Peer
    activeChat string  // peer fingerprint
    transfers  []*transfer.Transfer
    
    // Terminal dimensions
    width, height int
}
```

**Key Functions:**
- `NewModel(db, ipc, cfg) Model`
- `Model.Init() tea.Cmd` — start IPC event listener
- `Model.Update(msg tea.Msg) (tea.Model, tea.Cmd)` — global msg routing
- `Model.View() string` — render active screen

**Key Global Messages:**
```go
type IPCEventMsg struct{ Event *ipc.Event }
type SwitchScreenMsg struct{ Screen Screen }
type ErrorMsg struct{ Err error }
```

---

### `internal/tui/screens/welcome.go` — First-Run Welcome Screen

**Purpose:** Shown on first launch. Collects user alias and generates identity keys. Handles passphrase setup for DB encryption.

**UI Elements:**
- ASCII art logo
- Alias text input (bubbles/textinput)
- Passphrase + confirm input (masked)
- "Generate Identity" button → shows generated fingerprint with emoji
- "Copy to share" shows your listen address

---

### `internal/tui/screens/contacts.go` — Contact List Screen

**Purpose:** Shows all known peers with online/offline status. Allows selecting a peer to open chat, adding a new peer by address, and deleting contacts.

**UI Elements:**
- Peer list (bubbles/list with custom delegate)
- Online indicator (green ● / grey ○)
- Last message preview + timestamp
- `[n]` new peer, `[d]` delete, `[Enter]` open chat, `[q]` quit

---

### `internal/tui/screens/chat.go` — Chat Screen

**Purpose:** The primary messaging interface. Shows message history in a scrollable viewport and provides a text input for composing messages.

**UI Elements:**
- Header: peer alias, connection status, fingerprint (short)
- Message viewport (bubbles/viewport) — scrollable history
- Typing indicator (animated dots when peer is typing)
- Input box (bubbles/textinput) — Enter to send, Shift+Enter for newline
- Status bar: `[F2]` send file, `[F3]` view files, `[Esc]` back, `[/help]` commands

**Key Commands:**
```
/send <path>     — send a file
/clear           — clear local message view
/verify          — show peer key fingerprint for verification
/block           — block this peer
```

**Implementation Logic:**
```
Init:
  - Load last 100 messages from DB
  - Subscribe to IPC events filtered by activePeer
  - Start typing debounce timer

Update:
  - tea.KeyMsg: handle input, send on Enter
    - After each keystroke: debounce 500ms then send TYPING frame via IPC
  - IPCEventMsg with INCOMING_MSG: append to viewport, scroll to bottom
  - IPCEventMsg with TYPING: show typing indicator, hide after 3s
  - WindowSizeMsg: recalculate viewport height

View:
  - header | viewport | typingIndicator | input | statusBar
  - Each message rendered via message_bubble component
```

---

### `internal/tui/screens/filepicker.go` — File Picker Screen

**Purpose:** A terminal file browser for selecting a local file to send. Shows file size, type icon, and estimated transfer time.

**UI Elements:**
- Directory listing (bubbles/filepicker or custom impl)
- File size + MIME type preview
- `[Enter]` select, `[Esc]` cancel, `[Backspace]` parent dir

---

### `internal/tui/screens/settings.go` — Settings Screen

**Purpose:** Displays and edits configuration: alias, listen address, theme, notification preferences, and trusted peer management.

---

### `internal/tui/components/message_bubble.go` — Message Bubble

**Purpose:** Renders a single message with proper alignment, timestamp, status icon, and content.

**Rendering Logic:**
```
Sent message:   right-aligned, accent background color
Received msg:   left-aligned, subtle background color
System message: centered, italic, dimmed

For text:     render content with word wrap at viewport width - 6
For files:    show file icon + filename + size + [Download|Open] hint
For images:   if sixel/kitty supported: inline preview
              else: "📷 photo.jpg (2.1MB) — press [o] to open"

Status icons (sent messages only):
  ·  = sending
  ✓  = delivered to peer TCP buffer
  ✓✓ = peer ACK received
```

---

### `internal/tui/components/progress_bar.go` — Transfer Progress

**Purpose:** Shows an animated progress bar for active file transfers in the chat screen or a dedicated transfer panel.

```
Sending photo.jpg   ████████████░░░░░░░░  62%  1.2 MB/s  ETA 8s
```

Uses `bubbles/progress` with a custom formatter.

---

### `internal/tui/components/media_preview.go` — Media Preview

**Purpose:** Detects terminal graphics protocol support and renders images inline (or falls back to metadata display).

**Detection Order:**
1. Check `$TERM` and `$TERM_PROGRAM` for `kitty`, `WezTerm`, `iTerm2`
2. Check for Sixel support via `$COLORTERM` or terminfo query
3. Fallback: display metadata card with file info

**Inline Image Rendering:**
- For Kitty protocol: encode PNG as base64, emit `\x1b_Ga=T,...\x1b\\\` escape sequence
- For Sixel: use `golang.org/x/image` to scale image to fit viewport width, encode as sixel
- Scale images to max 80×24 terminal cells

---

### `internal/tui/styles/theme.go` — Lipgloss Theme

**Purpose:** Central style definitions. All UI components import from here to ensure visual consistency.

```go
var (
    // Colors
    ColorAccent     = lipgloss.Color("#7C3AED")  // Purple
    ColorBackground = lipgloss.Color("#1E1E2E")
    ColorSurface    = lipgloss.Color("#2A2A3E")
    ColorText       = lipgloss.Color("#CDD6F4")
    ColorTextMuted  = lipgloss.Color("#6C7086")
    ColorSuccess    = lipgloss.Color("#A6E3A1")
    ColorWarning    = lipgloss.Color("#F9E2AF")
    ColorError      = lipgloss.Color("#F38BA8")
    ColorOnline     = lipgloss.Color("#A6E3A1")
    ColorOffline    = lipgloss.Color("#585B70")
    
    // Styles
    SentBubble = lipgloss.NewStyle().
        Background(ColorAccent).
        Foreground(ColorBackground).
        Padding(0, 1).
        Align(lipgloss.Right)
    
    RecvBubble = lipgloss.NewStyle().
        Background(ColorSurface).
        Foreground(ColorText).
        Padding(0, 1)
    
    Header = lipgloss.NewStyle().
        BorderBottom(true).
        BorderStyle(lipgloss.NormalBorder()).
        BorderForeground(ColorAccent).
        Padding(0, 1)
    
    StatusBar = lipgloss.NewStyle().
        Background(ColorSurface).
        Foreground(ColorTextMuted).
        Padding(0, 1)
)
```

---

### `internal/daemon/service.go` — OS Service Lifecycle

**Purpose:** Integrates with `kardianos/service` to implement the `service.Interface`. Handles `Start()` and `Stop()` callbacks from the OS service manager.

**Key Functions:**
- `Service.Start(s service.Service) error` — launches daemon goroutines
- `Service.Stop(s service.Service) error` — signals graceful shutdown
- `Service.run()` — the main daemon loop (called from Start in a goroutine)

---

### `internal/daemon/eventbus.go` — Internal Event Bus

**Purpose:** Decoupled pub/sub for internal daemon events. Allows network layer to publish events without knowing about IPC, notifications, or logging.

**Key Structures:**
```go
type EventBus struct {
    mu   sync.RWMutex
    subs map[string]chan *Event  // subscriber ID → channel
}
```

**Key Functions:**
- `EventBus.Publish(event *Event)` — fanout to all subscribers (non-blocking with overflow drop)
- `EventBus.Subscribe() (id string, ch <-chan *Event)`
- `EventBus.Unsubscribe(id string)`

**Used by:** IPC server (subscribes to forward events to TUI), Notifier (subscribes to send desktop notifications), Logger.

---

### `internal/daemon/supervisor.go` — TUI Process Supervisor

**Purpose:** Launches or re-attaches the TUI application when a new peer connects or the user initiates a chat from the notification.

**Key Functions:**
- `Supervisor.LaunchTUI(peerID string) error` — exec `p2pmsg --peer peerID`
- `Supervisor.IsTUIRunning() bool` — check if child process is alive
- `Supervisor.AttachToTUI() error` — send SIGCONT or IPC FOCUS command

**Implementation Logic:**
```
LaunchTUI:
  if IsTUIRunning(): send IPC message "FOCUS_PEER:{peerID}"; return
  
  cmd = exec.Command("p2pmsg", "--peer", peerID)
  cmd.Stdin = os.Stdin    // inherit terminal
  cmd.Stdout = os.Stdout
  cmd.Stderr = os.Stderr
  cmd.Start()
  
  track PID for IsTUIRunning() check
```

---

### `pkg/ringbuf/ringbuf.go` — Generic Ring Buffer

**Purpose:** A lock-free (single-producer, single-consumer) ring buffer used for the TCP receive buffer to avoid allocations in the hot path.

**Key Functions:**
- `New[T any](size int) *RingBuf[T]`
- `RingBuf.Write(item T) bool` — returns false if full
- `RingBuf.Read() (T, bool)` — returns false if empty
- `RingBuf.Len() int`

**Implementation:** Uses `atomic.Uint64` for head/tail indices; correct for single-producer single-consumer without mutex.

---

### `Makefile`

```makefile
.PHONY: all build daemon tui proto clean install test lint

BINARY_TUI    = p2pmsg
BINARY_DAEMON = p2pmsgd
BUILD_FLAGS   = -ldflags="-s -w" -trimpath

all: tui daemon

tui:
	go build $(BUILD_FLAGS) -o bin/$(BINARY_TUI) ./cmd/p2pmsg

daemon:
	go build $(BUILD_FLAGS) -o bin/$(BINARY_DAEMON) ./cmd/p2pmsgd

proto:
	./scripts/gen-proto.sh

test:
	go test -race -cover ./...

lint:
	golangci-lint run ./...

install: all
	sudo cp bin/$(BINARY_TUI)    /usr/local/bin/
	sudo cp bin/$(BINARY_DAEMON) /usr/local/bin/
	bin/$(BINARY_DAEMON) --install

clean:
	rm -rf bin/

cross:
	GOOS=linux   GOARCH=amd64 go build $(BUILD_FLAGS) -o bin/$(BINARY_TUI)-linux-amd64    ./cmd/p2pmsg
	GOOS=darwin  GOARCH=arm64 go build $(BUILD_FLAGS) -o bin/$(BINARY_TUI)-darwin-arm64   ./cmd/p2pmsg
	GOOS=windows GOARCH=amd64 go build $(BUILD_FLAGS) -o bin/$(BINARY_TUI)-windows-amd64.exe ./cmd/p2pmsg
```

---

## 5. Step-by-Step Development Roadmap

### Phase 1 — Socket Baseline & Wire Protocol (Week 1–2)

**Goal:** Two nodes can connect, perform handshake, and exchange raw text messages. No TUI, no DB, no encryption yet. Use `nc` or a simple test client to verify.

**Build Order:**
1. `go mod init github.com/yourname/p2pmsg`
2. Implement `internal/protocol/frames.go` — write unit tests for `WriteFrame`/`ReadFrame` roundtrip
3. Implement protobuf schema (`messages.proto`) and `codec.go`
4. Implement `internal/net/listener.go` and `internal/net/dialer.go` with **plaintext** handshake (skip crypto for now)
5. Implement `internal/net/peer.go` with `readLoop`/`writeLoop` and TEXT_MSG dispatch
6. Write `cmd/p2pmsgd/main.go` that just prints received messages to stdout and sends typed lines

**Test:** Open two terminals. Run daemon on `:7337` in one. Dial it from another. Type text and see it appear.

**Done Criteria:**
- Bidirectional text exchange works
- `ReadFrame`/`WriteFrame` unit tests pass with 100% coverage
- Frame framing handles partial reads correctly (use `io.ReadFull`)

---

### Phase 2 — Cryptography & Secure Handshake (Week 2–3)

**Goal:** All communication is end-to-end encrypted. Persistent identity keys exist. TOFU works.

**Build Order:**
1. Implement `internal/crypto/identity.go` — generate + serialize keypairs
2. Implement `internal/crypto/session.go` — X25519 DH + HKDF key derivation
3. Implement `internal/crypto/encrypt.go` — ChaCha20-Poly1305 with nonce counter
4. Implement `internal/protocol/handshake.go` — full 3-phase state machine
5. Wire handshake into `listener.go` and `dialer.go`
6. Implement `internal/store/db.go` with SQLCipher — store identity in settings table
7. Add TOFU verification in `internal/store/peers.go`

**Test:** Wireshark/tcpdump the connection — all payload bytes should be unreadable ciphertext. Simulate key change attack by manually modifying the DB and verify rejection.

**Done Criteria:**
- All traffic is encrypted; frames unreadable without session key
- Identity keys persist across restarts
- TOFU warns on key mismatch
- Argon2id derivation takes ~200ms (tuned to security/UX balance)

---

### Phase 3 — TUI Application (Week 3–5)

**Goal:** Full terminal UI with contact list, chat view, message history, and persistence.

**Build Order:**
1. Implement `internal/tui/styles/theme.go` — define full color palette
2. Implement `internal/tui/components/message_bubble.go`
3. Implement `internal/tui/screens/welcome.go` — first-run setup
4. Implement `internal/tui/screens/contacts.go` — peer list with bubbles/list
5. Implement `internal/tui/screens/chat.go` — viewport + input + message bubbles
6. Implement `internal/tui/app.go` — root model, screen routing
7. Wire up `cmd/p2pmsg/main.go`
8. Connect TUI directly to net layer (without IPC yet — combine into single process)

**Test:** Full UX flow: first run → set alias → add peer address → chat → restart and see history.

**Done Criteria:**
- Smooth scroll through 500+ messages in viewport (test with DB seeder)
- Correct message bubble alignment (sent right, recv left)
- No visual glitching on terminal resize (handle `tea.WindowSizeMsg`)
- History loads from SQLite on chat open

---

### Phase 4 — File Transfer & Media Handling (Week 5–7)

**Goal:** Send/receive images, video, and audio files. Show progress. Verify integrity. Preview images inline where supported.

**Build Order:**
1. Implement `internal/transfer/sender.go` — file chunking + windowed send
2. Implement `internal/transfer/receiver.go` — assembly + checksum + resume
3. Implement `internal/transfer/tracker.go` — transfer state machine
4. Implement `internal/transfer/mediatype.go` — MIME detection
5. Implement FILE_OFFER / FILE_ACCEPT / FILE_CHUNK / FILE_COMPLETE handling in `peer.go`
6. Implement `internal/tui/components/progress_bar.go` — live transfer progress
7. Implement `internal/tui/screens/filepicker.go` — file selection
8. Implement `internal/tui/components/media_preview.go` — sixel/kitty inline images
9. Handle `/send` command in chat screen
10. Test resume: kill sender mid-transfer, restart, verify it picks up from last chunk

**Test Matrix:**
- Small file (100KB image): transfer < 1s on LAN
- Large file (500MB video): transfer completes, SHA256 matches
- Interrupted transfer: resume works correctly
- Corrupt chunk: checksum fails, file rejected

**Done Criteria:**
- Progress bar updates in real-time in TUI
- SHA256 verification on all received files
- Resume works after network interruption
- Inline image preview works in Kitty terminal

---

### Phase 5 — Background Daemon & OS Integration (Week 7–9)

**Goal:** Daemon runs as an OS service. Receives messages/files in background. Sends desktop notifications. Launches/focuses TUI on notification click.

**Build Order:**
1. Implement `internal/ipc/messages.go` — shared IPC type definitions
2. Implement `internal/ipc/server.go` — daemon-side Unix socket server
3. Implement `internal/ipc/client.go` — TUI-side IPC client
4. Refactor `cmd/p2pmsgd/main.go` to use IPC server
5. Refactor TUI to use IPC client instead of direct net layer access
6. Implement `internal/daemon/eventbus.go`
7. Implement `internal/notify/notifier.go` using beeep
8. Implement `internal/daemon/supervisor.go` — TUI process spawn
9. Implement `internal/daemon/service.go` — kardianos/service integration
10. Write `scripts/install-linux.sh` (systemd unit) and `install-macos.sh` (launchd plist)
11. End-to-end test: daemon running, close TUI, receive message → notification appears → click → TUI opens to that chat

**systemd Unit File (generated by install script):**
```ini
[Unit]
Description=P2P Messenger Daemon
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/p2pmsgd run
Restart=on-failure
RestartSec=5s
User=%i

[Install]
WantedBy=default.target
```

**Done Criteria:**
- `systemctl status p2pmsgd` shows running
- Notification appears within 1 second of message receipt
- TUI launches from notification in < 500ms
- Daemon auto-restarts on crash
- IPC handles TUI connect/disconnect gracefully (daemon keeps running when TUI exits)

---

## Appendix A — Dependency Summary

```
go.mod key dependencies:

github.com/charmbracelet/bubbletea      v1.x     # TUI framework
github.com/charmbracelet/lipgloss       v1.x     # TUI styling
github.com/charmbracelet/bubbles        v0.x     # TUI components
github.com/mattn/go-sqlite3             v1.x     # SQLite3 driver (CGO)
github.com/mutecomm/go-sqlcipher/v4     v4.x     # SQLCipher
google.golang.org/protobuf              v1.x     # Protocol Buffers v2
github.com/gen2brain/beeep              v0.x     # Desktop notifications
github.com/kardianos/service            v1.x     # OS service integration
github.com/nightlyone/lockfile          v1.x     # PID file locking
github.com/BurntSushi/toml             v1.x     # Config file
github.com/google/uuid                  v1.x     # UUID generation
github.com/klauspost/compress           v1.x     # Zstd compression
golang.org/x/crypto                     latest   # X25519, Argon2id, ChaCha20
golang.org/x/net                        latest   # Extended networking
golang.org/x/image                      latest   # Image decode/scale for sixel
```

---

## Appendix B — Security Threat Model

| Threat | Mitigation |
|---|---|
| Eavesdropping on wire | ChaCha20-Poly1305 AEAD; TLS-equivalent security |
| MITM on first connect | TOFU warning + fingerprint verification (emoji + hex) |
| Replay attacks | Per-session nonces; monotonic nonce counter |
| DB theft | SQLCipher AES-256; Argon2id key derivation |
| Malicious file chunks | SHA256 end-to-end checksum; chunk nonce |
| Daemon privilege escalation | Runs as user (not root); IPC socket chmod 0600 |
| Port scanning | Daemon only accepts after valid magic frame; no banner |

---

## Appendix C — Performance Targets

| Metric | Target |
|---|---|
| Daemon RAM (idle) | < 12 MB RSS |
| TUI RAM (idle) | < 20 MB RSS |
| Message latency (LAN) | < 5 ms end-to-end |
| File transfer throughput (LAN GbE) | > 80 MB/s (limited by disk I/O) |
| TUI startup time | < 200 ms to first frame |
| DB query (load 100 messages) | < 10 ms |
| Handshake time | < 50 ms on LAN |
