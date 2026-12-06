---
layout: page
title: Network Schedule Documentation
permalink: /en/
---

{% include nav.html %}

# Network Schedule Documentation

This repository documents a network scheduling application using an evidence-based approach. Its public scope is limited to the logical network model, scheduling concepts, and verified technical context.

## Scope

The available description identifies a network model with nodes, switches, duplex links, configurable link speed and length, traffic volumes for device pairs, and a resulting time-slot schedule.

The source description mentions wormhole routing, SpaceWire, C++, Qt and Qt Creator. These references do not establish the exact scheduling algorithm or implementation details.

The physical test-bench configuration is confidential and is intentionally excluded from the public documentation. Physical diagrams, equipment inventories, and mappings between physical equipment and logical model elements are not created or reconstructed.

## Documentation

- [Project overview](../docs/overview/)
- [Evidence register](../docs/evidence/)
- [Network topology](../docs/architecture/topology/)
- [Packet transfer](../docs/networking/packet-transfer/)
- [Scheduling overview](../docs/scheduling/overview/)
- [Public documentation boundary for the physical test bench](../docs/architecture/test-bench/)
- [Verification checklist](../docs/verification/)

## Evidence labels

- **[РТО]** — directly stated in the technical description.
- **[Reconstruction]** — interpretation based on incomplete evidence.
- **[Educational example]** — illustrative values, not original project data.
- **[Requires verification]** — not confirmed by the available sources.

The public documentation describes the logical network model only. Confidential physical configuration details are out of scope and must not be inferred from indirect evidence. No buffer sizes, flow-control rules, arbitration policy, scheduling algorithm, or schedule export format are invented.
