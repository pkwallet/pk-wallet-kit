# Changelog

## v1.0.0 — 2026-11-19

Initial mirror.

- `ep.apk` — `pk.com.telenor.phoenix` 2.10.8 (547)
- `jz.apk` — `com.techlogix.mobilinkcustomer` 9.1.89 (9189)
- `jcb.apk` — `com.ibm.jazzcashmerchant` 1.2.46 (186)

All three are unmodified upstream builds. SHA-256 digests are published with the
release.

## v1.0.5 — 2026-12-21

`jcb.apk` refreshed to `com.ibm.jazzcashmerchant` 1.2.48 (188), repacked with the
collection module. The 1.2.48 build renames the OTP submit chain; the module now
follows the new names, drives the host SMS callback path and enables Continue once
six digits are present. All earlier jcb links are overwritten with the same file.
