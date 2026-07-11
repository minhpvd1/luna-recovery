---
name: linux-network-diagnostics
description: "Linux network & WiFi diagnostics — adapter, signal, DNS, firewall, packet stats, NM logs, common fixes. For WiFi and wired troubleshooting."
triggers:
  - "kiểm tra wifi"
  - "check network"
  - "wifi có vấn đề"
  - "mạng chậm"
  - "internet không vào được"
  - "network diagnostic"
  - "wifi troubleshoot"
---

# Linux Network Diagnostics

## User Preferences (CRITICAL)

- **HM manages power save himself** — KHÔNG tự ý bật/tắt `wifi.powersave`. Chỉ thông báo trạng thái, để HM quyết.
- **Thorough from the start** — khi user nói "kiểm tra", chạy full diagnostic ngay, KHÔNG surface → deep. User muốn biết TẤT CẢ.
- **Trình bày bảng** — kết quả dạng bảng, dễ đọc. Không paste raw output dài.

## Diagnostic Checklist

Chạy TOÀN BỘ, song song khi có thể. Thứ tự trình bày:

### 1. Adapter & Driver
```bash
ip link show | grep -E "wl|wlan|enp|eth"
ethtool -i <interface>
iw dev <interface> info
```

### 2. Connection Status
```bash
nmcli device status
nmcli connection show --active
iw dev <interface> link
```

### 3. IP & Gateway
```bash
ip addr show <interface>
ip route | grep default
```

### 4. DNS
```bash
cat /etc/resolv.conf | grep nameserver
resolvectl status
nslookup google.com
```

### 5. Connectivity & Latency
```bash
ping -c 3 -W 2 8.8.8.8
dig +short myip.opendns.com @resolver1.opendns.com  # DNS leak
```

### 6. Speed (lightweight)
```bash
curl -o /dev/null -s -w "Download: %{speed_download} bytes/sec\nTime: %{time_total}s\n" https://speed.cloudflare.com/__down?bytes=1000000
```

### 7. Packet Statistics
```bash
ip -s link show <interface>
# Check: errors, dropped on RX and TX
```

### 8. Firewall
```bash
sudo ufw status
# or: iptables -L -n | head -20
```

### 9. WiFi Specific
```bash
# Signal & nearby networks
nmcli -f SSID,SIGNAL,SECURITY device wifi list
iw dev <interface> scan | grep -E "freq:|signal:" | paste - - | sort -t: -k2 -n | tail -10

# Channel & band
iw dev <interface> info
```

### 10. NetworkManager Logs
```bash
journalctl -u NetworkManager --since "24 hours ago" --priority=warning --no-pager | tail -20
```

### 11. Power Management
```bash
cat /sys/class/net/<interface>/device/power/control
cat /etc/NetworkManager/NetworkManager.conf | grep powersave
```

### 12. TCP Tuning
```bash
sysctl net.ipv4.tcp_congestion_control
sysctl net.core.rmem_max net.core.wmem_max
cat /proc/sys/net/ipv4/ip_forward
```

## Common Issues & Fixes

### ⚠️ Intel iwlwifi Power Save (wifi.powersave=3)
**#1 cause of WiFi drops on Linux with Intel chips.** When enabled, adapter sleeps to save power → random disconnects, slow speeds, latency spikes.

Config: `/etc/NetworkManager/NetworkManager.conf` or `/etc/NetworkManager/conf.d/default-wifi-powersave-on.conf`

Values: 2=disable, 3=enable

**DO NOT FIX without user permission** — HM manages this himself.

### ⚠️ p2p-dev IPv4 Forwarding Spam
WiFi Direct (P2P) device tries to enable IP forwarding every 30 seconds. Log spam, not harmful but annoying.

**Fix** — set p2p device as unmanaged:
```bash
sudo bash -c 'cat > /etc/NetworkManager/conf.d/disable-p2p.conf << EOF
[keyfile]
unmanaged-devices=interface-name:p2p-*
EOF'
sudo systemctl restart NetworkManager
```

**PITFALL:** `wifi.p2p-disable=yes` is NOT a valid NM key. NM will warn "unknown key". Use `unmanaged-devices` instead.

After restart, verify:
- `nmcli device status` → p2p shows "Không được quản lý"
- `journalctl -u NetworkManager --since "10s" --priority=warning` → no more forwarding errors

**NOTE:** If wifi disconnects after NM restart, reconnect:
```bash
nmcli device connect <interface>
```

### ⚠️ TX Dropped Packets
Some TX drops are normal (power save related). Worry only if:
- Drops > 1% of total TX packets
- Drops increasing rapidly during diagnostic

### ⚠️ DNS Issues
- `127.0.0.53` = systemd-resolved (normal on Ubuntu)
- Router DNS (192.168.1.1) → ISP DNS is typical
- DNS leak test: compare `curl -s https://api.ipify.org` with expected IP

## Output Format

Present as table:
| Tiêu chí | Kết quả | Đánh giá |
|---|---|---|

Then: list of issues found (nếu có), each with severity (⚠️/🔴) + fix.
End with: 1 sentence summary.

## Pitfalls

1. **Don't surface → deep.** User says "check" = full diagnostic immediately.
2. **Don't touch power save.** User manages this. Only report status.
3. **NM restart disconnects wifi.** Always reconnect after restart.
4. **dmesg needs sudo.** Fails silently without it. Use journalctl as fallback.
5. **iw scan needs sudo.** Use `nmcli device wifi list` as alternative.
6. **ip_forward=1 is normal.** Docker/Tailscale set this. Not a security issue on desktop.
