# IRS FIRE to IRIS 1099 (2027 Filing Season) Engineering Checklist

Technical migration reference and pre-flight validation checklist for converting legacy 750-byte **IRS Pub 1220 (FIRE)** fixed-width files into **IRS IRIS Pub 5717** 54-column CSV submissions for Tax Year 2026 returns filed in 2027.

Target ERPs and payroll systems include PeopleSoft, Microsoft Dynamics GP, QuickBooks Desktop, Sage, and NetSuite exports that still emit 750-byte `T/A/B/C/K/F` flat files.

---

## 1. IRS FIRE Retirement Timeline & IRC §6721 / §6722 Penalties

### Migration & Filing Deadlines (TY2026 Filed in 2027)

| Date | Milestone | Operational Impact |
|---|---|---|
| **Nov 19, 2026 (3:00 p.m. ET)** | IRS FIRE system permanent shutdown | Legacy FIRE stops accepting original, prior-year, and corrected returns. FIRE 5-char TCCs do not work in IRIS. |
| **Feb 1, 2027** | Form 1099-NEC filing deadline | Statutory due date (rolled from Sunday Jan 31, 2027) for IRS e-file and recipient copies. Also recipient copy deadline for 1099-DIV and standard 1099-MISC (`Feb 16, 2027` for 1099-MISC boxes 8 and 10). |
| **Mar 15, 2027** | Form 1042-S deadline | Due date for IRS electronic filing and recipient copies (also migrated off FIRE). |
| **Mar 31, 2027** | Form 1099-MISC & 1099-DIV e-file deadline | IRS IRIS electronic filing due date (mandatory e-file threshold: 10+ total aggregated information returns). |

### IRC §6721 / §6722 Penalty Tiers (Returns Required in 2027, Rev. Proc. 2025-32)

| Filing / Correction Window | Penalty per Return | Small Business Annual Cap (`<= $5M` avg gross receipts) | Standard Annual Cap |
|---|---|---|---|
| Corrected within 30 days of due date | **$60** | $244,500 | $698,500 |
| Corrected after 30 days through Aug 1, 2027 | **$130** | $698,500 | $2,095,500 |
| Corrected after Aug 1, 2027 or not filed | **$340** | $1,397,000 | $4,191,500 |
| Intentional disregard | **$690** (or 10% of aggregate amount if greater) | No cap | No cap |

> **Penalty stacking:** `IRC §6721` (failure to file correct information returns with the IRS) and `IRC §6722` (failure to furnish correct payee statements) apply independently. A single defective or missed 1099 can trigger both penalties simultaneously.

---

## 2. IRS Pub 1220 (Rev. 5-2026) 750-Byte Fixed-Width Offset Reference (`T / A / B / C / K / F`)

### Line Framing & Control Reconciliation

1. Split input on `\r?\n` (or slice fixed 750-byte blocks for continuous un-delimited streams). If a split line is `748` bytes (CRLF positions `749..750` stripped), right-pad 2 spaces to restore `750` bytes. Reject any other line length.
2. Verify byte sequence numbers in `500..507` (`slice(499, 507)`) increment strictly as `00000001..N` across the entire file.
3. Accumulate all money fields as integer cents (`BigInt`), never IEEE-754 floating-point `Number`:
   - Group count: `BigInt(C[2..9]) === BigInt(B_group.length)`
   - Slot control totals (`k = 1..18`, covering Codes `1..9`, `A..G`, `H`, `J`): `Sum_B(k) === Ctrl_C(k)`, and any slot not activated in `A[28..45]` must satisfy `Sum_B(k) === 0n`
   - State totals (`K`): `count(B where B[747..748] == s) === Number(K[2..9])` and `Sum(B_s[723..734]) === BigInt(K[707..724])`
   - File totals (`T`, `F`): `Number(T[296..303]) === B_all.length` and `Number(F[2..9]) === A_all.length` (plus `F[50..57]` mirror check if non-zero/non-blank)

### Record Field Offset Table

| Record | Field Group | 1-Based Pos | JS 0-Based `slice` | Format & Validation Rules |
|---|---|---|---|---|
| **T** (Transmitter) | Record Type | `1` | `[0, 1]` | Must be `T` on row 1. |
| **T** | Payment Year / Prior Year | `2..5` / `6` | `[1, 5]` / `[5, 6]` | 4-digit tax year; pos `6` = `P` for prior-year submission. |
| **T** | Transmitter TIN / Legacy TCC | `7..15` / `16..20` | `[6, 15]` / `[15, 20]` | 9-digit numeric TIN; 5-char legacy FIRE TCC (must be replaced with new IRIS TCC). |
| **T** | Test Indicator / Name / Total B | `28` / `30..109` / `296..303` | `[27, 28]` / `[29, 109]` / `[295, 303]` | Pos `28` = `T` marks test file (block before prod filing); 80B transmitter name; 8B zero-padded total `B` count. |
| **A** (Payer) | Record Type / Tax Year / CF/SF | `1` / `2..5` / `6` | `[0, 1]` / `[1, 5]` / `[5, 6]` | `A`; 4-digit year; pos `6` = `1` enables Combined Federal/State Filing. |
| **A** | Payer TIN | `12..20` | `[11, 20]` | 9-digit numeric TIN without hyphens; reject all-identical digits (e.g. `000000000`). |
| **A** | Return Type / Amount Codes | `26..27` / `28..45` | `[25, 27]` / `[27, 45]` | `NE` = 1099-NEC (`A ` = 1099-MISC, reject if expecting NEC); left-justified active amount codes (`1`, `4`, legacy `B`). |
| **A** | Foreign / Name 1..2 / Transfer | `52` / `53..92` / `93..132` / `133` | `[51, 52]` / `[52, 92]` / `[92, 132]` / `[132, 133]` | Pos `52` = `1` foreign entity; 40B Payer Name 1 and Name 2; pos `133` = `1` transfer agent. |
| **A** | Address / City / State / ZIP / Phone | `134..173` / `174..213` / `214..215` / `216..224` / `225..239` | `[133, 173]` / `[173, 213]` / `[213, 215]` / `[215, 224]` / `[224, 239]` | 40B street; 40B city; 2B USPS state; 9B left-justified ZIP; 15B phone. |
| **B** (Payee) | Correction / NameCtrl / TINType / TIN | `6` / `7..10` / `11` / `12..20` | `[5, 6]` / `[6, 10]` / `[10, 11]` / `[11, 20]` | Pos `6` = `G`/`C` indicates correction (IRIS original CSV rejects); 4B Name Control; pos `11` (`1`=EIN, `2`=SSN/ITIN); 9-digit TIN. |
| **B** | Account Number / Office Code | `21..40` / `41..44` | `[20, 40]` / `[40, 44]` | 20B payer account number (must be unique when payee has multiple returns); 4B office code. |
| **B** | Payment Amounts `1..9` | `55..162` | `[54, 162]` | Nine 12B integer-cent slots (`1`=`55..66` NEC Box 1, `2`=`67..78`, `3`=`79..90`, `4`=`91..102` NEC Box 4, ..., `9`=`151..162`). Unactivated slots must be all `0`. |
| **B** | Payment Amounts `10..16` (`A..G`) | `163..246` | `[162, 246]` | Seven 12B integer-cent slots (`10/A`=`163..174`, `11/B`=`175..186` legacy Box 3 golden parachute, ..., `16/G`=`235..246`). |
| **B** | Extended Slots `17/H` & `18/J` | `247..258` / `259..270` | `[246, 258]` / `[258, 270]` | Rev. 2021-2026 extended slots. If letters appear in `248..287`, treat file as pre-2020 16-slot ERP layout and shift left 40B. |
| **B** | Foreign / Payee Name 1 & 2 | `287` / `288..327` / `328..367` | `[286, 287]` / `[287, 327]` / `[327, 367]` | Pos `287` = `1` foreign; 40B Name 1 (required primary); 40B Name 2 (continuation or DBA). |
| **B** | Street / City / State / ZIP | `368..407` / `448..487` / `488..489` / `490..498` | `[367, 407]` / `[447, 487]` / `[487, 489]` / `[489, 498]` | 40B street (`408..447` blank); 40B city; 2B USPS state; 9B ZIP. |
| **B** | 2nd TIN / Direct Sales / Special | `544` / `547` / `663..722` | `[543, 544]` / `[546, 547]` / `[662, 722]` | Pos `544` = `2` 2nd TIN notice; pos `547` = `1` direct sales `$5,000+`; 60B state special data. |
| **B** | State Tax / Local Tax / CF/SF Code | `723..734` / `735..746` / `747..748` | `[722, 734]` / `[734, 746]` / `[746, 748]` | 12B state tax cents; 12B local tax cents; 2-digit Pub 1220 numeric CF/SF state code. |
| **C** (Control) | Payee Count / Controls `1..16` (`+H,J`) | `2..9` / `16..303` / `304..339` | `[1, 9]` / `[15, 303]` / `[303, 339]` | 8B group `B` count; eighteen 18B integer-cent totals: slot `k` at `16+18*(k-1)..33+18*(k-1)` (`1`=`16..33`, `4`=`70..87`, `16/G`=`286..303`, `H`=`304..321`, `J`=`322..339`). |
| **K** (State) | State Count / Controls / Taxes / Code | `2..9` / `16..339` / `707..724` / `725..742` / `747..748` | `[1, 9]` / `[15, 339]` / `[706, 724]` / `[724, 742]` / `[746, 748]` | One `K` row per CF/SF state: 8B count, 18B state tax total (`707..724`), 18B local tax total (`725..742`), 2-digit state code (`747..748`). |
| **F** (Trailer) | Total A Count / Total B Mirror | `2..9` / `50..57` | `[1, 9]` / `[49, 57]` | 8B total `A` count; optional 8B total `B` mirror (validate if non-zero and non-blank). |
| **All** | Record Sequence Number | `500..507` | `[499, 507]` | 8-digit strictly increasing sequence `00000001..N`. |

---

## 3. 24-Item Pre-Flight Checklist (Pub 1220 to IRIS Pub 5717 CSV)

### A. Credentials, TCC Scope & Return Type
- [ ] **1. Replace legacy FIRE TCC:** Confirm the submission uses a newly issued **IRIS TCC** (Transmitter or Issuer). Legacy 5-char FIRE TCCs in `T[16..20]` are invalid in IRIS.
- [ ] **2. Enforce single-EIN per file for Issuer TCCs:** Group rows by `(TaxYear, FormType, PayerTIN)`. Submitting multiple Payer EINs under an Issuer TCC triggers `A Transmitter TCC Must Be Used to Submit for More Than One Business`.
- [ ] **3. Verify production indicator and form type:** Confirm `T[28] != 'T'` before live filing and verify `A[26..27]` equals `NE` for `1099-NEC` (block `A ` for `1099-MISC`).
- [ ] **4. Intercept corrected records (`G`/`C`):** Block any `Record B` with `B[6] == 'G'` or `'C'` from original-filing IRIS CSVs; corrections must follow IRIS correction workflow.

### B. Fixed-Width Framing & Control Totals
- [ ] **5. Restore CRLF-stripped 748-byte lines:** Right-pad `748B` lines with 2 spaces to `750B`; fail fast on any other record length.
- [ ] **6. Validate sequence numbers and `T`/`F` counters:** Check `500..507` is contiguous `00000001..N` and match `T[296..303]` to total `B` count and `F[2..9]` to total `A` count.
- [ ] **7. Reconcile `Record B` vs `Record C` in integer cents:** Verify `Sum_B(k) === Ctrl_C(k)` across all 18 slots (`1..9`, `A..G`, `H`, `J`) with `BigInt` arithmetic and confirm inactive slots sum to `0n`.
- [ ] **8. Reconcile `Record K` CF/SF state summaries:** Match state payee counts and `707..724` / `725..742` tax totals against grouped `Record B` rows by `B[747..748]`.

### C. IRIS Pub 5717 54-Column Schema, TIN & ZIP Rules
- [ ] **9. Match exact 54-column `Col A..BB` header order:** Preserve verbatim `Pub 5717` (Rev. 9-2026) column headers (`A:Form Type` through `BB:State 2 - Special Data Entries`), wrapping `Col AM` (`"Box 2 - Payer made direct sales totaling $5,000 or more of consumer products to a recipient for resale"`) in double quotes because it contains a comma.
- [ ] **10. Block Excel scientific notation:** Parse all IDs and postal codes as strings and fail if any TIN, ZIP, or account field matches `/^\d+(\.\d+)?E\+\d+$/i`.
- [ ] **11. Restore TIN leading zeros and insert mandatory hyphens:** Strip non-digits, left-pad `7..8`-digit values to `9` digits, then insert hyphens (opposite of FIRE): `EIN/QI-EIN` -> `XX-XXXXXXX`, `SSN/ITIN/ATIN` -> `XXX-XX-XXXX`, `UND` -> 9 digits. Missing hyphens fail IRIS validation.
- [ ] **12. Map `Recipient TIN Type` (`Col T`) accurately:** Set `EIN` for `B[11] == '1'`; for `B[11] == '2'`, set `ITIN` if starting with `9` and digits `4..5` fall in `50..65`, `70..88`, `90..92`, or `94..99`, otherwise `SSN`; set `UND` if blank. Whenever `Col U` is populated, `Col T` is required.
- [ ] **13. Repair US ZIP leading zeros and strip hyphens (`Col Q`, `Col AH`):** Remove spaces/hyphens, left-pad `3..4` digits to `5` (e.g. `7030` -> `07030`), left-pad `8` digits to `9`, collapse trailing `0000` in 9-digit ZIPs to `5` digits, and emit digits only (hyphenated ZIPs are rejected).
- [ ] **14. Convert foreign countries to IRS 2-letter codes (`Col L`, `Col AC`):** Use `US` for domestic addresses and IRS country codes rather than ISO 3166 codes for foreign addresses (e.g. UK = `UK`, Germany = `GM`, Japan = `JA`, Australia = `AS`, Switzerland = `SZ`, Spain = `SP`).

### D. Recipient Name Type (`B` vs `I`), Addresses & Amounts
- [ ] **15. Enforce `Name Type` (`Col V`) mutual exclusivity:** Set `B` when `B[11] == '1'` (without sole-prop indicators) or when entity keywords match (`LLC`, `INC`, `CORP`, `LTD`, `LP`, `LLP`, `PLLC`, `PC`, `TRUST`, `ESTATE`, `COMPANY`, `PARTNERS`, `FOUNDATION`, `BANK`, `ASSN`), and clear `Y..AB`. Set `I` for `B[11] == '2'` or sole proprietors, and clear `W..X` (keep `B[328..367]` DBA out of `W..X`).
- [ ] **16. Split individual names cleanly (`Y..AB`, max 20 chars each):** Extract suffixes (`JR|SR|II|III|IV|V`) into `AB`; parse `Last, First [Middle]` on commas; otherwise match `B[7..10]` Name Control against first vs last token to resolve `Last First` vs `First Last`. Allow only letters, spaces, and hyphens.
- [ ] **17. Sanitize business names (`W..X`, max 40 chars each):** Strip periods (`Inc.` -> `Inc`) and restrict characters to alphanumeric, spaces, and `- & # ' ( )`.
- [ ] **18. Fit 40B addresses into 35-character IRIS fields (`AD`, `AE`):** Strip `.`, `,`, `#` (`#2B` -> `APT 2B`); split unit markers (`APT`, `STE`, `SUITE`, `UNIT`, `FL`, `RM`, `BLDG`) into `Address Line 2` (`AE`), and word-wrap remaining overflow at the last space boundary.
- [ ] **19. Emit blank `""` instead of `0.00` for zero-cent money columns (`AL`, `AN`, `AO`, `AR`, `AT`, `AU`):** Format positive values to two decimals with no `$` or commas, and leave zero-cent cells completely empty `""` (`0` or `0.00` rejects the batch). Require `AL` when `AM != 'Y'` and flag `AO > AL` (`F1099NEC001_001`).
- [ ] **20. Map CF/SF state codes (`AP`) and `State 1` (`AQ`):** Convert `B[747..748]` numeric codes to quoted 2-letter state codes in `AP`, and populate required `AQ (State 1)` from `B[488..489]` whenever any `AR..AV` field is non-empty.

### E. CSV Chunking, Encoding & Pub 4557 WISP Security
- [ ] **21. Split CSVs at `<= 250` data rows per file:** Exclude Row 1 header from the count (`250` payee rows max per CSV). Repeat the full 54-column header on every part (`{TaxYear}_1099-NEC_EIN-{last4}_Part{kk}of{MM}_{rows}rows.csv`).
- [ ] **22. Enforce `UTF-8` (no BOM) and `CRLF` (`\r\n`) line endings:** Reconcile the sum of Box 1 and Box 4 across all chunked CSVs back to `Record C` totals before uploading to IRIS.
- [ ] **23. Keep payee PII off external servers (`Pub 4557 WISP` / FTC Safeguards Rule):** Never upload raw `Pub 1220` files or unmasked TIN/SSN spreadsheets to hosted converters or third-party scripts. Process files locally in browser or air-gapped RAM with `0 bytes` network transmission.
- [ ] **24. Archive a cryptographic pre-flight audit trail:** Record the source `Pub 1220` byte size and `SHA-256` digest, masked Payer EIN (`**-***XXXX`), `Record B == Record C` balance proof, cleaning summary counts, and each output CSV chunk's row count, Box 1 subtotal, and `SHA-256` hash.

---

## 4. Browser-Local Zero-Upload Preflight Tool

Run `Pub 1220` control-total checks, `Pub 5717` 54-column conversion, `<= 250`-row CSV chunking, and `Pub 4557` WISP audit manifests locally in browser RAM without uploading payee PII:

[https://audit.intellifin.org/iris1099/](https://audit.intellifin.org/iris1099/)
