# LDFW working notes and recovered investigation context

- Collected: 20261205T083622Z
- Source repository: `mikethi/linux-omamobile`
- Source branch: `omamobile`
- Previously identified source revision: `0a2c07a5a154d03581f206e527813db173c29903`
- Archived evidence repository revision: `a8f91e55e32781af3bbf5e6a7b5d01982157ea35`
- Algorithm source: `artifacts/home/mikethi/linux-omamobile/ALGORITHM.txt`
- Algorithm size: 6911 bytes
- Algorithm SHA-256: `9799c4e5b48ed4ad0b3c7a90a3f4fa6203dec5796e3f59109c17780ec1eab275`

## 1. Algorithm specification (verbatim)

The following section is copied directly from the archived ALGORITHM.txt.
No decoding rules or wording have been silently rewritten.

╔══════════════════════════════════════════════════════════════════════════════╗
║         FBPK v2  –  Pixel bootloader container  –  parse / extract          ║
╠══════════════════════════════════════════════════════════════════════════════╣
║                                                                              ║
║  CONTAINER HEADER  (0x68 bytes, offset 0x00)                                 ║
║  ┌──────────┬──────┬──────────────────────────────────────────────────────┐  ║
║  │ offset   │ size │ field                                                │  ║
║  ├──────────┼──────┼──────────────────────────────────────────────────────┤  ║
║  │ 0x00     │  4   │ magic        – ASCII "FBPK"                          │  ║
║  │ 0x04     │  4   │ version      – uint32 LE  (2 for this image)         │  ║
║  │ 0x08     │  4   │ entry_count  – uint32 LE  (112 for this image)       │  ║
║  │ 0x0C     │  4   │ (reserved / file-size hint)                          │  ║
║  │ 0x10     │ 16   │ platform     – null-padded ASCII  ("zuma")           │  ║
║  │ 0x20     │ 32   │ build_id     – null-padded ASCII  ("ripcurrent-…")   │  ║
║  │ 0x40     │ 40   │ (reserved zeros)                                     │  ║
║  └──────────┴──────┴──────────────────────────────────────────────────────┘  ║
║                                                                              ║
║  ENTRY TABLE  (entry_count × 0x68 bytes, starting at offset 0x68)           ║
║  Each entry record is 0x68 bytes:                                            ║
║  ┌──────────┬──────┬──────────────────────────────────────────────────────┐  ║
║  │ +0x00    │  4   │ flags / index  (uint32 LE)                           │  ║
║  │ +0x04    │  4   │ extra field    (uint32 LE, 0 in most entries)        │  ║
║  │ +0x08    │  4   │ type           (uint32 LE:                           │  ║
║  │          │      │   0 = raw / partition-table block                   │  ║
║  │          │      │   1 = firmware blob (ELF / flat binary)             │  ║
║  │          │      │   2 = UFS firmware update package)                  │  ║
║  │ +0x0C    │ 76   │ name           (null-terminated ASCII string)        │  ║
║  │ +0x58    │  8   │ data_offset    (uint64 LE – byte offset in file)     │  ║
║  │ +0x60    │  8   │ data_size      (uint64 LE – payload length in bytes) │  ║
║  └──────────┴──────┴──────────────────────────────────────────────────────┘  ║
║                                                                              ║
║  EXTRACTION ALGORITHM                                                        ║
║  1. Read 4-byte magic at offset 0 → must be "FBPK".                         ║
║  2. Read entry_count (uint32 LE) at offset 0x08.                            ║
║  3. Read platform (bytes 0x10-0x1F) and build_id (bytes 0x20-0x3F).         ║
║  4. For each entry i  in  range(entry_count):                                ║
║       a. entry_base = 0x68  +  i × 0x68                                     ║
║       b. name       = entry_base + 0x0C  (null-terminated string)           ║
║       c. data_offset= uint64 LE at entry_base + 0x58                        ║
║       d. data_size  = uint64 LE at entry_base + 0x60                        ║
║       e. if data_size > 0 and data_offset > 0:                              ║
║              output_file = <name>.bin                                        ║
║              write file[data_offset : data_offset + data_size]              ║
║                                                                              ║
║  PARTITION MAP (this specific build)                                         ║
║   ufs           – UFS device descriptor / partition-table metadata          ║
║   partition:0‒3 – raw GPT partition-table blocks (one per UFS namespace)    ║
║   bl1 / bl1_a/b – Boot ROM second-stage loader  (Samsung BL1)               ║
║   pbl / pbl_a/b – Primary Boot Loader                                        ║
║   bl2 / bl2_a/b – Secondary Boot Loader                                      ║
║   abl / abl_a/b – Android Bootloader  (fastboot / recovery entry)           ║
║   bl31          – ARM Trusted Firmware BL31  (EL3 runtime firmware)         ║
║   tzsw          – TrustZone secure-world image                               ║
║   gsa           – Google Security chip Application firmware                  ║
║   gsa_bl1       – GSA first-stage loader                                     ║
║   ldfw          – Late-dispatch firmware                                     ║
║   gcf / gcf_a/b – Google Compute Firmware                                    ║
║   ufsfwupdate   – UFS firmware update payload                                ║
║   dpm_a/b       – Dynamic Power Manager                                      ║
║   dram_train    – DRAM training blob                                         ║
║   blenv         – Bootloader environment / variables partition               ║
║   vbmeta_*      – Android Verified Boot metadata (AVB)                      ║
║   boot_a/b      – Android boot partition placeholder                         ║
║   (and more A/B slot mirrors of the above)                                   ║
╚══════════════════════════════════════════════════════════════════════════════╝

## 2. Previously established LDFW binary identity

The following values were recovered from the earlier investigation. They
describe the previously identified original artifact and should be rechecked
against the binary before any new binary-level conclusions are made.

| Property | Recorded value |
|---|---|
| File | `ldfw.bin` |
| Size | 2,392,064 bytes (`0x248000`) |
| Git blob SHA-1 | `96a81d3c6fa5e5e25195e498129c3662d7d091b3` |
| Source revision | `0a2c07a5a154d03581f206e527813db173c29903` |
| Magic | `LDFW` at absolute offset `0x400` |
| Candidate payload interval | `0x1000–0x247FFF` |

The recorded SHA-1 is the Git blob identity, not a substitute for a fresh
raw-file SHA-256 or a byte-for-byte verification of a recovered copy.

## 3. Absolute-offset header map

All offsets below are absolute file offsets. Preserve them when producing
future maps, dumps, comparisons, or decoded structures.

| Absolute offset | Previously observed contents / interpretation |
|---|---|
| `0x000–0x01F` | 32-byte outer header; retain in the complete map, exclude from payload interpretation |
| `0x400` | `LDFW` magic |
| `0x404` | `2` |
| `0x408` | `3` |
| `0x40C` | `0x247000` |
| `0x410` | `0x212` |
| `0x420–0x43F` | Distinct 32-byte nonzero field |
| `0x440–0x45F` | Separate 32-byte nonzero field |
| `0x460–0x47F` | Zero-filled region |
| `0x480–0x48F` | Separate field requiring investigation |

The recorded value at `0x40C` is `0x247000`, equal to the total file size
minus `0x1000`. The candidate payload interval previously identified was
`0x1000–0x247FFF`.

The value at `0x410` was recorded as `0x212`; comparable firmware examples
were reported as `0x210`. This difference is an investigation target, not
an established version field or semantic interpretation.

## 4. Working interpretation: RISC-V communication windows

The working hypothesis supplied during the investigation is that the
relevant LDFW header fields describe windows used for RISC-V communication.

Treat this as a hypothesis to validate against implementation and other
firmware artifacts. Do not assign undocumented subfields, addresses, sizes,
permissions, ownership, or protocol meanings based only on their byte
patterns.

Investigate the fields at `0x410`, `0x420`, `0x440`, and `0x480` independently.
Establish exact field boundaries and compare equivalent artifacts before
assigning meanings.

## 5. Container and payload interpretation constraints

- Treat outer FBPK extraction and inner LDFW parsing as separate operations.
- Do not conflate FBPK container metadata with LDFW-internal fields.
- Retain the first 32 bytes in the complete file/header map.
- Exclude those first 32 bytes from payload interpretation.
- Preserve absolute offsets; do not silently renumber offsets relative to
  an extracted buffer or payload.
- Validate the candidate payload interval against the exact algorithm and
  actual binary before treating it as definitive.
- Keep raw observations, algorithm-defined transformations, and inferred
  semantics clearly separated.

## 6. Implementation correlation targets

Previously identified implementation symbols and paths to correlate with
the binary and algorithm include:

- `ldfw_service_loop`
- `ldfw_get_mem_handle`
- `ldfw_send_response`
- `ldfw_get_ipc_addr`
- `ldfw_handle_port_ready`
- `GSA_AOC_START`
- `gsa_load_aoc_fw_image`
- `aoc_fw_callback`
- `_aoc_fw_commit`
- `dma_alloc_coherent`
- `dma_wmb`
- LWIS and AOC mailbox / IPC paths

These names are search and correlation targets, not proof that every
function directly parses the LDFW header or implements the hypothesized
RISC-V window protocol.

## 7. Required follow-up evidence

1. Reacquire `ldfw.bin` from the source revision and verify its Git blob
   identity and raw-file hash.
2. Reproduce the header map directly from the binary, preserving absolute
   offsets and recording exact bytes.
3. Apply the archived algorithm step by step and record input/output
   intervals, transformations, and validation checks.
4. Determine whether the fields at `0x420`, `0x440`, and `0x480` correspond
   to communication windows by tracing their consumers and producers.
5. Trace address acquisition, DMA allocation/mapping, cache ordering,
   mailbox/IPC dispatch, response handling, and firmware loading.
6. Compare equivalent firmware versions to explain the `0x212` versus
   `0x210` difference at `0x410`.
7. Label every conclusion as directly observed, algorithm-defined,
   source-confirmed, or still hypothetical.

## 8. Evidence limitations

This note consolidates prior investigation findings and the archived
algorithm specification. It does not claim that the binary has been
reacquired or revalidated in this run. It does not establish physical
device runtime behavior, successful firmware execution, or verified
RISC-V window semantics.
