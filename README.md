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

**Adapter must support AP mode:**

```bash
iw list | sed -n '/Supported interface modes/,/^$/p'
```

`AP` must be listed. Tested: TP-Link Archer T2U Nano (RTL8811AU) with morrownr `8821au` DKMS driver; Intel `iwlwifi` on bare metal. **Not AP-capable:** Alfa AWUS036H (RTL8187L) — returns `-95`; monitor/injection only.

## VM setup

Full VirtualBox + T2U Nano recipe (kernel hold, `hostapd-wep`, `8821au` DKMS driver, `rtw88` binding fix) is in [docs/VM-SETUP.md](docs/VM-SETUP.md).

## Quick start

```bash
git clone https://github.com/wsa-toolkit/wsa-lab.git
cd wsa-lab
sudo python3 wsa-lab.py
```

First run prompts for AP + internet interfaces, saves `~/.config/wsa-lab/settings.json`, and opens the menu. Change later via `2 Adapter settings` or `--reconfigure`.

## Default lab credentials

| Mode | SSID | Credentials |
|---|---|---|
| 1 | `wsa_open_unrestricted` | none |
| 2 | `wsa_open_macfilter` | MAC allowlist |
| 3 | `00_wep` | `12345` (ASCII) / `3132333435` (hex) |
| 4 | `wpa1` | `LabPassword123` |
| 5 | `wsa_wpa_enterprise` | `user1` / `12345678` |
| 6 | `capture_wpa2_personal` | `LabPassword123` |
| 7 | `wsa_wpa2_enterprise` | `user1` / `12345678` |
| 8 | `wpa21-2` | `Password123456` |
| 9 | `owe` | none (Enhanced Open) |
| 10 | `Lab_WPA3_2.4GHz` | `password123` |
| 11 | `wsa_wpa3_enterprise` | `user1` / `12345678` |
| 12 | `wpa32` | `Password123456` |
| 13 | `wsa_wpa3_wpa2_enterprise` | `user1` / `12345678` |
| 14 | `custom-personal` | `changeme` |
| 15 | `custom-enterprise` | `user1` / `12345678` |

Enterprise users are managed in-menu (`Edit users/passwords`, stored in `/etc/freeradius/3.0/mods-config/files/authorize`). Mode 2 MAC allowlist is managed in-menu. Per-mode edits save to `~/.config/wsa-lab/MODE.conf`.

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
