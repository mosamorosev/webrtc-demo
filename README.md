# WebRTC P2P Demo

A simple WebRTC peer-to-peer **one-way audio + video** call demo with a Node.js
signaling server and console clients using native C++ WebRTC bindings. The caller
captures audio from the microphone and video from the camera; the callee plays
audio through speakers and displays video in a native Win32 window — suitable
for testing on a single device.

## Architecture

```
┌──────────┐     WebSocket      ┌──────────┐     WebSocket      ┌──────────┐
│ Client A ├───────────────────►│  Server  │◄───────────────────┤ Client B │
│ (Node.js │   JSON signaling   │ (Node.js)│   JSON signaling   │ (Node.js │
│ + C++)   ├────────────────────┤          ├────────────────────┤  + C++)  │
└────┬─────┘                    └──────────┘                    └────┬─────┘
     │                                                               │
     │              P2P Audio + Video (after ICE)                    │
     └───────────────────────────────────────────────────────────────┘
```

The client uses a **split-compilation** approach with a C ABI boundary:
- `webrtc_core.cc` — compiled with Chromium's clang-cl and libc++ to match `webrtc.lib` ABI
- `addon.cc` / `peer_connection_wrapper.cc` — compiled with MSVC STL to match Node.js ABI
- Communication between the two layers uses only C types (`const char*`, `int`, opaque pointers)

## Prerequisites

- Node.js 18+ with npm
- WebRTC source tree with `out\release_x64` build (containing `webrtc.lib`)
- Chromium's clang-cl (bundled in `third_party\llvm-build\Release+Asserts\bin`)
- node-gyp headers installed (`node-gyp install`)

## Setup

### 1. Server

```bash
cd demo\server
npm install
```

### 2. Client

```bash
cd demo\client
npm install
build.bat
```

`build.bat` uses Chromium's clang-cl and lld-link to compile the native addon
(`build\Release\webrtc_addon.node`), linking against `webrtc.lib` and the
libc++ runtime objects from the WebRTC build output.

## Running

Open **3 terminal windows**:

### Terminal 1: Server
```bash
cd demo\server
npm start
```
The server listens on port 8080 and logs each client connection/disconnection.

### Terminal 2: Client A
```bash
cd demo\client
npm start
```

### Terminal 3: Client B
```bash
cd demo\client
npm start
```

## Client Commands

| Command | Description |
|---------|-------------|
| `connect <name> [server]` | Connect to signaling server (default: `ws://localhost:8080`) |
| `call` | Start a call (sends audio + video from mic/camera) |
| `answer` | Answer an incoming call (plays audio, opens video window) |
| `end` | End the current call |
| `disconnect` | Disconnect from server |
| `status` | Show current connection status |
| `audioinfo` | Show audio track diagnostics |
| `videoinfo` | Show video track diagnostics |
| `help` | Show available commands |
| `quit` | Exit the client |

## Logging

WebRTC internal logs are written to `demo/client/log/<username>_webrtc.log`,
overwritten on each session.

## Example Session

**Client A:**
```
> connect alice
[12:00:01] Connected to server as "alice".
```

**Client B:**
```
> connect bob
[12:00:05] Connected to server as "bob".
[12:00:05] Peer joined: "alice". You can now type 'call' to start a call.
```

**Client A sees:**
```
[12:00:05] Peer joined: "bob". You can now type 'call' to start a call.
```

**Client A:**
```
> call
[12:00:10] Calling "bob"...
[12:00:10] Offer created and sent to peer.
```

**Client B sees:**
```
[12:00:10] Incoming call from "alice"!
[12:00:10] Type "answer" to accept the call.
> answer
[12:00:12] Answering call...
[12:00:12] Answer created and sent to peer.
[12:00:13] P2P connection established!
```

**To end the call:**
```
> end
[12:00:30] Call ended.
```

## Signaling Protocol

All messages are JSON over WebSocket:

| Message | Direction | Purpose |
|---------|-----------|---------|
| `{ type: "register", name }` | Client → Server | Register with server |
| `{ type: "registered", name }` | Server → Client | Registration confirmed |
| `{ type: "peer_joined", name }` | Server → Client | Another peer connected |
| `{ type: "peer_left", name }` | Server → Client | Peer disconnected |
| `{ type: "offer", sdp }` | Client → Server → Client | SDP offer |
| `{ type: "answer", sdp }` | Client → Server → Client | SDP answer |
| `{ type: "ice_candidate", candidate }` | Client → Server → Client | ICE candidate |
| `{ type: "hangup" }` | Client → Server → Client | End call |
