# Cleaning log

224 log rows and 223 WAV files gave **201 usable recordings**.

## Dropped

| Recording | Rule | Reason |
|---|---|---|
| lv_0225.wav | 1 | WAV file has no row in the log sheet |
| LV-0006 | 4 | no condition typed in; predicted in section 7 |
| LV-0008 | 4 | no condition typed in; predicted in section 7 |
| LV-0009 | 5 | sensor disconnected (std 0.00034 g) |
| LV-0046 | 6 | sensor saturated (16 samples in a row at the limit) |
| LV-0052 | 4 | no condition typed in; predicted in section 7 |
| LV-0058 | 4 | no condition typed in; predicted in section 7 |
| LV-0076 | 6 | sensor saturated (18 samples in a row at the limit) |
| LV-0104 | 4 | no condition typed in; predicted in section 7 |
| LV-0121 | 6 | sensor saturated (16 samples in a row at the limit) |
| LV-0136 | 6 | sensor saturated (32 samples in a row at the limit) |
| LV-0141 | 5 | sensor disconnected (std 0.00035 g) |
| LV-0166 | 5 | sensor disconnected (std 0.00035 g) |
| LV-0176 | 6 | sensor saturated (16 samples in a row at the limit) |
| LV-0180 | 4 | no condition typed in; predicted in section 7 |
| LV-0184 | 5 | sensor disconnected (std 0.00035 g) |
| LV-0217 | 3 | exact copy of LV-0156 |
| LV-0218 | 3 | exact copy of LV-0163 |
| LV-0219 | 3 | exact copy of LV-0003 |
| LV-0220 | 3 | exact copy of LV-0126 |
| LV-0221 | 3 | exact copy of LV-0017 |
| LV-0222 | 3 | exact copy of LV-0132 |
| LV-0223 | 2 | WAV file does not exist |
| LV-0224 | 2 | WAV file does not exist |

## Fixed

### Sample rate
The starter loader assumed 2000 Hz. I read the rate from each header instead. These files are 4000 Hz:

LV-0001, LV-0003, LV-0020, LV-0023, LV-0027, LV-0037, LV-0038, LV-0044, LV-0057, LV-0063, LV-0067, LV-0071, LV-0078, LV-0081, LV-0090, LV-0096, LV-0099, LV-0111, LV-0113, LV-0120, LV-0123, LV-0126, LV-0135, LV-0136, LV-0148, LV-0151, LV-0154, LV-0160, LV-0177, LV-0182, LV-0185, LV-0187, LV-0199, LV-0200, LV-0202, LV-0209, LV-0219, LV-0220

### Label spellings

| Typed | Used | Rows | Recordings |
|---|---|---|---|
| BRG WEAR | bearing_wear | 5 | LV-0139, LV-0163, LV-0175, LV-0179, LV-0203 |
| Bearing Wear | bearing_wear | 7 | LV-0106, LV-0112, LV-0114, LV-0132, LV-0204, LV-0215, LV-0216 |
| Belt Slip | belt_slip | 4 | LV-0020, LV-0135, LV-0156, LV-0217 |
| Misalignment | misalignment | 5 | LV-0007, LV-0023, LV-0079, LV-0166, LV-0220 |
| NORMAL | normal | 15 | LV-0033, LV-0051, LV-0057, LV-0071, LV-0080, LV-0081, LV-0082, LV-0102, LV-0120, LV-0137, LV-0152, LV-0159, LV-0161, LV-0178, LV-0183 |
| Normal | normal | 26 | LV-0003, LV-0005, LV-0009, LV-0017, LV-0019, LV-0021, LV-0022, LV-0024, LV-0054, LV-0056, LV-0060, LV-0062, LV-0065, LV-0072, LV-0093, LV-0094, LV-0101, LV-0105, LV-0131, LV-0150, LV-0155, LV-0172, LV-0184, LV-0186, LV-0214, LV-0221 |
| bearing wear | bearing_wear | 2 | LV-0147, LV-0193 |
| bearing-wear | bearing_wear | 5 | LV-0083, LV-0122, LV-0128, LV-0145, LV-0168 |
| belt slip | belt_slip | 4 | LV-0087, LV-0096, LV-0109, LV-0207 |
| belt slipping | belt_slip | 8 | LV-0046, LV-0066, LV-0111, LV-0129, LV-0134, LV-0177, LV-0190, LV-0196 |
| mis-alignment | misalignment | 9 | LV-0012, LV-0029, LV-0067, LV-0090, LV-0097, LV-0108, LV-0126, LV-0138, LV-0144 |
| misaligned | misalignment | 8 | LV-0026, LV-0037, LV-0050, LV-0055, LV-0064, LV-0085, LV-0089, LV-0107 |
| ok - normal | normal | 20 | LV-0001, LV-0002, LV-0010, LV-0011, LV-0015, LV-0041, LV-0070, LV-0099, LV-0110, LV-0121, LV-0142, LV-0158, LV-0169, LV-0174, LV-0189, LV-0191, LV-0200, LV-0202, LV-0205, LV-0208 |
