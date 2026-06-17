# CHANGELOG

All notable changes to RepatriaDesk are documented here. I try to keep this updated but sometimes I'm behind.

---

## [2.4.1] - 2026-06-02

- Hotfix for the apostille chain validator blowing up on Portuguese death certificates that use the older pre-2023 notarial format (#1337) — this was causing silent failures in the consular approval queue which is obviously bad
- Fixed a race condition in the airline cargo manifest generator when two cases share the same departure window; turns out the manifest ID collision was only happening with certain IATA prefix codes
- Minor fixes

---

## [2.4.0] - 2026-04-18

- Rewrote the country requirements matrix for the 47-country doc checklist to actually be maintainable — the old hardcoded mess was impossible to update and Saudi Arabia changed their embalming cert requirements again (#892)
- Added configurable expiry alerts for Interpol transit documentation; you can now set a warning threshold in hours rather than just getting the default 24h scream (#441)
- The consular approval queue now shows estimated wait times based on historical processing data per embassy — rough estimate, obviously, but better than nothing
- Performance improvements

---

## [2.3.2] - 2026-03-29

- Patched embalming cert validation logic for cases transiting through UAE; the previous regex was rejecting valid MOH-stamped certificates from about three specific issuing authorities (#1021)
- Dashboard no longer times out when loading cases with more than ~200 document events in the audit trail

---

## [2.2.0] - 2025-09-11

- Overhauled the cargo manifest builder to support dual-coffin shipments, which apparently is a thing that happens more than I expected and people have been working around it manually for months
- Added a repatriation timeline view so funeral directors can actually see where a case is stuck — usually the consulate, always the consulate — without having to dig through individual status logs (#774)
- First pass at email notifications for status changes; it works but the templates are still pretty bare, I'll clean them up in a future release
- Bunch of dependency updates, nothing exciting