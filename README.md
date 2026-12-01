# PSX PAL Database: PAL PlayStation release variants

Version 2026.12 (2026-12-01). One row per physical PAL PlayStation 1 release variant: the same game in a different pressing, case, hologram, country, barcode or label programme.

- **5,644** variants of **1,466** games, **2,599** distinct SCES/SLES codes
- **4,567** variants with a recorded EAN barcode
- **4,543** fully described variants; **620** are placeholders still waiting for details
- Browse the same data, with photographs: https://www.psxpaldb.com/

DOI: see the Zenodo record for this dataset.

## Files

| File | What it is |
|---|---|
| `psxpal_variants.csv` | The dataset (UTF-8, comma separated, one header row) |
| `COLUMNS.md` | What every column means |
| `CITATION.cff` | Machine-readable citation |
| `SHA256SUMS` | Checksums of the files in this release |
| `LICENSE.txt` | Creative Commons Attribution 4.0 International legal code |

## Licence and attribution

This dataset is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may copy, share and adapt it, including commercially, as long as you give credit and link to the licence and to https://www.psxpaldb.com/dataset/.

Suggested credit:

> PSX PAL Database (2026). *PSX PAL Database: PAL PlayStation release variants*, version 2026.12 [Data set]. https://www.psxpaldb.com/dataset/

The licence covers this dataset: the research and the compilation. It does **not** cover the photographs on https://www.psxpaldb.com/, which are not part of this release, nor any trademarks or game names, which belong to their owners. This project is not affiliated with Sony Interactive Entertainment.

## Reading the data

- **A blank cell means "not yet recorded", not "none".** The only confirmed negatives are `no_ean = true` (the release has no barcode) and the value `No Hologram`.
- Multi-value cells (publishers, languages, countries, ...) are joined with ` | `.
- Open the CSV as text if you use a spreadsheet: EANs keep their leading zeros only as text.
- `slug` is not unique. Releases without full details share a `<serial>_pending` slug.
- Release dates are deliberately not included. They are compiled by other projects and are not this project's research; use the serial number to join the dataset to a source of dates.

## Sources and thanks

The physical details (case, hologram, stickers, paperwork, release type, disc details, countries) are original research by this project and its contributors, recorded from the releases and photographs of them. EAN barcodes are transcribed and verified by hand from images of the case barcodes, including collectors' photographs and online listings. Titles, serial numbers, languages, publishers and developers began from public community compilations and are corrected against photographs of the releases when they disagree. With thanks to:

- [Redump](http://redump.org/) and [GameDB-PSX](https://github.com/niemasd/GameDB-PSX)
- [PlayStation Datacenter](https://psxdatacenter.com/)
- [GameFAQs](https://gamefaqs.gamespot.com/ps/), [Lost Releases](https://crimson-ceremony.net/lostreleases/), [SCPH by Maru Chang](https://maru-chang.com/hard/scph/index.php/all/english/), [PriceCharting](https://www.pricecharting.com/console/pal-playstation), eBay listings on [ebay.co.uk](https://www.ebay.co.uk/), ebay.de, ebay.fr, ebay.es, ebay.it and ebay.nl, [EAN-Search](https://www.ean-search.org/), [the Internet Archive](https://archive.org/) and the former Sony Index
- Every collector who sent in photos and release details: see https://www.psxpaldb.com/contributors/

## Corrections and contact

Spotted a mistake? Use the **Submit data for this release** button on the variant's page (https://www.psxpaldb.com/), or email jasper@psxpaldb.com. Corrections ship in the next version; published versions never change. See `CHANGELOG.md`.
