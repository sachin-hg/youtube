# DRM — Digital Rights Management

## What Is DRM and Why Does It Exist?

**DRM** (Digital Rights Management) is a system that prevents users from downloading and redistributing paid content.

Without DRM, anyone can:
1. Open browser DevTools
2. Find the URL of the video segment being played
3. Download all segments
4. Stitch them together into a full MP4 file
5. Share that file freely

Netflix, Disney+, and Amazon Prime spent billions licensing content. They cannot get those licenses without promising studios that content is protected. **DRM is a business requirement for premium content, not a technical one.**

---

## How DRM Works — The Key Idea

Without DRM, your browser's JavaScript can read the raw bytes of the video. With DRM:

1. Video segments are **encrypted** before being stored on S3 and CDN
2. The decryption key is stored on a **License Server**, not in the CDN
3. To play the video, your player must request the key from the License Server
4. The License Server validates: "Is this user authorized? Have they paid?"
5. The key is delivered to a **CDM** (Content Decryption Module) — a sandboxed, black-box component inside the browser
6. The CDM decrypts the video in a protected memory space
7. **JavaScript never sees the decrypted bytes** — the CDM feeds them directly to the display

```
CDN (encrypted segments) ──────────────────► CDM (decrypts)
                                               ↑
License Server (validates auth, sends key) ───┘
```

Even if someone intercepts the encrypted segments, they're useless without the key.

---

## CDM — Content Decryption Module

A **CDM** is a trusted, sandboxed module inside the browser. It's not accessible to JavaScript or even the browser's normal rendering engine.

- **Chrome's CDM:** Provided by Google (the Widevine CDM)
- **Safari's CDM:** Provided by Apple (FairPlay Streaming)
- **Edge's CDM:** Provided by Microsoft (PlayReady)

The CDM:
- Receives encrypted key from the License Server
- Stores it in protected memory
- Decrypts video in real time
- Feeds decrypted frames directly to the display hardware
- Never exposes decrypted bytes to JavaScript

This is why you can't "right-click → Save Video" on Netflix — the video is decrypted inside the CDM, never accessible to the browser in usable form.

**On iOS/Android:** The OS provides a system-level CDM (Widevine for Android, FairPlay for iOS). App-based DRM is even harder to circumvent than browser DRM.

---

## The Three DRM Systems

### Widevine (Google)

- Supported by: Chrome, Firefox, Android devices, Android TV, Chromecast, many Smart TVs
- Standard on the web — if you support one DRM, start here
- **Security levels:**
  - **L1:** Full hardware protection (secure video path in hardware). Required for 1080p+ on premium content. Android devices need Widevine L1 certification.
  - **L3:** Software-only decryption. Lower security. Usually limited to 720p by studios.
- License: Google manages Widevine — you integrate via their API or a DRM provider

### FairPlay Streaming (Apple)

- Supported by: Safari (macOS/iOS), Apple TV, AVPlayer apps
- **Required for all iOS/macOS content protection** — there is no alternative on Apple devices
- Works fundamentally differently from Widevine at the protocol level (different key delivery mechanism)
- Apple licenses FairPlay to certified content providers

### PlayReady (Microsoft)

- Supported by: Microsoft Edge, Internet Explorer, some Samsung TVs
- Required for Microsoft ecosystem, some Smart TV manufacturers
- Less critical than Widevine/FairPlay for most platforms today

---

## The License Request Flow — Step by Step

```
1. User clicks Play on premium movie

2. Player (Shaka/HLS.js) fetches the manifest
   Manifest contains: "This content is DRM-protected. 
                       Key server URL: https://license.example.com/widevine"

3. Player detects DRM, tells the CDM: "I need a license for this content"

4. CDM generates a "license request" — an opaque binary blob
   This contains the CDM's identity (proves it's a legitimate CDM) and
   information about what content it's requesting to decrypt.

5. Player sends license request to License Server:
   POST https://license.example.com/widevine
   Headers: Authorization: Bearer <user's JWT token>
   Body: [CDM license request binary]

6. License Server:
   a. Validates JWT: "Is this a logged-in user?"
   b. Checks entitlement: "Has this user paid for this movie?"
   c. If authorized: generates an encrypted license (contains the content key)
   d. Returns: [encrypted license binary]

7. Player hands the license to the CDM

8. CDM unwraps the license (it can do this because the license was encrypted
   specifically for this CDM's identity)
   
9. CDM now has the content key in protected memory

10. CDM decrypts video segments in real-time as they arrive from CDN

11. User watches the movie — JavaScript never touches decrypted bytes
```

**Why encrypt the license too?** The license (containing the content key) is encrypted specifically for the requesting CDM, identified by a hardware-backed certificate. Only that CDM can decrypt the license. Even if someone intercepts the license in transit, they can't extract the key.

---

## CENC — Common Encryption

**CENC** (Common Encryption Scheme) is a standard that allows a single set of encrypted video segments to work with multiple DRM systems.

Without CENC:
```
Widevine segments  (encrypted with Widevine key format)
FairPlay segments  (encrypted with FairPlay key format — completely different)
PlayReady segments (encrypted with PlayReady key format)

→ Three sets of encrypted video segments → 3× storage
```

With CENC:
```
ONE set of encrypted segments (encrypted with AES-128-CTR or AES-128-CBC)

Multiple "protection system" headers in each segment:
  - Widevine header (how Widevine finds the license)
  - FairPlay header (how FairPlay finds the license)
  - PlayReady header

→ Chrome (Widevine CDM): reads Widevine header, gets key → plays
→ Safari (FairPlay CDM): reads FairPlay header, gets key → plays
→ Same video files for all DRM systems
```

CENC is now the standard. All modern DRM providers support it.

---

## DRM Providers — Don't Build This Yourself

Building a License Server, key management, CDM integration, and multi-DRM support from scratch would take a team months and require security audits and studio certifications.

**Managed DRM providers** handle all of this:

### EZDRM
- Simple REST API
- Supports Widevine + FairPlay + PlayReady
- Pay per license request
- Good for startups
- URL: ezdrm.com

### Axinom DRM
- Enterprise-grade
- Supports advanced features (concurrent stream limits, geography restrictions)
- Good for larger platforms

### BuyDRM / KeyOS
- Used by major broadcasters
- Very robust, higher cost

**Integration pattern:**
```
Your backend → calls DRM provider API → "generate a key for movie123"
DRM provider → returns: content key + license server URL
Your backend → stores key reference in database

On playback:
Player → DRM provider license server (with your auth token)
DRM provider → validates with your backend (webhook: "is user X allowed?")
Your backend → yes/no
DRM provider → delivers or rejects license
```

You never touch the actual encryption keys — the DRM provider manages them.

---

## Signed URLs vs DRM — What's the Difference?

They protect different things:

**Signed URLs:** Prevent unauthorized *CDN access*. Even if someone knows the URL, the signature expires in minutes and is tied to the session.

```
Without signed URL: https://cdn.example.com/movie123/720p/seg001.ts
→ Anyone who knows this URL can download the segment forever

With signed URL: https://cdn.example.com/movie123/720p/seg001.ts?Expires=...&Sig=...
→ URL expires in 5 minutes, invalid if modified
```

**DRM:** Prevents *using* the segment even if downloaded. The segment is encrypted — useless without the key from the License Server.

**Used together:**
- Signed URLs: first layer — stop casual downloading from CDN
- DRM: second layer — even if someone bypasses CDN protection, the content is encrypted
- Studios require DRM for premium content; signed URLs alone don't satisfy studio requirements

---

## Widevine Security Levels in Practice

Studios often require different DRM levels for different content tiers:

```
Studio requirements for Netflix-style content:

4K content:   Widevine L1 (hardware) mandatory
              FairPlay on Apple (always hardware)
              
1080p:        Widevine L1 preferred, L3 may be permitted
720p:         Widevine L3 acceptable

Free content: No DRM required
```

This is why streaming 4K Netflix on Chrome only works on certain devices — your device needs Widevine L1 certification (hardware-backed DRM). Most desktops run Chrome with Widevine L3 (software) and are limited to 1080p for premium content.
