# EN 16931, XRechnung 3.0, SEPA ISO 20022 & IBAN Mod-97-10 Reference

Open machine-readable specification tables (`JSON` / `Markdown`) for European electronic invoicing (`EN 16931` / `UBL 2.1` / `XRechnung 3.0` / `Peppol BIS Billing 3.0`), `ISO 20022` SEPA payment XML (`pain.001.001.09` & `pain.008.001.08`), and `ISO 13616` / `ISO 7064 Mod-97-10` IBAN structure rules.

## Core Parity & Validation Equations

### 1. EN 16931 Invoice Tax & Monetary Parity
- `BT-106` (Sum of invoice line net amounts) = `Σ BT-131`
- `BT-109` (Invoice total amount without VAT) = `BT-106 - BT-107 (allowances) + BT-108 (charges)`
- `BT-110` (Invoice total VAT amount) = `Σ (BT-116 × BT-119 / 100)`
- `BT-112` (Invoice total amount with VAT) = `BT-109 + BT-110`

### 2. ISO 20022 SEPA XML Control Checks (`pain.001` / `pain.008`)
- `GrpHdr/NbOfTxs == count(CdtTrfTxInf)` (or `DrctDbtTxInf`)
- `GrpHdr/CtrlSum == Σ InstdAmt` (exact 2-decimal minor-unit arithmetic)
- Character set compliance: EPC Latin subset (`a-z A-Z 0-9 / - ? : ( ) . , ' + space`)

### 3. ISO 7064 Mod-97-10 IBAN Checksum
1. Remove whitespace and verify exact country length (`sepa-iban-specs.json`).
2. Move first 4 characters (`CC` + 2 check digits) to the end of the string.
3. Convert letters `A=10 .. Z=35`.
4. Compute arbitrary-precision integer `value mod 97 === 1`.

## Free Local Browser Validator (Zero Upload / GDPR-Safe)
If you want to inspect XRechnung/UBL XML invoices, audit SEPA `pain.001`/`pain.008` batches, or validate IBAN lists client-side without uploading financial files to any server, see **[UBLCheck](https://ublcheck.com)** (100% browser-local XML/IBAN validator & PDF audit viewer).

## Files
- [`sepa-iban-specs.json`](./sepa-iban-specs.json) — Machine-readable ISO 13616 country lengths and BBAN structure formats.
- [`LICENSE`](./LICENSE) — MIT License.
