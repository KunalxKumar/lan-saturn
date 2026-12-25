# LAN Saturn — v1 Prototype (Superseded)

> **Notice:** This repository holds the **v1 prototype** of LAN Saturn and has been superseded by [**KunalxKumar/lan-saturn-2**](https://github.com/KunalxKumar/lan-saturn-2).
>
> Please use **`lan-saturn-2`** for the active codebase, Windows installer, shadcn/ui + React Bits interface, and updated cryptographic test suite.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB)
![React](https://img.shields.io/badge/React-18-61DAFB)
![Status](https://img.shields.io/badge/Status-Superseded%20by%20v2-amber)
![License](https://img.shields.io/badge/License-MIT-green)

---

## What Was Built in v1

- Local-network P2P peer discovery over UDP (`lan-saturn` protocol, port `5001`) with persistent device UUIDs.
- Python/Flask + Socket.IO backend (`run.py`, `app/`) with byte-range HTTP file transfers and loopback administration controls.
- Client-side message encryption using `libsodium` (`XChaCha20-Poly1305` AEAD + `Argon2id` key derivation).

## Where to Go Next

- **Active Flagship Repo:** [github.com/KunalxKumar/lan-saturn-2](https://github.com/KunalxKumar/lan-saturn-2)
- **Applied Cryptography Lab (PBL):** [github.com/KunalxKumar/lan-saturn-lab-pbl](https://github.com/KunalxKumar/lan-saturn-lab-pbl)
