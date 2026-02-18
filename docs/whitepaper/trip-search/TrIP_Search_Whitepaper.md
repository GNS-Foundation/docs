# TrIP Search
## Spatial-Identity Discovery for the Physical World

**WHITEPAPER**
*Technical Specification & Architecture*
*2026 — Version 0.2 (Implementation Complete)*

**GNS Protocol / ULISSY Foundation**

---

## Abstract

TrIP Search is a discovery layer for the GNS Protocol ecosystem that enables privacy-preserving search over spatially-anchored, trust-scored identities and entities. Where traditional search engines index documents on the web, TrIP Search indexes the **spatial-identity graph** — the network of cryptographically verified entities that have proven their physical existence through TrIP (Trajectory-based Recognition of Identity Proof) trajectories.

Every result in TrIP Search is backed by cryptographic proof of physical existence. Businesses cannot appear at locations where they have no trajectory. Trust scores cannot be purchased or gamed through SEO. Reviews and claims are anchored to verified human identities. This fundamentally inverts the economics of search: ranking is determined by **proof of presence and behavioral trust**, not by ad spend or link authority.

TrIP Search does not expose trajectories. It operates on the public and semi-public outputs of the TrIP/GNS stack — @handles, trust scores, facets, organization namespaces, DIX posts, and gSites — all of which are anchored to private trajectories without revealing them. The search engine sees the *proofs*, never the *paths*.

---

## Table of Contents

1. [The Problem with Search Today](#1-the-problem-with-search-today)
2. [Architecture Overview](#2-architecture-overview)
3. [The Spatial-Identity Graph](#3-the-spatial-identity-graph)
4. [Query Model](#4-query-model)
5. [ULissy Search Primitives](#5-ulissy-search-primitives)
6. [Indexing Architecture](#6-indexing-architecture)
7. [Privacy Model](#7-privacy-model)
8. [Trust-Ranked Results](#8-trust-ranked-results)
9. [Use Cases](#9-use-cases)
10. [Relationship to TrIP Protocol](#10-relationship-to-trip-protocol)
11. [Business Model](#11-business-model)
12. [Roadmap](#12-roadmap)
13. [Conclusion](#13-conclusion)

---

## 1. The Problem with Search Today

### 1.1 The Trust Gap

Search engines were designed to index documents. They answer "what information exists about X?" but cannot answer more fundamental questions:

- **"Is this business actually at this location?"** — Google Maps listings are frequently fake or abandoned. An estimated 11 million fake business listings exist on Google Maps.
- **"Is this reviewer a real person?"** — Fake reviews are a $152 billion industry. Neither Google nor Yelp can cryptographically prove a reviewer physically visited a location.
- **"Is this entity trustworthy?"** — PageRank measures link authority, not behavioral trust. A website can rank #1 with zero physical presence.

### 1.2 The Incentive Problem

Traditional search ranking is an auction, not a meritocracy:

| Factor | Google Search | TrIP Search |
|--------|--------------|-------------|
| Ranking basis | Ad spend + SEO + link authority | Cryptographic proof of presence + trust score |
| Fake listings | ~11 million on Google Maps | Impossible — requires sustained trajectory |
| Fake reviews | $152B industry | Reviewers must have verified @handles |
| Gaming | SEO farms, link buying, click fraud | Cannot fake 6 months of human movement |
| Trust signal | Star ratings (easily gamed) | TrIP trust score (cryptographic) |
| Location proof | Self-reported (honor system) | H3 cell trajectory verification |

### 1.3 The Missing Layer

The internet has a document layer (the web), a naming layer (DNS), and a search layer (Google) for the digital world. For the physical world, it has none of these at the protocol level:

| Function | Digital World | Physical World | GNS Stack |
|----------|--------------|----------------|-----------|
| Naming | DNS | None | **GNS** (@handles) |
| Identity proof | SSL certificates | None | **TrIP** (trajectory proof) |
| Discovery | Google Search | None | **TrIP Search** |
| Payments | Stripe, PayPal | Fragmented | **IDUP** (@handle payments) |

TrIP Search fills the discovery gap — a search engine where every result is backed by cryptographic proof of physical existence.

---

## 2. Architecture Overview

### 2.1 Layer Position

```
┌─────────────────────────────────────────────┐
│              TrIP Search                     │  ← Application layer
│         (Discovery & Queries)                │     (this whitepaper)
├─────────────────────────────────────────────┤
│              GNS Protocol                    │  ← Identity layer
│    (@handles, facets, IDUP, DIX, gSites)     │
├─────────────────────────────────────────────┤
│             TrIP Protocol                    │  ← Proof layer
│   (breadcrumbs, epochs, TIT, trust scores)   │     (IETF I-D)
├─────────────────────────────────────────────┤
│             ULissy Language                  │  ← Implementation layer
│   (identity, location, time, crypto prims)   │
└─────────────────────────────────────────────┘
```

### 2.2 What Gets Indexed

TrIP Search does **not** index raw trajectories. It indexes the public and semi-public outputs of the GNS ecosystem:

| Data Source | Privacy Level | Example |
|-------------|--------------|---------|
| @handles | Public | `@camiloayerbe` — identity, trust score, verification level |
| Organization namespaces | Public | `acme@corp` — verified business namespace |
| Facets | Declared public | `cafe@luigi` — service facet at H3 cell |
| DIX posts | Public | Geotagged posts in the Decentralized Information Exchange |
| gSites | Public | Personal/business identity pages |
| Epoch summaries | Public (metadata only) | Epoch count, time range, cell diversity |
| Trust scores | Public | Computed T = D(t) × S × k |

### 2.3 What Is Never Indexed

| Data | Status | Reason |
|------|--------|--------|
| Raw GPS coordinates | NEVER | Destroyed at quantization (TrIP §3.3) |
| Individual breadcrumbs | NEVER | Private to identity holder |
| Trajectory paths | NEVER | Reconstructable from breadcrumbs |
| Private messages | NEVER | E2E encrypted |
| Private facets | NEVER | Only public-declared facets searchable |
| Context digests | NEVER | Sensor fingerprints are one-way hashes |

---

## 3. The Spatial-Identity Graph

### 3.1 Graph Structure

TrIP Search operates on a graph where nodes are verified entities and edges represent spatial, temporal, and identity relationships:

**Node Types**: Identity (@handle, public key, TIT, trust score), Organization (namespace, members, domain), Location Cell (H3 index, activity density), Facet (protocol prefix, owner, H3 cells), Content (DIX post, gSite, broadcast).

**Edge Types**: `PRESENT_AT` (identity→cell), `MEMBER_OF` (identity→org), `PUBLISHED` (identity→content), `OFFERS` (facet→service at cell), `ADJACENT` (cell→cell), `TRUSTS` (identity→identity).

### 3.2 Spatial Granularity

| Resolution | Cell Area | Use Case |
|-----------|-----------|----------|
| 7 | ~5.16 km² | City-district discovery |
| 8 | ~0.74 km² | Neighborhood search |
| 9 | ~0.105 km² | Block-level results |
| 10 | ~0.015 km² | Venue-level precision (TrIP default) |
| 11 | ~0.002 km² | Building-level (organizations) |
| 12 | ~0.0003 km² | Room-level (IoT) |

---

## 4. Query Model

### 4.1 Query Dimensions

Every TrIP Search query operates across four dimensions:

| Dimension | Primitive | Example |
|-----------|----------|---------|
| **Space** | `Location`, `H3Cell` | "within 500 meters of here" |
| **Identity** | `Identity`, `Handle` | "trust score above 3.0" |
| **Time** | `Moment`, `Duration` | "active in the last 7 days" |
| **Trust** | `TrustScore` | "verification level ≥ established" |

### 4.2 Query Types

**Spatial Discovery**: "What verified entities exist near this location?"

**Identity Lookup**: "What do we know about this entity?"

**Temporal-Spatial**: "What was happening in this area recently?"

**Organization Discovery**: "Which verified organizations operate in this region?"

**Facet Search**: "Who offers this service near me?"

**Semantic-Spatial**: "Natural language with spatial context" — combines text matching with spatial filtering and trust-ranked ordering.

### 4.3 Result Structure

Every search result carries cryptographic provenance:

```json
{
  "results": [{
    "entity": {
      "handle": "@luigi",
      "trust_score": 4.2,
      "verification_level": "trusted"
    },
    "spatial": {
      "h3_cell": "8a194da5329ffff",
      "distance_meters": 127,
      "presence_epochs": 42
    },
    "facets": [{
      "protocol": "commerce",
      "label": "cafe@luigi"
    }],
    "proof": {
      "epoch_count": 42,
      "first_seen": "2025-08-15",
      "spatial_diversity": 0.87,
      "trajectory_continuity": true
    }
  }]
}
```

The `proof` field is what makes TrIP Search fundamentally different: every result carries verifiable evidence of physical existence.

---

## 5. ULissy Search Primitives

Search is a **language construct** in ULissy, not a library call:

```ulissy
let results = search nearby(500.meters)
    where trust > 3.0
    and has_facet("commerce")
    ranked by distance asc

for result in results {
    print("\(result.handle) — \(result.distance) away")
}
```

**Privacy enforcement at compile time**: The compiler's `reject_private_in_search()` gate blocks `Breadcrumb`, `Trajectory`, `PrivateKey`, and `Identity` types from appearing in search contexts. If the code compiles, it respects the TrIP privacy model.

**Return types**: `search nearby` → `SearchResultSet`, `search @handle` → `Optional<SearchResult>` (supports `if let` unwrapping).

---

## 6. Indexing Architecture

### 6.1 H3 Spatial Index

Primary index structure is a hierarchical H3 cell map at resolutions 7-12. Each cell maintains aggregated presence data (never individual breadcrumbs), temporal activity metrics, content references, and trust aggregates.

### 6.2 Index Partitioning

Regional nodes are responsible for sets of resolution-7 cells. A lightweight global directory routes queries to responsible nodes (analogous to DNS root servers).

### 6.3 Index Updates

Events propagate only public metadata — the index node never receives breadcrumbs, trajectory data, or private messages. Latency targets: new handles <30s, facets <30s, DIX posts <10s, trust updates <5min.

---

## 7. Privacy Model

**Core principle: The search engine knows WHERE verified entities are, but not HOW they got there.**

Even with full index access, an attacker cannot: reconstruct trajectories (only aggregates stored), determine exact locations (H3 quantized), correlate temporal patterns (only `last_activity` stored), or link across identities (TITs are pseudonymous).

Searchability is **opt-in** at every level. An identity with all settings on "private" is invisible to TrIP Search.

---

## 8. Trust-Ranked Results

### 8.1 TrustRank Function

```
TrustRank(result, query) = 
    0.40 × TripTrust(identity) +
    0.25 × SpatialRelevance(distance) +
    0.20 × TemporalRecency(last_active) +
    0.15 × FacetMatch(terms)
```

85% of ranking comes from unforgeable cryptographic evidence. The only partially gameable component (FacetMatch, 15%) is anchored to verified identities.

### 8.2 Why This Cannot Be Gamed

| Attack | Google | TrIP Search |
|--------|--------|-------------|
| Buy ranking | Google Ads | Trust score is cryptographic |
| Fake listings | Fake GMB listings | Requires 100+ breadcrumbs |
| Fake reviews | Review farms | Reviewers need verified @handles |
| SEO manipulation | Keyword stuffing | 85% of rank from trajectory proof |
| Sybil attack | Multiple fake accounts | Each needs physical trajectory |

---

## 9. Use Cases

**Verified Local Discovery**: Electrician search returns only verified, trajectory-proven professionals at their claimed locations.

**Anti-Fraud Commerce**: Marketplace requires sellers to have `commerce@handle` facets with verified H3 presence and minimum trust scores.

**Emergency Services**: Real-time discovery of nearby verified medical professionals with recent physical presence.

**IoT Device Discovery**: Stationary devices with anchor breadcrumbs are discoverable and verifiable at their claimed locations.

**AI Training Data Provenance**: Every content item linked to a TrIP-verified human identity provides the provenance chain AI regulation demands.

**Decentralized Social Discovery**: Spatial and trust-based discovery replaces algorithmic manipulation.

---

## 10. Relationship to TrIP Protocol

TrIP Search is an **application** that consumes TrIP and GNS data. It is not a protocol. It does not define wire formats or require interoperability. The discovery mechanism could evolve into a formal **TrIP Discovery Protocol** (IETF I-D) if decentralized indexing proves viable.

---

## 11. Business Model

| Tier | Monthly | Queries/Month |
|------|---------|---------------|
| Developer | $0 | 10,000 |
| Startup | $99 | 100,000 |
| Business | $299 | 1,000,000 |
| Enterprise | Custom | Unlimited |

Revenue flywheel: More @handles → richer graph → better results → more queries → more businesses claim facets → more @handles.

---

## 12. Roadmap

- **Phase 0**: Language Foundation ✅ (ULissy v0.4.2 — search primitives, typed filters, privacy enforcement)
- **Phase 1**: Centralized Search API (current — `gns-search` crate, H3 index, REST API)
- **Phase 2**: Trust-Ranked Results (TrustRank function, proof generation, client SDKs)
- **Phase 3**: Decentralized Indexing (regional nodes, query routing, TrIP Discovery Protocol)

---

## 13. Conclusion

TrIP Search completes the GNS ecosystem's answer to a question the internet has never properly solved: **how do you discover verified, trustworthy entities in the physical world?**

Google indexes documents. DNS indexes domains. TrIP Search indexes **spatially-anchored, cryptographically-verified identities**. Every result carries proof of physical existence. Every ranking is earned through trajectory, not purchased through advertising.

The era of trusting search results because an algorithm said so is ending. The era of trusting search results because cryptography proved them is beginning.

**HUMANS PREVAIL.**

---

## References

- **TrIP Protocol**: `draft-ayerbe-trip-protocol-00`, IETF Internet-Draft, February 2026
- **ULissy Language Whitepaper**: Version 0.4.2, ULISSY Foundation / GNS Protocol
- **GNS Protocol**: Geospatial Naming System specification, ULISSY s.r.l.
- **H3 Spatial Index**: Uber Technologies, https://h3geo.org/
- **Ed25519**: RFC 8032, **SHA-256**: RFC 6234, **CBOR**: RFC 8949
- **Provisional Patent**: #63/948,788

---

*TrIP Search Whitepaper v0.2 — GNS Protocol / ULISSY Foundation — February 2026*
