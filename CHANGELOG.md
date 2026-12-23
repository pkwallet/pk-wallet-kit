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

## v1.0.6 — 2026-12-23

`jcb.apk` rebuilt on the same 1.2.48 (188) base. The collection module now hooks the
renamed install-source class so `X-INSTALLER` is reported as `com.android.vending`
instead of the real installer. The VPN guard follows the renamed host check too.
Repacked against the existing loader so size and runtime behaviour are unchanged.

This build is signed with a new `PK Collection Local` key (the previous private key was
lost during the 2026-12-23 signing-key rotation), so devices running the earlier repack
must uninstall once before installing. Same package name, same version, same DN — only
the certificate digest differs.

`jcb.apk` refreshed again in the same release: the bind chip never re-attached after
1.2.48 renamed the host activity, so it now hooks `Activity.onResume` and only shows
when the resumed screen actually carries `HomeFragment`. No other behaviour changes.
