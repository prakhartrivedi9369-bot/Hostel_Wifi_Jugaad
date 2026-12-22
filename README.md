# Hostel WiFi Jugaad

A small Linux script that keeps you connected to hostel WiFi.

## Introduction

Hostel networks often drop the connection, sometimes in the middle of a download, and then ask you to log in again. This script runs continuously, detects the drop, reconnects and signs in to the login portal for you.

## Features

- Automatic reconnect when the connection drops
- Automatic captive portal login
- Can run in the background as a systemd service

## Requirements

- Linux with NetworkManager (`nmcli`)
- `bash` and `curl`
- A valid account on the network

## Setup

```bash
git clone https://github.com/prakhartrivedi9369-bot/Hostel_Wifi_Jugaad.git
cd Hostel_Wifi_Jugaad
chmod +x wifi-autologin.sh
```

Set your WiFi name (SSID), login URL, username and password in the script. **Never commit real credentials.**

## Dependencies Needed

sudo pacman -S --needed networkmanager
sudo pacman -S --needed python
sudo pacman -S --needed python-pip
sudo pacman -S --needed tk
sudo systemctl enable --now NetworkManager

python -m venv ~/.venvs/wifi-manager
source ~/.venvs/wifi-manager/bin/activate

pip install --retries 10 --timeout 60 typing_extensions
pip install --retries 10 --timeout 60 greenlet
pip install --retries 10 --timeout 60 pyee
pip install --retries 10 --timeout 60 playwright

playwright install chromium(If you don't have one)

## Usage

Run it manually (stop with `Ctrl+C`):

```bash
./wifi-autologin.sh
```

### Run at boot (systemd)

Create `/etc/systemd/system/wifi-autologin.service`:

```ini
[Unit]
Description=Hostel WiFi Auto-Login
After=NetworkManager.service

[Service]
ExecStart=/usr/local/bin/wifi-autologin.sh
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Then install and start it:

```bash
sudo install -m 700 wifi-autologin.sh /usr/local/bin/
sudo systemctl daemon-reload
sudo systemctl enable --now wifi-autologin
journalctl -u wifi-autologin -f   # view logs
```

## Advantages

- Lightweight, with few dependencies
- No manual re-login
- Easy to read and modify

## Limitations

- Credentials are stored in plain text on your machine
- The login request is specific to one portal and may break if the portal changes
- It cannot fix weak signal or an outage, and interrupted downloads may not resume by themselves
- Portals with CAPTCHA or OTP are not supported

## Disclaimer

Use only with your own account and in line with your network's usage policy.

## License

No License is associated yet.

## Owner

**Prakhar Trivedi** ([@prakharpower](https://github.com/prakhartrivedi9369-bot))

## Contribution

All valuable contribution and suggestion are welcomed with those who really are passoinate about tech and Engineering