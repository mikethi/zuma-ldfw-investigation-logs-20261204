# AoC / ACPM provider transport — supporting LDFW research

- Captured: 20261205T090707Z
- Source tree: android_kernel_google_zuma-16.0.0-sultan
- Runtime inventory: husky_native_runtime.zip
- Preserved trace: `aoc-acpm-provider-transport-20261205T090707Z.txt`
- Trace size: 347524 bytes
- Trace lines: 3045
- Trace SHA-256: `7edacac277d6c86fdb1e8cb67f6488bf0b9490faff32f7e3f71c5ef985c60d36`
- Collection: read-only source and runtime archive inspection

## Purpose

This trace records Android-side AoC and ACPM provider/transport
implementation as supporting context for the LDFW investigation.

The working LDFW interpretation is that its header fields describe
communication windows for RISC-V. This trace provides host-side
implementation evidence for comparison with that interpretation.

## Collected areas

1. AoC initialization, firmware entry points, and mailbox acquisition.
2. AoC IPC core.
3. AoC service signaling and mailbox operations.
4. ACPM IPC initialization, queue layout, IRQ handling, and doorbell API.
5. ACPM device-tree references.
6. Runtime ZIP inventory of aggregate providers and module metadata.

The runtime archive inventory includes `mailbox-wc.ko`,
`modules.dep`, and `modules.symbols` for the 6.1-husky module tree.

## Preliminary observations

- ACPM IPC source initializes queue metadata including front/base
  pointers and indirect-buffer sizing.
- ACPM probe maps interrupt and SRAM resources and obtains framework
  initialization data.
- ACPM probe requests a threaded IRQ.
- The source exports an ACPM doorbell operation.
- The runtime archive contains the Whitechapel mailbox module.

These are host-side implementation observations. They do not prove
that ACPM is the LDFW transport or that a particular LDFW transaction
uses the Whitechapel mailbox provider.

## Correlation targets

Compare the exact LDFW header windows and offsets against:

- AoC IPC shared-memory allocation and address translation.
- Mailbox channel acquisition, send, and receive paths.
- ACPM SRAM base and framework initialization offsets.
- Device-tree reg, memory-region, mailbox, and interrupt declarations.
- Runtime module dependency and symbol metadata.
- LDFW service-loop request/response buffer handling.

Keep binary observations, source-confirmed semantics, and hypotheses
separate. Preserve absolute LDFW file offsets and retain the first
32 header bytes in the overall header map while excluding them from
payload interpretation.

## Limits and reproducibility

The complete captured output is preserved in the adjacent text artifact.
Its SHA-256 and exact byte count are recorded above.

This is source and archive inspection only. It does not establish
physical-device boot behavior or a proven LDFW-to-ACPM call path.
