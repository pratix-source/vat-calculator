# Monthly official-source audit

Scanned: 2027-01-01 14:23 UTC

This report detects public-page text/access changes only. It does not decide whether product copy, rates, rules, or generated output should change. Verify the linked source and make any production change manually.

## European Commission VAT rates / TEDB

Source: https://taxation-customs.ec.europa.eu/taxation/vat/vat-directive/vat-rates_en

HTTP: 200; text chars: 4806

```diff
--- previous public text
+++ current public text
@@ -103,6 +103,7 @@
 CBAM legislation and guidance
 CBAM Registry
 CBAM sectors
+EU Training
 Price of CBAM certificates
 Verification of CBAM emissions
 See all
```

## Review checklist

- Open each changed official source and verify its meaning and effective date.
- Distinguish legal requirements, specifications, recommendations, and feature eligibility.
- Do not merge a generated rule or copy change without a human decision and the repository test suite.
