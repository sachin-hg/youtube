# WebRTC — Real-Time Communication in the Browser

## What Is WebRTC?

**WebRTC** (Web Real-Time Communication) is a set of open standards and browser APIs that enable real-time audio/video/data communication directly between browsers — without needing a plugin, app, or special software.

Before WebRTC (pre-2011), video calling in a browser required Flash or Skype. WebRTC baked real-time communication into the browser itself.

**Key properties:**
- Built into every modern browser (Chrome, Firefox, Safari, Edge) — no install needed
- Uses **UDP** for media transport → sub-150ms latency
- End-to-end encrypted by default (DTLS-SRTP)
- Handles the horrendous complexity of NAT traversal automatically

---

## The Three Core Components

### 1. getUserMedia — Capturing Your Camera/Microphone

```javascript
// Ask the browser: "give me the user's camera and microphone"
const stream = await navigator.mediaDevices.getUserMedia({
    video: { width: 1280, height: 720 },
    audio: true
});

// stream is a MediaStream object containing video + audio tracks
videoElement.srcObject = stream; // show yourself on screen
```

The browser handles device access, shows the permission prompt, and returns a `MediaStream` — a live feed from the user's camera and microphone.

---

### 2. RTCPeerConnection — Managing the Connection

`RTCPeerConnection` is the main object. It manages:
- Encoding your camera stream
- Establishing the network path to the other person
- Sending and receiving encrypted media
- Adapting to network changes

```javascript
const pc = new RTCPeerConnection({
    iceServers: [
        { urls: 'stun:stun.example.com:3478' },           // STUN server
        { urls: 'turn:turn.example.com:3478',              // TURN server
          username: 'user', credential: 'password' }
    ]
});

// Add your camera stream to the connection
stream.getTracks().forEach(track => pc.addTrack(track, stream));
```

---

### 3. RTCDataChannel — Sending Arbitrary Data

Beyond audio/video, WebRTC can send any data (text, files, game state) with the same low-latency UDP transport:

```javascript
const channel = pc.createDataChannel('chat');
channel.send('Hello!');  // Sent over UDP, arrives in <100ms
```

Used for: in-call chat, cursor position sharing, collaborative whiteboards.

---

## The Connection Setup Process — Step by Step

Two users (Alice and Bob) want to video call. Here's the exact sequence:

### Step 1: SDP — Describing What You Can Do

**SDP** (Session Description Protocol) is a text format that describes a peer's media capabilities:
- What codecs I support (H.264, VP8, AV1, Opus...)
- What resolution/frame rates I can send
- What network addresses to try connecting to
- Encryption parameters

It's ugly but functional. An SDP offer looks like:
```
v=0
o=alice 2890844526 2890844526 IN IP4 203.0.113.1
s=-
t=0 0
m=audio 49170 UDP/TLS/RTP/SAVPF 111
a=rtpmap:111 opus/48000/2
m=video 51372 UDP/TLS/RTP/SAVPF 96 97
a=rtpmap:96 H264/90000
a=rtpmap:97 VP8/90000
a=fmtp:96 level-asymmetry-allowed=1;packetization-mode=1;profile-level-id=42e01f
```

Translation: "I can send audio (Opus codec) and video (H.264 or VP8), from these ports."

**The Offer/Answer exchange:**
```
Alice creates SDP Offer: "Here are my capabilities"
    ↓ (sent via Signaling Server)
Bob receives it, creates SDP Answer: "OK, here's what I support of those"
    ↓ (sent back via Signaling Server)
Alice: "Great, we'll use Opus audio + H.264 video"

Both sides now agree on codecs and media parameters.
```

---

### Step 2: ICE — Finding a Path Through the Network

**ICE** (Interactive Connectivity Establishment) is the process of finding a usable network path between Alice and Bob.

ICE tries multiple possible connection paths, called **candidates**. Each candidate is a possible IP:port the other side can try reaching you at:

**Types of ICE candidates:**

**Host candidate:** Your actual device's IP address on the local network
```
192.168.1.10:54321  (Alice's laptop on her home WiFi)
```
Only works if Alice and Bob are on the same network (rare in real world).

**Server Reflexive candidate:** Your public IP/port as seen from the internet
```
203.0.113.5:12345  (what Alice looks like to the outside internet)
```
Discovered using a STUN server (next section). Works if Bob can reach Alice's public IP.

**Relay candidate (TURN):** An address on a relay server
```
198.51.100.1:40000  (a TURN server that will forward traffic)
```
Always works but routes all media through your server (costly).

**ICE process:**
```
1. Both Alice and Bob gather all their candidates (host + srflx + relay)
2. Exchange candidates via Signaling Server
3. Try connecting to every candidate pair (Alice → Bob, Bob → Alice)
4. Use the best working pair (prefer direct, fall back to relay)
```

This "try everything, use what works" approach is why WebRTC works even through firewalls.

---

## STUN Servers — Discovering Your Public IP

**STUN** (Session Traversal Utilities for NAT) is a simple server that tells you what your public IP address and port look like from the internet.

```
Alice's device (private: 192.168.1.10)
    │
    ├── "What's my public IP?"  ──────► STUN server (1.2.3.4)
    │
    ◄── "You look like 203.0.113.5:54321 from out here"
    │
Alice tells Bob: "You can reach me at 203.0.113.5:54321"
Bob connects → success (if Alice's NAT allows it)
```

STUN servers are lightweight and cheap — they only help with discovery, not media relay. Google runs public STUN servers:
- `stun.l.google.com:19302`

**STUN fails** when Alice is behind symmetric NAT (see `04_networking_basics.md`). Then you need TURN.

---

## TURN Servers — The Last Resort Relay

**TURN** (Traversal Using Relays around NAT) is a media relay server. When direct connection is impossible, both peers connect to the TURN server and all media flows through it:

```
Without TURN (direct connection):
Alice's device ──────────────────────────► Bob's device
(direct UDP, ~30ms round trip)

With TURN (relay):
Alice's device → TURN server → Bob's device
                                (each hop adds ~20–50ms)
```

**Cost of TURN:**
- Every byte of media goes through your server
- A 1-hour video call at 1 Mbps = 450 MB through your TURN server
- At scale (10,000 concurrent calls × 1 Mbps) = 10 Gbps of TURN bandwidth
- Expensive. Budget carefully.

**~15–20% of WebRTC calls need TURN** — corporate firewalls, strict ISPs, symmetric NAT. The other 80% connect directly or through STUN only.

**COTURN** is the most popular open-source TURN server implementation.

---

## The Signaling Server — The Matchmaker

WebRTC itself doesn't define *how* Alice and Bob exchange their SDP and ICE candidates. That's left to the application — this is **signaling**.

You need to build a signaling server. It's simple: a WebSocket server that:
1. Manages rooms (who is in which call)
2. Relays SDP offers/answers between peers
3. Relays ICE candidates between peers

```
Alice                 Signaling Server (WebSocket)              Bob
  │                           │                                  │
  │─── join room "room1" ────►│                                  │
  │                           │◄── join room "room1" ────────────│
  │                           │                                  │
  │─── SDP Offer ────────────►│── forward to Bob ───────────────►│
  │                           │                                  │
  │◄── SDP Answer ────────────│◄── from Bob ─────────────────────│
  │                           │                                  │
  │─── ICE candidate ────────►│── forward to Bob ───────────────►│
  │◄── ICE candidate ─────────│◄── from Bob ─────────────────────│
  │                           │                                  │
  └───────── Direct UDP media connection established ────────────┘
```

Once the connection is established, media flows directly between Alice and Bob (or through TURN). The signaling server is no longer needed for that call.

**Technology for signaling:** WebSocket. Libraries: Socket.io, ws (Node.js). Cloud: Pusher, Ably.

---

## DTLS-SRTP — Encryption for Media

**SRTP** (Secure Real-time Transport Protocol) — the protocol that carries encrypted audio/video.

**DTLS** (Datagram Transport Layer Security) — like TLS (HTTPS encryption) but for UDP. Used to negotiate encryption keys for SRTP.

**The flow:**
```
1. Alice and Bob perform DTLS handshake (exchange encryption keys over UDP)
2. Both sides now have symmetric encryption keys
3. All subsequent media is encrypted with SRTP using those keys
4. Even the TURN server sees only encrypted packets — it can't read your media
```

WebRTC mandates DTLS-SRTP. You cannot do unencrypted WebRTC. This is a security guarantee built into the standard.

---

## RTP — Real-time Transport Protocol

**RTP** (Real-time Transport Protocol) is the format of the actual media packets sent over UDP.

Each RTP packet contains:
```
┌───────────────────────────────────────────┐
│ RTP Header                                │
│  - Sequence number (for ordering)         │
│  - Timestamp (for audio/video sync)       │
│  - SSRC (which stream this belongs to)    │
├───────────────────────────────────────────┤
│ Payload (encoded audio or video data)     │
└───────────────────────────────────────────┘
```

**Sequence numbers:** Detect lost or out-of-order packets.
```
Received: 1, 2, 4, 5   → Packet 3 was lost
```

**Timestamps:** Synchronize audio and video.
```
Video packet: timestamp = 90000 (in 90kHz clock = 1 second)
Audio packet: timestamp = 48000 (in 48kHz clock = 1 second)
Both represent the same point in time → player syncs them
```

**RTCP** (RTP Control Protocol) — a companion protocol that carries statistics:
- Packet loss percentage
- Round-trip time
- Jitter (variation in packet arrival times)

The WebRTC engine uses RTCP feedback to make real-time decisions: "20% packet loss → reduce video bitrate."

---

## The Complete WebRTC Call Setup (All Steps)

```
1. Alice opens the call page
   → Browser calls getUserMedia → camera/mic access

2. Alice creates RTCPeerConnection with STUN/TURN config

3. Alice connects to Signaling Server (WebSocket)

4. Alice creates SDP Offer ("I can do Opus audio + H.264 video")
   → Sends to Signaling Server → forwarded to Bob

5. Bob connects to Signaling Server
   → Receives Alice's SDP Offer

6. Bob creates RTCPeerConnection, sets Alice's offer as remote description
   → Creates SDP Answer ("I also support those codecs, let's use them")
   → Sends Answer → Signaling Server → Alice

7. Alice sets Bob's Answer as remote description
   → Both sides now agree on codecs

8. ICE candidate gathering begins on both sides:
   a. Gather host candidates (local IPs)
   b. Contact STUN server → get server reflexive candidates
   c. Contact TURN server → get relay candidates

9. Each candidate is sent via Signaling Server to the other side

10. ICE connectivity checks:
    → Try every combination of Alice's candidates × Bob's candidates
    → First working pair wins

11. DTLS handshake on the winning candidate pair
    → Encryption keys established

12. Media flows! (SRTP over UDP)
    → < 150ms latency, encrypted, adaptive quality
```

Total time for steps 1–12: typically 1–3 seconds.
