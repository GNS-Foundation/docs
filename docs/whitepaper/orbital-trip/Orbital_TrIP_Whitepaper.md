**ORBITAL TrIP**

Extending Proof-of-Trajectory to

Space Object Identity and Traffic Management

*A Foundational White Paper*

**Camilo Ayerbe Posada**

Founder & CEO, ULISSY s.r.l.

GNS Foundation

Version 0.2 --- February 2026

*US Provisional Patent Application No. 63/948,788*

*IETF Internet-Draft: draft-ayerbe-trip-protocol-00*

*Live Demo: https://orbital-trip-production.up.railway.app*

**Abstract**

*The satellite industry operates over 12,000 active spacecraft
identified by sequential integers assigned in the 1960s, coordinates
collision avoidance via email, and underwrites a \$600 million insurance
market using unverifiable telemetry. **There is no standardized
cryptographic identity system for objects in orbit.***

*This paper introduces **Orbital TrIP** --- an extension of the
Trajectory-based Recognition of Identity Proof (TrIP) protocol to space
objects. By generating cryptographically signed orbital breadcrumbs ---
location-time records chained via Ed25519 signatures --- space objects
build verifiable, decentralized identity that accumulates trust through
consistent behavior over time.*

*We propose a public registry model in which the GNS Foundation operates
as the **ICANN of orbital identity**: an open, transparent,
foundation-governed registry where every tracked object in space
receives a cryptographic identity, a breadcrumb chain, and a trust score
--- all freely accessible. Commercial value is captured through a paid
API tier delivering analytical depth to satellite insurance brokers, who
represent a \$600 million annual premium market desperate for
independent operational verification. We identify three application
domains: authenticated data for the emerging Traffic Coordination System
for Space (TraCSS), parametric insurance triggers for the satellite
insurance market, and spectrum compliance enforcement for ITU orbital
slot allocations.*

**1. Introduction: The Identity Crisis in Orbit**

On February 10, 2009, Iridium 33 and Cosmos 2251 collided at
approximately 11.7 km/s over northern Siberia, generating over 2,300
trackable debris fragments. The collision was predicted by publicly
available data but no coordination occurred --- Cosmos 2251 was a
defunct satellite with no active operator, and the conjunction
assessment process relied on manual evaluation of Two-Line Element (TLE)
data with no authentication, no trust scoring, and no accountability
framework.

Sixteen years later, the orbital environment has transformed in scale
but not in identity infrastructure. SpaceX alone operates over 9,500
Starlink satellites that executed approximately 300,000
collision-avoidance maneuvers in 2025. Chinese mega-constellations ---
Qianfan (15,000 planned), Guowang (13,000 planned), and Geespace (6,000
planned) --- are deploying with minimal cross-operator coordination. The
18th Space Defense Squadron tracks 45,000+ objects using NORAD catalog
numbers: sequential integers with no cryptographic binding to physical
spacecraft.

This paper argues that the satellite industry faces an identity crisis
structurally identical to the one the internet faced before public-key
cryptography --- and that the same class of solution applies.
Specifically, we propose extending the TrIP protocol, a system for
building identity through cryptographically signed movement history,
from terrestrial to orbital domains. In orbit, trajectory is the most
fundamental property of any object. A satellite's orbital elements
define what it is, where it is, and what it will do. Proof-of-Trajectory
is therefore not an imported metaphor but a tautological identity
primitive for space objects.

**1.1 The Current State of Satellite Identity**

Every trackable space object receives two identifiers. A NORAD Catalog
Number is a sequential integer assigned by the U.S. Space Force upon
detection and correlation. A COSPAR International Designator encodes the
launch year, launch number, and piece identifier (e.g., 1998-067A for
the ISS). Neither identifier carries any cryptographic binding to the
physical object. There is no digital certificate, no challenge-response
authentication, no public key infrastructure, and no decentralized trust
mechanism.

The consequences manifest across multiple domains. After rideshare
launches deploying dozens of CubeSats simultaneously, tracking systems
observe an undifferentiated debris cloud and must correlate each object
through orbital mechanics alone --- a process that can take weeks and
sometimes fails entirely. Russia's Luch/Olymp-K satellites have visited
over 30 geostationary positions between 2014 and 2025, approaching
within 5 km of Western military and commercial satellites with no
identity verification or enforcement mechanism.

**1.2 Why Now**

Three converging trends create urgency. First, the orbital population is
growing exponentially: from roughly 2,000 active satellites in 2018 to
over 12,000 today, with projections exceeding 100,000 by 2030. Second,
the U.S. is transferring civilian space traffic management from the
Department of Defense to the Department of Commerce, with the Traffic
Coordination System for Space (TraCSS) actively being built and
onboarding beta users. Third, the satellite insurance market suffered a
catastrophic 179% loss ratio in 2023, with major insurers demanding
better operational verification data. The window for establishing an
identity standard is narrow: once TraCSS reaches full operational
capability and Chinese mega-constellations deploy at scale,
architectural choices will be locked in for decades.

**2. The TrIP Protocol: Background**

The Trajectory-based Recognition of Identity Proof (TrIP) protocol,
specified in IETF Internet-Draft draft-ayerbe-trip-protocol-00,
establishes identity through accumulated physical movement. Rather than
relying on biometric scanning, knowledge-based authentication, or
federated identity providers, TrIP proves the existence and uniqueness
of an entity through the unfakeability of sustained physical trajectory.

**2.1 Core Architecture**

The protocol operates through four primitives. First, an identity is an
Ed25519 public key, generated on the entity's secure hardware. This key
simultaneously serves as the entity's identifier, its signing authority,
and (in the GNS ecosystem) its Stellar blockchain wallet. Second, a
breadcrumb is a cryptographically signed record containing an index,
timestamp, privacy-quantized location (using Uber's H3 hexagonal grid),
environmental context digest, hash of the previous breadcrumb, and an
Ed25519 signature binding all fields to the identity key. Third, a
trajectory chain is the append-only sequence of breadcrumbs, forming a
hash-linked chain analogous to a personal blockchain. Fourth, epochs
bundle breadcrumbs into Merkle-tree-committed batches, enabling
efficient verification without transmitting the full chain.

**2.2 Trust Score Computation**

Trust accumulates through four weighted components: breadcrumb volume
(40%), representing total accumulated movement records; spatial
diversity (30%), measuring the number of unique spatial cells visited;
temporal continuity (20%), reflecting the duration since the first
breadcrumb; and chain integrity (10%), verifying cryptographic
consistency of the hash-linked chain. The resulting score (0--100)
represents the entity's accumulated proof of physical existence.

**2.3 The Geospatial Naming System (GNS)**

The GNS provides human-readable naming (e.g., \@camiloayerbe) that
resolves to TrIP-backed identities. Handle registration requires a
minimum breadcrumb count and trust score, ensuring that only entities
with verified physical trajectory can claim namespace entries. The
system is designed to be domain-agnostic: while the current
implementation targets smartphones and human movement, the protocol's
primitives --- signed location, chained history, trust scoring --- apply
to any entity that moves through space and time.

**3. From Sidewalks to Satellites: Domain Generalization**

The extension of TrIP from terrestrial to orbital domains requires
adapting four parameters while preserving the protocol's core
invariants. The fundamental insight is that the protocol's security
model --- identity built through accumulated, unfakeable physical
trajectory --- is actually stronger in orbit than on Earth, because
orbital mechanics are more deterministic and observationally verifiable
than pedestrian movement.

  ----------------------- ----------------------- -----------------------
  **Parameter**           **Terrestrial TrIP**    **Orbital TrIP**

  Spatial quantization    H3 hexagonal cells      Keplerian element space
                          (res. 10, \~15,000 m²)  or ECEF voxels

  Temporal resolution     30--600 second          TLE update cadence
                          intervals               (\~2/day from 18 SDS)

  Context digest          WiFi, cell towers, IMU  Solar radiation
                          sensors                 pressure, J2
                                                  perturbation, drag

  Trust score weights     Emphasizes spatial      Emphasizes orbital
                          diversity               predictability +
                                                  compliance

  Identity key storage    Device secure enclave   Onboard crypto module
                          (TEE)                   or ground station HSM

  Velocity range          0--40 m/s (walking to   6,900--7,800 m/s (LEO
                          driving)                orbital velocity)
  ----------------------- ----------------------- -----------------------

**3.1 Orbital Breadcrumb Structure**

An orbital breadcrumb extends the terrestrial format with fields
specific to orbital mechanics. The location field replaces an H3 cell
index with a full orbital state vector or mean element set in the CCSDS
Orbit Mean-Elements Message (OMM) format. The context digest
incorporates observable perturbation parameters: atmospheric drag
coefficient, solar radiation pressure coefficient, and gravitational
harmonics.

The critical architectural choice is whether the satellite generates its
own breadcrumbs (self-attestation) or whether external observers
generate them (third-party attestation). We propose a hybrid model. In
the cooperative case, a TrIP-enabled satellite generates and signs its
own breadcrumbs using an onboard Ed25519 key. In the non-cooperative
case, ground-based tracking systems generate observation records that
can be incorporated into a satellite's trajectory chain by any
authorized observer, creating a trust distinction between self-attested
and externally-observed breadcrumbs.

**3.2 Orbital Trust Score Adaptation**

Trust scoring for orbital objects adapts the terrestrial model to
reflect the physics and operational norms of spaceflight:

  ----------------------- ----------------------- -----------------------
  **Component**           **Weight**              **Orbital Metric**

  Trajectory consistency  35%                     Deviation between
                                                  predicted and observed
                                                  orbit (lower = higher
                                                  trust)

  Operational compliance  25%                     Adherence to assigned
                                                  orbital slot,
                                                  station-keeping norms

  Chain maturity          20%                     Duration of continuous
                                                  breadcrumb chain
                                                  (months/years)

  Observation             10%                     Number of independent
  corroboration                                   sources confirming
                                                  trajectory

  Chain integrity         10%                     Cryptographic
                                                  verification of
                                                  hash-linked breadcrumb
                                                  chain
  ----------------------- ----------------------- -----------------------

This weighting reflects a fundamental difference from terrestrial TrIP:
in orbit, predictability is a virtue. A geostationary communications
satellite maintaining its assigned slot within ±0.1° for ten years
represents the highest-trust behavior. Conversely, unexpected orbital
maneuvers --- such as the Luch/Olymp-K repositioning events --- reduce
trust and trigger anomaly flags, even though the satellite is clearly
operational.

**4. Application: Space Traffic Management**

Space traffic management is transitioning from a military-operated
service to a civilian coordination system. The U.S. Office of Space
Commerce is building TraCSS (Traffic Coordination System for Space),
which won the SpaceNews Icon Award for 2025 and has onboarded ten beta
users including SpaceX. TrIP provides the missing authenticated data
layer.

**4.1 Authenticated Ephemeris**

Today, operators share predicted orbital positions with no cryptographic
proof of authenticity. A TrIP-enabled satellite would continuously
generate signed breadcrumbs that constitute self-authenticating
ephemeris data. Any recipient can verify the signature against the
satellite's known public key and check chain continuity. This transforms
ephemeris from a trust-me assertion into a verify-it proof.

**4.2 Post-Maneuver Identity Continuity**

When a satellite maneuvers, its trajectory changes and tracking systems
must re-acquire the object. With a TrIP chain, the satellite's identity
persists through maneuvers because the post-maneuver breadcrumb is
cryptographically linked to the pre-maneuver chain. For Starlink
satellites averaging 14 maneuvers per six-month period, this provides
continuous identity that external tracking alone cannot guarantee.

**4.3 Debris Provenance**

When fragmentation events create debris clouds, attribution to a
specific parent object is often impossible. The 2021 Russian ASAT test
on Cosmos 1408 generated over 1,800 trackable debris pieces. If the
parent object carried a TrIP chain, its last signed breadcrumb before
breakup would provide forensic evidence of its orbital state at the
moment of destruction --- critical for liability claims under the 1972
Liability Convention.

**5. Application: Satellite Insurance**

The satellite insurance market collects approximately \$500--600 million
in annual premiums and suffered a catastrophic 179% loss ratio in 2023,
with claims approaching \$1 billion. This market represents the primary
near-term commercial opportunity for Orbital TrIP.

**5.1 The Verification Gap**

Only approximately 300 of 13,000+ active satellites carry in-orbit
insurance. Insurance penetration is 43--50% for GEO commercial
satellites but less than 1% for LEO satellites. Major insurers --- AXA
XL, Munich Re, Lloyd's syndicates, and brokers Aon (35%+ market share)
and Marsh McLennan --- employ in-house aerospace engineers, but ITAR
restrictions limit even what reinsurers can access. The industry has no
independent data source for verifying that a satellite is maintaining
its orbit, performing station-keeping maneuvers, or operating within its
design parameters. This verification gap is the core market failure that
Orbital TrIP addresses.

**5.2 TrIP-Verified Operational Data**

A satellite with a verified trajectory chain provides insurers with
independently verifiable operational data. Specific use cases include
parametric insurance triggers where orbital insertion is confirmed by
trajectory chain verification, station-keeping compliance is verified by
breadcrumb consistency over months and years, and end-of-life disposal
is confirmed by trajectory showing movement to a graveyard orbit. Claims
dispute resolution benefits from the immutable trajectory record
providing evidence of satellite behavior before, during, and after
anomalies. ESG-linked premiums can leverage debris-mitigation compliance
verified through actual behavioral data rather than operator assertions.

**5.3 What Insurance Brokers Pay For**

The public registry (described in Section 8) provides trust scores,
ground tracks, and anomaly alerts freely. Insurance brokers require
deeper analytical products delivered via authenticated API: historical
trust score trends over months and years showing operational
consistency, parametric trigger data formatted for insurance contracts
(station-keeping compliance windows, orbital insertion verification,
end-of-life disposal confirmation), fleet-level analytics across entire
constellations, multi-source corroboration data cross-referencing radar,
optical, and operator telemetry, and real-time webhook alerts when a
satellite's trust score changes or an anomaly is detected.

**5.4 Market Sizing**

At \$500--600 million in annual premiums, a 1% data-verification fee on
the insured fleet represents a \$5--6 million annual market as a
starting baseline. More significantly, if TrIP-verified data enables
insurers to expand coverage from 300 to thousands of satellites by
reducing information asymmetry, the addressable market grows by an order
of magnitude. Three Lloyd's syndicates already offer 50% premium
reductions for reusable launch vehicles with proven track records ---
the same logic of trust-through-history that TrIP formalizes.

**6. Application: Spectrum Compliance Enforcement**

The International Telecommunication Union (ITU) manages satellite
spectrum through a multi-year filing process. Spectrum rights at
commercially attractive geostationary positions can be worth hundreds of
millions of dollars. Three structural problems exist where
trajectory-based identity offers direct solutions.

**6.1 Paper Satellites**

The ITU receives 400--500 filing requests annually, but only roughly
one-tenth ever reach the launch pad. Rwanda filed for a
337,320-satellite constellation. China's combined filings exceed 200,000
satellites. WRC-19 introduced deployment milestones, and WRC-23 added
verification mechanisms, but no financial penalties exist for
non-deployment. An open TrIP registry provides cryptographic proof of
actual deployment: a satellite that doesn't generate trajectory
breadcrumbs simply does not appear in the registry. The paper satellite
problem becomes visually obvious to anyone with a browser.

**6.2 Orbital Slot Compliance**

There is no comprehensive real-time system verifying that satellites
operate within their allocated orbital positions. A GNS-registered
satellite identity, anchored to a verified trajectory chain, can be
automatically cross-referenced with ITU Master International Frequency
Register entries to flag when a satellite operates outside its
authorized parameters.

**6.3 EPFD Dispute Resolution**

The dispute between LEO mega-constellations and GEO operators over
Equivalent Power Flux Density (EPFD) limits is among the most
significant current regulatory battles. TrIP data --- precise,
authenticated, historical trajectory records --- provides the
independent evidence base needed to adjudicate these disputes, replacing
contested modeling with verified behavioral data.

**7. Technical Architecture**

**7.1 Cryptographic Foundations**

Orbital TrIP uses the same cryptographic primitives as terrestrial TrIP:
Ed25519 for digital signatures (already recommended by CCSDS 350.9-G2
for space applications), SHA-256 for hash chaining (the CCSDS standard
digest algorithm), and X25519 for key exchange in inter-satellite
authenticated communication.

**7.2 Breadcrumb Generation Modes**

Three operational modes accommodate the heterogeneous satellite
ecosystem:

  ----------------- ----------------- ----------------- ------------------
  **Mode**          **Source**        **Trust Level**   **Use Case**

  Self-Attested     Onboard crypto    Highest           Cooperative
                    module signs own                    satellites with
                    state vector                        TrIP firmware

  Ground-Attested   Ground station    Medium            Any tracked object
                    signs observed                      (including
                    orbit after                         non-cooperative)
                    radar/optical                       
                    track                               

  Cross-Attested    Peer satellite    High              Constellation
                    validates and                       members with
                    co-signs                            inter-satellite
                    breadcrumb                          links
  ----------------- ----------------- ----------------- ------------------

**7.3 Data Sources**

The prototype implementation draws on three publicly available data
sources. CelesTrak provides no-authentication-required APIs delivering
real-time orbital data for 45,000+ objects and SOCRATES conjunction
reports. Space-Track.org provides the full USSPACECOM catalog with 138
million+ historical element sets. The ITU SpaceExplorer provides
satellite network filings with orbital slot assignments and spectrum
allocations. These sources enable ground-attested TrIP chains for any
publicly tracked satellite without requiring hardware modifications.

**7.4 GNS Namespace for Space Objects**

The GNS naming system extends naturally to orbital objects. A
satellite's GNS handle follows the pattern \@operator/constellation-id
(e.g., \@spacex/starlink-5247 or \@ses/o3b-mpower-3). The GNS record for
an orbital object includes the satellite's Ed25519 public key, current
orbital elements as breadcrumb metadata, module declarations for
telemetry and communication, and the latest epoch commitment for chain
verification. Just as the terrestrial GNS issues Trajectory Badges
(Seedling through Odysseus) for human identities based on movement
complexity, the same five-tier badge system applies to satellites: a GEO
satellite maintaining its assigned slot for a decade earns Odysseus
tier, while newly launched or anomalously behaving objects begin at
Seedling.

**8. The Public Registry Model**

The commercialization strategy for Orbital TrIP follows the model
established by ICANN (Internet Corporation for Assigned Names and
Numbers), the organization that maintains the DNS root zone. ICANN does
not sell DNS lookups. It maintains the authoritative registry that
everyone trusts because it is transparent, governed by a foundation, and
available to all. The commercial value sits on top: Cloudflare,
Verisign, and GoDaddy build billion-dollar businesses using DNS as a
public primitive. But none of them is DNS.

The GNS Foundation operates as the ICANN of orbital identity. Every
tracked object in space receives a GNS identity --- a public key, a
breadcrumb chain, a trust score. All of it open, auditable, and free to
access. The public dashboard becomes a global utility: anyone on Earth
can look up any satellite and see its verified trajectory history, its
trust tier, its operator, and its compliance record.

**8.1 Why Open, Not Proprietary**

The decision to make the registry open and foundation-governed, rather
than proprietary, is strategic rather than ideological. A proprietary
orbital identity system faces an adoption paradox: its value increases
with coverage, but coverage requires trust, and trust requires
transparency. An open registry resolves this paradox by design.
Transparency creates legitimacy, legitimacy drives adoption, and
adoption creates commercial opportunity in the analytical layer built on
top.

There is a second, more pragmatic reason. Commercial Space Situational
Awareness (SSA) companies --- Slingshot Aerospace, LeoLabs, ExoAnalytic
Solutions, COMSPOC --- already track satellites and sell data to
operators and governments. A partnership approach with these companies
carries an inherent risk: the protocol's value is visible, and any
competent engineering team could replicate a proprietary signing system
within a quarter once shown the architecture. An open registry
eliminates this threat by changing the game: SSA providers become
attestors in the system rather than competitors to it. Their
observations registered in the GNS increase the value of their own data,
because a LeoLabs-attested breadcrumb corroborated by a Slingshot
observation and an operator's self-attestation is worth more than any
single source alone. The common identity layer is what enables
cross-source validation.

**8.2 Geopolitical Transparency**

The open registry serves a geopolitical function that a proprietary
system cannot. When Russia moves Luch/Olymp next to an Athena-Fidus
military satellite, today that information is buried in Space-Track data
requiring a login and domain expertise to interpret. In the public
registry model, anyone with a browser sees a red anomaly alert with the
full documented approach history. Transparency operates as deterrence.

When China files for 200,000 paper satellites at the ITU, anyone can
check the GNS registry and see that zero of those catalog numbers have
active breadcrumb chains. The paper satellite problem becomes visually
self-evident. When debris from an ASAT test threatens the International
Space Station, the public registry shows the debris field's provenance,
trust scores (zero compliance, zero operator), and historical chain ---
providing accountability that currently exists only in classified
military databases.

This public accountability function creates a constituency of
researchers, journalists, policy analysts, and civil society
organizations who depend on the registry and advocate for its continued
operation --- exactly the network effect that sustains ICANN, IETF, and
similar internet infrastructure organizations.

**8.3 What Is Free vs. What Is Paid**

The public registry provides trust scores, ground tracks on a world map,
anomaly alerts, breadcrumb chain summaries, operator identification,
orbital parameters, and the Trajectory Badge tier for every tracked
object. This is sufficient for journalists, researchers, governments,
space enthusiasts, and the general public. It is the equivalent of
looking up a domain's WHOIS record.

The paid API tier, operated commercially by Globe Crumbs Inc. (the
for-profit entity within the GNS dual-entity structure), provides depth
behind the scores: raw signed breadcrumb data with full cryptographic
evidence chains, historical trust score trends over months and years,
parametric trigger data formatted for insurance contracts, fleet-level
analytics across constellations, multi-source corroboration metrics,
real-time webhook alerts for trust score changes and anomaly detection,
and CCSDS-compatible formatted output for integration with existing
space ground systems.

An insurance broker does not need to understand Ed25519 or SGP4. They
need a dashboard that says: this satellite has maintained ±0.05°
station-keeping compliance for 1,247 consecutive days, verified by
independent observation chains, confidence 94%. That analytical product
is what they pay for. The public registry gives them confidence the
underlying system is legitimate and transparent, which is why they trust
it over an operator's self-reported telemetry.

**9. Competitive Positioning and Defensibility**

**9.1 Existing Approaches**

Several initiatives address aspects of space object identity. ELROI (Los
Alamos National Laboratory) is an optical beacon demonstrated in 2018
but not widely deployed. DogTag (NearSpace Launch) is an RF
identification beacon on over 300 OneWeb satellites. BESTA (MITRE
Corporation) is a proposed permissioned blockchain for space traffic
awareness. Photometric and RF fingerprinting identify satellites through
physical characteristics. Each approach solves a subset of the identity
problem. TrIP provides the integrating framework: a cryptographic
identity layer that incorporates optical, RF, and behavioral data into a
unified trust model.

**9.2 Why SSA Providers Cannot Replicate This**

If Slingshot Aerospace, LeoLabs, or any SSA company builds their own
signing system, it is proprietary to their ecosystem. Their signed data
is trusted only within their own customer base. A LeoLabs-signed
ephemeris and a Slingshot-signed ephemeris cannot cross-validate each
other because there is no common identity layer. GNS is the common
layer. If the public registry becomes the reference that insurance
brokers check, then SSA providers actually want their observations
registered in GNS because it increases the value of their own data. They
become contributors to the ecosystem rather than competitors within it.

**9.3 Moat Components**

Three elements provide defensibility that no single competitor can
assemble simultaneously. First, the provisional patent (#63/948,788) and
the forthcoming second provisional protect the specific
Proof-of-Trajectory mechanism and its orbital application --- the method
of building identity through cryptographically signed, hash-chained
location breadcrumbs with trust scoring. Second, the IETF
standardization track (draft-ayerbe-trip-protocol-00) positions TrIP as
an open protocol rather than a proprietary technology, creating a
standards moat: companies that implement TrIP are implementing the GNS
Foundation's specification, regardless of whether they interact with GNS
directly. Third, the foundation governance structure provides the
neutrality that a for-profit company cannot offer. Insurance brokers,
operators, and regulators need to trust that the identity registry is
not controlled by any single commercial interest --- the same trust
model that makes ICANN credible.

**9.4 Bidirectional Value: Satellites Enhancing Terrestrial GNS**

The relationship between Orbital TrIP and terrestrial GNS is
bidirectional. Satellite infrastructure enhances GNS on Earth through
authenticated GNSS signals (Galileo's OSNMA became operational in July
2025), LEO PNT constellations providing Proof-of-Position verification
(Xona Space Systems, TrustPoint), and LEO mesh networking for GNS
breadcrumb relay in GPS-denied environments. GNS becomes the identity
layer that unifies terrestrial and orbital positioning, navigation, and
timing.

**10. Roadmap**

The roadmap is structured in three phases that build the public registry
first, scale it to critical mass, then layer commercial services on top.

**Phase 1: Enhanced Demo and Outreach (Now -- Q2 2026)**

  ----------------------------------- -----------------------------------
  **Milestone**                       **Deliverable**

  Live data refresh                   Replace embedded TLE data with
                                      continuous CelesTrak API ingestion
                                      (3-hour cadence), automatic Ed25519
                                      re-signing, and persistent chain
                                      storage

  Story satellites                    Add 3--4 satellites with compelling
                                      narratives: a recently deorbited
                                      satellite (end-of-life tracking), a
                                      satellite that experienced a known
                                      anomaly, a Starlink that performed
                                      documented collision avoidance

  Full catalog expansion              Scale from 16 demonstration
                                      satellites to 100+ curated objects
                                      covering all orbital regimes and
                                      operator types

  Second provisional patent           File US provisional covering
                                      orbital TrIP claims: orbital
                                      breadcrumbs, parametric insurance
                                      triggers, spectrum compliance
                                      verification

  Y Combinator application            Submit with live demo link, white
                                      paper, and patent filings as
                                      supporting material

  TraCSS Pathfinder application       Apply to the TraCSS Consolidated
                                      Pathfinder program as an
                                      authenticated data provider
  ----------------------------------- -----------------------------------

**Phase 2: Public Registry at Scale (Q3 -- Q4 2026)**

  ----------------------------------- -----------------------------------
  **Milestone**                       **Deliverable**

  Full CelesTrak catalog              Scale the public registry to all
                                      45,000+ tracked objects with
                                      automatic chain generation, trust
                                      scoring, and anomaly detection

  Multi-source attestation            Integrate Space-Track.org catalog
                                      data and ITU SpaceExplorer filings
                                      for cross-reference and compliance
                                      checking

  Public awareness                    Position the registry as a global
                                      utility that journalists,
                                      researchers, and policy analysts
                                      cite when covering orbital events

  Conference presentation             Present at IAC 2026 or AMOS
                                      Conference (premier space domain
                                      awareness venue)

  Non-provisional patent              Consolidate terrestrial and orbital
                                      provisional patents into single
                                      non-provisional application

  CubeSat identity module spec        Hardware specification for
                                      TrIP-enabled identity beacon
                                      compatible with CubeSat form
                                      factors
  ----------------------------------- -----------------------------------

**Phase 3: Commercial API and Insurance Pilot (Q1 -- Q2 2027)**

  ----------------------------------- -----------------------------------
  **Milestone**                       **Deliverable**

  Paid API tier launch                Authenticated REST/GraphQL
                                      endpoints delivering raw breadcrumb
                                      data, historical trends, parametric
                                      triggers, fleet analytics, and
                                      webhook alerts

  Insurance broker pilot              Deliver TrIP-verified satellite
                                      behavioral data to one insurance
                                      broker (Aon, Marsh, or Gallagher)
                                      with 90-day free trial

  IETF extension draft                Submit Orbital TrIP extension as
                                      companion draft to TrIP protocol
                                      specification

  Revenue model validation            Establish subscription pricing:
                                      \$500/month for 50 satellites,
                                      \$2,000/month for 500, enterprise
                                      pricing for full catalog

  SSA provider attestation            Enable SSA companies to register
                                      their observations in the GNS
                                      registry, increasing corroboration
                                      scores and their own data value
  ----------------------------------- -----------------------------------

**11. Conclusion**

The satellite industry is experiencing a collision between exponential
growth and primitive identity infrastructure. Twelve thousand active
satellites identified by sequential integers, voluntary data sharing
coordinated by email, and an insurance market built on unverifiable
telemetry --- this is the status quo.

Orbital TrIP offers a fundamentally different approach: identity
anchored to cryptographically verified physical trajectory, where trust
accumulates through consistent behavior over time. The public registry
model ensures that this identity layer is transparent, neutral, and
universally accessible --- the ICANN of geospatial moving machines. The
commercial API layer captures value by delivering the analytical depth
that insurance brokers, regulators, and operators need to make informed
decisions.

The protocol's domain-agnostic design means that the same Ed25519 key,
the same hash-chained breadcrumb structure, and the same trust scoring
model that proves a person walked through Rome can prove a satellite
maintained its geostationary slot for a decade. The GNS Foundation
governs the protocol. Globe Crumbs Inc. operates the commercial
services. The public registry creates legitimacy and demand. The paid
API captures revenue.

In orbit, you are your trajectory. Orbital TrIP makes that tautology
cryptographically verifiable.

**References**

**\[1\]** Ayerbe Posada, C. \"TRIP: Trajectory-based Recognition of
Identity Proof.\" IETF Internet-Draft draft-ayerbe-trip-protocol-00,
February 2026.

**\[2\]** U.S. Patent Application No. 63/948,788. \"Geospatial Naming
System (GNS): Proof-of-Trajectory Method for Decentralized Identity
Verification.\" Filed December 26, 2025.

**\[3\]** CCSDS 502.0-B-3. \"Orbit Data Messages.\" Consultative
Committee for Space Data Systems, November 2009.

**\[4\]** CCSDS 350.9-G2. \"CCSDS Cryptographic Algorithms.\"
Consultative Committee for Space Data Systems.

**\[5\]** Kelso, T.S. \"Satellite Orbital Conjunction Reports Assessing
Threatening Encounters in Space (SOCRATES).\" CelesTrak, 2004--present.

**\[6\]** Ramirez-Atencia, C. et al. \"Blockchain Enabled Space Traffic
Awareness (BESTA).\" AMOS Conference, 2019.

**\[7\]** Robertson, M.E. and Hightower, M.M. \"ELROI: A License Plate
for Your Satellite.\" Sandia National Laboratories, SAND2017-12721,
2018.

**\[8\]** U.S. Office of Space Commerce. \"Traffic Coordination System
for Space (TraCSS).\" 2024--present.

**\[9\]** International Telecommunication Union. \"Radio Regulations,
Articles 9 and 11.\" ITU, Geneva.

**\[10\]** Slingshot Aerospace. \"State of Space Safety Report.\" 2024.

**\[11\]** Orbital TrIP Live Demo.
https://orbital-trip-production.up.railway.app. February 2026.
