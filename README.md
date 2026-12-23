# wsa-lab - Wireless Practice Range

| | |
|---|---|
| **Version** | 0.1.1 |
| **Author** | Astite Abdelkader ([@443k](https://github.com/443k)) |
| **License** | GPL-2.0-or-later |
| **Homepage** | https://github.com/wsa-toolkit/wsa-lab |
| **Language** | Python 3 |

One-command lab access point for authorized wireless security training.
Companion to [WSA](https://github.com/wsa-toolkit/wsa), and usable with any assessment tool that needs a safe, reproducible target.

Pick a protocol from the menu and get a working AP with DHCP, RADIUS (Enterprise) and optional internet sharing — isolated on `192.168.99.0/24`, reproducible, cleaned up on exit. All 15 profiles are verified end-to-end on Kali 2026.x (bare-metal Intel `iwlwifi`; VirtualBox with TP-Link Archer T2U Nano using the morrownr `8821au` DKMS driver).

Building these targets by hand means aligning `hostapd`, `dnsmasq`, `iptables` and FreeRADIUS for every protocol, then undoing it all — error-prone and slow in a class. `wsa-lab` wraps it into one menu.

## What it does

```
AP SECURITY PROFILE

    1  1997  Open                                          no auth
    2  1997  Open (MAC Filter)                             allowlist only
    3  1997  WEP                             legacy        RC4, broken
    4  2003  WPA-Personal (TKIP)             legacy        PSK, deprecated
    5  2003  WPA-Enterprise (TKIP)           legacy        802.1X, deprecated
    6  2004  WPA2-Personal (CCMP)                          PSK, offline attack
    7  2004  WPA2-Enterprise (CCMP)                        802.1X
    8  2004  WPA/WPA2-Personal               mixte         TKIP+CCMP
    9  2017  OWE (Enhanced Open)                           RFC 8110
   10  2018  WPA3-Personal (SAE)                           SAE, online-only guessing
   11  2018  WPA3-Enterprise (EAP-SHA256)                  PMF required
   12  2018  WPA2/WPA3-Personal              mixte         PSK+SAE, Dragonblood surface
   13  2018  WPA2/WPA3-Enterprise            mixte         EAP+EAP-SHA256
   14  ----  Custom Personal                 custom        user config
   15  ----  Custom Enterprise               custom        user config
```

(`mixte` = mixed / transition mode.)

## Requirements

- Root (`sudo`) — interface changes need `CAP_NET_ADMIN`
- Kali or Debian-derived; packages: `hostapd`, `dnsmasq`, `iw`, `iptables`
- Mode 3 (WEP): `hostapd` built with `CONFIG_WEP=y` (stock 2.10+ lacks it) — see [docs/VM-SETUP.md](docs/VM-SETUP.md)
- Enterprise modes (5, 7, 11, 13, 15): `freeradius`, `freeradius-utils`
- WPA3 modes (10–13): `hostapd` 2.9+ with SAE (stock 2.11 is fine)

**Adapter + driver must expose AP mode:**

```bash
iw list | sed -n '/Supported interface modes/,/^$/p'
```

`AP` must be listed. The same chip can behave differently depending on the loaded driver — e.g. RTL8811AU with in-kernel `rtw88_8821au` starts the AP but stalls WEP DHCP, while the morrownr `8821au` DKMS driver works; RTL8187L (`rtl8187`) has no AP mode at all in mainline. Verified on Kali VM with:

- **Adapter:** TP-Link Archer T2U Nano (RTL8811AU)
- **USB ID:** `2357:011e`
- **Driver:** morrownr `8821au` DKMS (`ethtool -i wlan0` must show `driver: 8821au`, not `rtw88_8821au`)

```bash
lsusb | grep 2357:011e
ethtool -i wlan0 | grep driver
```

## VM setup

Full VirtualBox + T2U Nano recipe (kernel hold, `hostapd-wep`, `8821au` DKMS driver, `rtw88` binding fix) is in [docs/VM-SETUP.md](docs/VM-SETUP.md).

## Quick start

```bash
git clone https://github.com/wsa-toolkit/wsa-lab.git
cd wsa-lab
sudo python3 wsa-lab.py
```

### Workflow

1. **Start the tool** — on first run it asks for:
   - **Wireless (AP)** interface (e.g. `wlan0`)
   - **Internet** interface (e.g. `eth0`, or *none — isolated lab*)
   Settings are saved to `~/.config/wsa-lab/settings.json`. Change later via `2 Adapter settings` or `--reconfigure`.
2. **Initiate AP** (`1`) → choose the protocol from the profile list.
3. **Optional edits before running:**
   - `1 Edit configuration` — change SSID, passphrase, WEP key, channel, etc.
   - `2 Edit users/passwords` — add/change FreeRADIUS users (Enterprise modes 5, 7, 11, 13, 15)
   - Mode 2 prompts for the **MAC allowlist** interactively
4. **Run AP** — starts `hostapd`, `dnsmasq` (and FreeRADIUS for Enterprise); Ctrl+C stops everything and restores the interface.

Edits are saved in `~/.config/wsa-lab/MODE.conf` and reused next run. Delete the file to return to the template default.

## Command-line options

```bash
sudo python3 wsa-lab.py --help              # full help
sudo python3 wsa-lab.py --list-modes        # print all modes
sudo python3 wsa-lab.py --mode N --no-edit  # run mode N directly
sudo python3 wsa-lab.py --reconfigure       # re-prompt interfaces
sudo python3 wsa-lab.py --reset             # clear all settings
sudo python3 wsa-lab.py --no-share          # isolated lab (no NAT)
```

## Known issues

- **OWE on some 8811AU drivers** — beacon advertises OWE correctly; in-kernel `rtw88_8821au` cannot complete the DH exchange in AP mode. Use the morrownr `8821au` DKMS driver or an AR9271/MT7612U adapter.
- **GCMP unsupported on rtl8821au** — templates use CCMP (valid for WPA3). WPA3-Enterprise 192-bit clients will not connect.
- **`airodump-ng` shows WPA3-Enterprise as WPA2** — display only. `tshark` shows AKM=5, Android shows "WPA3-Enterprise".
- **WPA3 needs capable client hardware** — some clients associate then drop.

## Legal notice

For authorized assessments and training only. `wsa-lab` transmits real radio signals; use only on adapters and networks you own and follow local radio regulations. Never test networks without written authorization. Authors assume no liability for misuse.

## License

GPL-2.0-or-later. See `LICENSE` and `CONTRIBUTING.md`.
