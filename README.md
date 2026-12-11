# Busboard firmware

Signed firmware releases for Busboard, a departure board for Budapest public transport.

Boards with automatic updates switched on check `releases/latest/download/update.json` here about
once a day, and install a newer version at night. Each release holds:

- `busboard.bin`: the firmware, signed. Boards refuse images without a valid signature.
- `update.json`: the version, size and short release notes the board shows.
- The user guide as PDF, in English and Hungarian.

To install a release by hand, open Settings on the board, scan the QR code, and upload
`busboard.bin` on the settings page.

This repository holds releases only.
