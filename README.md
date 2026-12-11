# 8T 4x4 SRAM (GPDK090, 90 nm)

Layout and verification of a 16-bit (4 words x 4 bits) SRAM macro using an
8-transistor bitcell with separate read and write ports, designed in
Cadence Virtuoso with Assura.

## Architecture
- 8T bitcell: 6T core + 2-transistor read stack (non-destructive read)
- 4x4 bitcell array
- Two 2-to-4 row decoders (write and read wordlines)
- 4 write column drivers (wr_col), 4 read columns with precharge (rd_col)

## Physical results
- Bitcell: 5.84 x 3.16 um
- Array: ~24.6 x 13.5 um
- Macro (sram_4x4): 40.69 x 20.35 um (~828 um^2)

## Verification
- DRC: clean (Assura)
- LVS: clean (sram_4x4 layout vs schematic)
- RCX: full RC extraction, ground VSS, 25 C, GPDK090 capgen data
- GDSII: sram_4x4.gds, XStream Out, 0 errors / 0 warnings
- Functional test: 4 words written and read back correctly post-layout

## Pre- vs post-layout simulation
| Metric | Pre-layout | Post-layout |
|---|---|---|
| Read delay (RE to DOUT) | 123 ps | 159 ps |
| DOUT high level | 999.9 mV | 999.94 mV |
| Fall time | 47.2 ps | 49.5 ps |
| Rise time | 52.3 ps | 54.46 ps |
| Peak supply current | 74.7 uA | 75.53 uA |
| Idle current | ~1.7 uA | 2.385 uA |
| Write energy / word | ~570 fJ | 603.7 fJ |
| Read energy / word | ~110 fJ | 133.1 fJ |

## Limitations
- GPDK090 is a generic educational PDK; no foundry signoff deck.
- ERC not run: no ERC rule set in the PDK package.
- No seal ring or pad frame.
- GDS contains no text labels (pin names not exported).
