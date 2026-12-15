# Motor Survey Report Generator

A single-page browser toolkit for motor insurance surveyors and loss assessors.

**Current public edition: V40 (December 2026).** This is an early-stage community project, not certified insurance assessment software. Always review calculations, policy wording and final documents before professional use.

## Download and run

- [Download V40 as a ZIP](motor-survey-report-generator.zip?raw=true), extract it, and open `index.html` in a current desktop browser.
- Alternatively, download [index.html](index.html?raw=true) or clone this repository.
- For local development, run `python -m http.server 8000` in the repository directory and open http://localhost:8000.

No package installation or application backend is required. Some browser features, particularly directory access, depend on browser support and security context. Chromium-based desktop browsers are recommended.

## Features

- Motor survey, spot survey and vehicle valuation reports.
- Labour and spare-parts assessments, depreciation, GST and settlement summaries.
- Fee bills, report previews and print/PDF workflows.
- Photo sheets for crash, kept-open and reinspection photographs.
- RC/DL online-verification record fields and links; verification must be performed and checked by the user.
- Optional Claude or Gemini document extraction.
- Browser-local report history, backups and supported local-folder workflows.
- Editable surveyor letterheads, with blank personal details in the distributed source.

## Getting started

1. Open the application and select the surveyor profile to edit the letterhead. Enter your own professional details.
2. Choose the report workflow and complete the required fields.
3. Optionally configure your own Claude or Gemini API key in API Settings. No API credentials are supplied with this release.
4. Check extracted fields, assessment calculations, report previews and print layouts against source documents.
5. Back up records securely and keep real claim files out of this repository.

## Privacy and API usage

This application has no project-operated backend or built-in cloud synchronization. Letterhead settings, report history and other settings may be stored in browser storage. **V40 also persists user-entered Claude and Gemini API keys in localStorage.** This storage is not encrypted by the application. Use only a private browser profile and clear keys through API Settings when no longer needed. Never use a shared maintainer-owned key or commit credentials.

When AI extraction is invoked, document contents are sent directly from the browser to the selected external provider. Provider charges and terms apply. Obtain appropriate authorization before transmitting insurance, identity or other sensitive documents. Online verification links may open third-party services. Do not assume the software automatically verifies official records.

Exported backups, local folders and printed outputs may contain confidential personal information. Keep them private. Browser storage can be lost when clearing site data. Moving from an older version or opening the app under a different URL may affect access to previously saved data; export a backup first.

See [SECURITY.md](SECURITY.md).

## Development and limitations

The application uses HTML, CSS and JavaScript. Browser capabilities, optional external services, model availability and print behavior may vary. This project does not provide authentication, encrypted storage, a formal audit trail, or independent validation of legal/regulatory compliance. Full browser integration testing and independently verified calculation test cases remain outstanding.

The versioned [V40 public source](survey-report-generator-v40-public.html) is retained alongside the main entry point. See [CHANGELOG.md](CHANGELOG.md), [ROADMAP.md](ROADMAP.md) and [CONTRIBUTING.md](CONTRIBUTING.md). Use fictional data in all examples and contributions.

## Licence

MIT — see [LICENSE](LICENSE). Third-party assets and dependencies retain their respective licences.

## Disclaimer

This is an administrative productivity tool, not insurance, financial, engineering or legal advice. A qualified user is responsible for verifying all source information, calculations, policy terms, applicable requirements and final reports.
