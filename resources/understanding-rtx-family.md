# Understanding the NVIDIA RTX Family

A beginner-friendly guide to reading RTX GPU names and choosing the right card for running LLMs.

---

## What "RTX" Means

RTX is NVIDIA's brand name for graphics cards that support **ray tracing** (RTX = "Ray Tracing"). It replaced the older "GTX" line starting in 2018.

For running LLMs, the ray tracing itself doesn't matter much. What matters is that RTX cards have:

- **CUDA cores** — general parallel compute units
- **Tensor cores** — specialized units for AI/matrix math
- **VRAM** — video memory (the single most important spec for LLMs)

---

## How to Read the Name

Take a name like **RTX 4070 Ti Super** and split it into pieces:

```
RTX   40    70    Ti Super
 │     │     │      │
 │     │     │      └── "enhanced" variant (faster than base)
 │     │     └───────── tier (power level within its generation)
 │     └─────────────── generation / series
 └───────────────────── the brand (ray-tracing capable)
```

So "RTX 4070 Ti Super" reads as: *4th generation, mid-range tier, enhanced version.*

---

## The First Two Digits = Generation

How new the card is:

| Series | Year | Architecture | Example Cards |
|--------|------|--------------|---------------|
| RTX 20 | 2018 | Turing | 2060, 2070, 2080 |
| RTX 30 | 2020 | Ampere | 3060, 3070, 3080, 3090 |
| RTX 40 | 2022 | Ada Lovelace | 4060, 4070, 4080, 4090 |
| RTX 50 | 2025 | Blackwell | 5060, 5070, 5080, 5090 |

Newer generations are more power-efficient and faster per watt.

---

## The Last Two Digits = Tier

How powerful the card is within its generation:

| Tier | Level | Description |
|------|-------|-------------|
| **60** | Entry / Budget | Cheapest, good for small models |
| **70** | Mid-range | The sweet spot for most people |
| **80** | High-end | Powerful, more expensive |
| **90** | Flagship | Most powerful, most VRAM |

---

## Suffixes

Just enhanced versions of the base card:

- **Ti** — a boosted version (e.g., 4070 Ti is faster than a plain 4070)
- **Super** — a mid-cycle refresh, also faster than the base card

Ordering example, slowest to fastest:
`4070` → `4070 Super` → `4070 Ti` → `4070 Ti Super`

---

## The Key Trick for LLMs

> **A higher tier in an OLD generation can beat a lower tier in a NEW generation.**

For **gaming**, newer + higher number is usually better.

For **running LLMs**, the single most important spec is **VRAM**, because the entire model must fit into it. This is why a 5-year-old **RTX 3090 (24GB)** is still recommended for AI over a newer **RTX 4070 (12GB)** — the older flagship simply has more memory.

---

## VRAM → Model Size Guide

| VRAM | What You Can Run |
|------|------------------|
| **8GB** | Small 7B models only |
| **12GB** | 7B comfortably, 13B tight |
| **16GB** | 13B comfortably |
| **24GB** | 30B models, or 70B quantized |

---

## Your Mental Model for Any RTX Card

When you see any RTX card, ask these three questions **in this order** for LLM use:

1. **How much VRAM?** → decides which models you can run at all
2. **What tier?** (60/70/80/90) → rough power level
3. **What generation?** → newer = more efficient, but matters less than VRAM

---

## A Note on Professional Cards

There's a separate professional line (RTX A-series, RTX 6000, etc.) aimed at workstations and data centers. These are much more expensive and not what a hobbyist would buy — you can safely ignore them for now.

---

## Quick Reference Summary

| If you want... | Look for... |
|----------------|-------------|
| Cheapest entry point | RTX 3060 12GB (used) |
| Best value for AI | RTX 3090 24GB (used) |
| New budget card | RTX 4060 Ti 16GB |
| Latest generation budget | RTX 5060 Ti 16GB |

**Golden rule:** For LLMs, prioritize **VRAM** over everything else.
