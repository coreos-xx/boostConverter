# boostConverter

A small 5 V → 12 V boost converter based on the Analog Devices **LT8364**, designed in KiCad 9.

- **Input:** 5 V on J3 (2-pin, 2.00 mm header, marked `+ -`), protected by a 2 A PPTC fuse (F1) and an LC input filter.
- **Output:** ≈12 V on J2 (2-pin, 2.00 mm header, marked `+ -`). The output is set by R1/R2: 1.6 V × (1 + 1 MΩ / 154 kΩ) ≈ 12.0 V. It is filtered through a ferrite bead (FB1).
- **Board:** 31.4 × 15 mm, 2 layers. All parts are SMD on the top side except the two headers.

## Files

| Path | What |
|---|---|
| `boostConverter.kicad_pro` / `.kicad_sch` / `.kicad_pcb` | KiCad project, schematic and PCB |
| `libs/` | LT8364 symbol, footprint and 3D model (from SnapEDA) |
| `libs/jlcpcb.pretty`, `libs/jlcpcb.3dshapes` | Footprints and 3D models for C6, D1, L1 and L2 (from EasyEDA/LCSC, via easyeda2kicad) |
| `jlcpcb/boostConverter_gerbers.zip` | Gerbers + drill files |
| `jlcpcb/boostConverter_bom.csv` | BOM with LCSC part numbers |
| `jlcpcb/boostConverter_cpl.csv` | Pick-and-place (SMD parts only) |
| `jlcpcb/make_jlcpcb.py` | Regenerates the three files above from the PCB |

## Ordering at JLCPCB

1. Upload `jlcpcb/boostConverter_gerbers.zip`.
2. Enable PCB Assembly (top side) and upload the BOM and CPL files.
3. Check the part rotations in the assembly preview.
4. Hand-solder the J2 and J3 headers after delivery. They are not in the BOM or CPL.

## Regenerating the fabrication files

After you change the PCB, save it in KiCad and run:

```sh
python3 jlcpcb/make_jlcpcb.py
```

This needs `kicad-cli` (KiCad 9). LCSC part numbers are set in the script.
