# Ultimate 0.1nm Phone Processor — chip layout generator

A small Python design that sketches a **0.1 nm-class phone processor chip layout**:

1. Calculates lithography scaling numbers for 1 nm → 0.1 nm nodes
   using the Rayleigh formula `CD = k1 * λ / NA`.
2. Draws a simple chip layout (power rails, PMOS/NMOS layers, gate lines)
   and writes it as a **GDSII** mask file with `gdstk`.
3. Saves a preview image of the layout.

## Files

| File | What it is |
| --- | --- |
| `design.py` | The design script (all the logic) |
| `requirements.txt` | Python packages needed (`gdstk`, `matplotlib`) |
| `ultimate_01nm_chip.gds` | Generated GDSII layout file |
| `chip_layout_preview.png` | Generated preview of the layout |

## Run it

```bash
pip install -r requirements.txt
python3 design.py
```

The script prints a scaling table for four lithography options and writes
`ultimate_01nm_chip.gds` and `chip_layout_preview.png` in the current folder.

Example output:

```
• Standard EUV (0.33 NA): फिजिकल साइज = 12.27 nm | प्रभावी नोड = 3.07 nm
• High-NA EUV (0.55 NA): फिजिकल साइज = 6.87 nm | प्रभावी नोड = 1.37 nm
• High-NA + Multi-Patterning (1nm): फिजिकल साइज = 3.44 nm | प्रभावी नोड = 0.98 nm
• Future BEUV + Hyper-NA + 2D CFET (0.1nm): फिजिकल साइज = 1.07 nm | प्रभावी नोड = 0.11 nm
```

## Important note

This is a **conceptual / educational illustration**, not a manufacturable chip.
As of 2026 the leading-edge processes are 2 nm-class (TSMC N2, Samsung SF2,
Intel 18A); no 0.1 nm process exists. The scaling numbers come from the simple
Rayleigh formula and the layout is a toy rectangle sketch — a real chip needs
design rules, standard cells, DRC and many more layers.

## हिंदी में

यह एक छोटा Python डिज़ाइन है जो **0.1 nm क्लास फ़ोन प्रोसेसर चिप** का
लेआउट स्केच बनाता है:

1. 1 nm से 0.1 nm तक लिथोग्राफी स्केलिंग का हिसाब (`CD = k1 * λ / NA`)।
2. `gdstk` से चिप लेआउट (पावर रेल, PMOS/NMOS लेयर, गेट लाइन) बनाकर
   **GDSII** फ़ाइल `ultimate_01nm_chip.gds` में सेव करता है।
3. लेआउट का प्रीव्यू `chip_layout_preview.png` में सेव करता है।

चलाने के लिए:

```bash
pip install -r requirements.txt
python3 design.py
```

**ध्यान दें:** यह सिर्फ़ एक कॉन्सेप्ट / पढ़ाई के लिए डिज़ाइन है, असली
बनने वाली चिप नहीं। 2026 में सबसे आगे की प्रोसेस 2 nm क्लास है
(TSMC N2, Samsung SF2, Intel 18A); 0.1 nm प्रोसेस नहीं होता।

## License

MIT — see [LICENSE](LICENSE).
