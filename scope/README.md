# SCOPE — Investigation Workspace

SCOPE is a standalone, local-first investigation workspace published as a static web page.

## Open

https://i1k4y8s.github.io/SENTINEL/scope/

## Current version

0.1.0 — browser prototype.

## Included

- Local case files
- People, organizations, places, events and object records
- Source and attachment library
- SHA-256 fingerprinting of imported attachments
- Explicitly labelled relationships
- Relationship graph and timeline
- Cross-record search
- Schematic room plan with annotated points
- JSON backup and restore
- IndexedDB storage; no application server or account

## Privacy

Records and attachments are stored in the browser's IndexedDB on the current device. They are not uploaded by this application. Browser storage is not automatically encrypted by this prototype. Use a device passcode, keep backups secure, and do not store highly sensitive material until encryption-at-rest and recovery have been independently reviewed.

## Important limitations

- The room module is a schematic plan, not a LiDAR scanner or certified survey.
- No direct LiDAR access is provided by Safari.
- SHA-256 detects byte-level changes when the same file is compared; it does not prove authenticity, origin, capture time or truth.
- Relationship links are user-entered and must not be interpreted as proof of personal association.
- The tool does not access private accounts, track people or bypass access controls.

## Architecture

Single-page HTML/CSS/JavaScript application. No external runtime dependencies, no analytics, no remote API calls. Data is held in IndexedDB and can be exported as a JSON backup.

## Roadmap

1. Validate local data model and backup/restore on iPhone Safari.
2. Add encrypted local vault and recovery workflow.
3. Add robust document text extraction and source citation.
4. Add import of external 3D scans and photo-to-room anchoring.
5. Add evidence change history and report generation.
