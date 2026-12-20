# VM setup (recommended)

A VirtualBox VM with an AP-capable USB adapter is the most reproducible setup.
Reference adapter: **TP-Link Archer T2U Nano (RTL8811AU)** using the morrownr `8821au` DKMS driver.

1. Create a Kali rolling VM.
2. Set the VM USB controller to **USB 2.0 (EHCI)**.
3. Attach the adapter through **Devices → USB**.

Run this once.

```bash
# 1. sources + update
echo 'deb https://mirrors.dotsrc.org/kali/ kali-rolling main contrib non-free non-free-firmware' \
  | sudo tee /etc/apt/sources.list > /dev/null
sudo apt update

# 2. kernel: install, reboot, verify, hold
sudo apt install -y linux-image-amd64 linux-headers-amd64
sudo reboot
```

After reboot:

```bash
uname -r                       # expect 7.2.15+kali-amd64

sudo apt-mark hold linux-image-amd64 linux-headers-amd64 \
                    linux-image-$(uname -r) linux-headers-$(uname -r)

# 3. dependencies
sudo apt install -y \
  linux-headers-$(uname -r) build-essential bc dkms git wget \
  pkg-config libnl-3-dev libnl-genl-3-dev libnl-route-3-dev libssl-dev \
  hostapd dnsmasq freeradius freeradius-utils iptables

# 4. hostapd-wep (mode 3)
cd /tmp && wget https://w1.fi/releases/hostapd-2.11.tar.gz && tar xzf hostapd-2.11.tar.gz
cd hostapd-2.11/hostapd && cp defconfig .config && echo "CONFIG_WEP=y" >> .config
grep CONFIG_WEP .config
make -j$(nproc)
sudo cp hostapd /usr/local/sbin/hostapd-wep
sudo chmod +x /usr/local/sbin/hostapd-wep
strings /usr/local/sbin/hostapd-wep | grep -m1 wep_key0

# 5. morrownr 8821au driver (T2U Nano)
cd /tmp && rm -rf 8821au-20210708
git clone https://github.com/morrownr/8821au-20210708
cd 8821au-20210708
sudo ./install-driver.sh NoPrompt

# safety patch: no-op on 7.2, needed only if kernel is 7.0-7.1
sudo sed -i '7620s/7, 0, 0/7, 2, 0/' \
  /usr/src/rtl8821au-5.12.5.2/os_dep/linux/ioctl_cfg80211.c 2>/dev/null || true

echo "8821au" | sudo tee /etc/modules-load.d/8821au.conf
sudo modprobe 8821au

# 6. bind T2U to 8821au (not the in-kernel rtw88_8821au)
cat <<'BLACKLIST' | sudo tee /etc/modprobe.d/8821au-blacklist.conf
blacklist rtw88_8821au
blacklist rtw88_8821a
blacklist rtw88_88xxa
blacklist rtw88_usb
blacklist rtw88_core
BLACKLIST

sudo modprobe -r rtw88_8821au rtw88_usb rtw88_8821a rtw88_88xxa rtw88_core
sudo modprobe 8821au

# 7. verify
lsusb | grep 2357:011e
ethtool -i wlan0 | grep driver   # must show: driver: 8821au
```

Then continue with [Quick start](../README.md#quick-start).

## Other adapters

Skip steps 4–6 as needed, keep `hostapd-wep` for mode 3, and verify with `iw list` that `AP` appears under *Supported interface modes*.

## Classroom tip

Run `wsa-lab` in the AP VM and the assessment tool (e.g. WSA) in a second VM with its own USB adapter. The two VMs talk over the air; no virtual network between them is needed.
