# GNS Protocol API v1 — Complete Documentation

**Version:** 1.5.0  
**Base URL:** `https://gns-browser-production.up.railway.app`  
**Status:** ✅ DEPLOYED TO PRODUCTION  
**Last Updated:** January 23, 2026

---

## Table of Contents

| # | Section | Description |
|---|---------|-------------|
| 1 | [Executive Summary](#1-executive-summary) | What we built and why it matters |
| 2 | [Overview](#2-overview) | Core principles and architecture |
| 3 | [Authentication](#3-authentication) | How to authenticate requests |
| 4 | [Proof of Humanity](#4-proof-of-humanity) | Core verification endpoints |
| 5 | [OAuth 2.0 / OIDC](#5-oauth-20--oidc) | "Login with GNS" implementation |
| 6 | [Identity Resolution](#6-identity-resolution) | Handle and public key lookups |
| 7 | [QR Login Sessions](#7-qr-login-sessions) | Browser pairing flow |
| 8 | [Messaging](#8-messaging) | Encrypted communication |
| 9 | [Payments](#9-payments) | Stellar-based payment requests |
| 10 | [Webhooks](#10-webhooks) | Real-time event notifications |
| 11 | [Error Codes](#11-error-codes) | Standard error responses |
| 12 | [Rate Limits](#12-rate-limits) | API usage limits |
| 13 | [Database Schema](#13-database-schema) | Supabase tables |
| 14 | [Deployment](#14-deployment) | Infrastructure details |
| 15 | [SDKs & Integration](#15-sdks--integration) | How to integrate GNS |
| 16 | [Competitor Comparison](#16-competitor-comparison) | GNS vs alternatives |
| A | [Appendix A: Endpoint Reference](#appendix-a-complete-endpoint-reference) | All endpoints table |
| B | [Appendix B: Testing](#appendix-b-testing-with-hoppscotch) | Hoppscotch URLs |
| C | [Appendix C: File Structure](#appendix-c-file-structure) | Codebase organization |

---

## 1. Executive Summary

We successfully designed, built, and deployed a complete API infrastructure for GNS Protocol, transforming it from a mobile app into a **protocol-level identity verification service**. The API enables any application to verify human identity through GNS's unique "proof-of-trajectory" system.

### Key Achievement

```bash
curl https://gns-browser-production.up.railway.app/v1/verify/@camiloayerbe
```

```json
{
  "success": true,
  "data": {
    "verified": true,
    "handle": "@camiloayerbe",
    "trust_score": 92.33,
    "breadcrumb_count": 1074,
    "verification_level": "maximum",
    "chain_valid": true,
    "last_activity": "2026-01-21T18:57:17.992696+00:00"
  }
}
```

**This is GNS's core differentiator working in production** — proof of humanity through movement patterns, not biometrics.

### What We Built

| Module | Endpoints | Description |
|--------|-----------|-------------|
| **Proof of Humanity** | 5 | Verify humans through trajectory |
| **OAuth 2.0 / OIDC** | 9 | "Login with GNS" |
| **Webhooks** | 7 | Real-time event notifications |
| **Payments** | 7 | Stellar-based payment requests |
| **Identity Resolution** | 4 | Handle and public key lookups |
| **QR Login** | 3 | Browser pairing flow |
| **Messaging** | 3 | E2E encrypted communication |

---

## 2. Overview

### What is GNS Protocol?

GNS (Geospatial Naming System) is a decentralized identity protocol that proves humanity through **Proof-of-Trajectory** — cryptographically-signed location breadcrumbs collected over time — rather than biometric scanning.

### Core Principles

| Principle | Description |
|-----------|-------------|
| **Identity = Public Key** | Your Ed25519 public key IS your identity. No usernames, no passwords. |
| **Proof-of-Trajectory** | Prove you're human by moving through the physical world over time. |
| **Self-Sovereign** | You own your keys, your data, your identity. |
| **Protocol-First** | GNS is infrastructure that other apps build on. |

### Key Technical Insight

```
Ed25519 Identity Key = Stellar Wallet Address
```

The same cryptographic key that proves your identity also controls your cryptocurrency wallet. One key for everything:
- Your GNS public key IS your Stellar wallet address
- No separate wallet setup needed
- Payments work natively

---

## 3. Authentication

GNS API supports multiple authentication methods:

### 3.1 No Auth (Public Endpoints)

Many endpoints are public and require no authentication:

```bash
GET /health
GET /.well-known/openid-configuration
GET /v1/verify/@handle
GET /aliases/:handle
GET /identities/:publicKey
```

### 3.2 Ed25519 Signature Auth

For authenticated requests, sign the request with your Ed25519 private key:

```
X-GNS-PublicKey: <your-64-char-hex-public-key>
X-GNS-Timestamp: <unix-timestamp-ms>
X-GNS-Signature: <128-char-hex-signature>
```

**What to sign:**
```
{METHOD}:{PATH}:{TIMESTAMP}:{BODY_HASH}
```

**Example:**
```
POST:/v1/webhooks:1706012400000:sha256-of-body
```

### 3.3 Bearer Token (OAuth)

After completing OAuth flow, use the access token:

```
Authorization: Bearer <access_token>
```

### 3.4 Session Token (Browser Pairing)

After QR login approval:

```
Authorization: Session <session_token>
```

---

## 4. Proof of Humanity

**GNS's core differentiator** — verify humans through movement patterns, not iris scans.

### 4.1 Verify Identity

Verify any identity by @handle or public key.

```
GET /v1/verify/:identifier
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `identifier` | string | @handle or 64-char hex public key |

**Example Request:**

```bash
curl https://gns-browser-production.up.railway.app/v1/verify/@camiloayerbe
```

**Example Response:**

```json
{
  "success": true,
  "data": {
    "verified": true,
    "public_key": "0042d1dccf036d10f7699892ea3fe621cd7c76218ad89fddab51adad2c90b758",
    "handle": "@camiloayerbe",
    "trust_score": 92.33,
    "breadcrumb_count": 1074,
    "trajectory_days": 39,
    "verification_level": "maximum",
    "chain_valid": true,
    "last_activity": "2026-01-21T18:57:17.992696+00:00"
  }
}
```

### 4.2 Verification Levels

| Level | Breadcrumbs | Trust Score | Use Case |
|-------|-------------|-------------|----------|
| `none` | < 10 | Any | Insufficient data |
| `basic` | 10-49 | < 20 | Bot filtering, comment systems |
| `standard` | 50-99 | 20-49 | Account creation, social platforms |
| `advanced` | 100-499 | 50-79 | KYC-lite, financial transactions |
| `maximum` | 500+ | 80+ | High-value transactions, legal identity |

**Level Calculation Logic:**

```typescript
function calculateVerificationLevel(breadcrumbs: number, trustScore: number): VerificationLevel {
  if (breadcrumbs >= 500 && trustScore >= 80) return 'maximum';
  if (breadcrumbs >= 100 && trustScore >= 50) return 'advanced';
  if (breadcrumbs >= 50 && trustScore >= 20) return 'standard';
  if (breadcrumbs >= 10) return 'basic';
  return 'none';
}
```

### 4.3 Check Minimum Level

Quick boolean check if identity meets a minimum verification level.

```
GET /v1/verify/:identifier/level/:level
```

**Example:**

```bash
curl https://gns-browser-production.up.railway.app/v1/verify/@camiloayerbe/level/advanced
```

**Response:**

```json
{
  "success": true,
  "data": {
    "meets_level": true,
    "current_level": "maximum",
    "required_level": "advanced"
  }
}
```

### 4.4 Batch Verify

Verify multiple identities in one request (up to 100).

```
POST /v1/verify/batch
Content-Type: application/json
```

**Request Body:**

```json
{
  "identifiers": ["@camiloayerbe", "@echo", "@user123"],
  "min_level": "basic"
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "results": [
      { "identifier": "@camiloayerbe", "verified": true, "level": "maximum" },
      { "identifier": "@echo", "verified": true, "level": "maximum" },
      { "identifier": "@user123", "verified": false, "error": "not_found" }
    ],
    "summary": {
      "total": 3,
      "verified": 2,
      "failed": 1
    }
  }
}
```

### 4.5 Interactive Challenge

For high-security scenarios, create a challenge that must be signed by the user's device.

```
POST /v1/verify/challenge
Content-Type: application/json
```

**Request Body:**

```json
{
  "identifier": "@camiloayerbe",
  "purpose": "withdraw_funds",
  "expires_in": 300,
  "require_location": true
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "challenge_id": "ch_abc123...",
    "challenge": "64-char-hex-challenge-string",
    "expires_at": "2026-01-23T10:05:00Z",
    "qr_data": "{...}" 
  }
}
```

**Submit Challenge Response:**

```
POST /v1/verify/challenge/:id
Content-Type: application/json
```

```json
{
  "signature": "ed25519-signature-of-challenge",
  "public_key": "signer-public-key",
  "location": {
    "h3_cell": "8a2a1072b59ffff",
    "timestamp": "2026-01-23T10:01:00Z"
  }
}
```

---

## 5. OAuth 2.0 / OIDC

Full OpenID Connect implementation for **"Login with GNS"**.

### 5.1 OIDC Discovery

Auto-discover all OAuth endpoints.

```
GET /.well-known/openid-configuration
```

**Response:**

```json
{
  "issuer": "https://gns-browser-production.up.railway.app",
  "authorization_endpoint": "https://gns-browser-production.up.railway.app/v1/oauth/authorize",
  "token_endpoint": "https://gns-browser-production.up.railway.app/v1/oauth/token",
  "userinfo_endpoint": "https://gns-browser-production.up.railway.app/v1/oauth/userinfo",
  "jwks_uri": "https://gns-browser-production.up.railway.app/v1/oauth/jwks",
  "scopes_supported": [
    "openid",
    "identity:read",
    "identity:verify",
    "messages:read",
    "messages:write",
    "payments:read",
    "payments:write"
  ],
  "response_types_supported": ["code", "token"],
  "grant_types_supported": ["authorization_code", "refresh_token"],
  "code_challenge_methods_supported": ["S256"]
}
```

### 5.2 Authorization Endpoint

Start the OAuth flow. Displays QR code for mobile app approval.

```
GET /v1/oauth/authorize
```

**Query Parameters:**

| Parameter | Required | Description |
|-----------|----------|-------------|
| `client_id` | Yes | Your registered app ID |
| `redirect_uri` | Yes | Where to redirect after auth |
| `response_type` | Yes | `code` or `token` |
| `scope` | Yes | Space-separated scopes |
| `state` | Recommended | CSRF protection |
| `code_challenge` | For PKCE | S256 hash of verifier |
| `code_challenge_method` | For PKCE | `S256` |

**Example:**

```
https://gns-browser-production.up.railway.app/v1/oauth/authorize
  ?client_id=my-app
  &redirect_uri=https://myapp.com/callback
  &response_type=code
  &scope=openid%20identity:read
  &state=random123
  &code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM
  &code_challenge_method=S256
```

### 5.3 Session Status (Polling)

Browser polls to check if user approved via mobile app.

```
GET /v1/oauth/session/:sessionId
```

**Pending Response:**

```json
{
  "status": "pending",
  "expires_at": "2026-01-23T10:05:00Z"
}
```

**Approved Response:**

```json
{
  "status": "approved",
  "code": "authorization_code_here",
  "state": "random123"
}
```

### 5.4 Mobile App Approval

Mobile app signs approval with Ed25519 key.

```
POST /v1/oauth/session/:sessionId/approve
Content-Type: application/json
```

```json
{
  "public_key": "0042d1dccf036d10f7699892ea3fe621cd7c76218ad89fddab51adad2c90b758",
  "signature": "ed25519-signature-of-session-challenge",
  "handle": "camiloayerbe"
}
```

### 5.5 Token Exchange

Exchange authorization code for access token.

```
POST /v1/oauth/token
Content-Type: application/x-www-form-urlencoded
```

**Request Body:**

```
grant_type=authorization_code
&code=AUTH_CODE_HERE
&redirect_uri=https://myapp.com/callback
&client_id=my-app
&code_verifier=dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk
```

**Response:**

```json
{
  "access_token": "eyJhbGciOiJFZDI1NTE5...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "refresh_token": "rt_abc123...",
  "scope": "openid identity:read",
  "id_token": "eyJhbGciOiJFZDI1NTE5..."
}
```

### 5.6 User Info

Get authenticated user's profile.

```
GET /v1/oauth/userinfo
Authorization: Bearer <access_token>
```

**Response:**

```json
{
  "sub": "0042d1dccf036d10f7699892ea3fe621cd7c76218ad89fddab51adad2c90b758",
  "handle": "camiloayerbe",
  "name": "Camilo Ayerbe",
  "verified": true,
  "trust_score": 92.33,
  "verification_level": "maximum"
}
```

### 5.7 JWKS (Public Keys)

Get public keys to verify JWT signatures.

```
GET /v1/oauth/jwks
```

**Response:**

```json
{
  "keys": [
    {
      "kty": "OKP",
      "crv": "Ed25519",
      "kid": "gns-key-1",
      "x": "base64url-encoded-public-key"
    }
  ]
}
```

### 5.8 Register OAuth Client

Register a new OAuth application.

```
POST /v1/oauth/clients
Content-Type: application/json
X-GNS-PublicKey: <admin-public-key>
X-GNS-Signature: <signature>
```

```json
{
  "name": "My App",
  "redirect_uris": ["https://myapp.com/callback"],
  "scopes": ["openid", "identity:read"]
}
```

### 5.9 Revoke Token

Revoke an access or refresh token.

```
POST /v1/oauth/revoke
Content-Type: application/x-www-form-urlencoded
```

```
token=<access_token_or_refresh_token>
&token_type_hint=access_token
```

### 5.10 Supported Scopes

| Scope | Description |
|-------|-------------|
| `openid` | Required for OIDC compliance |
| `identity:read` | Read profile data |
| `identity:verify` | Access verification endpoints |
| `messages:read` | Read messages |
| `messages:write` | Send messages |
| `payments:read` | View payment history |
| `payments:write` | Create/send payments |
| `webhooks:manage` | Manage webhook subscriptions |

### 5.11 Security Features

- **PKCE required** for public clients (S256)
- **Ed25519 signature verification** for approvals
- **JWT tokens** with configurable expiry
- **Refresh token rotation** for security

---

## 6. Identity Resolution

Look up identities by handle or public key.

### 6.1 Resolve Handle

Get public key and metadata for a handle.

```
GET /aliases/:handle
```

**Example:**

```bash
curl https://gns-browser-production.up.railway.app/aliases/camiloayerbe
```

**Response:**

```json
{
  "success": true,
  "data": {
    "handle": "camiloayerbe",
    "pk_root": "0042d1dccf036d10f7699892ea3fe621cd7c76218ad89fddab51adad2c90b758",
    "created_at": "2025-12-15T20:10:10.622885+00:00",
    "verified": true
  }
}
```

### 6.2 Get Identity by Public Key

Get full identity data including encryption key for messaging.

```
GET /identities/:publicKey
```

**Example:**

```bash
curl https://gns-browser-production.up.railway.app/identities/0042d1dccf036d10f7699892ea3fe621cd7c76218ad89fddab51adad2c90b758
```

**Response:**

```json
{
  "success": true,
  "data": {
    "public_key": "0042d1dccf036d10f7699892ea3fe621cd7c76218ad89fddab51adad2c90b758",
    "encryption_key": "x25519-public-key-for-messaging",
    "handle": "camiloayerbe",
    "display_name": "Camilo Ayerbe",
    "bio": "Building GNS Protocol",
    "trust_score": 92.33,
    "breadcrumb_count": 1074,
    "created_at": "2025-12-15T20:10:10.622885+00:00"
  }
}
```

### 6.3 Web Profile

Get profile formatted for web display.

```
GET /web/profile/:handle
```

**Response:**

```json
{
  "success": true,
  "data": {
    "handle": "camiloayerbe",
    "publicKey": "0042d1dcc...",
    "displayName": "Camilo Ayerbe",
    "bio": "Building GNS Protocol",
    "avatarUrl": "https://...",
    "trustScore": 92.33,
    "breadcrumbCount": 1074,
    "isVerified": true,
    "modules": [...],
    "endpoints": [...]
  }
}
```

### 6.4 Search Identities

Search for identities by name or handle.

```
GET /web/search?q=:query&limit=:limit
```

**Example:**

```bash
curl "https://gns-browser-production.up.railway.app/web/search?q=camilo&limit=10"
```

**Response:**

```json
{
  "success": true,
  "data": {
    "results": [
      {
        "type": "identity",
        "identity": {
          "handle": "camiloayerbe",
          "publicKey": "0042d1dcc...",
          "displayName": "Camilo Ayerbe",
          "trustScore": 92.33,
          "isVerified": true
        },
        "relevanceScore": 1.0
      }
    ],
    "query": "camilo",
    "count": 1
  }
}
```

---

## 7. QR Login Sessions

Passwordless browser authentication via QR code scanning.

### 7.1 Flow Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                     QR LOGIN FLOW                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   BROWSER                    SERVER                 MOBILE APP   │
│      │                          │                       │        │
│      │  1. POST /sessions/request                       │        │
│      │─────────────────────────►│                       │        │
│      │                          │                       │        │
│      │  2. {sessionId, challenge, qrData}               │        │
│      │◄─────────────────────────│                       │        │
│      │                          │                       │        │
│      │  3. Display QR Code                              │        │
│      │  ▓▓▓▓▓▓▓▓                │                       │        │
│      │  ▓▓▓▓▓▓▓▓  ◄─────────────┼───── 4. Scan QR      │        │
│      │  ▓▓▓▓▓▓▓▓                │                       │        │
│      │                          │                       │        │
│      │                          │  5. Sign & Approve    │        │
│      │                          │◄──────────────────────│        │
│      │                          │                       │        │
│      │  6. Poll GET /sessions/:id                       │        │
│      │─────────────────────────►│                       │        │
│      │                          │                       │        │
│      │  7. {status: approved, sessionToken}             │        │
│      │◄─────────────────────────│                       │        │
│      │                          │                       │        │
│      │  ✅ AUTHENTICATED                                │        │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 7.2 Request Login Session

Browser requests a new login session.

```
POST /auth/sessions/request
Content-Type: application/json
```

**Request Body:**

```json
{
  "browserInfo": "Chrome on MacOS"
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "sessionId": "e8936c17c1fde6308f2895f32107aed9",
    "challenge": "1c04e7d64455668b29c52406a3d33ecbab23086db4b8f102180b2be381592224",
    "expiresAt": 1769157783689,
    "expiresIn": 300,
    "qrData": "{\"type\":\"gns_browser_auth\",\"version\":2,\"sessionId\":\"e8936c17...\",\"challenge\":\"1c04e7d6...\",\"browserInfo\":\"Chrome on MacOS\",\"expiresAt\":1769157783689}"
  }
}
```

**QR Code Content:**

The `qrData` field contains JSON that should be encoded into a QR code:

```json
{
  "type": "gns_browser_auth",
  "version": 2,
  "sessionId": "e8936c17c1fde6308f2895f32107aed9",
  "challenge": "1c04e7d64455668b29c52406a3d33ecbab23086db4b8f102180b2be381592224",
  "browserInfo": "Chrome on MacOS",
  "expiresAt": 1769157783689
}
```

### 7.3 Poll Session Status

Browser polls for approval status.

```
GET /auth/sessions/:sessionId
```

**Pending Response:**

```json
{
  "success": true,
  "data": {
    "status": "pending",
    "expiresAt": 1769157783689
  }
}
```

**Approved Response:**

```json
{
  "success": true,
  "data": {
    "status": "approved",
    "publicKey": "0042d1dccf036d10f7699892ea3fe621cd7c76218ad89fddab51adad2c90b758",
    "handle": "camiloayerbe",
    "sessionToken": "st_abc123...",
    "expiresAt": 1769244183689
  }
}
```

### 7.4 Mobile App Approval

Mobile app signs and approves the session.

```
POST /auth/sessions/:sessionId/approve
Content-Type: application/json
```

**Request Body:**

```json
{
  "publicKey": "0042d1dccf036d10f7699892ea3fe621cd7c76218ad89fddab51adad2c90b758",
  "signature": "ed25519-signature-of-challenge",
  "handle": "camiloayerbe"
}
```

---

## 8. Messaging

End-to-end encrypted messaging using X25519 + ChaCha20-Poly1305.

### 8.1 Encryption Details

| Component | Algorithm |
|-----------|-----------|
| Key Exchange | X25519 (Curve25519) |
| Encryption | ChaCha20-Poly1305 |
| Key Derivation | HKDF-SHA256 |
| Signatures | Ed25519 |

### 8.2 Send Message

Send an encrypted message to another identity.

```
POST /messages/send
Authorization: Session <token>
Content-Type: application/json
```

**Request Body:**

```json
{
  "to": "@recipient",
  "payload": "encrypted-base64-payload",
  "payload_type": "gns/text",
  "thread_id": "optional-thread-id"
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "message_id": "msg_abc123",
    "status": "delivered",
    "timestamp": "2026-01-23T10:00:00Z"
  }
}
```

### 8.3 Get Inbox

Retrieve pending messages.

```
GET /messages/inbox
Authorization: Session <token>
```

**Response:**

```json
{
  "success": true,
  "data": {
    "messages": [
      {
        "id": "msg_abc123",
        "from_pk": "sender-public-key",
        "from_handle": "@sender",
        "payload": "encrypted-payload",
        "payload_type": "gns/text",
        "timestamp": "2026-01-23T10:00:00Z"
      }
    ]
  }
}
```

### 8.4 Get Conversations

List conversation threads.

```
GET /messages/conversations
Authorization: Session <token>
```

**Response:**

```json
{
  "success": true,
  "data": {
    "conversations": [
      {
        "thread_id": "thread_abc123",
        "with_handle": "@echo",
        "with_public_key": "82a21be9...",
        "last_message": "Hello!",
        "last_timestamp": "2026-01-23T10:00:00Z",
        "unread_count": 2
      }
    ]
  }
}
```

---

## 9. Payments

Stellar-based payment requests with QR codes.

### 9.1 Create Payment Request

Create a payment request that can be paid via QR code.

```
POST /v1/payments/request
Content-Type: application/json
```

**Request Body:**

```json
{
  "to": "@merchant",
  "amount": "25.00",
  "currency": "GNS",
  "memo": "Coffee purchase",
  "callback_url": "https://merchant.com/payment-callback",
  "expires_in": 900
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "payment_id": "pay_abc123",
    "status": "pending",
    "amount": "25.00",
    "currency": "GNS",
    "stellar_amount": "25.0000000",
    "to_handle": "@merchant",
    "to_stellar_address": "G...",
    "qr_url": "/v1/payments/pay_abc123/qr",
    "deep_link": "gns://pay/pay_abc123",
    "expires_at": "2026-01-23T10:15:00Z"
  }
}
```

### 9.2 Get Payment Status

Check payment status.

```
GET /v1/payments/:paymentId
```

**Response:**

```json
{
  "success": true,
  "data": {
    "payment_id": "pay_abc123",
    "status": "completed",
    "amount": "25.00",
    "currency": "GNS",
    "from_handle": "@customer",
    "to_handle": "@merchant",
    "stellar_tx": "abc123...",
    "completed_at": "2026-01-23T10:02:30Z"
  }
}
```

### 9.3 Get Payment QR Code

Get QR code image for payment.

```
GET /v1/payments/:paymentId/qr
```

**Response:** PNG image of QR code

### 9.4 Execute Payment

Customer pays via API (alternative to QR scan).

```
POST /v1/payments/:paymentId/pay
Authorization: Session <token>
Content-Type: application/json
```

```json
{
  "signature": "ed25519-signature-of-payment-details"
}
```

### 9.5 Cancel Payment Request

Cancel a pending payment request.

```
POST /v1/payments/:paymentId/cancel
Authorization: Session <token>
```

### 9.6 Direct Payment (Send)

Send payment directly without creating a request.

```
POST /v1/payments/send
Authorization: Session <token>
Content-Type: application/json
```

```json
{
  "to": "@recipient",
  "amount": "50.00",
  "currency": "GNS",
  "memo": "Thanks!"
}
```

### 9.7 Get Balance

Get token balances for authenticated user.

```
GET /v1/payments/balance
Authorization: Session <token>
```

**Response:**

```json
{
  "success": true,
  "data": {
    "stellar_address": "GABCD...",
    "balances": [
      { "currency": "XLM", "balance": "150.0000000" },
      { "currency": "GNS", "balance": "1250.0000000" }
    ]
  }
}
```

### 9.8 Supported Currencies

| Currency | Description | Status |
|----------|-------------|--------|
| `GNS` | GNS Protocol Token | ✅ Live |
| `XLM` | Stellar Lumens | ✅ Live |
| `USDC` | USD Coin (Stellar) | 🔄 Planned |
| `EUR` | Euro (SEPA) | 🔄 Planned |
| `BTC` | Bitcoin (Lightning) | 🔄 Planned |

### 9.9 Payment Flow

```
1. Merchant creates request → POST /v1/payments/request
2. Server returns payment_id, QR code URL, deep link
3. Customer scans QR or clicks deep link
4. GNS app shows payment details
5. Customer approves → Stellar transaction executes
6. Webhook notification sent to merchant callback_url
```

---

## 10. Webhooks

Real-time event notifications for application integration.

### 10.1 Create Webhook

Subscribe to events.

```
POST /v1/webhooks
Authorization: Bearer <api_key>
Content-Type: application/json
```

**Request Body:**

```json
{
  "url": "https://myapp.com/gns-webhook",
  "events": [
    "message.received",
    "payment.received",
    "handle.claimed"
  ],
  "secret": "my-webhook-secret"
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "webhook_id": "wh_abc123",
    "url": "https://myapp.com/gns-webhook",
    "events": ["message.received", "payment.received", "handle.claimed"],
    "created_at": "2026-01-23T10:00:00Z"
  }
}
```

### 10.2 List Webhooks

```
GET /v1/webhooks
Authorization: Bearer <api_key>
```

### 10.3 Get Webhook Details

```
GET /v1/webhooks/:webhookId
Authorization: Bearer <api_key>
```

### 10.4 Update Webhook

```
PATCH /v1/webhooks/:webhookId
Authorization: Bearer <api_key>
Content-Type: application/json
```

```json
{
  "events": ["message.received", "payment.received"],
  "enabled": true
}
```

### 10.5 Delete Webhook

```
DELETE /v1/webhooks/:webhookId
Authorization: Bearer <api_key>
```

### 10.6 Test Webhook

Send a test event to verify your endpoint.

```
POST /v1/webhooks/:webhookId/test
Authorization: Bearer <api_key>
```

### 10.7 View Delivery History

```
GET /v1/webhooks/:webhookId/deliveries
Authorization: Bearer <api_key>
```

### 10.8 Available Events

| Event | Description |
|-------|-------------|
| `handle.claimed` | New handle registered |
| `handle.transferred` | Handle ownership changed |
| `message.received` | New message received |
| `message.read` | Message marked as read |
| `payment.received` | Payment received |
| `payment.sent` | Payment sent |
| `payment.request.created` | Payment request created |
| `payment.request.completed` | Payment request fulfilled |
| `payment.request.expired` | Payment request expired |
| `trust.threshold.reached` | User reached verification level |
| `facet.activated` | Protocol facet activated |
| `facet.deactivated` | Protocol facet deactivated |
| `gsite.updated` | Profile page updated |
| `org.member.added` | Organization member added |
| `org.member.removed` | Organization member removed |

### 10.9 Webhook Payload Format

```json
{
  "event": "payment.received",
  "timestamp": "2026-01-23T10:02:30Z",
  "webhook_id": "wh_abc123",
  "data": {
    "payment_id": "pay_abc123",
    "amount": "25.00",
    "currency": "GNS",
    "from_handle": "@customer"
  }
}
```

### 10.10 Webhook Security

Verify webhook signatures using HMAC-SHA256:

**Headers sent with webhook:**

```
X-GNS-Signature: sha256=<hmac-of-body-using-secret>
X-GNS-Timestamp: <unix-timestamp>
X-GNS-Webhook-ID: wh_abc123
```

**Verification (Node.js):**

```javascript
const crypto = require('crypto');

function verifyWebhook(body, signature, secret) {
  const expected = 'sha256=' + crypto
    .createHmac('sha256', secret)
    .update(body)
    .digest('hex');
  return crypto.timingSafeEqual(
    Buffer.from(signature),
    Buffer.from(expected)
  );
}
```

### 10.11 Delivery Retry Policy

- **Automatic retry** with exponential backoff
- **Retry schedule:** 1min, 5min, 30min, 2hr, 24hr
- **Max attempts:** 5
- **Timeout:** 30 seconds per attempt

---

## 11. Error Codes

### Standard Error Response

```json
{
  "success": false,
  "error": "Human-readable error message",
  "code": "ERROR_CODE"
}
```

### Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `HANDLE_NOT_FOUND` | 404 | Handle does not exist |
| `IDENTITY_NOT_FOUND` | 404 | Public key not registered |
| `INVALID_SIGNATURE` | 401 | Ed25519 signature invalid |
| `SESSION_EXPIRED` | 410 | Login session expired |
| `SESSION_NOT_FOUND` | 404 | Session ID not found |
| `INSUFFICIENT_BREADCRUMBS` | 403 | Not enough breadcrumbs for action |
| `RATE_LIMITED` | 429 | Too many requests |
| `INVALID_PUBLIC_KEY` | 400 | Public key format invalid (must be 64 hex chars) |
| `HANDLE_TAKEN` | 409 | Handle already claimed |
| `PAYMENT_EXPIRED` | 410 | Payment request expired |
| `PAYMENT_NOT_FOUND` | 404 | Payment ID not found |
| `INSUFFICIENT_BALANCE` | 402 | Not enough funds |
| `INVALID_AMOUNT` | 400 | Invalid payment amount |
| `WEBHOOK_NOT_FOUND` | 404 | Webhook ID not found |
| `INVALID_WEBHOOK_URL` | 400 | Webhook URL not reachable |
| `CHALLENGE_EXPIRED` | 410 | Verification challenge expired |
| `INVALID_SCOPE` | 400 | Requested scope not valid |
| `UNAUTHORIZED` | 401 | Authentication required |
| `FORBIDDEN` | 403 | Insufficient permissions |

---

## 12. Rate Limits

| Endpoint Category | Limit | Window |
|-------------------|-------|--------|
| Public (verify, resolve) | 1000 | per minute |
| Authenticated | 100 | per minute |
| Payments | 30 | per minute |
| Webhooks | 10 | per minute |
| OAuth | 20 | per minute |

**Rate Limit Headers:**

```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 998
X-RateLimit-Reset: 1769157840
```

**When Rate Limited (429):**

```json
{
  "success": false,
  "error": "Rate limit exceeded",
  "code": "RATE_LIMITED",
  "retry_after": 45
}
```

---

## 13. Database Schema

We created 7 tables in Supabase:

```sql
-- OAuth
oauth_clients          -- Registered OAuth applications
oauth_sessions         -- QR-based login sessions

-- Webhooks  
webhook_subscriptions  -- Event subscriptions
webhook_deliveries     -- Delivery history/logs

-- Payments
payment_requests       -- Stripe-like payment requests

-- Verification
verification_challenges -- Interactive PoH challenges

-- Profiles
gsites                 -- Identity profile pages (JSON-LD)
```

All tables have:
- Row Level Security (RLS) enabled
- Service role policies for backend access
- Appropriate indexes for performance

---

## 14. Deployment

### Environment

| Component | Technology |
|-----------|------------|
| **Platform** | Railway |
| **Runtime** | Node.js 20 (Alpine) |
| **Database** | Supabase (PostgreSQL) |
| **URL** | https://gns-browser-production.up.railway.app |

### Dependencies

```json
{
  "dependencies": {
    "express": "^4.18.x",
    "jsonwebtoken": "^9.0.2",
    "qrcode": "^1.5.3",
    "@supabase/supabase-js": "^2.x",
    "ws": "^8.x"
  }
}
```

### Health Check

```bash
curl https://gns-browser-production.up.railway.app/health
```

```json
{
  "status": "healthy",
  "database": true,
  "node_id": "gns-node-1",
  "websocket": true,
  "bots": {
    "echo": {
      "enabled": true,
      "running": true,
      "publicKey": "82a21be951b484e3c2c39f6bf92b4507d6d023bf154042dc1541be7444a01cc8",
      "handle": "@echo"
    }
  }
}
```

---

## 15. SDKs & Integration

### 15.1 Quick Integration (No SDK)

Add humanity verification to any app with a single HTTP call:

**JavaScript:**

```javascript
async function verifyHuman(handle) {
  const res = await fetch(
    `https://gns-browser-production.up.railway.app/v1/verify/@${handle}`
  );
  const { data } = await res.json();
  return data.verification_level === 'advanced' || 
         data.verification_level === 'maximum';
}

// Usage
if (await verifyHuman('camiloayerbe')) {
  // Allow high-value action
}
```

**Python:**

```python
import requests

def verify_human(handle):
    r = requests.get(
        f'https://gns-browser-production.up.railway.app/v1/verify/@{handle}'
    )
    data = r.json()['data']
    return data['verification_level'] in ['advanced', 'maximum']

# Usage
if verify_human('camiloayerbe'):
    # Allow high-value action
```

**cURL:**

```bash
curl -s https://gns-browser-production.up.railway.app/v1/verify/@camiloayerbe \
  | jq '.data.verification_level'
```

### 15.2 OAuth Integration

Use any standard OAuth/OIDC library:

```javascript
// Using openid-client (Node.js)
const { Issuer } = require('openid-client');

const issuer = await Issuer.discover(
  'https://gns-browser-production.up.railway.app'
);

const client = new issuer.Client({
  client_id: 'my-app',
  redirect_uris: ['https://myapp.com/callback'],
  response_types: ['code']
});

const authUrl = client.authorizationUrl({
  scope: 'openid identity:read identity:verify',
  code_challenge: codeChallenge,
  code_challenge_method: 'S256'
});
```

### 15.3 Webhook Integration

```javascript
// Express.js webhook handler
const crypto = require('crypto');

app.post('/gns-webhook', (req, res) => {
  // Verify signature
  const signature = req.headers['x-gns-signature'];
  const expected = 'sha256=' + crypto
    .createHmac('sha256', WEBHOOK_SECRET)
    .update(JSON.stringify(req.body))
    .digest('hex');
  
  if (signature !== expected) {
    return res.status(401).send('Invalid signature');
  }
  
  // Handle event
  const { event, data } = req.body;
  
  switch (event) {
    case 'payment.received':
      console.log(`Payment received: ${data.amount} ${data.currency}`);
      break;
    case 'message.received':
      console.log(`Message from ${data.from_handle}`);
      break;
  }
  
  res.status(200).send('OK');
});
```

### 15.4 Planned SDKs

| Language | Package | Status |
|----------|---------|--------|
| TypeScript | `@gns-protocol/sdk` | 🔄 In Development |
| Rust | `gns-sdk` | 📋 Planned |
| Python | `gns-protocol` | 📋 Planned |
| Swift | `GNSKit` | 📋 Planned |
| Dart | `gns_sdk` | 📋 Planned |

---

## 16. Competitor Comparison

| Feature | GNS | Auth0 | Worldcoin | ENS |
|---------|-----|-------|-----------|-----|
| **Proof of Humanity** | ✅ Trajectory | ❌ None | ✅ Iris Scan | ❌ None |
| **No Biometrics** | ✅ | N/A | ❌ Iris required | N/A |
| **No Special Hardware** | ✅ Phone only | ✅ | ❌ $300K Orb | ✅ |
| **Native Payments** | ✅ Stellar | ❌ | ✅ | ❌ |
| **OAuth/OIDC** | ✅ | ✅ | ❌ | ❌ |
| **Self-Sovereign** | ✅ | ❌ Centralized | Partial | ✅ |
| **Cost per Verify** | ~$0.01 | N/A | Free | N/A |
| **KYC Replacement** | ✅ | ❌ | ✅ | ❌ |
| **Decentralized** | ✅ | ❌ | Partial | ✅ |
| **Privacy** | ✅ H3 quantized | Low | Medium | High |

---

## Appendix A: Complete Endpoint Reference

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/health` | None | API health check |
| GET | `/.well-known/openid-configuration` | None | OIDC discovery |
| GET | `/v1/verify/:identifier` | None | Verify identity |
| GET | `/v1/verify/:id/level/:level` | None | Check minimum level |
| POST | `/v1/verify/batch` | None | Batch verify |
| POST | `/v1/verify/challenge` | None | Create challenge |
| POST | `/v1/verify/challenge/:id` | None | Submit challenge |
| GET | `/v1/oauth/authorize` | None | Start OAuth flow |
| GET | `/v1/oauth/session/:id` | None | Poll session |
| POST | `/v1/oauth/session/:id/approve` | Signature | Approve session |
| POST | `/v1/oauth/token` | None | Exchange code |
| GET | `/v1/oauth/userinfo` | Bearer | Get user info |
| GET | `/v1/oauth/jwks` | None | Get public keys |
| POST | `/v1/oauth/clients` | Signature | Register client |
| POST | `/v1/oauth/revoke` | None | Revoke token |
| GET | `/aliases/:handle` | None | Resolve handle |
| GET | `/identities/:publicKey` | None | Get identity |
| GET | `/web/profile/:handle` | None | Get web profile |
| GET | `/web/search` | None | Search identities |
| POST | `/auth/sessions/request` | None | Request QR login |
| GET | `/auth/sessions/:id` | None | Poll session |
| POST | `/auth/sessions/:id/approve` | Signature | Approve session |
| POST | `/messages/send` | Session | Send message |
| GET | `/messages/inbox` | Session | Get inbox |
| GET | `/messages/conversations` | Session | List conversations |
| POST | `/v1/payments/request` | Session | Create payment |
| GET | `/v1/payments/:id` | None | Get payment status |
| GET | `/v1/payments/:id/qr` | None | Get payment QR |
| POST | `/v1/payments/:id/pay` | Session | Execute payment |
| POST | `/v1/payments/:id/cancel` | Session | Cancel payment |
| POST | `/v1/payments/send` | Session | Direct payment |
| GET | `/v1/payments/balance` | Session | Get balances |
| GET | `/v1/webhooks` | Bearer | List webhooks |
| POST | `/v1/webhooks` | Bearer | Create webhook |
| GET | `/v1/webhooks/:id` | Bearer | Get webhook |
| PATCH | `/v1/webhooks/:id` | Bearer | Update webhook |
| DELETE | `/v1/webhooks/:id` | Bearer | Delete webhook |
| POST | `/v1/webhooks/:id/test` | Bearer | Test webhook |
| GET | `/v1/webhooks/:id/deliveries` | Bearer | Delivery history |

---

## Appendix B: Testing with Hoppscotch

Import these URLs into [Hoppscotch](https://hoppscotch.io/) to test:

```bash
# Health
GET https://gns-browser-production.up.railway.app/health

# OIDC Discovery
GET https://gns-browser-production.up.railway.app/.well-known/openid-configuration

# Proof of Humanity
GET https://gns-browser-production.up.railway.app/v1/verify/@camiloayerbe

# Resolve Handle
GET https://gns-browser-production.up.railway.app/aliases/camiloayerbe

# Get Identity
GET https://gns-browser-production.up.railway.app/identities/0042d1dccf036d10f7699892ea3fe621cd7c76218ad89fddab51adad2c90b758

# Request QR Login (POST)
POST https://gns-browser-production.up.railway.app/auth/sessions/request
Content-Type: application/json
Body: {"browserInfo": "Hoppscotch Test"}

# Search
GET https://gns-browser-production.up.railway.app/web/search?q=camilo&limit=10
```

---

## Appendix C: File Structure

```
gns-browser-tauri/server/
├── src/
│   ├── index.ts                 # Main entry point
│   ├── api/
│   │   ├── verify.ts            # Proof of Humanity (~550 lines)
│   │   ├── oauth.ts             # OAuth 2.0 / OIDC (~1015 lines)
│   │   ├── webhooks.ts          # Webhook system (~830 lines)
│   │   ├── payments-v2.ts       # Payment requests (~860 lines)
│   │   ├── auth_sessions.ts     # QR login sessions
│   │   ├── identities.ts        # Identity resolution
│   │   ├── aliases.ts           # Handle resolution
│   │   ├── messages.ts          # Messaging + WebSocket
│   │   ├── records.ts           # Record storage
│   │   └── web.ts               # Web profile API
│   ├── lib/
│   │   ├── db.ts                # Database functions
│   │   ├── crypto.ts            # Cryptographic utilities
│   │   └── validation.ts        # Zod schemas
│   ├── services/
│   │   └── echo_bot.ts          # Test echo bot
│   └── types/
│       └── api.types.ts         # TypeScript interfaces (~300 lines)
└── migrations/
    └── 001_api_tables.sql       # Database schema (~250 lines)
```

---

<div align="center">

## Summary

We transformed GNS from a mobile app into **protocol-level identity infrastructure**. 

The API enables any application to:

✅ **Verify humanity** through trajectory (not biometrics)  
✅ **Authenticate users** via OIDC-compliant OAuth  
✅ **Receive notifications** through webhooks  
✅ **Process payments** with QR codes and deep links  

**Live Production Data:**
- **1,074 breadcrumbs** proving @camiloayerbe's humanity
- **92.33% trust score** through movement patterns
- **"maximum" verification level** achieved

---

**GNS Protocol API v1**

*The identity layer the internet never had.*

🌍 **GLI UMANI PREVALGONO** 🌍

---

**Document Version:** 1.5.0  
**Last Updated:** January 23, 2026  
**Authors:** Camilo Ayerbe + Claude (Anthropic)

</div>
