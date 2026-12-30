# pfSense Home Router Configuration

Replaces the existing home/ISP router with pfSense, which will handle routing, NAT, firewall, DHCP and DNS for the home network.

To add a separate 44Net network on this router, see `pfSense-LAN44-44Net-Connect.md`.

## 1. Summary

| Setting | Value |
|---|---|
| Hostname / domain | `pfsense` / `home.arpa` |
| WAN | DHCP from the ISP |
| **LAN subnet** | **`192.168.10.0/24`** (mask `255.255.255.0`) |
| **LAN gateway (pfSense)** | **`192.168.10.1`** |
| **DHCP pool** | **`192.168.10.100` to `192.168.10.249`** (150 addresses) |
| DNS server given to clients | `192.168.10.1` (pfSense DNS Resolver) |
| Broadcast address | `192.168.10.255` |
| NAT | Automatic outbound NAT |
| Inbound from internet | Blocked (no WAN rules) |

### Assumptions to confirm

- **ISP equipment is a Cox Panoramic Wifi Gateway** (combined modem and router) on Cox **cable** service, with DHCP on the WAN. It will run in **bridge mode**, so it acts only as a modem.
- **The home does not use Cox fiber, IPTV or activated Panoramic Extenders/Pods.** These prevent bridge mode (section 4).
- **The pfSense machine has two network ports**, one for WAN and one for LAN.
- **A separate Wi-Fi access point is available.** Bridge mode turns off the Panoramic gateway's private Wi-Fi, so it cannot be reused for this (section 8).

### Why this subnet

- It does not overlap the current network (`192.168.0.0/24`), so pfSense can be built and tested behind the existing router before the switch.
- It avoids `192.168.0.x` and `192.168.1.x`, the most common defaults on modems and other people's networks. That reduces conflicts if you add a VPN later.
- It does not overlap the Hyper-V virtual switch on the current PC (`172.30.64.1`).
- A `/24` gives 254 usable addresses, and `192.168.20.0/24`, `192.168.30.0/24` and so on stay free for guest or IoT networks.

## 2. Network layout

```
   Internet
      |
  [ Cox Panoramic ]      Bridge mode: modem only, private Wi-Fi off
      |
      |  WAN: public IP from ISP (DHCP)
  [ pfSense ]
      |  LAN: 192.168.10.1/24
      |
  [ Switch ]
      |-- Wired devices        DHCP .100-.249
      |-- Printer / NAS        DHCP reservations .10-.99
      '-- Wi-Fi access point   192.168.10.2
             '-- Phones, laptops, TVs   DHCP .100-.249
```

## 3. IP address plan

| Range | Use | Assigned by |
|---|---|---|
| `192.168.10.1` | pfSense LAN / default gateway | Static on pfSense |
| `192.168.10.2` - `.9` | Access points, managed switches | Static on the device |
| `192.168.10.10` - `.99` | Printers, NAS, cameras, servers | DHCP reservation |
| **`192.168.10.100` - `.249`** | **Phones, laptops, TVs, guests** | **DHCP pool** |
| `192.168.10.250` - `.254` | Spare | Unassigned |

Reservations sit outside the pool so a reserved address can never be leased to another device.

## 4. Before you start

1. **Check that bridge mode will work.** According to Cox, it does not work if:
   - fiber delivers your service (you have an ONT box installed),
   - you use MoCA services such as Cox IPTV, or
   - Panoramic Extenders (Pods) are already activated.

   If you have Cox Homelife, ask Cox before switching. If bridge mode is not possible, see section 9.5.
2. **Check that you can log in to the Admin Tool** at `http://192.168.0.1`. The username is `admin`, and the password is on the label under the gateway. If that fails, try `password`, or the password you set earlier.
3. **Check that the Wi-Fi name is not the factory default.** Cox requires this before bridge mode is enabled.
4. **Record the current settings:** Wi-Fi name and password, port forwards, and reserved addresses.
5. **Get a Wi-Fi access point** and an Ethernet cable for the PC. You will have no home Wi-Fi after the switch without the access point.
6. **Download the pfSense installer** from the official site and write it to a USB stick. The installer may need a working internet connection on the WAN port.
7. **Leave the gateway in its normal mode** until pfSense and the access point have been tested behind it.

## 5. Install and first setup

Build it behind the Panoramic gateway first, so the house stays online. During this stage pfSense gets a private `192.168.0.x` WAN address, which is expected.

1. Connect the pfSense **WAN** port to any Ethernet port on the Panoramic gateway.
2. Connect a PC directly to the pfSense **LAN** port.
3. Install pfSense from the USB stick, then remove the stick and reboot.
4. At the console, check that WAN and LAN are assigned to the right ports. Use option **1) Assign Interfaces** if not.
5. Browse to `https://192.168.1.1` (the factory LAN address) and accept the certificate warning. The factory login is `admin` / `pfsense`, unless you set a password during installation.
6. Complete the setup wizard:

| Wizard field | Value |
|---|---|
| Hostname | `pfsense` |
| Domain | `home.arpa` |
| Primary / secondary DNS | Leave blank |
| Override DNS | Unchecked |
| Timezone | Your local timezone |
| WAN type | DHCP |
| WAN MAC address | Leave blank |
| Block RFC1918 private networks | Checked |
| Block bogon networks | Checked |
| LAN IP address | `192.168.10.1` |
| Subnet mask | `24` |
| Admin password | A strong, unique password |

7. After the reload, renew the PC's address and log in at **`https://192.168.10.1`**:

```powershell
ipconfig /release
ipconfig /renew
```

If the PC does not get a `192.168.10.x` address, use console option **2) Set interface(s) IP address** to set LAN to `192.168.10.1`, `/24`, with DHCP from `192.168.10.100` to `192.168.10.249`.

## 6. Core configuration

Click **Save** and then **Apply Changes** wherever they appear. Menu names can vary slightly between versions.

### 6.1 WAN: Interfaces > WAN

| Setting | Value |
|---|---|
| Enable | Checked |
| IPv4 Configuration Type | DHCP |
| IPv6 Configuration Type | None for now (see section 10) |
| Block private networks | Checked |
| Block bogon networks | Checked |

### 6.2 LAN: Interfaces > LAN

| Setting | Value |
|---|---|
| Enable | Checked |
| IPv4 Configuration Type | Static IPv4 |
| IPv4 Address | `192.168.10.1` / `24` |
| IPv4 Upstream gateway | **None** |
| IPv6 Configuration Type | None for now |

Setting an upstream gateway on LAN makes pfSense treat it as a WAN, so leave it at None.

### 6.3 DHCP server: Services > DHCP Server > LAN

| Setting | Value |
|---|---|
| Enable DHCP server on LAN | Checked |
| Range from | `192.168.10.100` |
| Range to | `192.168.10.249` |
| DNS servers | Blank (clients receive `192.168.10.1`) |
| Gateway | Blank (clients receive `192.168.10.1`) |
| Domain name | Blank (uses `home.arpa`) |
| Default lease time | `86400` (1 day) |
| Maximum lease time | `172800` (2 days) |

**Reservations.** On the same page, add a static mapping with the device's MAC address, or add it from **Status > DHCP Leases**.

| Device | MAC address | Reserved IP |
|---|---|---|
| Printer (example) | `__:__:__:__:__:__` | `192.168.10.10` |
| NAS (example) | `__:__:__:__:__:__` | `192.168.10.20` |
| | | |

Only one DHCP server should run on this network. Turn DHCP off on the access point.

### 6.4 DNS

**Services > DNS Resolver**

| Setting | Value |
|---|---|
| Enable DNS Resolver | Checked |
| DNSSEC | Checked |
| DNS Query Forwarding | Unchecked |

**System > General Setup:** leave the DNS servers blank and uncheck **DNS Server Override**.

pfSense then looks names up directly rather than through the ISP. If you prefer a provider such as `1.1.1.1` or `9.9.9.9`, add it in General Setup and enable **DNS Query Forwarding**.

### 6.5 NAT: Firewall > NAT > Outbound

Leave the mode on **Automatic outbound NAT**. pfSense creates the rules that translate `192.168.10.0/24` to the WAN address.

### 6.6 Firewall rules: Firewall > Rules

| Interface | Action | Source | Destination | Purpose |
|---|---|---|---|---|
| WAN | (no rules) | - | - | All unsolicited inbound traffic is blocked by default |
| LAN | Pass | Any | LAN address, web ports | Anti-lockout rule (automatic) |
| LAN | Pass | LAN subnet | Any | Internet access (default rule) |

Replies to connections started from inside are allowed automatically. Do not add an "allow any" rule on WAN.

## 7. Security settings

- [ ] Change the default admin password.
- [ ] **System > Advanced > Admin Access:** use HTTPS, and leave SSH off unless needed.
- [ ] Never open the pfSense web page to the internet. Use a VPN (WireGuard or OpenVPN) for remote access.
- [ ] Leave UPnP off. If a game console needs it, allow only that console's reserved IP.
- [ ] Check **System > Update** regularly, and back up before each update.

## 8. Wi-Fi access point

Use a dedicated access point, a mesh kit in access point mode, or a spare Wi-Fi router. Set it up **before** the switch, while the Panoramic gateway still provides Wi-Fi.

1. Select **Access Point mode**. On a spare router without that mode, turn off its DHCP server.
2. Set its address to `192.168.10.2`, mask `255.255.255.0`, gateway `192.168.10.1`.
3. Connect it to the switch or the pfSense LAN port. On a spare router without Access Point mode, use one of its **LAN** ports, not its WAN port.
4. Give it a temporary Wi-Fi name, and check that a phone gets a `192.168.10.x` address and can browse.
5. After the switch, change it to your current Wi-Fi name and password. Most devices will then reconnect on their own.

## 9. Switch over and test

### 9.1 Switch

Do this when nobody needs the internet. Save a copy of this guide on the PC first.

1. Back up the pfSense configuration (section 11).
2. Connect a PC directly to the Panoramic gateway with an Ethernet cable and open `http://192.168.0.1`.
3. Log in, then go to **Gateway > At a Glance**.
4. Next to **Bridge Mode**, click **Enable**, then **OK** on the warning. The gateway restarts and its private Wi-Fi turns off.
5. Unplug everything from the gateway's Ethernet ports, including the PC.
6. Connect only the pfSense **WAN** port to the gateway. Cox says any Ethernet port works. If your model has a faster 2.5 Gb port (often marked with an orange stripe), use that one.
7. Power off pfSense and the gateway. Power on the gateway, wait until it is fully online, then power on pfSense.
8. Connect the PC and access point to the pfSense LAN side, and give the access point your usual Wi-Fi name and password.

If WAN gets no public address, power-cycle the gateway and then pfSense again, because cable modems can hold on to the first device they see. If it still fails, contact Cox.

### 9.2 Test from a Windows PC

```powershell
ipconfig /all                    # Expect 192.168.10.100-249, gateway and DNS 192.168.10.1
ping 192.168.10.1                # pfSense reachable
ping 1.1.1.1                     # Internet routing and NAT
nslookup example.com             # DNS via 192.168.10.1
tracert -d 1.1.1.1               # First hop is 192.168.10.1
```

### 9.3 Checklist

- [ ] **Status > Interfaces** shows a public WAN address. `192.168.0.x` means bridge mode is not on. An address starting `10.`, `192.168.`, `172.16.`-`172.31.` or `100.64.`-`100.127.` means another router or carrier NAT is upstream.
- [ ] The PC gets an address between `.100` and `.249`.
- [ ] Web browsing works on wired and Wi-Fi devices.
- [ ] **Status > DHCP Leases** lists the connected devices.
- [ ] Reserved devices receive their planned addresses.
- [ ] Everything recovers after pfSense is rebooted.

### 9.4 Go back to the Panoramic gateway

1. Unplug pfSense from the gateway and connect a PC to the gateway **with an Ethernet cable**. Cox requires a wired connection for this.
2. Open `http://192.168.0.1` and log in.
3. Go to **Gateway > At a Glance** and set **Bridge Mode** to **Disable**.
4. After it restarts, check that your Wi-Fi name and password are still set.

### 9.5 If bridge mode is not possible

- **Buy your own modem (cable service only).** Choose one from Cox's certified list that supports your plan, and return the gateway. Check first if you have Cox home phone, because it needs a voice-capable modem.
- **Keep the gateway as a router, with pfSense behind it.** This is the section 5 test layout. Browsing works, but double NAT can affect port forwarding, some games and incoming VPN connections.
- **Fiber service.** Ask Cox whether pfSense can connect directly to the ONT.

### 9.6 CoxWiFi hotspot

Bridge mode does **not** turn off the public `CoxWiFi` hotspot. Cox says it is separate from your home network. To turn it off, sign in at `cox.com/myprofile` and go to **Security & privacy > Cox Hotspot > Disable**.

Some customers reported in late 2026 that this option was missing from their account. If so, contact Cox support. Using your own modem removes the hotspot completely.

## 10. Optional: IPv6

Add this once IPv4 is stable **and the gateway is in bridge mode**. Without bridge mode, LAN devices are unlikely to get IPv6. pfSense users on Cox report that a `/56` prefix works.

| Page | Setting | Value |
|---|---|---|
| Interfaces > WAN | IPv6 Configuration Type | DHCP6 |
| Interfaces > WAN | DHCPv6 Prefix Delegation size | `56` (try `60` or `64` if it fails) |
| Interfaces > WAN | Send IPv6 prefix hint | Checked |
| Interfaces > LAN | IPv6 Configuration Type | Track Interface |
| Interfaces > LAN | IPv6 Interface / Prefix ID | WAN / `0` |

Check that router advertisements are enabled for LAN, and that **Firewall > Rules > LAN** has the default IPv6 allow rule. IPv6 does not use NAT, so the WAN firewall is what protects devices. Do not add broad IPv6 pass rules on WAN.

## 11. Backup and restore

- **Back up:** Diagnostics > Backup & Restore > Download configuration as XML. Turn on encryption, because the file contains password hashes and keys.
- **Restore:** use the same page, on this machine or on replacement hardware. Reassign the interfaces if the port names differ.
- Keep a copy somewhere other than the pfSense machine.

## 12. Troubleshooting

| Symptom | Check |
|---|---|
| No WAN address | Power-cycle the modem; check WAN/LAN are not swapped; Status > System Logs > DHCP |
| WAN address is `192.168.0.x` | Panoramic gateway is not in bridge mode; check **Gateway > At a Glance** |
| Bridge Mode cannot be enabled, or turns itself off | Activated Extenders/Pods, or a default Wi-Fi name (section 4) |
| No home Wi-Fi after the switch | Expected from the gateway; check the access point (section 8) |
| PC gets `169.254.x.x` | DHCP server is off on LAN, or the cable is in the wrong port |
| PC gets `192.168.0.x` | It is still connected to the old router, or the old router's DHCP is on |
| `ping 1.1.1.1` works but websites do not | DNS Resolver: Status > Services, then Diagnostics > DNS Lookup |
| PC reaches pfSense but not the internet | LAN allow rule, outbound NAT mode, LAN upstream gateway set to None |
| Locked out of the web page | Console option **3) Reset webConfigurator password** |

## 13. Change log

| Date | Change | By |
|---|---|---|
| 2026-12-29 | Initial proposed configuration | |
| 2026-12-29 | Added Cox Panoramic gateway bridge mode, access point and rollback steps | |
| 2026-12-30 | Linked the separate LAN44 and 44Net Connect guide | |

## 14. Sources

- [Cox: Enabling Bridge Mode on the Panoramic Wifi Gateway](https://www.cox.com/residential/support/enabling-bridge-mode-on-the-panoramic-wifi-gateway.html)
- [Cox: Hotspots with Panoramic Wifi](https://www.cox.com/residential/support/hotspots-with-panoramic-wifi.html)
- [Cox Community: Lack of hotspot setting](https://forums.cox.com/conversations/internet/lack-of-hotspot-setting/6ad82890db7dac565ed58c37)
- [Netgate Forum: Cox IPv6 Settings](https://forum.netgate.com/topic/160048/cox-ipv6-settings)
