# Sync changelog (Windows -> Android / Raspberry Pi)

Windows (`infsofit/crocaun`) is the **reference implementation**; other platforms follow it. This file is written for the
people and agents who port features: every release gets an entry saying what changed, whether the **wire protocol or stored
data** changed, and what a port has to do. User-facing history is in `../changelog.txt`; this file adds the technical detail.

How to read an entry: **Protocol** = anything that other devices see on the network or in shared files. **Port action** says
`none`, `optional` or `required` (required = a Windows device and a port would stop interoperating without it). Entries are
newest first. Source files are in the repository root (Go, package `main`).

---

## Android port status (2026-11-30; based on Windows v1.12)

Windows reference: tag `v1.12`, commit `5d36b01`. Android discovery implementation: commit `cb1b06e`, preview [`v1.12-android.2`](https://github.com/infsofit/crocaun-android/releases/tag/v1.12-android.2), built from that commit; local and GitHub Actions run [46442886675](https://github.com/infsofit/crocaun-android/actions/runs/46442886675) passed (42 JVM tests, no failures/errors). Android `main` also contains status-only documentation commit `8e44558`. No Windows source files were changed.

- Android now sends and extracts the Windows-compatible `crocau-text.txt` sidecar. Android currently limits it to 256 KiB: larger sidecars are discarded with a warning while ordinary received files are retained. The inspected Windows sender has no corresponding size check and the receiver reads the sidecar without an explicit limit, so a larger Windows text payload is a user-visible Android/Windows mismatch. **Decision needed:** either agree on and enforce a shared 256 KiB limit in both clients, or change Android to accept larger text with bounded/streaming handling.
- **Implemented Android follow-up for Windows 1.12 multi-instance discovery:** Croc and LAN-chat discovery now probe all 10 UDP slots (`base + 100*N`) on broadcast targets and the first 4 slots per unicast IP. The common Android planner deduplicates hosts, reserves capacity for broadcasts, and preserves the existing limit of 2048 distinct IP targets; subnet narrowing wider than `/22` to a local `/24` remains unchanged. This increases UDP probes, not IP-range coverage. Android connects using the service port advertised in Croc/chat replies. A manual Croc address without a port still means slot 0 (`29009`); a higher relay slot needs `ip:port`.
- Android's own LAN-chat TCP listener remains at slot 0 (`29014`), while its chat client can connect to a Windows peer using the advertised higher-slot TCP port. No Windows protocol or source change is requested. Device interop is not yet verified: test Windows slots 0 and 1+ over Wi-Fi and ZeroTier, including route/firewall behavior.
- Other Android updates in `v1.12-android.1`: encrypted last Send/Receive passwords, operation and cumulative logs, chat-history reopening with the original password, and clearer Receive outcomes. These are local UI/storage changes and do not change the Windows wire protocol.

**Next Android gate:** install `v1.12-android.2` and verify Croc and LAN-chat discovery against Windows v1.12 slot 0 and slot 1+ over Wi-Fi and ZeroTier; record device IP/prefix, routes, and firewall behavior. Then verify transfer and chat both directions. Resolve the 256 KiB text-sidecar decision before describing text transfer as fully symmetric. Internet/Nostr chat and proxy parity remain later work.

---

## 1.12 (2026-11-27) - port slots, auto-selected ports

**Protocol: compatible extension, no packet format change.**

| Resource | Slot 0 (base, unchanged) | Slot N (N = 1..9) |
|---|---|---|
| Exchange discovery, UDP | 29008 | 29008 + 100*N |
| Exchange relay block (TCP, 5 ports) | 29009-29013 | (29009-29013) + 100*N |
| LAN chat, TCP | 29014 | 29014 + 100*N |
| LAN chat discovery, UDP | 29015 | 29015 + 100*N |

- Each listener independently takes the **first free slot** (first copy of the program keeps the base ports, so older
  versions and Android keep working with it). Used when several profiles (`-w`) or copies run on one computer.
- The **real port is already carried in the replies**: exchange `Peer.port`, chat discovery reply `{"id","port"}` and the chat
  `hello` (`port`). A client must connect to the port from the reply, not assume the base port (Windows did this before;
  Android should verify it does).
- Discovery queries are sent to **all 10 slots** of the broadcast addresses and to the first **4 slots** of every unicast
  address of the subnet sweep (`ports.go`, `planScanPort` in `lan.go`).
- Manual address without a port means the slot-0 relay port (29009); another slot needs `ip:port`.
- Firewall rules (Windows only) now cover all slots; names end with ` s` (old rules are removed on install).

**Port action:** `optional` for a single instance (slot 0 behaves exactly as before). `required` only for a device that must
*find* a second profile on the same network: send discovery queries to the slot ports and use the port from the reply.

Selftest: `PORT SLOTS` block in `selftest.go`; helpers in `ports.go`.

## 1.11 (2026-11-23)

**Protocol: none.** UI/infrastructure only: live language switch, chat auto-scroll, one GitHub release per version,
release notes taken from `changelog.txt`. **Port action:** none (the language switch and the chat scroll are UI behaviour; copy
the idea if useful).

## 1.10 (2026-11-22)

**Protocol: none** on the wire. **Data/layout changes that matter to ports:**

- **Chat folder** is now `crocaun-chat` (was `crocau-chat`), configurable (`ChatDir=` in `crocaun.ini`), created only when the
  chat is enabled. If both the old and the new folder exist, files with the same name are merged: the newer modification time wins.
- **`-w` / `--workdir <dir>`**: all working files live in that folder (several profiles from one binary).
- **Chat participants pane**: derived from the room history (everyone who wrote or sent `hi`); the *Check status* button
  triggers a rescan (LAN) or posts `hi` and waits ~3 s (internet); "online" in the internet chat = activity within the last 10 minutes.
  *Remove old* hides offline participants; stored per room in `<room id>.hide` (JSON `uid -> ms`), they reappear after new activity.
- **Languages**: English/Russian, `Lang=auto|ru|en` in `crocaun.ini`. Dictionary keyed by the Russian source string (`i18n_en.go`).
- New settings keys: `Lang`, `ChatDir`, `ChatDirLast`.

**Port action:** `optional` (participants/status semantics are worth matching so both apps show the same thing).

## 1.9 (2026-11-19)

**Self-extracting BAT** (`cab.go`, `batpack.go`): CAB archive with MSZIP compression, base64-encoded into a text `.bat`;
decoders certutil -> VBScript -> PowerShell; optional embedded `crocaun.exe`; splitting into parts of a chosen size.
Windows-only feature (the receiver is a Windows batch file); **Port action:** `none` (an Android/RPi build may *produce* such a
script, but nothing on the network changes).

---

## Protocol reference (state as of 1.12)

Kept short; the source is authoritative (file names in brackets).

- **croc transfer** [`runner.go`]: croc v10.0.12 with a patch (`patches/croc-v10.0.12-sendfile-race.patch`). The short user
  password (3+ characters) is mapped to a croc code; the relay is chosen from the password hash with fallback rotation over the
  public relays (`1-4.getcroc.com`, `croc.schollz.com`). Both sides must use the same mapping.
- **Exchange discovery** [`lan.go`]: UDP. Query `CROCAU1?<asker id>|<wanted role or empty>`; reply
  `CROCAU1!{"id","name","port","role"}` with `role` = `recv` (exchange mode, accepts data) or `send` (waits for a receiver).
  Own queries (same id) are ignored. `port` is the TCP port of the croc relay the device opened.
- **Hosted send / exchange** [`lanhost.go`, `exchange.go`]: the device runs a local croc relay on the 5-port block and
  announces `port`; the peer connects to it with the usual croc flow using the shared password.
- **LAN chat discovery** [`chatnet.go`]: UDP query `CROCAUCHAT1?<node id>`, reply `CROCAUCHAT1!{"id","port"}`.
- **LAN chat link** [`chatnet.go`]: TCP, one JSON object per line (max 2 MiB). Fields of `chatWire`: `t` (type: `hello`, `who`,
  `rooms`, `have`, `m`, `get`), `id`, `port`, `addrs`, `gossip`, `rooms`, `r` (room id), `ids`, `i`, `ts`, `c`, `tok`, `u`, `n`,
  `ok`, `size`. Each side sends `hello` first; one connection per pair (the node with the smaller id keeps the connection it
  opened). Missing messages are exchanged with `have` (list of ids) -> `m` (frames). Files: peer sends `get` with a token and
  receives the bytes directly.
- **Rooms and encryption** [`chatcore.go`]: key = PBKDF2-HMAC-SHA256(password, salt `crocau-chat-v1`, 20000 iterations, 32
  bytes); room id = hex(first 8 bytes of SHA-256(key + `|room-id`)); messages are AEAD-encrypted frames
  `{"i","ts","c"[, "a","s"]}`; the plain message is JSON `{"u","n","ts","k","x","f"}` with `k` = `msg`, `file`, `hi`
  (also a `clear` marker). Common room default password: `crocau-common`.
- **Internet chat** [`chatinet.go`]: Nostr relays (WebSocket), same frames as above; list of relays in
  `<chat folder>/relays.txt` or the built-in list; traffic follows the proxy settings.

## Checklist for every Windows release (maintainer)

1. Add an entry at the top of this file: protocol (yes/no, details), data/settings keys, port action.
2. Update `../changelog.txt`, `../README.md` and `../README-EN.md`.
3. Android side records its verification in `crocaun-android/docs/windows-parity/README.md`.
