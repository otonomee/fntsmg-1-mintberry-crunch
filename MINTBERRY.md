# Mintberry Crunch

Personal build of FNTSMG-1 0.11 for the M-VAVE FM-1.

- Boot voltage fix: raises VDC14 to 7 (1.60 V) and SYSVDD to 15 (1.38 V) at `fm1_cstart()` (fixes crashes on units that misread flash/SRAM at bootloader voltage).
- English is the default language; old saved Spanish setting is ignored once.
- Mintberry palette: deep berry background, gentle mint text, cool steel secondary, vintage lavender lines, grape soda accent, turquoise highlights.

Version string: `FNTSMG-1 0.11-mintberry-crunch`

Install: `python3 vendor/Felucca/tools/fm1_install.py --port Hortator --yes fntsmg-1-0.11-mintberry-crunch.fwsc`
