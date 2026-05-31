# CHANGELOG

All notable changes to RaptorWarden are noted here. I try to keep this up to date but no promises.

---

## [2.4.1] - 2026-05-08

- Hotfix for the 3-186A generator choking on hyphenated band numbers from certain USFWS districts — turned out to be a parsing edge case that's been lurking since 2.2.0 (#1337). Sorry to everyone who reported this.
- Fixed apprentice license expiry notifications firing twice in some timezones (related to that daylight saving bug I thought I killed in 2.4.0)
- Minor fixes

---

## [2.4.0] - 2026-04-03

- CITES Appendix I/II documentation flow has been substantially reworked — re-exports should now correctly inherit the source permit chain rather than requiring manual entry every time (#892). This one took a while.
- Added molt-cycle health log reminders; you can now configure reminder windows per bird individually instead of a global setting, which several people had been asking for
- Jurisdiction coverage expanded to cover 6 additional Canadian provinces plus updated regs for the UAE and Qatar falconry licensing schemas
- Performance improvements

---

## [2.3.2] - 2026-02-14

- Patched an issue where transfer paperwork for passage birds was pulling the wrong acquisition category code from the lookup table (#441). If you filed anything between Jan 19 and Feb 13 you should double check your docs — I posted more detail in the community thread
- Band number validation against the USFWS database now retries properly on timeout instead of silently failing and showing the record as unverified

---

## [2.2.0] - 2025-09-27

- Major overhaul of the permit dashboard — jurisdiction-specific fields now collapse when not applicable to your license tier, which should make the UI a lot less overwhelming for apprentices logging in for the first time
- Added initial support for raptor acquisition via falconry meets and game fair transfers, which have slightly different paperwork chains than standard importer/breeder acquisition (#788)
- The 3-186A auto-generation is now actually usable for multi-bird households; previous behavior was generating one form and just… stopping
- Various stability fixes and dependency updates