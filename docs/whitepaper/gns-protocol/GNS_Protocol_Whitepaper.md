# GNS Protocol
## Geospatial Naming System — The Identity Layer the Internet Never Had

**WHITE PAPER**
*Version 1.0 — February 2026*

**Camilo Ayerbe Posada**
Founder & CEO, ULISSY s.r.l.
GNS Foundation

US Provisional Patent Application No. 63/948,788
IETF Internet-Draft: [draft-ayerbe-trip-protocol-00](https://datatracker.ietf.org/doc/draft-ayerbe-trip-protocol/)

---

## Abstract

The internet was built without an identity layer. DNS names domains, not people. Phone numbers belong to carriers, not users. Passwords are stolen, biometrics are irrevocable, and centralized identity providers can suspend any account at any time. Meanwhile, AI-generated content floods every platform, making the question "is this a real human?" the defining challenge of the decade.

GNS (Geospatial Naming System) is a decentralized identity protocol that resolves these failures through a single architectural insight: **Identity = Public Key, Proof of Humanity = Trajectory**. Instead of scanning your eyeball or trusting a corporation, GNS proves you are human by how you move through the physical world over time — a signal that is universally accessible, privacy-preserving, and computationally unforgeable.

A GNS identity is an Ed25519 cryptographic keypair generated on your device. As you move, your phone signs location breadcrumbs — H3-quantized, chain-linked, cryptographically attested records of physical presence. After 100 breadcrumbs (~17 hours of real movement), you claim a permanent `@handle` that works for authentication, messaging, payments, and every application that needs to know you are real.

GNS is to identity what DNS is to domains — a naming resolution protocol. But unlike DNS, your identity cannot be seized, your name cannot be squatted, and your humanity is proven by mathematics rather than corporate permission.

**HUMANS PREVAIL.**

---

## Table of Contents

1. [The Problem](#1-the-problem-digital-identity-is-fundamentally-broken)
2. [Protocol Architecture](#2-protocol-architecture)
3. [Proof-of-Trajectory](#3-proof-of-trajectory)
4. [Identity Model](#4-identity-model)
5. [The Facet System](#5-the-facet-system)
6. [Cryptographic Architecture](#6-cryptographic-architecture)
7. [Messaging](#7-messaging-architecture)
8. [IDUP Payments & Token Economics](#8-idup-payments--token-economics)
9. [Competitive Landscape](#9-competitive-landscape)
10. [Standards & Legal Status](#10-standards--legal-status)
11. [Ecosystem](#11-the-gns-ecosystem)
12. [Business Model](#12-business-model)
13. [Traction & Roadmap](#13-traction--roadmap)
14. [Conclusion](#14-conclusion)
15. [Glossary](#glossary)
16. [References](#references)

---

## 1. The Problem: Digital Identity Is Fundamentally Broken

### 1.1 The Three Failures

For over 40 years, digital identity has rested on systems never designed for the role they now play:

**DNS (1983)** was designed to map domain names to IP addresses. It became an identity system by accident. ICANN and registrars can seize your domain at any time. Squatters occupy every valuable name. DNS spoofing and cache poisoning redirect millions of users to fraudulent servers. WHOIS exposes registrant data to the world. And fundamentally, DNS cannot answer the question: "is the entity behind this domain a real person?"

**Phone Numbers (1876)** were assigned by telephone operators to connect wire pairs. They became critical identity anchors — used for 2FA, account recovery, and contact identity — despite being controlled entirely by carriers. SIM swap attacks cost consumers billions annually. Caller ID spoofing enables robocall epidemics. Moving countries means losing your number, losing your identity. And like DNS, a phone number proves nothing about humanity — bots can have phone numbers too.

**Passwords (1961)** were the first digital authentication mechanism, invented for MIT's Compatible Time-Sharing System. Sixty-five years later, they remain the primary method of proving identity online. Over 80% of data breaches involve compromised credentials. Password reuse across services means a single breach cascades everywhere. And the entire model is architecturally backwards: you prove identity by sharing a secret, which by definition is no longer secret once shared.

### 1.2 The AI Crisis

These legacy systems face an existential new threat: AI-generated identity fraud. Large language models produce text indistinguishable from human writing. Generative adversarial networks create photorealistic faces of people who don't exist. AI voice cloning replicates anyone's speech from seconds of audio. Deepfake video technology makes visual verification meaningless.

The result: every platform is flooded with synthetic content, bot armies, and AI-powered social engineering. Traditional defenses — CAPTCHAs, knowledge-based questions, document verification — are rendered obsolete by AI that can pass them trivially. The internet faces a fundamental question with no adequate answer: **how do you prove a human is real?**

### 1.3 The Biometric Trap

Some projects (notably World, formerly Worldcoin) propose biometric scanning — specifically iris recognition — as the solution. This approach has critical flaws:

- **Irrevocable**: If your iris scan is compromised, you cannot generate a new eyeball. Unlike passwords or keys, biometric data cannot be rotated.
- **Hardware-dependent**: Requires specialized scanning devices (Orbs), creating distribution bottlenecks and geographic exclusion.
- **Centralized by nature**: A database of iris scans is a honeypot. Whoever controls the database controls the identities.
- **Privacy-hostile**: You cannot prove your humanity without surrendering your most personal biological data to a corporation.
- **Culturally exclusionary**: Many populations have religious, cultural, or personal objections to biometric scanning.

### 1.4 The GNS Insight

GNS starts from a different premise entirely:

> **You are not your username, your phone number, or your iris scan. You are your trajectory through the physical world.**

Every human being moves through space over time in patterns that are unique, continuous, and computationally impossible to forge at scale. A person walking through Rome, commuting to work, visiting shops, meeting friends — this behavioral trajectory is as unique as a fingerprint but far more difficult to fake, requires no special hardware to capture, and reveals nothing about the person's biology.

GNS captures this insight in a cryptographic protocol: signed location breadcrumbs, chained together over time, accumulated into a trust score that quantifies confidence in physical humanity. No biometrics. No passwords. No central authority. Just mathematics proving you exist in the physical world.

| | DNS | Phone # | Passwords | Biometrics (World) | **GNS** |
|---|---|---|---|---|---|
| **Who owns it?** | Registrar | Carrier | Service provider | Corporation | **YOU** |
| **Can be seized?** | Yes | Yes | Yes (account ban) | Yes (database) | **No (cryptographic)** |
| **Spoofable?** | DNS poisoning | Caller ID spoof | Phishing | Deep fakes | **No (Ed25519 signed)** |
| **Proves humanity?** | No | No | No | Yes (invasive) | **Yes (movement)** |
| **Special hardware?** | No | SIM card | No | Iris scanner | **No (any smartphone)** |
| **Works offline?** | No | No | No | No | **Yes (local keys)** |
| **Revocable/rotatable?** | Pay again | Carrier decides | Reset | **Never** | **Yes (new keypair)** |
| **Recurring cost?** | $10-50/yr | $20-100/mo | Free | Free | **Free forever** |

---

## 2. Protocol Architecture

### 2.1 Layer Model

GNS is organized as a layered protocol stack. Each layer has a distinct responsibility and can be understood, implemented, and extended independently:

```
┌──────────────────────────────────────────────────────────────┐
│                      Application Layer                        │
│   Globe Crumbs Mobile · Panthera Browser · Third-party apps   │
├──────────────────────────────────────────────────────────────┤
│                    Discovery Layer                             │
│         TrIP Search — spatial-identity queries                │
├──────────────────────────────────────────────────────────────┤
│                     Service Layer                              │
│   DIX (broadcasting) · gSites · Email · IoT · Org Namespaces │
├──────────────────────────────────────────────────────────────┤
│                     Naming Layer — GNS                         │
│   @handles · Facets · IDUP Payments · Identity Resolution     │
├──────────────────────────────────────────────────────────────┤
│                      Proof Layer — TrIP                        │
│   Breadcrumbs · Epochs · TIT · Trust Scores · Verification    │
├──────────────────────────────────────────────────────────────┤
│                    Cryptographic Layer                         │
│   Ed25519 (identity) · X25519 (encryption) · ChaCha20-Poly1305│
├──────────────────────────────────────────────────────────────┤
│                   Implementation Layer                         │
│   ULissy Language · gns-runtime · gns-crypto-core             │
└──────────────────────────────────────────────────────────────┘
```

**TrIP** (Trajectory-based Recognition of Identity Proof) handles the fundamental question: "is this a real entity?" It produces cryptographic proof of physical existence through breadcrumb chains and trust scores. TrIP is specified independently as IETF Internet-Draft `draft-ayerbe-trip-protocol-00`.

**GNS** (Geospatial Naming System) handles naming and identity resolution: "who is this entity and how do I reach them?" It maps `@handles` to public keys, manages faceted identity, and routes communications and payments.

**TrIP Search** handles discovery: "what verified entities exist near me?" It provides privacy-preserving spatial-identity queries ranked by cryptographic trust rather than advertising spend.

### 2.2 Design Principles

The protocol is built on five non-negotiable principles:

1. **User sovereignty**: Your identity is your keypair. No entity can revoke, suspend, or modify it. If you control the private key, you ARE the identity.

2. **Privacy by architecture**: Raw GPS coordinates are destroyed at the point of collection, replaced by H3 hexagonal cell identifiers. The system mathematically cannot reveal where you have been — only that you have been somewhere.

3. **Proof over trust**: Every claim is cryptographically verifiable. Trust scores are computed from signed evidence, not self-reported assertions.

4. **Transport agnostic**: GNS operates over any communication medium — internet, Bluetooth, radio, satellite, QR codes, physical media. The protocol specifies data formats and verification procedures, not transport.

5. **Protocol first, platform later**: GNS is an open protocol with a public API, not a walled garden. Any application can integrate GNS identity verification with a single HTTP request.

### 2.3 Relationship to DNS

GNS is to personal/device identity what DNS is to domain identity:

| Function | DNS | GNS |
|----------|-----|-----|
| Maps | Domain name → IP address | @handle → Ed25519 public key |
| Record type | A, AAAA, MX, TXT, CNAME | GNS Record (identity manifest) |
| Resolution | Recursive resolver chain | Direct lookup via GNS API |
| Authentication | DNSSEC (optional, rarely used) | Ed25519 signatures (always) |
| Trust model | Certificate Authorities | Proof-of-Trajectory |
| Registration | Registrar + annual fee | 100 breadcrumbs (free) |
| Uniqueness | Globally unique (first-come) | Non-unique (disambiguated by trajectory) |

A critical difference: DNS requires global uniqueness (`google.com` can exist only once). GNS allows **multiple identities to share the same @handle**, disambiguated by their cryptographic keys and trajectory history. `@johnsmith` from Iowa and `@johnsmith` from Rome both exist — squatting is impossible because claiming a handle requires proving physical humanity.

---

## 3. Proof-of-Trajectory

### 3.1 Core Concept

Proof-of-Trajectory is the mechanism by which GNS establishes that an identity corresponds to a physical entity (human or device) that exists and moves in the real world. It is formally specified in IETF Internet-Draft `draft-ayerbe-trip-protocol-00` as TrIP (Trajectory-based Recognition of Identity Proof).

The fundamental insight: **a bot farm can register infinite email accounts. A script can generate infinite phone numbers. But no algorithm can fake a human moving through the physical world over time.**

Proof-of-Trajectory works by accumulating cryptographically signed location breadcrumbs into a chain that, over time, creates a behavioral pattern computationally impossible to fabricate at scale. The security guarantee is not that a single breadcrumb is unforgeable — it is that a sustained, realistic trajectory over weeks and months is.

### 3.2 Breadcrumb Structure

A breadcrumb is the atomic unit of proof. Each breadcrumb is a signed record of physical presence at a specific place and time:

```
BreadcrumbBlock {
    index:              Uint64          // Sequential position in chain
    identityPublicKey:  Ed25519PubKey   // 32-byte identity binding
    timestamp:          DateTime        // ISO 8601 with milliseconds
    locationCell:       H3Cell          // Hexagonal cell identifier
    locationResolution: Uint8           // H3 precision (default: 10)
    contextDigest:      SHA-256         // WiFi + cell + IMU sensor hash
    previousHash:       SHA-256?        // Hash of previous block (null for genesis)
    metaFlags:          Map             // Battery level, GPS accuracy, etc.
    signature:          Ed25519Sig      // 64-byte signature over canonical form
    blockHash:          SHA-256         // Hash of this block (derived)
}
```

**Chain integrity**: Each breadcrumb contains the hash of the previous breadcrumb, forming a tamper-evident chain. Modifying any block invalidates all subsequent hashes.

**Identity binding**: The `identityPublicKey` and `signature` cryptographically bind each breadcrumb to a specific identity. No one can insert breadcrumbs into another identity's chain.

**Privacy preservation**: The `locationCell` is an H3 hexagonal cell, not raw GPS coordinates. At resolution 10 (the default), each cell covers approximately 15,000 m² (~0.015 km²). Raw latitude/longitude never enters the breadcrumb — it is destroyed at the point of quantization.

### 3.3 H3 Spatial Quantization

GNS uses Uber's H3 hierarchical hexagonal grid system for all spatial operations. H3 divides the Earth's surface into hexagonal cells at 16 resolution levels:

| Resolution | Cell Area | GNS Usage |
|-----------|-----------|-----------|
| 7 | ~5.16 km² | City-district aggregation, public display |
| 8 | ~0.74 km² | Neighborhood-level search |
| 10 | **~0.015 km²** | **Breadcrumb default — venue-level precision** |
| 12 | ~0.0003 km² | IoT device placement, building-level |

Quantization is a **one-way privacy transform**: given an H3 cell at resolution 10, an observer knows the entity was somewhere within a ~15,000 m² hexagon, but cannot determine the exact position within it. This is enforced at the language level in ULissy — the type system prevents raw `Coordinates` from being transmitted or printed.

### 3.4 Context Digest

Each breadcrumb includes a `contextDigest` — a SHA-256 hash of ambient sensor data collected at the moment of breadcrumb creation:

- **WiFi access points**: BSSID list (hashed, not stored)
- **Cell towers**: Cell IDs visible to the device
- **IMU data**: Accelerometer and gyroscope readings
- **Barometric pressure**: Altitude indicator

The context digest serves as an anti-spoofing measure. A GPS spoofer can fake coordinates but cannot simultaneously fake the WiFi environment, cell tower configuration, and inertial measurements of a physical location. The digest is a one-way hash — the raw sensor data is never stored or transmitted, only the fingerprint.

### 3.5 Location Deduplication

True Proof-of-Trajectory requires **movement**. The breadcrumb engine enforces this: if a device has not moved to a new H3 cell since the last breadcrumb, the drop is rejected. This prevents accumulating breadcrumbs by leaving a stationary device running. Humanity is proven through movement, not through time.

### 3.6 Trust Score Computation

Trust is computed from the breadcrumb chain using three components, as specified in TrIP §6:

```
T = D(t) × S × k
```

Where:

- **D(t)** = Temporal decay function (Gaussian). Recent breadcrumbs contribute more than old ones. An identity must maintain activity to maintain trust.
- **S** = Spatial diversity. An identity that moves across many distinct H3 cells scores higher than one confined to a single location. This penalizes stationary spoofing attempts.
- **k** = Chain continuity coefficient. A continuous, unbroken chain scores higher than one with gaps. Large temporal gaps between breadcrumbs reduce trust.

**Verification levels** provide human-readable thresholds:

| Level | Breadcrumbs | Approximate Time | Meaning |
|-------|------------|-------------------|---------|
| `anonymous` | 0 | None | Key exists but no trajectory proof |
| `minimal` | 1-99 | Hours | Some movement detected |
| `verified` | 100-499 | Days to weeks | Handle claimable, basic humanity proof |
| `established` | 500-999 | Weeks to months | Strong behavioral pattern |
| `maximum` | 1000+ | Months | Extensive, diverse trajectory history |

### 3.7 Flocking Energy — Trajectory Criticality Analysis

Beyond breadcrumb count, GNS employs the Flocking Energy H v3 engine for deeper trajectory classification. Inspired by Nobel laureate Giorgio Parisi's work on complex systems, this analysis examines:

- **Power Spectral Density (PSD)**: Natural human movement exhibits 1/f criticality — a characteristic frequency signature absent in algorithmic or bot-generated paths.
- **Gyration Radius**: 2D trajectory visualization measuring bounded exploration. Humans show characteristic exploration-return patterns; bots show mechanical repetition.
- **IMU Cross-Correlation**: Correlation between GPS-derived turn rate and device gyroscope (r > 0.9 indicates real device). Spoofed GPS shows zero IMU correlation.
- **Phase Space Analysis**: Speed vs. turn rate attractor maps. Human trajectories cluster in characteristic regions of phase space.

This analysis provides a second layer of assurance beyond breadcrumb chain integrity, enabling detection of sophisticated spoofing attempts that pass basic chain validation.

### 3.8 Epochs

Breadcrumbs are bundled into **epochs** for efficient verification. An epoch is a Merkle tree over a range of breadcrumbs:

```
Epoch {
    identity:       Ed25519PubKey
    startIndex:     Uint64
    endIndex:       Uint64
    merkleRoot:     SHA-256         // Root of breadcrumb Merkle tree
    breadcrumbCount: Uint32
    timeRange:      (DateTime, DateTime)
    cellDiversity:  Float           // Unique cells / total breadcrumbs
    signature:      Ed25519Sig      // Over canonical epoch representation
}
```

Epochs enable efficient proof: rather than transmitting every breadcrumb, an identity can prove its trajectory integrity by providing the epoch Merkle root and a Merkle proof for any challenged breadcrumb. This scales verification from O(n) to O(log n).

---

## 4. Identity Model

### 4.1 Identity = Public Key

At its core, a GNS identity is an Ed25519 cryptographic keypair:

```
GNS Identity {
    Ed25519 Private Key  →  32 bytes  →  Secure enclave (never leaves device)
    Ed25519 Public Key   →  32 bytes  →  YOUR identity address
    X25519 Private Key   →  32 bytes  →  Encryption (separate keypair)
    X25519 Public Key    →  32 bytes  →  Shared with contacts for E2E encryption
}
```

GNS uses a **dual-key architecture**: Ed25519 for identity and signatures, X25519 for encryption. These are independent keypairs — no Ed25519→X25519 conversion is performed, avoiding the cryptographic complexity and potential vulnerabilities of key conversion.

The Ed25519 public key **is** the identity. No registration server, no certificate authority, no intermediary. If you control the private key, you are the identity. This is mathematically guaranteed by the properties of elliptic curve cryptography.

### 4.2 Stellar Wallet Integration

A GNS identity simultaneously functions as a Stellar blockchain wallet. The same Ed25519 keypair used for GNS identity is a valid Stellar account keypair. This means:

- **No separate wallet creation**: Claiming a GNS `@handle` automatically activates a Stellar account
- **No seed phrases**: The identity IS the wallet
- **Native payments**: Send money to `@handle` instead of copying long wallet addresses
- **Token support**: The GNS token is a Stellar asset issued by the GNS Foundation

This architectural decision eliminates an entire class of complexity — wallet onboarding, seed phrase management, multi-account confusion — while providing GNS identities with native financial capabilities.

### 4.3 Handle System

A `@handle` is a human-readable name claimed after accumulating 100 breadcrumbs:

- **Format**: 1-20 characters, lowercase alphanumeric and underscores (`[a-z0-9_]`)
- **Examples**: `@camiloayerbe`, `@alice`, `@marco_roma`
- **Claim requirement**: 100+ breadcrumbs proving physical movement
- **Cost**: Free forever (no annual fees, no renewal)

**Non-unique names**: Unlike DNS, GNS handles are not globally unique. Multiple people can claim `@johnsmith`. They are disambiguated by their cryptographic keys and trajectory. This eliminates name squatting entirely — you cannot register a handle without proving physical humanity.

### 4.4 GNS Record

The GNS Record is the identity manifest — analogous to a DNS zone file but for personal identity:

```json
{
  "version": 2,
  "handle": "@camiloayerbe",
  "publicKey": "abc123...",
  "x25519PublicKey": "def456...",
  "breadcrumbCount": 933,
  "trustScore": 90.68,
  "verificationLevel": "maximum",
  "chainValid": true,
  "facets": ["dix", "pay", "home"],
  "createdAt": "2025-06-15T...",
  "lastActivity": "2026-02-18T...",
  "signature": "..."
}
```

The record is signed by the identity's Ed25519 key. Any party can verify that the record was produced by the identity holder and has not been tampered with. Records are served via the GNS API and cached by resolution infrastructure.

### 4.5 DID Method — `did:gns:`

GNS identities conform to the W3C Decentralized Identifier (DID) specification:

```
did:gns:<ed25519-public-key-hex>
```

Example:
```
did:gns:3b6a27bcceb6a42d62a3a8d02a6f0d73653215771de243a63ac048a18b59da29
```

This enables interoperability with the broader DID ecosystem — any system that understands W3C DIDs can resolve and verify GNS identities.

### 4.6 Trust Mesh Recovery

If a device is lost or destroyed, the identity's private key is lost with it. GNS addresses this through Trust Mesh — a social recovery system using Shamir's Secret Sharing:

- The private key is split into N shares distributed among trusted contacts
- K-of-N shares are required to reconstruct the key (threshold scheme)
- No single contact (or small coalition) can recover the identity without cooperation
- Recovery requires the human to be physically present with their trusted contacts

This eliminates the single point of failure (device loss) while maintaining the decentralized security model.

---

## 5. The Facet System

### 5.1 Concept

A single GNS identity extends into multiple application domains through **facets** — contextual identities using the `prefix@handle` addressing format. Facets allow one cryptographic identity to present different faces to different contexts while maintaining a single trust score and proof chain.

### 5.2 Protocol Facets

Protocol facets are reserved namespaces managed by the GNS Protocol that unlock specific platform capabilities:

| Prefix | Example | Function |
|--------|---------|----------|
| `dix@` | `dix@camilo` | Public broadcasting — decentralized social media (DIX: Decentralized Information Exchange) |
| `home@` | `home@camilo/tv` | IoT smart home control — cloud-free device management |
| `car@` | `car@camilo/tesla` | Vehicle control, mobility, logistics |
| `pay@` | `pay@camilo` | Payment receiving endpoint (IDUP) |
| `email@` | `email@camilo` | Identity-routed sovereign email |
| `health@` | `health@camilo` | Medical records, health data sharing |
| `store@` | `store@camilo` | Commerce facet — marketplace listings |

Each protocol facet has a defined behavior type: `publicBroadcast` (DIX), `paymentEndpoint` (pay), `publicListing` (store), `apiEndpoint` (programmable), or `publicProfile` (link-in-bio).

### 5.3 Organization Facets

Companies register their namespace through the GNS Foundation to issue verifiable affiliations:

- `microsoft@camilo` → Verified Microsoft employee
- `stanford@researcher` → Academic credential
- `ups@driver123` → Verified delivery personnel
- `airbnb@host` → Platform participation

Organization namespaces are verified through a registration process that confirms the organization's legal identity. Once registered, the organization can issue and revoke facets for its members. This creates a decentralized credentialing system where employment verification, membership status, and organizational roles are cryptographically provable.

### 5.4 Sub-Facet Addressing

Facets support hierarchical addressing for device control and complex organizational structures:

```
home@camilo/lights          → Living room lights
home@camilo/tv              → Samsung TV
home@camilo/thermostat      → Climate control
microsoft@camilo/azure      → Azure team role
```

---

## 6. Cryptographic Architecture

### 6.1 Algorithm Selection

| Function | Algorithm | Standard | Size |
|----------|-----------|----------|------|
| Identity & signatures | Ed25519 | RFC 8032 | 32-byte key, 64-byte signature |
| Key exchange | X25519 | RFC 7748 | 32-byte shared secret |
| Symmetric encryption | ChaCha20-Poly1305 | RFC 8439 | 256-bit key, 96-bit nonce |
| Hashing | SHA-256 | RFC 6234 | 256-bit digest |
| Wire format | CBOR | RFC 8949 | Variable |
| Schema definition | CDDL | RFC 8610 | — |

This selection prioritizes performance on mobile devices (ChaCha20 outperforms AES on ARM without hardware acceleration), security margin (Ed25519 provides 128-bit security), and standards compliance (all algorithms are IETF-specified).

### 6.2 GNS Envelope

All GNS communications are wrapped in a universal envelope structure:

```
GNS Envelope {
    id:                 UUID v4             // Unique message identifier
    version:            Int                 // Protocol version
    fromPublicKey:      Ed25519PubKey       // Sender identity
    fromHandle:         String?             // Sender @handle (display)
    toPublicKey:        Ed25519PubKey       // Recipient identity
    toHandle:           String?             // Recipient @handle (display)
    threadId:           String              // Conversation identifier
    threadType:         Enum                // direct | group | channel
    payloadType:        String              // Message type identifier
    encryptedPayload:   Ciphertext          // ChaCha20-Poly1305 encrypted
    ephemeralPublicKey: X25519PubKey        // Forward secrecy
    nonce:              12 bytes            // Encryption nonce
    signature:          Ed25519Sig          // Sender authentication
    timestamp:          DateTime            // Creation time
}
```

**Forward secrecy**: Each envelope uses an ephemeral X25519 keypair for key agreement. Even if a long-term X25519 key is compromised, past messages remain secure because each conversation uses unique session keys derived from ephemeral Diffie-Hellman.

**Payload agnosticism**: The envelope wraps any payload type — text messages, files, payment requests, IoT commands, email — using a type discriminator. This enables protocol extensibility without modifying the envelope format.

### 6.3 Key Management

- **Ed25519 private key**: Stored in the device's secure enclave (iOS Keychain / Android Keystore). Never exported, never transmitted.
- **X25519 private key**: Stored alongside Ed25519 in secure storage. Used only for decryption operations.
- **X25519 public key**: Published in GNS Record. Recipients use this for encryption.
- **Ephemeral keys**: Generated per-message or per-session. Destroyed after use.

---

## 7. Messaging Architecture

### 7.1 End-to-End Encryption

GNS messaging provides end-to-end encryption between any two `@handles`:

1. **Sender** generates an ephemeral X25519 keypair
2. **ECDH key agreement**: ephemeral private + recipient's X25519 public → shared secret
3. **KDF**: shared secret → symmetric key via HKDF
4. **Encrypt**: ChaCha20-Poly1305 with the derived key
5. **Sign**: Ed25519 signature over the encrypted envelope
6. **Transport**: Envelope sent via relay server (server sees only encrypted data)

The relay server never possesses the decryption key. It stores and forwards encrypted envelopes but cannot read their contents.

### 7.2 Payload Types

GNS messaging supports multiple payload types within the same envelope format:

| Type | Description |
|------|-------------|
| `chat_message` | Text message with optional attachments |
| `payment_request` | IDUP payment request with amount and memo |
| `payment_receipt` | Confirmation of completed payment |
| `file_transfer` | Encrypted file with metadata |
| `email_message` | Full email (subject, body, headers) |
| `iot_command` | Smart home / device control |
| `broadcast` | Public DIX post |
| `key_exchange` | X25519 public key update |

### 7.3 Cross-Device Synchronization

GNS supports QR-based browser pairing for cross-device access. The mobile app scans a QR code displayed by the Panthera browser client, establishing an encrypted WebSocket channel. Messages are then synchronized in real-time between devices, with all encryption/decryption happening client-side.

---

## 8. IDUP Payments & Token Economics

### 8.1 IDUP: Identity-Driven Universal Payment

IDUP is the payment layer integrated into the GNS identity system. Because every GNS identity is simultaneously a Stellar wallet, payments are as simple as:

```
pay@recipient → amount + currency
```

No bank accounts. No payment processors. No intermediaries. Just cryptographic identity to cryptographic identity.

### 8.2 Stellar Integration

GNS operates on the Stellar blockchain (mainnet) for all financial operations:

- **Token code**: GNS
- **Issuer**: `GBVZTFST4PIPV5C3APDIVULNZYZENQSLGDSOKOVQI77GSMT6WVYGF5GL`
- **Network**: Stellar Public Network (mainnet)
- **Transaction time**: ~5 seconds
- **Transaction cost**: ~0.00001 XLM (~$0.000003)

### 8.3 Token Economics: Humanity, Not Wealth

The GNS token represents **proof of humanity**, not speculative value:

- Every person who proves their humanity receives **exactly 200 GNS tokens** — no more, no less
- A free user gets 200 GNS. A $2,500 backer gets 200 GNS. The amount is identical.
- GNS tokens are **never sold** — they can only be earned by proving you are a real human
- Additional XLM is provided for wallet activation (2 XLM minimum) and transaction fees

**Principle**: *"A refugee walking across a border earns the same 200 GNS as a tech billionaire driving a Tesla. Humanity is the great equalizer."*

### 8.4 Wallet Activation

When a user claims an `@handle`, the system automatically:

1. Derives the Stellar keypair from the GNS Ed25519 identity
2. Creates and funds the Stellar account (2 XLM airdrop)
3. Establishes a trustline to the GNS token issuer
4. Distributes 200 GNS tokens to the new account

The user never needs to understand blockchain mechanics — they simply claim their handle and receive a working wallet.

---

## 9. Competitive Landscape

### 9.1 Comparison Matrix

| Feature | World (Worldcoin) | Auth0/Okta | GNS Protocol |
|---------|-------------------|------------|-------------|
| **Proof of humanity** | Iris scan (biometric) | None (authn only) | Trajectory (behavioral) |
| **Hardware required** | Orb device ($300+) | None | Any smartphone |
| **Identity model** | Centralized database | Federated (OIDC) | Decentralized (keypair) |
| **Can identity be revoked?** | Yes (by operator) | Yes (by provider) | No (user controls key) |
| **Privacy model** | Biometric database | Service-provider controlled | H3 quantization (privacy by design) |
| **Payment integration** | WLD token (speculative) | None | IDUP + Stellar (non-speculative) |
| **Messaging** | None | None | E2E encrypted, built-in |
| **Works offline** | No (needs Orb) | No (needs IdP) | Yes (local keys) |
| **Open protocol** | No (proprietary) | Yes (OIDC) | Yes (IETF I-D) |
| **Sybil resistance** | One iris = one ID | None | Sustained trajectory requirement |

### 9.2 Positioning

GNS occupies a unique position: it is an **identity protocol** (like OIDC), a **proof of humanity system** (like World), and a **payment network** (like Stellar) — unified under a single cryptographic identity. No existing system spans all three domains.

Authentication providers (Auth0, Okta) can answer "is this the right user?" GNS answers the more fundamental question: "**is this a real human?**" This makes GNS complementary to existing auth providers — they can integrate GNS as a trust signal alongside their existing OIDC flows.

---

## 10. Standards & Legal Status

### 10.1 IETF Internet-Draft

The Proof-of-Trajectory mechanism is formally specified as an IETF Internet-Draft:

> **draft-ayerbe-trip-protocol-00**
> *TrIP: Trajectory-based Recognition of Identity Proof*
> February 2026 — Informational
> Co-authored with Usama Sardar (IETF RATS WG)
> https://datatracker.ietf.org/doc/draft-ayerbe-trip-protocol/

The I-D specifies TrIP independently of ULissy, GNS, or any specific implementation. It defines breadcrumb wire formats (CBOR), epoch aggregation, TIT derivation, trust computation, and verification procedures using established IETF standards (RFC 8032, RFC 6234, RFC 8949, RFC 8610).

Target trajectory: Informational → Standards Track with two independent implementations and RATS working group adoption.

### 10.2 Provisional Patent

US Provisional Patent Application No. 63/948,788: *"Geospatial Naming System (GNS): Proof-of-Trajectory Method for Decentralized Identity Verification."* Filed December 26, 2025.

### 10.3 Corporate Structure

- **ULISSY s.r.l.**: Italian for-profit company (P.IVA 18315191009, REA RM-1777154). Via Gaetano Sacchi 16, 00153 Roma. Camilo Ayerbe Posada, Amministratore Unico.
- **GNS Foundation**: Swiss non-profit for protocol governance (planned).

### 10.4 Licensing — COSS Model

GNS follows a Commercial Open Source Software (COSS) strategy:

| Component | License | Access |
|-----------|---------|--------|
| TrIP Protocol (IETF I-D) | Public standard | Open |
| ULissy Language & Compiler | MIT | Open source |
| GNS API Specification | Public | Open |
| Client SDKs | MIT | Open source |
| GNS Backend & Infrastructure | Source-available | Visible, restricted use |
| Commercial Products | Proprietary | Licensed |

---

## 11. The GNS Ecosystem

### 11.1 Document Map

The GNS Protocol is documented across five companion whitepapers:

| Document | Scope |
|----------|-------|
| **GNS Protocol Whitepaper** (this document) | Master specification — architecture, identity, cryptography, payments |
| [**ULissy Language Whitepaper**](../ulissy-language/ULissy_Whitepaper.md) | Domain-specific programming language for moving machines |
| [**TrIP Search Whitepaper**](../trip-search/TrIP_Search_Whitepaper.md) | Spatial-identity discovery — trust-ranked search |
| [**GNS API Documentation**](../api/GNS_API_Documentation.md) | Complete REST API reference (v1.5) |
| [**Orbital TrIP Whitepaper**](../orbital-trip/Orbital_TrIP_Whitepaper.md) | Extension to space object identity |

### 11.2 Applications

**Globe Crumbs Mobile** (iOS/Android — Flutter/Dart): The consumer mobile application for creating identities, collecting breadcrumbs, messaging, payments, and managing facets.

**Panthera Browser** (Desktop/Web — React): Browser-based identity explorer and communication client, paired to mobile via QR code.

**GNS API v1** (Production — Node.js/TypeScript on Railway): REST API providing identity verification, OAuth 2.0/OIDC flows, messaging, and payment endpoints. 38 endpoints across 7 modules.

**Orbital TrIP** (Live demo): Extension of Proof-of-Trajectory to satellite identity, tracking 45,000+ space objects with TLE-derived orbital breadcrumbs, trust scores, and collision assessment.

**Flocking Energy Demo** (Live): Real-time trajectory criticality analysis using Parisi k=7 analysis, PSD, gyration radius, IMU cross-correlation, and phase space visualization.

### 11.3 ULissy — The Implementation Language

ULissy is a domain-specific programming language that treats identity, location, time, cryptography, and energy as first-class primitives. The core GNS breadcrumb algorithm reduces from ~250 lines of Rust to ~15 lines of ULissy:

```ulissy
identity me = Keychain.primary

every 10.minutes when battery > 20% {
    let cell = here.h3(10)
    let prevHash = me.trajectory.last?.hash ?? "genesis"
    let hashInput = "\(cell)|\(now.millis)|\(prevHash)"
    
    let crumb = Breadcrumb {
        cell: cell,
        timestamp: now,
        hash: sha256(hashInput),
        signature: me.sign(hashInput)
    }
    
    me.trajectory.append(crumb)
}
```

Status: Complete compiler pipeline (lexer → parser → type checker → Rust code generator), 68 token types, 20 statement types, 9 standard library modules, VS Code extension. Repository: https://github.com/GNS-Foundation/ulissy

---

## 12. Business Model

### 12.1 COSS Revenue Strategy

GNS follows the Stripe model: protocol-level infrastructure that becomes indispensable, with revenue generated through value-added services layered on top.

### 12.2 Revenue Streams

| Stream | Model | Target Customer |
|--------|-------|----------------|
| **Identity Verification API** | Per-request pricing | Platforms needing proof of humanity |
| **Organization Namespaces** | Annual subscription | Enterprises verifying employees |
| **TrIP Search API** | Usage-based | Apps integrating spatial discovery |
| **Bot Protection** | Monthly subscription | Websites replacing CAPTCHAs |
| **Premium @handles** | One-time fee | Vanity handles, brand reservations |
| **Managed Infrastructure** | Enterprise contract | Companies running GNS nodes |

### 12.3 Market Opportunity

| Vertical | TAM | GNS Entry Point |
|----------|-----|-----------------|
| Identity Verification | $16.7B by 2027 | Proof of humanity API |
| Bot Management | $1.2B by 2027 | Trajectory-based bot detection |
| Digital Payments | $12.5T by 2028 | IDUP @handle payments |
| IoT Device Identity | $34.8B by 2028 | Device trajectory authentication |
| Space Traffic Management | $600M insurance premiums | Orbital TrIP |

---

## 13. Traction & Roadmap

### 13.1 Current Traction (February 2026)

| Metric | Status |
|--------|--------|
| GNS API | ✅ Production (Railway) — 38 endpoints, 7 modules |
| Breadcrumb collection | ✅ Live — 900+ breadcrumbs collected |
| Trust score | ✅ 90.68 — "maximum" verification level |
| IETF submission | ✅ draft-ayerbe-trip-protocol-00 posted |
| Patent | ✅ Provisional #63/948,788 filed |
| ULissy compiler | ✅ Complete — lexer, parser, type checker, code generator |
| Stellar integration | ✅ Mainnet — GNS token distributed |
| E2E encryption | ✅ ChaCha20-Poly1305 + X25519 ECDH |
| Orbital TrIP | ✅ Live demo — 45,000+ tracked objects |
| Flocking Energy | ✅ Live demo — trajectory criticality analysis |

### 13.2 Roadmap

**Q2 2026**: iOS app launch via TestFlight / App Store. Gamified Trajectory Badge system (5 tiers: Explorer → Trailblazer → Pathfinder → Navigator → Odysseus). Discord community beachhead.

**Q3 2026**: Android launch. Organization namespace registration portal. Enterprise pilot programs.

**Q4 2026**: TrIP Search API public launch. Cloudflare bot protection integration. IETF TrIP draft revision with additional co-authors.

**2027**: Auth0/OIDC integration packages. Verified link-in-bio (Linktree killer). Creator economy platform with theme marketplace. IETF Standards Track advancement.

### 13.3 Fundraising

Pre-seed round: targeting $150K at ~$2.14M post-money valuation. Funds allocated to iOS/Android launches, team expansion, and IETF standards work.

---

## 14. Conclusion

The internet was built without an identity layer, and we have spent forty years patching that omission with increasingly fragile systems — passwords, phone numbers, biometric scans, corporate databases. Each patch addresses symptoms while ignoring the root cause: digital identity is not grounded in physical reality.

GNS resolves this by anchoring identity in the one thing every human does and no algorithm can fake: **moving through the physical world over time**. The protocol combines three innovations:

1. **Naming resolution** (like DNS): `@handle` → public key
2. **Identity proof** (like a passport): trust scores from trajectory
3. **Decentralized identifiers** (W3C DID): `did:gns:` method

With the TrIP protocol formally submitted to the IETF — the same body that standardized TCP, HTTP, TLS, and DNS — the Proof-of-Trajectory mechanism has entered the international standards pipeline. ULissy provides the developer-facing language. TrIP Search provides the discovery layer. IDUP provides the payment layer. And the GNS API makes it all accessible with a single HTTP request:

```bash
curl https://gns-browser-production.up.railway.app/v1/verify/@camiloayerbe

{
  "verified": true,
  "handle": "@camiloayerbe",
  "trust_score": 90.68,
  "breadcrumb_count": 933,
  "verification_level": "maximum",
  "chain_valid": true
}
```

**Identity = Public Key. Trajectory = Proof. The journey IS the identity.**

**HUMANS PREVAIL.**

---

## Glossary

| Term | Definition |
|------|-----------|
| **Breadcrumb** | A cryptographically signed record of physical presence at an H3 cell at a specific time |
| **CBOR** | Concise Binary Object Representation (RFC 8949) — wire format for TrIP |
| **CDDL** | Concise Data Definition Language (RFC 8610) — schema language for CBOR |
| **Context Digest** | SHA-256 hash of ambient sensor data (WiFi, cell, IMU) at breadcrumb creation |
| **DIX** | Decentralized Information Exchange — public broadcasting facet |
| **Ed25519** | Edwards-Curve Digital Signature Algorithm (RFC 8032) |
| **Epoch** | A Merkle tree over a range of breadcrumbs for efficient verification |
| **Facet** | A contextual identity layer using `prefix@handle` addressing |
| **GNS** | Geospatial Naming System — the identity protocol |
| **GNS Record** | Identity manifest (analogous to DNS zone file) |
| **H3** | Uber's hierarchical hexagonal spatial indexing system |
| **IDUP** | Identity-Driven Universal Payment — the payment layer |
| **TIT** | Trajectory Identity Token — 128-bit pseudonym derived from genesis breadcrumb |
| **TrIP** | Trajectory-based Recognition of Identity Proof — the proof protocol (IETF I-D) |
| **Trust Score** | Computed T = D(t) × S × k — confidence in physical existence |
| **ULissy** | Domain-specific programming language for moving machines |
| **X25519** | Elliptic-curve Diffie-Hellman function (RFC 7748) |

---

## References

[1] IETF Internet-Draft: `draft-ayerbe-trip-protocol-00`. *TrIP: Trajectory-based Recognition of Identity Proof*. February 2026. https://datatracker.ietf.org/doc/draft-ayerbe-trip-protocol/

[2] US Patent Application No. 63/948,788. *"Geospatial Naming System (GNS): Proof-of-Trajectory Method for Decentralized Identity Verification."* Filed December 26, 2025.

[3] Bernstein, D.J. et al. *"High-speed high-security signatures."* RFC 8032: Edwards-Curve Digital Signature Algorithm. January 2017.

[4] Langley, A. et al. *"Elliptic Curves for Security."* RFC 7748: X25519 key exchange. January 2016.

[5] Bormann, C., Hoffman, P. *"Concise Binary Object Representation (CBOR)."* RFC 8949. December 2020.

[6] Nir, Y., Langley, A. *"ChaCha20 and Poly1305 for IETF Protocols."* RFC 8439. June 2018.

[7] Uber Technologies. *"H3: Hexagonal Hierarchical Geospatial Indexing System."* https://h3geo.org/

[8] W3C. *"Decentralized Identifiers (DIDs) v1.0."* W3C Recommendation. July 2022.

[9] Parisi, G. *"Complex systems: a physicist's viewpoint."* Physica A. 1999.

[10] Stellar Development Foundation. *"Stellar Protocol."* https://www.stellar.org/

---

**Document Version**: 1.0
**Last Updated**: February 2026
**Author**: Camilo Ayerbe Posada, ULISSY s.r.l. / GNS Foundation

**Live Systems**:
- GNS API: https://gns-browser-production.up.railway.app
- Protocol Site: https://www.ulissy.app
- Commercial Site: https://www.gcrumbs.com
- ULissy: https://github.com/GNS-Foundation/ulissy

---

*"You are not your username, your phone number, or your iris scan. You are your trajectory through the physical world."*
