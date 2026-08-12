# What is Containerlab? (Simple Explanation)

Website: https://containerlab.dev/

## What is a "lab" here?

A **lab** is a **practice/test network you build on your own computer** — fake
routers and switches wired together — instead of buying real, expensive
networking hardware.

**Containerlab** is the tool that builds this fake network for you using
**containers** (lightweight virtual machines, powered by Docker).

## A real-world analogy

Want to learn to drive or test a new car part? You have two options:

- Buy a real car, real road, real fuel = **expensive, slow, risky**.
- Use a **driving simulator** = cheap, instant, safe, repeatable.

Containerlab is the **driving simulator for computer networks**. Real network
gear (Cisco, Juniper, Nokia routers) costs thousands of dollars. Containerlab
lets you run software versions of them on your laptop for free.

## How it works (3 steps)

1. You write a small text file describing your network:
   _"I want 2 routers, connect router A to router B."_
2. You run one command: `containerlab deploy`.
3. Containerlab instantly builds that network so you can log in, configure, and
   test it.

When you're done, one command (`containerlab destroy`) removes it all. No mess,
nothing left behind.

## What are the benefits?

| Benefit                 | What it means for you                                                          |
| ----------------------- | ------------------------------------------------------------------------------ |
| **Saves money**         | No need to buy physical routers/switches (which cost thousands).               |
| **Fast**                | A full network is ready in seconds, not days of cabling.                       |
| **Safe to break**       | Experiment freely — if you crash it, just rebuild it instantly.                |
| **Repeatable**          | The network is saved as a text file, so anyone can recreate the exact setup.   |
| **Great for learning**  | Practice for certifications (Cisco CCNA, etc.) or learn how networks work.      |
| **Great for testing**   | Test network changes _before_ applying them to the real network.               |
| **Automatic testing**   | Runs in CI pipelines to check that network configs still work after a change.  |

## Who uses it?

- **Students** learning networking.
- **Network engineers** testing designs before going live.
- **Companies** validating changes safely and automatically.

## In one sentence

> Containerlab lets you build, test, and throw away realistic computer networks
> on your own machine — fast, free, and safe — instead of using expensive
> physical hardware.

## Common commands

| Command                | What it does                          |
| ---------------------- | ------------------------------------- |
| `containerlab deploy`  | Build and start the lab network.      |
| `containerlab destroy` | Tear down and remove the lab.         |
| `containerlab inspect` | Show running nodes and their details. |
| `containerlab graph`   | Draw a diagram of the topology.       |
| `containerlab save`    | Save the current configs.             |
