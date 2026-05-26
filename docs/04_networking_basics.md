# Networking Basics — How Data Moves Across the Internet

## IP Addresses — The Internet's Postal Addresses

Every device on the internet has an **IP address** — a unique number that identifies it, like a postal address.

**IPv4:** The classic format. Four numbers (0–255) separated by dots:
```
192.168.1.1   (your home router)
8.8.8.8       (Google's DNS server)
142.250.80.46 (Google's web server)
```

IPv4 supports ~4 billion addresses. We've run out. Hence **IPv6**, which uses a longer format (`2001:db8::1`) and supports effectively unlimited addresses.

---

## TCP vs UDP — Two Ways to Send Data

When two computers communicate, they need rules for how to exchange data. The two dominant protocols are **TCP** and **UDP**.

### TCP — Transmission Control Protocol

TCP is like sending certified mail with delivery confirmation.

**How it works:**
1. Sender sends packet 1
2. Receiver gets it, sends back "ACK 1" (acknowledgment)
3. Sender sends packet 2
4. If sender doesn't receive ACK 2 within a timeout, it resends packet 2
5. This continues until all data is delivered

**Guarantees:**
- **Reliability:** Every packet arrives (retransmitted if lost)
- **Order:** Packets arrive in the same order they were sent
- **No duplicates:** TCP handles duplicate detection

**The TCP Handshake (establishing a connection):**
```
Client:  SYN   → "I want to connect"
Server:  SYN-ACK → "OK, I'm ready"
Client:  ACK   → "Great, let's go"

(3 messages before any real data is sent — adds latency)
```

**Use case:** Web pages, emails, file downloads — anything where correctness matters more than speed. If you're loading a bank page, you need every byte to arrive correctly.

**Problem for live video:** If a packet is lost, TCP waits for the retransmission. During a live stream or video call, waiting 50–200ms for a retransmission is a disaster — you get a freeze. A slightly blurry frame is infinitely better than a frozen frame.

---

### UDP — User Datagram Protocol

UDP is like dropping postcards in a mailbox with no confirmation of delivery.

**How it works:**
Sender sends packet → done. No acknowledgment, no retry, no ordering guarantee. If the packet is lost, it's gone.

**No handshake.** UDP just sends data immediately.

**Advantages:**
- **Speed:** No ACKs, no retransmission delays
- **Lower latency:** No head-of-line blocking (TCP must deliver packet 2 before packet 3, even if 3 arrived first)
- **Efficiency:** Less overhead per packet

**Use case:** Anything real-time where timeliness beats correctness:
- Video calls (a lost video frame? Just skip it, show the next one)
- Online gaming (a lost position update? Use the next one)
- DNS lookups (need a quick answer, not a reliable stream)
- Live video (slight blur is better than freeze)

**WebRTC uses UDP.** SRT runs over UDP. This is why video conferencing achieves <150ms latency.

---

## HTTP and HTTPS

**HTTP** (HyperText Transfer Protocol) runs over TCP. It's the language your browser speaks to web servers.

A basic HTTP request:
```
GET /video/segment001.ts HTTP/1.1
Host: cdn.example.com
Range: bytes=0-1048576
```

A response:
```
HTTP/1.1 200 OK
Content-Type: video/mp2t
Content-Length: 1048576

[binary video data follows]
```

**HTTPS** = HTTP + **TLS** (Transport Layer Security) encryption. The data is encrypted so nobody between you and the server can read it. Identified by the padlock in your browser. All streaming uses HTTPS.

---

### HTTP/2 — A Faster Version

Regular HTTP/1.1 has a limitation: only one request per connection at a time. If you need to download 10 segments, you open 10 connections or wait for them sequentially.

**HTTP/2** allows **multiplexing** — many requests share one connection simultaneously:

```
HTTP/1.1:
Connection 1: GET seg001 → wait → GET seg002 → wait → GET seg003

HTTP/2:
Connection 1: GET seg001
              GET seg002  (simultaneously, same connection)
              GET seg003  (simultaneously)
              ← seg001 arrives
              ← seg002 arrives
              ← seg003 arrives
```

**HTTP/2 Server Push:** The server can proactively send data to the client before the client asks for it. Used in LL-HLS to push partial segments to the CDN edge as they're created.

---

## DNS — The Internet's Phone Book

**DNS** (Domain Name System) translates human-readable domain names into IP addresses.

**Example:**
```
You type: https://cdn.example.com/segment001.ts

Your computer asks DNS: "What is the IP for cdn.example.com?"
DNS responds:           "It's 203.0.113.42"
Your computer then connects to 203.0.113.42
```

**Why does this matter for streaming?**

The CDN uses DNS to route you to the nearest edge server. When you look up `cdn.example.com`, the DNS server returns a *different IP address* depending on where in the world you're located:

```
User in Mumbai:   cdn.example.com → 103.21.48.1  (Mumbai CDN edge)
User in New York: cdn.example.com → 198.41.212.1 (NYC CDN edge)
User in Tokyo:    cdn.example.com → 202.12.28.1  (Tokyo CDN edge)
```

This is called **GeoDNS** — DNS that returns different answers based on geography.

---

## Anycast — One IP, Many Locations

**Anycast** is a more advanced routing trick where the *same IP address* is announced from many different physical locations worldwide.

```
IP address: 1.2.3.4 announced from:
  - A server in Mumbai
  - A server in London
  - A server in São Paulo

User in India sends a packet to 1.2.3.4
→ Internet routers automatically route to Mumbai (closest)

User in UK sends a packet to 1.2.3.4
→ Internet routers automatically route to London (closest)
```

**Used for:**
- CDN routing (Cloudflare uses anycast extensively)
- STUN/TURN servers for WebRTC
- DNS servers (8.8.8.8 is anycast — you always reach Google's nearest DNS server)
- Live stream ingest servers (broadcasters automatically connect to the nearest ingest point)

The advantage over GeoDNS: anycast routing happens in the network backbone, which is faster and more resilient. If a location goes down, traffic automatically reroutes to the next closest.

---

## NAT — Network Address Translation

### The Problem

You have one public IP address from your ISP (say `203.0.113.5`). But you have 10 devices at home — phone, laptop, tablet, smart TV, etc. How do they all get internet access?

**NAT** is the solution. Your router acts as a translator:

```
Internet ←→ Router (public IP: 203.0.113.5)
                │
                ├── Your laptop    (private IP: 192.168.1.10)
                ├── Your phone     (private IP: 192.168.1.11)
                └── Your TV        (private IP: 192.168.1.12)
```

Private IP addresses (192.168.x.x, 10.x.x.x) are not routable on the internet — they exist only within your local network. The router translates between them:

```
Laptop (192.168.1.10, port 54321) sends packet to Google (8.8.8.8, port 443)
→ Router translates: source is now (203.0.113.5, port 12345)
→ Packet travels internet to Google

Google responds to (203.0.113.5, port 12345)
→ Router translates back: forward to (192.168.1.10, port 54321)
→ Laptop receives response
```

### Why NAT Is a Problem for WebRTC

When Alice and Bob want to video call directly (P2P):

```
Alice's device: private IP 192.168.1.10 (behind her router)
Bob's device:   private IP 10.0.0.5    (behind his router)
```

Neither knows the other's private IP. And even if they knew each other's public IPs (`203.0.113.5` for Alice, `198.51.100.7` for Bob), the router wouldn't know to forward incoming packets to the right internal device — it only forwards responses to *outgoing* connections.

This is the NAT traversal problem. STUN and TURN servers exist specifically to solve it (see `06_webrtc.md`).

---

### Symmetric NAT — The Worst Case

Most home routers use "full-cone NAT" — any external server can send packets through the hole your device opened. But some strict corporate firewalls use **symmetric NAT**:

```
Symmetric NAT rule: for each outgoing connection,
create a new external port that ONLY accepts responses
from the exact IP:port the packet was sent to.

Alice sends to STUN server (1.2.3.4:3478) → opens port 54321
STUN says: "Your external address is 203.0.113.5:54321"
Alice tells Bob: "Connect to 203.0.113.5:54321"

Bob tries to connect to 203.0.113.5:54321 from 198.51.100.7:45678
→ Alice's symmetric NAT REJECTS this (Bob's IP isn't 1.2.3.4)
```

With symmetric NAT, the only solution is a **TURN relay server** — both parties connect to a common relay and send all media through it.

---

## WebSocket — Persistent Two-Way HTTP Connections

Normal HTTP is request-response: client asks, server answers, connection closes. The server can't *push* data to the client without being asked.

**WebSocket** upgrades an HTTP connection into a persistent two-way channel:

```
Client: "I want to upgrade to WebSocket" (HTTP Upgrade request)
Server: "OK" (101 Switching Protocols)

Now both sides can send messages freely, in real time, without asking:

Server → Client: "New participant joined the room"
Client → Server: "I'm muting my microphone"
Server → Client: "Participant X disconnected"
```

**Used for:**
- WebRTC signaling (exchanging connection setup messages between peers)
- Live chat in streams
- Notifications ("your upload finished processing")
- Real-time collaborative features

---

## Chunked Transfer Encoding — Serving Data as It's Created

Normally HTTP waits until a file is completely ready before sending it. **Chunked Transfer Encoding** lets the server start sending a file while it's still being created.

```
Without chunked transfer:
Server: "I'll send you segment001.ts"
...encodes 1 second of video... (takes 800ms)
Server: [sends entire 1MB file at once]
Client: receives it at 800ms

With chunked transfer:
Server: "I'll send you segment001.ts, in chunks as I encode it"
Server: [sends chunk 1: first 200ms of video] at t=200ms
Client: receives first chunk, starts decoding
Server: [sends chunk 2: next 200ms] at t=400ms
Server: [sends chunk 3] at t=600ms
Server: [sends chunk 4] at t=800ms, signals "done"
Client: playback starts at t=200ms, 600ms earlier
```

This is the mechanism that makes LL-HLS possible at the CDN layer — CDN edges forward chunks of a segment as they arrive from the transcoder, before the full segment exists.

---

## Ports — Which Service?

A single server runs many services simultaneously. **Ports** distinguish between them (like apartment numbers in a building):

| Port | Protocol/Service |
|---|---|
| 80 | HTTP |
| 443 | HTTPS |
| 1935 | RTMP (live stream ingest) |
| 5349 | STUN/TURN over TLS |
| 3478 | STUN/TURN (UDP) |
| Various | WebRTC media (dynamic ports, usually 10000–60000) |
