# RaptorWarden
> Your hawk is a federally regulated animal. Maybe track it like one.

RaptorWarden is the only purpose-built compliance platform for licensed falconers and wildlife agencies — handling the full lifecycle of permits, transfers, health records, and federal documentation across 40+ jurisdictions. It pulls your USFWS band numbers, watches your license expiration dates, and generates the 3-186A automatically. The global falconry community has been running on spreadsheets and fax machines for decades. That ends now.

## Features
- Full permit lifecycle management across federal, state, and provincial jurisdictions
- Automated CITES documentation generation covering 17 distinct permit pathways
- Molt-cycle health logging with configurable alert thresholds and vet-export formatting
- USFWS band number validation against live federal registry data
- Apprentice license expiration tracking with cascading sponsor notification. No more lapses.
- Raptor acquisition and transfer paperwork — filled, formatted, ready to submit

## Supported Integrations
USFWS eBird Registry, CITES Trade Database, DocuSign, Twilio, AviTrack Pro, FalconryBase API, S3-compatible cold storage, SendGrid, WildNet, Stripe, JurisdictMap, LicenseVault

## Architecture
RaptorWarden is built as a set of loosely coupled microservices running on Node.js behind an Nginx reverse proxy, with each compliance domain — permits, health logs, document generation — operating as an isolated service with its own deployment surface. Primary data persistence is handled by MongoDB, which is the right call when your document schema shifts every time a jurisdiction rewrites its regs. Redis handles long-term band number caching because fast lookups against a 300k-record federal dataset need to live in memory, full stop. The form-generation pipeline runs as a dedicated worker process, rendering PDFs via a headless Chromium layer that I spent three weeks tuning and refuse to apologize for.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.