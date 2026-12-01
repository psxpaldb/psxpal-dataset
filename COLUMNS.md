# Columns in `psxpal_variants.csv`

One row per variant. A blank cell means "not yet recorded" unless stated below. Multi-value cells use ` | ` as separator.

| Column | Meaning |
|---|---|
| `slug` | Identifier of the variant, as used in its web address. Not unique: variants without full details share a `<serial>_pending` slug |
| `url` | The variant's page on psxpaldb.com, with photographs |
| `serial` | SCES/SLES code printed on the case, e.g. `SCES-00001`. A bullet printed in a code is kept |
| `disk_suffix` | Marker that separates the discs of a multi-disc release, as stored (spacing is significant) |
| `disc_serial` | Code printed on the disc, only when it differs from the case code |
| `title` | Game title as stored in the database |
| `alt_title` | Title as displayed on the site |
| `release_type` | Pressing or label programme: `Original`, `Platinum`, `Value Series Black Label`, `Best Of Infogrames`, `Rental`, `EA Classics`, `Reprint`, ... |
| `case_type` | Case format, e.g. `Full Jewel PAL`, `Mini Jewel`, multi-disc, cardboard, rental |
| `hologram` | Hologram on the case: `No Hologram`, `Hologram A`, `Hologram B`, ... `No Hologram` is a confirmed value |
| `ean` | EAN-13 barcode as printed on the back of the case. Treat as text: leading zeros matter |
| `no_ean` | `true` when the release is confirmed to have no barcode (e.g. promos); `ean` is then blank |
| `number_of_disks` | Number of discs in this release |
| `disk_design` | Rental releases only: `Coloured`, `Mk1`, `Mk2` or `Other` |
| `publishers` | Publisher(s) printed on the release |
| `developers` | Developer(s) |
| `languages` | Languages of the release |
| `countries` | Countries the release was sold in |
| `case_stickers` | Stickers applied to the case |
| `loose_paperwork` | Loose paperwork and inserts found with the release |
| `tags` | Notable traits of the release |

Not included: release dates, photographs, contributor names, free-text notes and descriptions.
