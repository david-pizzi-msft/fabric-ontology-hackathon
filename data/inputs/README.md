# Notebook input data

These five CSVs are inputs to the Fabric ingestion notebook:

- `documents.csv` identifies the four sample PDFs and their page counts and
  SHA-256 hashes.
- `clients.csv`, `matters.csv`, `invoices.csv` and
  `party_client_crosswalk.csv` contain fictional business data.

The notebook generates the document evidence and selected taxonomy tables
from the [sample PDFs](../documents/) and
[noslegal source files](../noslegal-taxonomy/). Follow
[section 0.6 of the instructions](../../hackathon-instructions.md) to upload
the inputs into the Lakehouse `documents`, `taxonomy` and `business`
subfolders.

The PDF samples come from the Unite Group:

- [Scheme effective announcement](https://www.unitegroup.com/wp-content/uploads/2026/01/Scheme-Effective-Announcement.pdf)
- [Peel Hunt consent letter](https://www.unitegroup.com/wp-content/uploads/2025/09/Peel-Hunt-Consent-Letter-Scheme-Document.pdf)
- [Jefferies consent letter](https://www.unitegroup.com/wp-content/uploads/2025/09/Jefferies-Consent-Letter-Scheme-Document.pdf)
- [Lazard consent letter](https://www.unitegroup.com/wp-content/uploads/2025/09/Lazard-Consent-Letter-QFBS-Confirmation-Scheme-Document.pdf)
