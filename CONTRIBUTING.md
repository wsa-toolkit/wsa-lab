# Contributing to wsa-lab

## Reporting issues

Open an issue on GitHub. Include:

- Protocol number you attempted
- Adapter model and driver
- Output of `iw dev` before starting
- Client device (OS, model) used to test
- For Enterprise modes: relevant excerpt from `/tmp/freeradius.log`

## Testing new adapters

If you verify wsa-lab on a new adapter, add a row to the **Hardware**
section in `README.md` (or `docs/adapter-matrix.md` if present) and open a PR.
Include:

- Adapter name and chipset
- Driver and kernel version
- Which protocols you tested
- Any mode-specific requirements (`hostapd-wep`, morrownr DKMS driver, etc.)

## Pull requests

- One feature per PR
- Keep the code style consistent with the existing file
- Test at least Open + WPA2-Personal before submitting
- Mention any tested protocols in the PR description

## License

By contributing, you agree your changes are released under
GPL-2.0-or-later.
