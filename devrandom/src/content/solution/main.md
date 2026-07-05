---
title: "One substrate, four layers"
subtitle: "A runtime where identity, memory, and messaging are load-bearing — not bolted on. Built in the open, in Rust."
steps:
  - title: "Identity — cesr"
    description: "KERI/CESR primitives in Rust: self-certifying identifiers with rotatable keys, delegation, and revocation. Published on crates.io as cesr-rs — fuzzed, no_std/WASM-capable, byte-for-byte parity with the reference implementation."
  - title: "Memory — nexus"
    description: "A strongly-typed CQRS / event-sourcing kernel. Every state change is an ordered, replayable fact — an audit trail by construction, not by promise."
  - title: "Runtime — bombay"
    description: "A Zenoh-native actor runtime: supervised, location-transparent actors that mesh peer-to-peer across laptops, phones, servers, and devices — with or without internet."
  - title: "Platform — agency"
    description: "Agents and users as equal cryptographic principals: delegated authority, capability grants, signed tool actions, and a kill switch that works mid-task."
features:
  - title: "Signed & replayable"
    description: "Every action lands in a tamper-evident event log, signed by the actor that took it."
    benefit: "Forensics becomes replay, not archaeology."
  - title: "Revocable — live"
    description: "Rotate a key or revoke a delegation, and the agent's next action fails verification. Mid-task."
    benefit: "A kill switch with cryptographic finality."
  - title: "Your keys, your agents"
    description: "Identity is self-certifying and portable. No vendor account, no platform tenancy, no lock-in."
    benefit: "Switch models, clouds, or vendors without your agents losing who they are."
  - title: "Offline is a feature"
    description: "Peer-to-peer mesh over Zenoh: your agents keep coordinating on the local network with the internet unplugged."
    benefit: "Sovereignty that survives airplane mode."
---

Four layers, one property preserved end to end: everything that acts has an identity, everything that happens leaves a verifiable fact, and everything granted can be revoked.
