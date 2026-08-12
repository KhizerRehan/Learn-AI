# From Spanning Tree to VXLAN — Why Data Center Networks Changed

This file maps a spoken explanation into a mental model. The story is really
**one question asked over 30 years**: *"How do we connect a lot of devices at
Layer 2 without creating loops — and without it falling apart at scale?"*

Every technology below is just a better answer to that same question.

## The core problem (start here)

A **Layer 2 network** (Ethernet) **floods**. When a switch doesn't know where a
device is, it sends the frame out **every** port. If you wire switches in a loop,
that flood goes around forever and multiplies → a **broadcast storm** that melts
the network.

Layer 2 has **no TTL** (no "hop limit") to kill looping frames, unlike Layer 3
(IP). So loops at Layer 2 are fatal. That single fact drives this entire story.

```mermaid
flowchart LR
    A[Layer 2 floods unknown traffic] --> B[A physical loop exists]
    B --> C[Frame circles forever<br/>no TTL to stop it]
    C --> D[Broadcast storm<br/>network dies]
    D --> E[We MUST prevent loops]
```

## The evolution (the whole timeline on one page)

```mermaid
flowchart TD
    STP["1. Spanning Tree (STP)<br/>One big broadcast domain<br/>Block links to kill loops"]
    VLAN["2. VLANs<br/>Slice one switch into many<br/>virtual networks"]
    PVST["3. Per-VLAN STP (PVST)<br/>A separate spanning tree<br/>inside each VLAN"]
    MSTP["4. MSTP<br/>Map many VLANs onto a few<br/>shared spanning-tree instances"]
    VXLAN["5. VXLAN + BGP EVPN (today)<br/>No real L2 anymore.<br/>L2 tunneled over L3, signaled by BGP"]

    STP --> VLAN --> PVST --> MSTP --> VXLAN

    STP -. "wastes links, slow" .-> Pain1[ ]
    MSTP -. "complex, still blocks links" .-> Pain2[ ]
    VXLAN -. "uses ALL links, scales to many sites" .-> Win[ ]

    style VXLAN fill:#1f6f3f,color:#fff
    style STP fill:#7a2e2e,color:#fff
```

### Stage 1 — Spanning Tree (STP)

- **Idea:** Let switches talk to each other, detect loops, and **shut off
  redundant links** until the network is a loop-free *tree*.
- **Win:** No more loops. You can have backup cables (they activate if a link
  dies).
- **Pain:** Those backup links sit **idle** (wasted money). Reconverging after a
  failure was **slow** (tens of seconds, originally). Everything was **one giant
  broadcast domain** — no isolation between teams/apps.

> Mental model: STP is a traffic cop that **closes roads** so cars can never
> drive in a circle. Safe, but half your roads are blocked.

### Stage 2 — VLANs (segmentation)

- **Idea:** Carve **one physical switch into many virtual switches**. Each VLAN
  is its own isolated broadcast domain.
- **Win:** Now Finance, Engineering, and Guests can share hardware but stay
  separated. Smaller broadcast domains = less flooding, more security.

> Mental model: VLANs are **floors in one building**. Same building (switch),
> but each floor is sealed off from the others.

### Stage 3 — Per-VLAN Spanning Tree (PVST)

- **Idea:** Run a **separate STP instance inside each VLAN**.
- **Win:** VLAN 10 can block a different link than VLAN 20. So you can manually
  **load-balance** — half your VLANs use cable A, half use cable B. No more
  fully-idle backup links.
- **Pain:** One spanning tree **per VLAN**. Have 1,000 VLANs? That's 1,000 trees
  for the switch CPU to compute and maintain. **Doesn't scale.**

### Stage 4 — MSTP (Multiple Spanning Tree)

- **Idea:** Stop making one tree per VLAN. Instead **group many VLANs into a few
  "instances,"** and run one spanning tree per *instance*.
- **Win:** Get the load-balancing of PVST without 1,000 trees. Map VLANs 1–500
  to Instance 1, 501–1000 to Instance 2, etc.
- **Pain:** **Complex** to design and operate. And it is *still spanning tree* —
  it still works by **blocking links**. You still aren't using all your bandwidth.

> Mental model: MSTP = **carpools**. Instead of every VLAN driving its own car
> (PVST), groups of VLANs share a few cars. Fewer cars to manage — but you're
> still on the same old road system that blocks lanes.

### Stage 5 — VXLAN + BGP EVPN (what we use today)

This is the big jump. **We stop relying on a real Layer 2 network entirely.**

- **Idea:** Wrap (encapsulate) Layer 2 Ethernet frames **inside Layer 3 (IP/UDP)
  packets**. This tunnel is **VXLAN**. The whole physical network underneath is
  pure routed Layer 3.
- Because the real network is **Layer 3, it has TTL** → looping packets die on
  their own → **spanning tree is no longer needed at all.**
- Every link is **active and load-balanced** (Layer 3 uses ECMP — equal-cost
  multipath). Nothing is blocked. You use 100% of your bandwidth.
- The "how do devices find each other" job (the flooding-and-learning that L2
  used to do) is now handled by **BGP** carrying a special route type called
  **EVPN**.
- It can **stretch across data centers** because it's just IP underneath — and IP
  goes anywhere.

```mermaid
flowchart LR
    subgraph DC["What a server sees"]
        S1[Server A<br/>thinks it's on a flat L2 LAN]
    end
    S1 --> VTEP1[Switch wraps the<br/>Ethernet frame in VXLAN]
    VTEP1 -->|"plain routed IP<br/>(L3, has TTL, ECMP)"| VTEP2[Remote switch<br/>unwraps VXLAN]
    VTEP2 --> S2[Server B<br/>also thinks it's on the same LAN]
    BGP[(BGP EVPN<br/>tells every switch<br/>who lives where)] -.signals.-> VTEP1
    BGP -.signals.-> VTEP2
```

> Mental model: VXLAN is a **shipping container on a highway**. The Ethernet
> frame is the cargo; it doesn't know or care about the roads. The IP network is
> the **highway system** that can reach any city (data center). **BGP EVPN is the
> logistics database** that tells every truck exactly which warehouse a package
> lives in — so there's no need to "shout and flood" to find anyone.

## Why BGP won (the side-story that matters)

The speaker made a key point: **BGP barely changed since the 1990s, yet runs
almost everything.** How?

Because BGP has **address families** — a built-in way to teach BGP to carry a
**new kind of information** without redesigning the protocol. Two BGP routers
just agree "we both speak address family X," and now they can exchange that new
data type.

- IPv4 routes? An address family.
- IPv6 routes? Another address family.
- **L2 MAC addresses for VXLAN (EVPN)?** Just another address family.

So when VXLAN needed a "control plane" (something to advertise who-lives-where),
nobody invented a new protocol — they **added an EVPN address family to BGP.**
BGP version 4 from the 90s is still the same protocol; it just keeps getting new
"plug-in" cargo types.

> Mental model: BGP is a **freight train**. The engine never changed. They just
> keep designing **new types of train cars** (address families) to haul whatever
> new cargo the industry invents.

In a VXLAN data center, all the switches (VTEPs) typically run a **full mesh of
iBGP** (every speaker peers with every other), exchanging EVPN routes so each one
learns every MAC/IP behind every other switch.

## The IPv6 / ISIS / OSPF aside (same lesson, different protocol)

The speaker compared two interior routing protocols to make the same point about
**designing for the future**:

| Protocol | Runs on... | What happened when IPv6 arrived |
| -------- | ---------- | ------------------------------- |
| **OSPF** | Runs **on IP itself** | Needed a **whole new version (OSPFv3)** to handle IPv6 |
| **IS-IS** | Runs **directly on Layer 2**, not on IP | Just **added IPv6 as new cargo** — no new protocol version needed |

**Why IS-IS had it easier:** IS-IS doesn't depend on IP at all. It's protocol-
agnostic, so it can carry IPv4, IPv6, or whatever — just by adding support for
the new address type. OSPF was *built on* IP, so a new IP version forced a new
OSPF.

> The lesson the speaker is driving home: **protocols that separate "the
> transport" from "the cargo" (an abstraction layer) survive for decades.** BGP
> (address families) and IS-IS (protocol-independent) both did this. That's why
> they outlasted everything.

## One-page summary table

| Era | Tech | How it stops loops | Uses all links? | Scales? |
| --- | ---- | ------------------ | --------------- | ------- |
| 1 | STP | Blocks redundant links | ❌ idle backups | small only |
| 2 | VLANs | (segmentation, not loop control) | — | adds isolation |
| 3 | PVST | One STP per VLAN | ⚠️ manual balance | ❌ too many trees |
| 4 | MSTP | One STP per VLAN-group | ⚠️ better | ⚠️ complex |
| 5 | **VXLAN+EVPN** | **No loops to fix — it's L3 (TTL)** | ✅ ECMP, all active | ✅ even across DCs |

## The three takeaways

1. **Everything here solves one problem:** Layer 2 loops, because L2 has no TTL.
2. **The modern answer is to stop using real Layer 2.** Tunnel L2 inside L3
   (VXLAN), let IP's TTL + ECMP do the work, and you never need spanning tree.
3. **BGP runs the show because it's extensible.** Address families let one 1990s
   protocol absorb IPv6, VXLAN/EVPN, and more — without ever being rewritten.

> **If you remember one sentence:** *Modern data centers fake a flat Layer 2
> network on top of a fully-routed Layer 3 fabric, using VXLAN to tunnel and BGP
> EVPN to signal — which kills spanning tree, uses every link, and stretches
> across sites.*
</content>
</invoke>
