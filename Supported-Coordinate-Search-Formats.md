
---

## Decimal Degrees

Example | Notes
--- | ---
`59.91273, 10.74609` | Comma-separated
`60.391263 5.322054` | Space-separated
`59.91273; 10.74609` | Semicolon-separated
`lat: 59.91273, lon: 10.74609` | With `lat:`/`lon:` prefixes
`60,135106, 10,618917` | European decimal commas (3+ digits)
`60,13, 10,61` | European decimal commas (short, space after separator)
`60,13,10,61` | European decimal commas, no spaces
`-45.5, -10.75` | Negative values (southern/western hemisphere)
`59.9494° N, 10.7564° E` | Degree symbol with N/E suffix
`45.5° S, 10.75° W` | Degree symbol with S/W suffix
`60° N, 10° E` | Degree symbol, integer, N/E suffix
`N 60°, E 10°` | Degree symbol with N/E prefix
`E 10.7564°, N 59.9494°` | Longitude-first with E prefix

> **Coordinate order:** without direction letters the first value is always treated as **latitude**.

---

## DMS – Degrees, Minutes, Seconds

Seconds may use `"`, `″`, `''` (two single quotes) or be omitted (treated as 0).
Degree and minute markers accept both ASCII (`° '`) and Unicode prime characters (`° ′ ″`).

> **Validity:** minutes and seconds must each be in `[0, 60)`. Values ≥ 60 return `null`.

### Direction after coordinates

Example | Notes
--- | ---
`59°54'45.8"N 10°44'45.9"E` | ASCII quotes, N/E suffix
`59° 54' 45.8" N, 10° 44' 45.9" E` | Spaces around markers
`59°54′45.8″N 10°44′45.9″E` | Unicode prime characters (′ ″)
`45°30'0"S 10°15'0"W` | Southern/western hemisphere
`60° 14' 18.306", 9° 55' 45.113"` | Quote after both second values
`60° 14' 18.306, 9° 55' 45.113"` | Quote on last coord only
`60°10'10,10°10'10` | No direction, no quotes on seconds

### Direction before coordinates

Example | Notes
--- | ---
`N 60° 5' 38'', E 10° 50' 10''` | Double-single-quote seconds
`S 45° 30' 0'', W 10° 15' 0''` | Southern/western hemisphere

---

## DM – Degrees, decimal Minutes

> **Minute validity:** minutes must be in `[0, 60)`. Values ≥ 60 return `null`.

### Direction after coordinates

Example | Notes
--- | ---
`60° 50.466' N, 04° 52.535' E` | Both N/E suffixes
`66°45.005 N, 13°08.050 Ø` | Norwegian Ø accepted
`58° 09.83' N, 06° 48.76'` | Only first direction specified
`45° 30.0' S, 10° 15.0'` | Southern hemisphere, one direction
`60°10.5',10°10.5'` | No direction

### Direction before coordinates

Example | Notes
--- | ---
`N 60° 44.077 E 011° 15.943` | Space-separated, no minute marker
`N 60° 44.077, E 011° 15.943` | Comma-separated

---

## UTM – Projected Coordinates

Default projection is **EPSG:25833 (UTM 33N)** unless overridden via fallback or explicit zone.

### No zone specified

Example | Notes
--- | ---
`598515 6643994` | Space-separated, defaults to UTM 33N
`598515, 6643994` | Comma-separated
`east: 598515, north: 6643994` | With `east:`/`north:` prefixes
`6643994 598515` | Auto-detect northing-first (first value > 1 000 000)

### Explicit zone prefix

Example | Notes
--- | ---
`33W 598515 6643994` | Zone + letter prefix
`35N 123456 6750000` | Zone 35 → EPSG:25835
`36W 123456 6750000` | Zone 36 → EPSG:25836
`32633 598515 6643994` | 5-digit WGS84 UTM EPSG (32632–32636)
`25833 598515 6643994` | 5-digit ETRS89 UTM EPSG (25832–25836)

Supported zone numbers via prefix: **32 – 36** (maps to EPSG:25832 – 25836).

### Direction letters (N/E)

Example | Notes
--- | ---
`6653873 N, 227047 E` | Northing first with N/E letters
`227047 E, 6653873 N` | Easting first (normal order, explicit)
`6653873.01 N, 227047.11 E` | Decimal values with N/E letters

### Fallback projection (via `fallbackProjection` parameter)

Pass a `ProjectionIdentifier` as the second argument to steer ambiguous pairs:

```ts
parseCoordinateInput('598515 6643994', 'EPSG:25832')   // → UTM 32N
parseCoordinateInput('1252344 8400055', 'EPSG:3857')   // → Web Mercator
```

---

## Explicit EPSG via `@`

Appending `@<code>` or `@EPSG:<code>` forces a specific projection. This path is evaluated **before** all other parsers.

Example | Notes
--- | ---
`425917 7730314@25833` | UTM 33N
`598515 6643994@25832` | UTM 32N
`123456 6750000@25835` | UTM 35N
`59.91273 10.74609@4326` | WGS84 decimal degrees
`163834.01 6663030.01@EPSG:25833` | Full `EPSG:` prefix
`242366.00,6736146.01@EPSG:25833` | European decimal in coords
`59.91273 10.74609@4258` | ETRS89 — normalised to EPSG:4326
`1197516 8399737@3857` | Web Mercator
`300000 6750000@23033` | ED50 UTM 33N
`300000 6750000@27394` | NGO 1948 zone 4
`59.5 10.5@4230` | ED50 geographic

**Supported EPSG codes via `@`:** `4326`, `4258`, `3857`, `4230`, `25832`–`25836`, `23031`–`23036`, `27391`–`27398`

> **EPSG:4258 normalisation:** ETRS89 (`@4258`) is silently mapped to `EPSG:4326`. The two datums differ by < 1 m, which is below display precision.
>
> **EPSG:4230 (ED50 geographic):** accepted and returned as-is. No datum shift is applied — coordinates are treated as a projected (easting, northing) pair.

---

## Norwegian Direction Words

Norwegian (and English) cardinal direction words are normalised before parsing.

Word | Normalised to
--- | ---
`Nord` / `NORD` / `North` / `NORTH` | `N`
`Sør` / `SØR` / `Syd` / `SYD` / `South` / `SOUTH` | `S`
`Øst` / `ØST` / `Ost` / `OST` / `East` / `EAST` / `Ø` | `E`
`Vest` / `VEST` / `West` / `WEST` | `W`

Example | Notes
--- | ---
`60 Nord, 10 Øst` | Norwegian words
`59.91273 Nord, 10.74609 Øst` | Norwegian words with decimal degrees
`59.91273 North, 10.74609 East` | English full words
`59°54'45.8"N 10°44'45.9"Vest` | DMS with Norwegian west
`45°30'0"Syd 10°15'0"Øst` | DMS with Norwegian south

> **Note:** `S` and `W` direction words work reliably in DMS/DM contexts (after a degree symbol) but **not** as suffixes to plain decimal numbers (e.g. `45.5 Sør, 10 Øst` will fail). Use negative values or DMS notation for southern/western coordinates in decimal form.

---

## European Decimal Separator

Commas used as decimal separators (e.g. `60,135106`) are automatically converted to dots before parsing. The conversion is heuristic:

Input | Interpretation | Result
--- | --- | ---
`60,135106, 10,618917` | 3+ digits after comma → decimal | `60.135106, 10.618917`
`60,13, 10,61` | Two short patterns → decimals | `60.13, 10.61`
`60,13,10,61` | Two short patterns, no spaces → decimals | `60.13, 10.61`
`1,5 10,5` | Two short patterns + space → decimals | `1.5 10.5`
`500000,7000000` | Both sides ≥ 1 000 → separator | left as-is (UTM pair)
`60,10` | Single ambiguous pattern → separator | `60, 10` (two integers)
`60.5,10.5` | Before-comma has dot → separator | left as-is

The `@EPSG` syntax also benefits from this normalisation:
```
242366,00 6736146,01@EPSG:25833   ← commas converted to dots first
```

---

## Accepted EPSG Codes

### Geographic

EPSG | Datum | Notes
--- | --- | ---
`4326` | WGS 84 | Standard GPS / web mapping
`4258` | ETRS89 | Normalised → `4326`
`4230` | ED50 | Accepted; no datum shift applied
`3857` | Web Mercator (WGS 84) | Metre values

### ETRS89 UTM (Norway)

EPSG | Zone | Area
--- | --- | ---
`25832` | 32N | Western Norway / Denmark
`25833` | 33N | **Default** — central Norway
`25834` | 34N | Northern Norway (east)
`25835` | 35N | Svalbard / far north
`25836` | 36N | Far northeast

### ED50 UTM (legacy Norwegian charts)

`23031` `23032` `23033` `23034` `23035` `23036` (zones 31N – 36N)

### NGO 1948 Gauss-Krüger (legacy Norwegian cadastre)

`27391` `27392` `27393` `27394` `27395` `27396` `27397` `27398` (zones 1 – 8)

---


## Known Limitations

Limitation | Detail
--- | ---
**S/W in plain decimal** | `45.5 Sør, 10 Øst` fails — use `-45.5, 10` or DMS notation instead
**No MGRS support** | Military Grid Reference System strings (e.g. `32V NR 94154 72258`) are not parsed
**No lon/lat auto-swap** | The parser always reads the first value as latitude in plain decimal form. Use `isLikelyLonLatSwap()` to detect suspicious pairs
**ED50 geographic (4230)** | Treated as a projected CRS internally (easting, northing order). Not suitable for decimal-degree input via `@4230`
**UTM zone range** | Without `@`, only zones 32–36 are detected from a zone prefix. Zones outside this range require `@EPSG` syntax
**Bounding box** | Without `@`, UTM coordinates are validated against a Norway bounding box. Coordinates outside Norway / Svalbard require `@EPSG` syntax
