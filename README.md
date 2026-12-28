## VPN IP (GNOME Shell extension)

Shows your active local VPN IPv4 address in the top bar, click to copy, a clone of the Kali Linux panel feature for other distros using GNOME. Each watched interface that is up gets its own click-to-copy item. The item disappears when no VPN is connected.
### Compatibility

- GNOME Shell 45 to 48 (Ubuntu 23.10+, Fedora 39+, Debian 13, Arch, …).
- Works on both X11 and Wayland.
- GNOME only, not Xfce/KDE/etc.
- Needs only `iproute2` and GNOME's built-in `St.Clipboard`.
### Install

Download ZIP: [`vpnip-extension.zip`](https://github.com/cac3r/vpnip_gnome_extension/blob/main/vpnip-extension.zip)

Install:

```
gnome-extensions install --force ~/Downloads/vpnip-extension.zip
```

Reload session:
- x11: Alt+F2 → `r` → Enter
- Wayland: log out and back in

Enable:

```
gnome-extensions enable vpnip@custom.local
```

Configure:

```
gnome-extensions prefs vpnip@custom.local
```

| Setting                 | Description                                                                                 |
| ----------------------- | ------------------------------------------------------------------------------------------- |
| **Interfaces**          | Comma-separated, in display order (`tun0,tun1,wg0`). Blank = auto-detect any VPN interface. |
| **Label prefix**        | Text/emoji before the IP (`IP:`, `🔒`, `🌐`). Blank = plain IP.                             |
| **Show interface name** | Prefix each IP with its interface, e.g. `tun0: 10.10.14.3`.                                 |
| **Refresh interval**    | Poll rate in seconds (1–60).                                                                |

Changes apply live. Default watches `tun0` only (HTB, Proving Grounds, ...)

Auto-detected VPN interface name patterns: `tun*`, `tap*`, `wg*`, `ppp*`, `proton*`, `nordlynx`, `tailscale*`, `mullvad*`. To add more, edit `VPN_PATTERNS` at the top of `extension.js`.

### Uninstall

```
gnome-extensions uninstall vpnip@custom.local
```
