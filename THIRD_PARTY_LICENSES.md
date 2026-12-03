# Third-party licenses

## Vazirmatn font

- Project: Vazirmatn by the Vazirmatn Project Authors
- Source: https://github.com/rastikerdar/vazirmatn
- License: SIL Open Font License 1.1
- Files: `radreport/resources/fonts/Vazirmatn-Regular.ttf`, `Vazirmatn-Bold.ttf` (release v33.003) and
  `radreport/resources/fonts/OFL.txt`

The original OFL 1.1 license is included alongside the font.

## Inter font

- Project: Inter by The Inter Project Authors (Rasmus Andersson)
- Source: https://github.com/rsms/inter (release v4.1)
- License: SIL Open Font License 1.1
- Files: `radreport/resources/fonts/inter/Inter-Regular.ttf`, `Inter-SemiBold.ttf`, `Inter-Bold.ttf` and
  `radreport/resources/fonts/inter/LICENSE.txt`
- Used as an optional interface font (Settings → Report design → App font).

## Source Serif 4 font

- Project: Source Serif 4 by The Source Serif 4 Project Authors (Adobe), https://github.com/adobe-fonts/source-serif
- License: SIL Open Font License 1.1 (no Reserved Font Name), full text in
  `radreport/resources/fonts/source-serif/LICENSE.txt`
- File: `radreport/resources/fonts/source-serif/SourceSerif4-SemiBold.ttf`, made from the Google Fonts variable
  font (`SourceSerif4[opsz,wght].ttf`) as a static SemiBold instance (wght 600, opsz 20) with fontTools,
  named "Source Serif 4 SemiBold". Used for big headings only.

## Python packages included in the Windows program

| Package | License |
|---|---|
| PySide6 / Qt 6 | LGPL-3.0 (used as separate, replaceable libraries in the program folder) |
| pydicom | MIT |
| numpy | BSD-3-Clause (and compatible permissive licenses for bundled parts) |
| Pillow | MIT-CMU (HPND) |
| python-gdcm / GDCM | Apache-2.0 (wrapper), BSD-3-Clause (GDCM) |
| pylibjpeg | MIT |
| pylibjpeg-openjpeg / OpenJPEG | MIT / BSD-2-Clause |
| keyring | MIT |
| cryptography | Apache-2.0 or BSD-3-Clause |

GPL-only packages are deliberately not used (for example `pylibjpeg-libjpeg` is GPL-3.0).
The full license texts are available from each project's website and package metadata.
