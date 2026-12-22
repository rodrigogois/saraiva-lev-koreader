# Saraiva Lev without light (CYBOY4S-SA): it worked on one device

The original guide targets the "Lev com luz" (4F) and says not to try the 4S.
This is a report from a single 4S unit (2026-12-22). It is not a guarantee. You can brick your device.

## Device
- SKU CYBOY4S-SA (serial characters 8-9 = `4S`), Allwinner A13
- Linux 3.0.8+ armv7l, Boo Reader 6.3, boot[7] rootfs[18] build 2643
- `boordr` and `ebrmain` md5 matched the values the guide expects

## What was done
- `preflight.sh`: everything passed except the SKU check (expected). The script window stopped
  responding after the free-space line, so the remaining checks were run by hand (PWM check skipped).
- Backup of the user drive and of nanda..nandf, all verified OK
- KOReader `koreader-bookeen-v2026.07.2-237-g2adaff6` (CI artifact), sha256 checked
- Dry run without installing, then the `boordr` shim (original kept as `boordr.stock`)
- **Skipped all light-related steps** (frontlight script, `S98luz`)

## Worked
- KOReader boots by default, fast, touch correct
- `.disabled` file starts the stock reader
- Plugin "USB mode (mass storage)"

## Changed
- `lev.koplugin/main.lua`: asks "USB mode?" when a cable is plugged in

## Seen once
- Touch stopped responding before the shim was installed; it recovered later. Cause unknown.

## NOT tested
- Plugin "Enable ADB" and "Back to the stock reader"
- Restore from microSD (CybUpdate.bin)
- Long-term use, battery drain, sleep/wake, Wi-Fi

## Limits
- KOReader does not open Adobe DRM books.

Never share your serial number, MAC, Wi-Fi data or system backup images.
