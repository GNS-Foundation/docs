# GNS Protocol — Documentation

**The Identity Layer the Internet Never Had**

This repository contains the complete technical documentation for the GNS (Geospatial Naming System) Protocol ecosystem — a decentralized identity system that proves humanity through Proof-of-Trajectory rather than biometrics.

---

## Documents

| Document | Description | Status |
|----------|-------------|--------|
| [**GNS Protocol Whitepaper**](gns-protocol/GNS_Protocol_Whitepaper.md) | The master specification — architecture, Proof-of-Trajectory, cryptography, identity model, facets, payments, and ecosystem overview | v1.0 |
| [**ULissy Language Whitepaper**](ulissy-language/ULissy_Whitepaper.md) | Domain-specific programming language for moving machines — type system, compiler architecture, standard library, and IETF alignment | v0.4.2 |
| [**TrIP Search Whitepaper**](trip-search/TrIP_Search_Whitepaper.md) | Spatial-identity discovery layer — trust-ranked search over cryptographically verified entities | v0.2 |
| [**GNS API Documentation**](api/GNS_API_Documentation.md) | Complete REST API reference — proof of humanity, OAuth 2.0/OIDC, messaging, payments, webhooks | v1.5 |
| [**Orbital TrIP Whitepaper**](orbital-trip/Orbital_TrIP_Whitepaper.md) | Extension of Proof-of-Trajectory to space object identity and traffic management | v0.2 |

---

## Architecture

The GNS ecosystem is organized in layers, each documented in its own whitepaper:

```
┌──────────────────────────────────────────────────────┐
│                    Applications                       │
│   Globe Crumbs · Panthera Browser · Orbital TrIP     │
├──────────────────────────────────────────────────────┤
│                   TrIP Search                         │  ← trip-search/
│          Spatial-Identity Discovery                   │
├──────────────────────────────────────────────────────┤
│                  GNS Protocol                         │  ← gns-protocol/
│   @handles · Facets · IDUP Payments · DIX · gSites   │
├──────────────────────────────────────────────────────┤
│                 TrIP Protocol                         │  ← IETF I-D
│   Breadcrumbs · Epochs · TIT · Trust Scores           │
├──────────────────────────────────────────────────────┤
│                ULissy Language                         │  ← ulissy-language/
│   Identity · Location · Time · Crypto primitives      │
├──────────────────────────────────────────────────────┤
│                  GNS API v1                            │  ← api/
│   REST endpoints for all protocol operations          │
└──────────────────────────────────────────────────────┘
```

---

## Standards & Legal

| Item | Reference |
|------|-----------|
| **IETF Internet-Draft** | [draft-ayerbe-trip-protocol-00](https://datatracker.ietf.org/doc/draft-ayerbe-trip-protocol/) — TrIP: Trajectory-based Recognition of Identity Proof |
| **Provisional Patent** | US #63/948,788 — Proof-of-Trajectory methodology |
| **W3C DID Method** | `did:gns:` — Decentralized Identifier method |
| **Company** | ULISSY s.r.l. — P.IVA 18315191009, Roma, Italy |
| **Foundation** | GNS Foundation — Swiss non-profit (protocol governance) |

---

## Live Systems

| System | URL |
|--------|-----|
| GNS API (Production) | https://gns-browser-production.up.railway.app |
| Protocol Site | https://www.ulissy.app |
| Commercial Site | https://www.gcrumbs.com |
| ULissy Playground | https://gns-foundation.github.io/ulissy/playground/ |
| Flocking Energy Demo | https://flocking-energy-demo-production.up.railway.app |
| Orbital TrIP Demo | https://orbital-trip-production.up.railway.app |

---

## Repositories

| Repo | Description |
|------|-------------|
| [GNS-Foundation/ulissy](https://github.com/GNS-Foundation/ulissy) | ULissy compiler (Rust) |
| [GNS-Foundation/docs](https://github.com/GNS-Foundation/docs) | This documentation repository |

---

*"Identity = Public Key. Trajectory = Proof. The journey is the proof."*

**HUMANS PREVAIL.**
