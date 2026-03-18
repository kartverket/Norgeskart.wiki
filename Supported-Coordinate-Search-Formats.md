# Supported Coordinate Search Formats

All formats are tested in [`test/shared/utils/coordinateParser.test.ts`](../test/shared/utils/coordinateParser.test.ts).

---

## Decimal Degrees

| Example | Notes |
|---------|-------|
| `59.91273, 10.74609` | Comma-separated |
| `60.391263 5.322054` | Space-separated |
| `59.91273; 10.74609` | Semicolon-separated |
| `lat: 59.91273, lon: 10.74609` | With `lat:`/`lon:` prefixes |
| `60,135106, 10,618917` | European decimal commas (3+ digits) |
| `60,13, 10,61` | European decimal commas (short) |
| `60,13,10,61` | European decimal commas, no spaces |
| `59.9494° N, 10.7564° E` | Degree symbol with N/E suffix |
| `60° N, 10° E` | Degree symbol, integer, N/E suffix |
| `N 60°, E 10°` | Degree symbol with N/E prefix |

---

## DMS – Degrees, Minutes, Seconds

### Direction after coordinates

| Example | Notes |
|---------|-------|
| `59°54'45.8"N 10°44'45.9"E` | ASCII quotes, N/E suffix |
| `59° 54' 45.8" N, 10° 44' 45.9" E` | Spaces around markers |
| `60° 14' 18.306", 9° 55' 45.113"` | Quote after both second values |
| `60° 14' 18.306, 9° 55' 45.113"` | Quote on last coord only |
| `60°10'10,10°10'10` | No direction, no quotes on seconds |
| `59°54′45.8″N 10°44′45.9″E` | Unicode prime characters (′ ″) |

### Direction before coordinates

| Example | Notes |
|---------|-------|
| `N 60° 5' 38'', E 10° 50' 10''` | Double-single-quote seconds |

---

## DM – Degrees, decimal Minutes

### Direction after coordinates

| Example | Notes |
|---------|-------|
| `60° 50.466' N, 04° 52.535' E` | Both N/E suffixes |
| `58° 09.83' N, 06° 48.76'` | Only first direction specified |
| `60°10.5',10°10.5'` | No direction |

### Direction before coordinates

| Example | Notes |
|---------|-------|
| `N 60° 44.077 E 011° 15.943` | Space-separated, no minute marker |
| `N 60° 44.077, E 011° 15.943` | Comma-separated |

---

## UTM – Projected Coordinates

Default projection is **EPSG:25833 (UTM 33N)** unless overridden via fallback or explicit zone.

### No zone specified

| Example | Notes |
|---------|-------|
| `598515 6643994` | Space-separated, defaults to UTM 33N |
| `598515, 6643994` | Comma-separated |
| `east: 598515, north: 6643994` | With `east:`/`north:` prefixes |
| `6643994 598515` | Auto-detect northing-first (first value > 1 000 000) |

### Explicit zone prefix

| Example | Notes |
|---------|-------|
| `33W 598515 6643994` | Zone letter prefix |
| `32633 598515 6643994` | 5-digit EPSG code prefix |

### Direction letters (N/E)

| Example | Notes |
|---------|-------|
| `6653873 N, 227047 E` | Northing first with N/E letters |
| `6653873.01 N, 227047.11 E` | Decimal values with N/E letters |

---

## Explicit EPSG via `@`

Appending `@<code>` forces a specific projection.

| Example | Notes |
|---------|-------|
| `425917 7730314@25833` | UTM 33N |
| `598515 6643994@25832` | UTM 32N |
| `59.91273 10.74609@4326` | WGS84 decimal degrees |
| `163834.01 6663030.01@EPSG:25833` | Full `EPSG:` prefix |
| `242366.00,6736146.01@EPSG:25833` | European decimal in coords |

**Supported EPSG codes via `@`:**
`4326`, `3857`, `4230`, `25832`–`25836`, `23031`–`23036`, `27391`–`27398`

---

## Norwegian Direction Words

Norwegian (and English) cardinal direction words are normalized before parsing.

| Word | Normalized to |
|------|---------------|
| `Nord` / `NORD` / `North` / `NORTH` | `N` |
| `Sør` / `SØR` / `Syd` / `SYD` / `South` / `SOUTH` | `S` |
| `Øst` / `ØST` / `Ost` / `OST` / `East` / `EAST` / `Ø` | `E` |
| `Vest` / `VEST` / `West` / `WEST` | `W` |

| Example | Notes |
|---------|-------|
| `60 Nord, 10 Øst` | Norwegian words |
| `59.91273 Nord, 10.74609 Øst` | Norwegian words with decimal degrees |
| `59.91273 North, 10.74609 East` | English full words |
