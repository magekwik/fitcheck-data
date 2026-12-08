# MageKwik FitCheck data

Compatibility matrix data for [MageKwik FitCheck](https://github.com/magekwik/fitcheck), a CLI that checks a Magento 2 store for compatibility problems.

## Files

| File | What it holds |
| --- | --- |
| `matrix.json` | For every Magento 2.4.4 to 2.4.9 release: the supported PHP, database, search, cache, queue, web server and Composer versions (on-premises and Adobe Commerce on Cloud), support end dates, and the Mage-OS to Magento mapping |
| `matrix.schema.json` | JSON Schema for `matrix.json` |
| `matrix.overrides.json` | The few places where FitCheck differs from Adobe's table on purpose, each with Adobe's value and the reason |

Values come from Adobe's system requirements page (https://experienceleague.adobe.com/en/docs/commerce-operations/installation-guide/system-requirements), read by `tools/sync-matrix.php` in the FitCheck repository and checked by hand against the live page. Entries checked by hand carry `"verified": true`.

## Releases

Each release is tagged `data-YYYY.MM.DD` and attaches the files above. `magekwik-fitcheck data:update` downloads `matrix.json` from the latest release. FitCheck 1.1.2 and older cannot read releases that carry `notes` (from 2026-12-08 on) and keep using the matrix bundled with them, which holds the same values.

## Licence

CC BY 4.0. The files hold version values and dates only. Not affiliated with Adobe.
