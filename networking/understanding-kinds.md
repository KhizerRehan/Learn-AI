# Understanding "Kinds" in Containerlab

Reference: https://containerlab.dev/manual/kinds/

## First, the big picture (concept)

A real router/switch is made of **two parts**:

1. **Hardware** — the physical box, ports, and special forwarding chips (ASICs).
2. **Software** — the Network Operating System (NOS) that is the "brain"
   (e.g. Cisco IOS-XR, Nokia SR Linux, Juniper Junos).

**Containerlab runs the software part (the NOS) inside a container.**

That means:

- The **CLI commands, config syntax, and protocols (BGP, OSPF, etc.) are the
  same** as the real physical device.
- What is **missing** is only the special physical hardware (the high-speed
  forwarding chips and real physical ports).

So the configuration you write in containerlab is the **same configuration**
you would type on the real hardware. That's why engineers trust it for learning
and testing.

## What is a "kind"?

A **kind** = the **"type" of a node**, which tells containerlab **how to start
that specific vendor's software**.

Why is this needed? Starting a plain Linux container is simple, but each vendor
NOS boots very differently — different startup commands, mounted files, system
permissions, and boot sequences. Instead of memorizing all those vendor-specific
details, you just write one word: the **kind**.

```yaml
topology:
  nodes:
    node1:
      kind: nokia_srlinux # tells clab HOW to boot Nokia SR Linux
      image: ghcr.io/nokia/srlinux
    node2:
      kind: arista_ceos # tells clab HOW to boot Arista cEOS
      image: ceos:4.32.0F
  links:
    - endpoints: ["node1:e1-1", "node2:eth1"] # virtual cable between them
```

Change `kind: nokia_srlinux` to `kind: arista_ceos` and containerlab handles a
completely different launch process for you, automatically.

## Common misunderstandings (cleared up)

| Question                                                 | Answer                                                                                   |
| -------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Is a "kind" a company-specific network policy?           | **No.** A kind is the device's vendor/OS type + how to launch it. Not a policy.          |
| Are policies (BGP, ACLs) part of the kind?               | **No.** You configure those *inside* the node after it boots. They are separate.         |
| Is the Cisco software here the same as in real hardware? | **Yes.** It is the same NOS (or its official virtual edition); config & behavior match.  |
| Can I mix different vendors in one lab?                  | **Yes.** Nokia + Cisco + Juniper can run together and be wired up (interop testing).     |

## Mental model

| Concept          | What it really is                              | Analogy                  |
| ---------------- | ---------------------------------------------- | ------------------------ |
| **Containerlab** | The tool that builds & wires the lab           | The stage + cables       |
| **Node**         | One device in your lab                         | One actor                |
| **Kind**         | Which vendor OS the node runs + how to boot it | The actor's role/costume |
| **Image**        | The actual software file (the NOS)             | The actor's script       |
| **Links**        | Virtual cables between nodes                   | The wiring between them  |
| **Your config**  | BGP/OSPF/ACL/policies you type in              | The actor's performance  |

## Container kinds vs VM kinds

In the official kinds table, each kind is marked as either `container` or `VM`:

- **container** — the NOS ships as a native container. Starts fastest, uses
  least resources (e.g. `nokia_srlinux`, `arista_ceos`, `cisco_xrd`).
- **VM** — the NOS only exists as a virtual machine, so containerlab wraps the
  VM inside a container using **vrnetlab** (e.g. `juniper_vmx`,
  `cisco_xrv9k`, `nokia_sros`). These are heavier and need more CPU/RAM.

## A few popular kinds

| Vendor / Project | Kind name        | Type      |
| ---------------- | ---------------- | --------- |
| Nokia SR Linux   | `nokia_srlinux`  | container |
| Arista cEOS      | `arista_ceos`    | container |
| Cisco XRd        | `cisco_xrd`      | container |
| Juniper cRPD     | `juniper_crpd`   | container |
| SONiC (VS)       | `sonic-vs`       | container |
| Juniper vMX      | `juniper_vmx`    | VM        |
| Cisco XRv9k      | `cisco_xrv9k`    | VM        |
| Nokia SR OS      | `nokia_sros`     | VM        |
| Plain Linux      | `linux`          | container |

## One-line takeaway

> A **kind** tells containerlab *what type of device* a node is and *how to boot
> that vendor's real network OS* — so you can mix many vendors in one lab and
> configure them exactly like the physical hardware.
