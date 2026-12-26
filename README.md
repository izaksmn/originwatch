# OriginWatch | UK statement on origin checker

[Try the free browser demo](https://izaksmn.github.io/originwatch/) · [UK tariff lookup](https://izaksmn.github.io/originwatch/#lookup)

Review a replacement EU supplier statement against the previous one. Trace a reference to GB import lines and export a review record. No account needed.

## Try it in a minute

1. Click **Compare records** with the example loaded. Two lines match SO-14. P02 disappears from the replacement list.
2. Select **Start blank** before using redacted files. Load two text PDFs or TXT files. Check each extracted page. Add missing labels manually. Use YYYY-MM-DD dates.
3. Optionally add a CSV with the exact header below. Supply your own duty difference in percentage points. Only unquoted fields are supported.

```csv
line,date,sku,reference,gbp,delta_pct
A1,2026-06-07,P01,SO-14,12000,4
```

## Would you use a paid batch version?

[Register interest in the first 10 pilot places](https://github.com/izaksmn/originwatch/issues/new?title=Batch%20pilot%20interest&body=Monthly%20volume%20range%3A%20%0AWould%20you%20pay%20GBP%2019%20per%20month%20for%20batch%20review%3F%20). Proposed price £19/month. No payment or commitment. Issues are public. Use only approximate volumes and feature requests. Never attach documents or identify your business partners.

## Limits and privacy

Files are processed in your browser. GitHub hosts the website. A manual tariff lookup sends the commodity code to the UK Trade Tariff. If browser access fails, save the official JSON response and load it in the panel. The tariff panel does not set CSV rates. Reports contain the supplied text. Keep them private.

No OCR, legal advice, live monitoring, classification, eligibility determination or customs filing. Missing labels may mean extraction failed. Always verify original evidence, dates and applicable measures with a qualified adviser.

## Run locally

Serve the folder using a local static web server in a modern browser. PDF modules require HTTP or HTTPS. Mozilla PDF.js 5.6.205 is included under the [Apache 2.0 licence](PDFJS-LICENSE.txt).

[UK Trade Tariff](https://www.trade-tariff.service.gov.uk/) data contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).
