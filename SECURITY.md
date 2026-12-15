# Security Policy

## Supported versions

Security fixes are intended for the latest version on the default branch. No formal support matrix is currently provided.

## Reporting vulnerabilities

Use GitHub's private vulnerability reporting if enabled. Otherwise contact a maintainer privately through a verified channel. Do not post live secrets, real insurance records, personal information or claim documents in public issues, pull requests or screenshots.

## Security and privacy

- The application has no project-operated backend.
- Report history, letterhead settings and other local records are not encrypted by the application.
- V40 stores user-entered Claude and Gemini API keys in browser localStorage. Masked input does not encrypt a key. Clear keys through API Settings, avoid shared browser profiles, and revoke exposed keys with the provider.
- AI extraction sends document content directly to the selected provider when invoked. Review provider terms, data controls, billing and your authority to transmit the documents.
- Exported backups, local directories and PDF outputs can contain confidential information. Store them securely and never commit them to the repository.
- Public source distributions must contain no real customer information, live credentials, personal signatures or confidential surveyor records.
- Do not deploy a shared instance with a maintainer-owned API key. Multi-user use needs a properly secured backend, authentication, authorization and data protection controls.
- Review third-party assets and dependencies, browser permissions and storage behavior before professional deployment.
