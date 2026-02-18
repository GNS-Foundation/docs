# ULissy — A Programming Language for Moving Machines

**WHITEPAPER**
*Technical Edition for Language Designers & Protocol Engineers*
*2025–2026 — Version 0.4.2 (IETF I-D: draft-ayerbe-trip-protocol-00)*

**ULISSY Foundation / GNS Protocol**

**Repository**: https://github.com/GNS-Foundation/ulissy
**Playground**: https://gns-foundation.github.io/ulissy/playground/

---

## Abstract

ULissy is a domain-specific programming language designed for machines that move through physical space—mobile phones, vehicles, drones, wearables, and IoT devices. By treating **identity**, **location**, **time**, **cryptography**, and **energy** as first-class language primitives rather than library imports, ULissy enables developers to write secure, efficient, spatially-aware applications with compile-time safety guarantees.

ULissy transpiles to Rust and integrates natively with the GNS Protocol (Geospatial Naming System), providing a unified development experience from source code to deployed application across iOS, Android, desktop, and WebAssembly targets.

The name honors Ulysses (Odysseus)—the mythological figure who proved his identity not through credentials, but through his journey. In ULissy, as in the Odyssey, **trajectory is identity**.

---

## Implementation Status

| Component | Status | Description |
|-----------|--------|-------------|
| **Lexer** | ✅ Complete | 68 token types, handles, facets, interpolation, `search`/`nearby`/`ranked`/`by` keywords |
| **Parser** | ✅ Complete | 20 statement types, full expression parsing, search expressions, `if let` binding |
| **Type Checker** | ✅ Complete | Domain-specific types, inference, validation, two-pass function resolution, privacy enforcement |
| **Code Generator** | ✅ Complete | Rust emission, Cargo.toml generation, typed search builder pattern |
| **CLI** | ✅ Complete | `ulissy build`, `check`, `run`, `new`, `lex`, `parse`, `fmt`, `info` |
| **Runtime** | ✅ Complete | `gns-runtime` crate with scheduling, sensors, location |
| **Standard Library** | ✅ Complete | 9 modules: core, spatial, crypto, temporal, sensors, trajectory, messaging, network, prelude |
| **VS Code Extension** | ✅ Complete | Syntax highlighting, 40+ snippets, commands, diagnostics |

---

## The Breadcrumb Algorithm — 250 Lines → 15 Lines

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

The equivalent in Swift + CoreLocation + CryptoKit: 300+ lines.

---

## Design Philosophy

1. **Spatial-First**: Location is a primitive type, not a library call
2. **Secure by Default**: Encryption and signing happen automatically
3. **Energy-Aware**: Power consumption is part of the type system
4. **Protocol-Native**: GNS constructs are language constructs
5. **Single Source**: One codebase compiles to all platforms

---

## Type System Highlights

**Identity**: `PublicKey`, `PrivateKey`, `Signature`, `Handle`, `SharedSecret`
**Spatial**: `H3Cell`, `Resolution`, `Distance`, `Heading`, `Coordinates` (restricted — cannot be printed or transmitted)
**Temporal**: `Moment`, `Duration`, `Interval`
**Crypto**: `Hash`, `Ciphertext`, `Nonce`
**Energy**: `BatteryLevel`, `PowerMode`
**Search** (v0.4.0+): `TrustScore`, `SearchResult`, `SearchResultSet`, `PresenceProof`, `SearchQuery`, `SpatialFilter`, `IdentityFilter`

**Privacy enforcement**: Raw `Coordinates` type cannot be printed, transmitted, or used in search contexts. The compiler enforces this at the type level — if the code compiles, it respects the privacy model.

---

## Search Primitives (v0.4.0+)

```ulissy
// Search is a keyword, not a function call
let results = search nearby(500.meters)
    where trust > 3.0
    and has_facet("commerce")
    ranked by distance asc

// Identity lookup returns Optional
let alice = search @alice
if let peer = alice {
    print("Found: \(peer.handle) with trust \(peer.trust)")
}
```

Compile-time privacy gate `reject_private_in_search()` blocks `Breadcrumb`, `Trajectory`, `PrivateKey`, and `Identity` from search contexts.

---

## Compiler Pipeline

```
Source (.ul) → Lexer (68 tokens) → Parser (20 statements) → Type Checker (privacy enforcement) → Codegen (Rust) → cargo build → Native Binary
```

---

## Standards Alignment

ULissy serves as the reference implementation language for TrIP (`draft-ayerbe-trip-protocol-00`). The `ulissy.trajectory` and `ulissy.crypto` modules directly implement the IETF Internet-Draft data structures.

---

## Roadmap

- ✅ **v0.4.2** (current): Complete compiler, search primitives, `if let`, privacy enforcement
- ⏳ **v0.5**: `trip-core` Rust crate, `gns-search` runtime, mobile FFI bridge
- ⏳ **v0.6**: Language Server Protocol, module registry, TrIP Search API
- ⏳ **v1.0**: Debugger, self-hosting, IETF Standards Track

---

*For the complete whitepaper including full type system specification, syntax reference, standard library, changelog, and appendices, see the canonical document in the GNS-Foundation/ulissy repository.*

*"The journey is the proof." — ULissy Design Principle*

**Document Version**: 0.4.2 · **License**: MIT · **February 2026**
