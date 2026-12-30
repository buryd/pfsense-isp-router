# pfSense LAN44 and 44Net Connect

Adds a **LAN44** network to the working home router described in `pfSense-Home-Router-Configuration.md`. Devices on LAN44 get **44Net addresses by DHCP** from a **routed 44Net Connect subnet**. Those devices may talk only to other **44Net** addresses, and that traffic may enter and leave only through the **44Net Connect** tunnel.

The home LAN (`192.168.10.0/24`) keeps using the Cox connection for normal internet. This procedure has not been applied to a router.

Section 11 lists every interface, gateway, route, and firewall rule this setup needs. The worked example for subnet `44.27.10.192/28` is in `LAN44-traffic-flow.md`.

## 1. What this adds

| Item | Value |
|---|---|
| New device network | **LAN44** |
| Addresses on LAN44 | The routed subnet issued by 44Net Connect |
| Address assignment | DHCP on LAN44 |
| Tunnel | 44Net Connect, which uses **WireGuard** |
| Tunnel interface name | **NET44** |
| Traffic allowed on LAN44 | Destinations in `44.0.0.0/9` or `44.128.0.0/10`, plus DHCP and DNS to pfSense |
| Path for that traffic | The NET44 tunnel only |
| Home internet | Unchanged, still through WAN |

44Net, also called AMPRNet, is the amateur-radio IP network `44.0.0.0/9` and `44.128.0.0/10`. `44.192.0.0/10` is ordinary internet space and is **not** treated as 44Net in this design.

### Before you start

- The home router in the main guide is working: WAN has a public address, and the home LAN can browse.
- You have a [44Net Portal](https://portal.ampr.org) account and a **verified amateur radio callsign**.
- You can sign in to the [44Net Connect](https://connect.44net.cloud) dashboard.
- pfSense can reach the Connect endpoint over UDP. The usual Cox connection can do this.
- You have a place to plug in LAN44 devices: a spare Ethernet port, or a VLAN-capable switch and a VLAN on the existing LAN port. See section 4.

44Net addresses are for amateur radio use. Request only the addresses you will use.

## 2. How the pieces fit

```
                         Internet (Cox)
                              |
                         [ pfSense ]
                         /    |     \
            LAN          |     \     NET44  WireGuard tunnel
     192.168.10.1        |      \    44Net Connect
            |            |       \
     home devices        |        44.0.0.0/9 and 44.128.0.0/10
                         |
                      LAN44
                 routed 44Net subnet
                 gateway = first usable address
                         |
              44Net devices, addresses from DHCP
```

Three addresses are always reserved on the routed subnet:

| Address | Use |
|---|---|
| First address | Network address. Do not assign it. |
| First usable address | pfSense **LAN44** gateway. DHCP gives this to clients as their default gateway. |
| Last address | Broadcast address. Do not assign it. |

The tunnel itself has a **separate** single address, written as a `/32`. That address is the pfSense end of the WireGuard link. It is not the LAN44 gateway, and it is not handed out by DHCP.

## 3. Choose the subnet size

Count the devices that will live on LAN44, then add the gateway and leave a few spare addresses. Ask Connect for the smallest size that fits.

| Size | Total addresses | Usable host addresses, after network, gateway and broadcast |
|---|---|---|
| `/28` | 16 | 13 |
| `/27` | 32 | 29 |
| `/26` | 64 | 61 |
| `/25` | 128 | 125 |

Connect approves requests up to a `/28` automatically. A larger block needs a justification and may take longer. Connect currently offers routed blocks from `/29` through `/25`.

**If you meant 44 devices,** a `/27` is too small. Request a **`/26`**, which leaves 61 host addresses.

Use the subnet Connect actually assigns. The rest of this guide writes that subnet as `44.x.y.0/zz`. Replace every such value with yours.

### Example only: a `/26` for 44 devices

This example is **not** an assignment. Use it only to see how the numbers are laid out, then substitute your real subnet.

| Item | Example |
|---|---|
| Subnet | `44.60.10.0/26` |
| Network address | `44.60.10.0` |
| LAN44 gateway | `44.60.10.1` |
| Subnet mask | `255.255.255.192` (`/26`) |
| Static or reserved devices | `44.60.10.2` - `44.60.10.9` |
| **DHCP pool** | **`44.60.10.10` - `44.60.10.53`** (44 addresses) |
| Spare | `44.60.10.54` - `44.60.10.62` |
| Broadcast | `44.60.10.63` |

For a different size, keep the same pattern: gateway on the first usable address, reservations below the pool, DHCP pool large enough for every device, broadcast unused.

## 4. Plan the LAN44 connection

Pick one:

| Option | When to use it |
|---|---|
| Spare Ethernet port on pfSense | The firewall has a third port. This is the simplest. |
| VLAN 44 on the existing LAN port | The firewall has only WAN and LAN ports, and you have a switch that can tag VLAN 44. |
| USB Ethernet adapter | Only if the adapter is supported by your pfSense version. A spare built-in port is more reliable. |

Do **not** put LAN44 devices on the home LAN or on the home Wi-Fi network. They would receive `192.168.10.x` addresses, and 44Net traffic would be mixed with home traffic.

If LAN44 devices need Wi-Fi, use a separate access point, or a separate SSID, bridged only to LAN44. Turn DHCP off on that access point.

## 5. Request the tunnel and the subnet

Do this in the Connect dashboard **before** changing pfSense, because approval of a subnet larger than `/28` can take time.

### 5.1 Create the tunnel and keep the private key on pfSense

1. In pfSense, install WireGuard if it is not installed: **System > Package Manager > Available Packages**, search for `WireGuard`, install it.
2. Go to **VPN > WireGuard > Tunnels > Add Tunnel**.
3. Check **Enable Tunnel**. Description: `44Net Connect`.
4. Click **Generate**. Copy the **public** key. Leave this page open. The private key stays on pfSense.
5. In Connect, request a tunnel, choose a nearby endpoint, paste the pfSense public key, and create the tunnel.
6. Open the WireGuard configuration Connect shows you. If it contains `REPLACE_WITH_YOUR_PRIVATE_KEY`, that is expected. pfSense already has the private key.

If you instead let Connect generate the key pair, paste Connect's `PrivateKey` into pfSense and treat that file as a secret.

### 5.2 Record these values

| From the Connect configuration | Used for |
|---|---|
| `Address` (the IPv4 value) | Tunnel address. Use the address with prefix **`/32`**, even if Connect shows `/24`. |
| `MTU`, if present | Tunnel and NET44 MTU. If Connect omits it, use `1380`, the value in the 44Net examples. |
| Peer `PublicKey` | The Connect server's public key |
| Peer `PresharedKey`, if present | Pre-shared key |
| Peer `Endpoint` | Hostname or IP, and the port after the colon |
| Peer `PersistentKeepalive` | Keep-alive interval |
| Peer `AllowedIPs` | Paste exactly what Connect shows. Often `0.0.0.0/0`. On pfSense this means the peer **may** carry that traffic. It does **not** send all internet traffic through the tunnel. The routes in section 7 decide what is sent. |

Also record the **endpoint's IPv4 address**. If the endpoint is a hostname, resolve it and write down the address. You need it in section 7.

### 5.3 Request and attach the subnet

1. In Connect, go to **My Resources > Networks > Request Network**.
2. Request the size from section 3. For 44 devices, request a `/26` and state that the subnet will serve that many amateur-radio hosts behind one gateway.
3. Wait until the request is approved.
4. Edit the tunnel, set routing to **Static**, select the new network, and save.
5. Download the updated configuration. Write down:
   - Subnet, for example `44.x.y.0/zz`
   - Prefix length
   - The gateway address Connect shows, if it shows one. It should be the first usable address.

## 6. Create the WireGuard tunnel in pfSense

### 6.1 Tunnel

1. **VPN > WireGuard > Tunnels**, open `44Net Connect`.
2. Under **Interface Addresses**, enter the tunnel IPv4 address and select **`/32`**.
3. Set **MTU** to the value from section 5.2.
4. Save.

### 6.2 Peer

1. Open the tunnel and click **Add Peer**.
2. Leave the peer enabled.
3. Uncheck **Dynamic Endpoint**.
4. Enter the endpoint hostname or IP, and the port.
5. Enter **Keep Alive** from `PersistentKeepalive`.
6. Paste the Connect server's **Public Key**.
7. Paste **Pre-shared Key** only if the configuration includes one.
8. Under **Allowed IPs**, enter the IPv4 `AllowedIPs` value from the configuration.
9. Save.

### 6.3 Turn WireGuard on

1. **VPN > WireGuard > Settings**. Check **Enable WireGuard** and save.
2. Apply changes if asked.
3. **Status > WireGuard**. Expand the tunnel and confirm a recent handshake.

A handshake means pfSense can reach Connect. It does not yet mean LAN44 devices can use 44Net.

## 7. Route only 44Net through the tunnel

### 7.1 Keep the home internet on WAN

1. **System > Routing > Gateways**.
2. Set **Default Gateway IPv4** to the WAN gateway, not **Automatic**.
3. Save and apply.

If the default gateway stays on Automatic, pfSense can start sending home internet traffic into the 44Net tunnel.

### 7.2 Assign the tunnel as NET44

1. **Interfaces > Assignments**. Select the WireGuard port, which looks like `tun_wg0`, and click **Add**.
2. Open the new interface.
3. Check **Enable interface**. Description: `NET44`.
4. **IPv4 Configuration Type:** Static IPv4.
5. Enter the same tunnel address and **`/32`**.
6. **IPv6 Configuration Type:** None.
7. Set **MTU** to the same value as the tunnel.
8. Leave **Block private networks** and **Block bogon networks** unchecked.

### 7.3 Add the tunnel gateway

The Connect side of a `/32` tunnel has no separate gateway address, so the 44Net pfSense guide uses the tunnel's own address as the gateway.

1. Next to **IPv4 Upstream Gateway**, click **Add a new gateway**.
2. Name: `NET44_GW`.
3. Gateway address: the tunnel IPv4 address, **without** `/32`.
4. Add the gateway, then save and apply the interface.
5. **System > Routing > Gateways**, edit `NET44_GW`, check **Disable Gateway Monitoring**, save and apply.

### 7.4 Add the routes

1. **System > Routing > Static Routes**.
2. If the Connect endpoint's IPv4 address is inside `44.0.0.0/9` or `44.128.0.0/10`, add this route **first**, then save and apply it:

| Destination | Gateway |
|---|---|
| Endpoint address `/32` | WAN gateway |

   Without this route, the 44Net routes can send the tunnel's own packets into the tunnel, and the connection drops. If the endpoint address changes later, update this route.

3. Add these two routes:

| Destination | Gateway |
|---|---|
| `44.0.0.0/9` | `NET44_GW` |
| `44.128.0.0/10` | `NET44_GW` |

4. Apply changes.
5. **Diagnostics > Routes**. Confirm both 44Net routes use the WireGuard interface, and that the default route still uses WAN.
6. **Diagnostics > Ping**. Ping a known 44Net host, with the tunnel address as the source. Replies confirm the tunnel path. A host that does not answer ping is not proof that the tunnel failed; try another known host if you have one.

## 8. Create LAN44

### 8.1 Interface

**If you are using a spare port or USB adapter**

1. **Interfaces > Assignments**, add that port.
2. Open it and continue with the settings below.

**If you are using VLAN 44**

1. **Interfaces > VLANs > Add**.
2. Parent interface: the home **LAN** port. VLAN tag: `44`. Description: `LAN44`.
3. **Interfaces > Assignments**, add the new VLAN.
4. On the switch, tag VLAN 44 on the port that connects to pfSense. Put the ports for 44Net devices on VLAN 44 as untagged access ports. Do not leave those devices on the home VLAN.

**Interface settings**

| Setting | Value |
|---|---|
| Enable | Checked |
| Description | `LAN44` |
| IPv4 Configuration Type | Static IPv4 |
| IPv4 Address | First usable address of your subnet, prefix length from Connect |
| IPv4 Upstream Gateway | **None** |
| IPv6 Configuration Type | None |
| Block private networks | Unchecked |
| Block bogon networks | Unchecked |

Save and apply. Setting an upstream gateway here would make pfSense treat LAN44 as a WAN.

### 8.2 Keep 44Net addresses unchanged

Home devices must still be translated to the Cox address. LAN44 addresses must **not** be translated. If they are, other 44Net hosts see the wrong source address and replies fail.

1. **Firewall > NAT > Outbound**.
2. Select **Hybrid Outbound NAT**. Save.
3. Add a rule and place it **above** the automatic rules:

| Setting | Value |
|---|---|
| Do not NAT | Checked |
| Interface | `NET44` |
| Protocol | Any |
| Source | Your LAN44 subnet, for example `44.x.y.0/zz` |
| Destination | Any |
| Description | `LAN44 44Net addresses stay unchanged` |

4. Add a second **Do not NAT** rule with the same source, this time on interface **WAN**. This stops pfSense from rewriting a LAN44 address if a packet ever tries to leave through Cox.
5. Apply changes.

Leave the automatic rules for `192.168.10.0/24` in place.

## 9. DHCP for LAN44

**Services > DHCP Server**, open the **LAN44** tab.

| Setting | Value |
|---|---|
| Enable DHCP server on LAN44 | Checked, **after** the firewall rules in section 10 are in place |
| Address pool range | 44 addresses if you have 44 devices. On the example `/26`, `44.60.10.10` to `44.60.10.53`. On your subnet, a range that stays inside the usable addresses and outside the gateway. |
| DNS servers | The LAN44 gateway address. Do not give these devices `1.1.1.1` or the Cox DNS servers. |
| Gateway | Blank. Clients then receive the LAN44 address. |
| Domain name | `lan44.home.arpa` |
| Default lease time | `86400` |
| Maximum lease time | `172800` |

The home LAN DHCP server stays as it is.

**Reservations.** For a device that should keep the same 44Net address, add a static mapping with its MAC address, using an address outside the DHCP pool. On the example `/26`, that is `44.60.10.2` - `44.60.10.9`, or the spare addresses.

**DNS Resolver.** Under **Services > DNS Resolver**, make sure LAN44 is allowed to use the resolver, or that the resolver listens on all interfaces. LAN44 devices ask pfSense for names. They do not query public DNS servers directly.

## 10. Firewall rules

pfSense blocks traffic unless a rule allows it. Add the rules in each table from top to bottom. Do not add an "allow any" rule on LAN44 or NET44.

Use two aliases first, under **Firewall > Aliases**:

| Alias | Type | Contents |
|---|---|---|
| `NET44_NETS` | Network | `44.0.0.0/9` and `44.128.0.0/10` |
| `LAN44_NET` | Network | Your routed subnet |

### 10.1 Rules on LAN44

These rules control traffic **leaving the LAN44 devices**.

| Order | Action | Protocol | Source | Destination | Gateway | Purpose |
|---|---|---|---|---|---|---|
| 1 | Pass | UDP | LAN44 subnet | LAN44 address, port 67 | Default | DHCP, if your version does not add this automatically |
| 2 | Pass | TCP/UDP | LAN44 subnet | LAN44 address, port 53 | Default | DNS to pfSense |
| 3 | Pass | ICMP | LAN44 subnet | LAN44 address | Default | Ping the gateway while testing |
| 4 | Block | Any | LAN44 subnet | LAN44 address | Default | No other access to the firewall, including the web page |
| 5 | Block | Any | LAN44 subnet | `192.168.10.0/24` | Default | No access to the home LAN |
| 6 | Pass | Any | LAN44 subnet | `NET44_NETS` | **`NET44_GW`** | 44Net destinations, forced into the tunnel |
| 7 | Block | Any | LAN44 subnet | Any | Default | Everything else, including the public internet |

On rule 6, open **Display Advanced** and set **Gateway** to `NET44_GW`. That policy route is what keeps 44Net traffic on the tunnel.

Rule 7 is the rule that stops LAN44 devices from using Cox, from reaching `44.192.0.0/10`, and from reaching any other non-44Net address.

### 10.2 Rules on NET44

Put these on the **NET44** interface tab, not on the **WireGuard** group tab. Rules on the assigned tunnel tab send replies back through the same tunnel. A broad rule on the WireGuard group tab can skip that and break return traffic.

| Order | Action | Protocol | Source | Destination | Purpose |
|---|---|---|---|---|---|
| 1 | Block | Any | Any | `192.168.10.0/24` | 44Net cannot reach the home LAN |
| 2 | Block | Any | Any | This Firewall | 44Net cannot open the pfSense web page or other services on the firewall |
| 3 | Pass | Any | `NET44_NETS` | `LAN44_NET` | Other 44Net hosts may reach the LAN44 devices |
| 4 | Block | Any | Any | Any | Drop anything that is not from 44Net |

Rule 3 allows a 44Net host to start a connection to a LAN44 device, which is what "hosted" devices need. Replies to connections that a LAN44 device started are allowed automatically.

If a particular device should offer only one service, replace rule 3 with narrower rules, for example one port on one reserved address. The default above allows any 44Net host to reach any LAN44 device, because the addresses are public on 44Net.

### 10.3 Rules that stay as they are

| Interface | What to do |
|---|---|
| WAN | Do not add a rule that forwards internet traffic to LAN44. The tunnel starts from inside, so the WireGuard port does not need to be opened. |
| LAN (home) | Leave the existing internet rule. Home devices are **not** given a path onto LAN44. pfSense can still reach 44Net itself, which is useful for testing. |
| WireGuard group tab | Do not add an allow-all rule. |

### 10.4 Stop 44Net traffic from leaking to Cox

Add these under **Firewall > Rules > Floating**:

| Action | Interface | Direction | Source | Destination | Purpose |
|---|---|---|---|---|---|
| Block | WAN | Out | `LAN44_NET` | Any | A LAN44 packet must never leave through Cox |
| Block | WAN | Out | Any | `NET44_NETS` | 44Net destinations must not be sent to Cox |

The second rule does not block the tunnel itself. WireGuard packets are addressed to the Connect endpoint. If that endpoint address is inside 44Net, add a pass rule **above** the second block rule: WAN, out, destination = the endpoint `/32`, protocol UDP, destination port = the Connect port.

## 11. Required interfaces, gateways, routes, and rules

Use this list after sections 6 through 10. Replace `44.x.y.0/zz` and the LAN44 address with the subnet Connect assigned. The tunnel `/32` and the Connect endpoint address come from the tunnel configuration. The WAN address and WAN gateway come from Cox.

### 11.1 Interfaces

| Interface | Address | Upstream gateway on the interface | Role |
|---|---|---|---|
| WAN | Public IPv4 from Cox, by DHCP | The gateway Cox supplies | Internet, and the outer WireGuard packets |
| LAN | `192.168.10.1/24` | None | Home network |
| LAN44 | First usable address of `44.x.y.0/zz` | None | 44Net devices |
| NET44 | Tunnel address `/32` | `NET44_GW` | Inner 44Net traffic |

LAN44 may be a spare Ethernet port, a supported USB adapter, or VLAN 44 on the LAN port. Do not set an upstream gateway on LAN or LAN44.

### 11.2 Gateways

| Gateway | Address | Used by |
|---|---|---|
| WAN gateway | The gateway Cox gives the WAN interface | Default route, and the endpoint `/32` route when that route is required |
| `NET44_GW` | Tunnel IPv4 address, without `/32` | Static routes for `44.0.0.0/9` and `44.128.0.0/10`, and the LAN44 policy route |
| LAN44 gateway | First usable address of `44.x.y.0/zz` | Default gateway and DNS server for every LAN44 device |
| Home gateway | `192.168.10.1` | Default gateway and DNS server for home devices |

Set **Default Gateway IPv4** to the WAN gateway. Disable gateway monitoring on `NET44_GW`.

### 11.3 Routes on pfSense

Connected routes appear when the interfaces are addressed. Add the static routes yourself.

| Destination | Next hop | Kind |
|---|---|---|
| `0.0.0.0/0` | WAN gateway | Default route |
| WAN subnet | WAN, connected | Reach the Cox gateway |
| `192.168.10.0/24` | LAN, connected | Reach home devices |
| `44.x.y.0/zz` | LAN44, connected | Reach LAN44 devices |
| Tunnel address `/32` | NET44, connected | The WireGuard interface |
| `44.0.0.0/9` | `NET44_GW` | Static route into the tunnel |
| `44.128.0.0/10` | `NET44_GW` | Static route into the tunnel |
| Connect endpoint `/32` | WAN gateway | Static route, only if the endpoint address is inside `44.0.0.0/9` or `44.128.0.0/10` |

44Net Connect must also route `44.x.y.0/zz` to this tunnel. That route is created in the Connect dashboard when the subnet is attached to the tunnel. It is not a route typed into pfSense.

### 11.4 Routes on a LAN44 device

| Destination | Next hop |
|---|---|
| Its own subnet `44.x.y.0/zz` | Directly on LAN44 |
| Every other address | LAN44 gateway |

The device does not need a route to the tunnel. pfSense sends permitted 44Net traffic into the tunnel.

### 11.5 Firewall and NAT rules

Aliases:

| Alias | Contents |
|---|---|
| `NET44_NETS` | `44.0.0.0/9`, `44.128.0.0/10` |
| `LAN44_NET` | `44.x.y.0/zz` |

LAN44, from the top:

| Order | Action | Protocol | Source | Destination | Gateway |
|---|---|---|---|---|---|
| 1 | Pass | UDP | `LAN44_NET` | LAN44 address, port 67 | Default |
| 2 | Pass | TCP/UDP | `LAN44_NET` | LAN44 address, port 53 | Default |
| 3 | Pass | ICMP | `LAN44_NET` | LAN44 address | Default |
| 4 | Block | Any | `LAN44_NET` | LAN44 address | Default |
| 5 | Block | Any | `LAN44_NET` | `192.168.10.0/24` | Default |
| 6 | Pass | Any | `LAN44_NET` | `NET44_NETS` | `NET44_GW` |
| 7 | Block | Any | `LAN44_NET` | Any | Default |

NET44, from the top, on the NET44 tab only:

| Order | Action | Protocol | Source | Destination |
|---|---|---|---|---|
| 1 | Block | Any | Any | `192.168.10.0/24` |
| 2 | Block | Any | Any | This Firewall |
| 3 | Pass | Any | `NET44_NETS` | `LAN44_NET` |
| 4 | Block | Any | Any | Any |

WAN and floating:

| Where | Action | Direction | Source | Destination | Notes |
|---|---|---|---|---|---|
| WAN | No pass rule to LAN44 | In | Any | `LAN44_NET` | Internet clients must not reach LAN44 through the Cox address |
| WAN | No WireGuard pass rule | In | Any | WAN address | The tunnel starts from inside |
| Floating | Block | Out on WAN | `LAN44_NET` | Any | LAN44 packets must not leave through Cox |
| Floating | Block | Out on WAN | Any | `NET44_NETS` | 44Net destinations must not leave through Cox |
| Floating, only if the endpoint is inside 44Net | Pass | Out on WAN | Any | Endpoint `/32`, UDP, Connect port | Place this above the 44Net block |

Home LAN keeps its existing rule that allows the home subnet to reach the internet. Do not add a home-LAN rule that passes traffic to LAN44. Do not add an allow-all rule on the WireGuard group tab.

Outbound NAT, Hybrid mode:

| Interface | Source | Action |
|---|---|---|
| WAN | `192.168.10.0/24` | Translate to the WAN address. This is the automatic rule. |
| NET44 | `LAN44_NET` | Do not NAT |
| WAN | `LAN44_NET` | Do not NAT |

## 12. Turn it on and test

1. Back up the configuration first. See the main guide.
2. Confirm the rules in section 10 are saved and applied, the list in section 11 matches the router, and DHCP on LAN44 is still off.
3. Enable DHCP on LAN44.
4. Connect **one** test device to LAN44, by cable or by the LAN44 Wi-Fi network. Do not connect it to the home LAN.
5. On that device, check the address it received.

On Windows:

```powershell
ipconfig /all
```

Expect:

- An address inside your DHCP pool, not a `192.168.10.x` address
- Subnet mask matching your prefix
- Default gateway equal to the LAN44 address
- DNS server equal to the LAN44 address

6. From the test device:

```powershell
ping <LAN44 gateway>          # Should reply
ping <a known 44Net host>     # Should reply if that host answers ping
ping 1.1.1.1                  # Should fail
ping 192.168.10.1             # Should fail
```

7. From a home LAN device, confirm ordinary browsing still works, and that `ping` to the test device's 44Net address fails.
8. From another 44Net host, if you have one, connect to the test device. The connection should arrive through the tunnel.
9. On pfSense, open **Diagnostics > States** and confirm LAN44 connections to 44Net addresses show the WireGuard interface, not WAN.
10. Unplug or disable the tunnel briefly, from **VPN > WireGuard**, and ping a 44Net host from the test device again. The ping should fail. It must not start working through Cox. Turn the tunnel back on.
11. Reboot pfSense and repeat steps 5 to 8.
12. When one device works, connect the rest. **Status > DHCP Leases** should show only LAN44-pool addresses for devices on that network.

## 13. What LAN44 devices can and cannot do

| From a LAN44 device | Result |
|---|---|
| Reach another `44.0.0.0/9` or `44.128.0.0/10` address | Allowed, through the tunnel |
| Be reached by another 44Net host | Allowed, through the tunnel |
| Get an address by DHCP, and use pfSense for DNS | Allowed |
| Browse the ordinary internet | Blocked |
| Reach home devices on `192.168.10.0/24` | Blocked |
| Open the pfSense web page | Blocked. Manage pfSense from the home LAN. |
| Reach `44.192.0.0/10` | Blocked. That range is not 44Net. |

Software updates on LAN44 devices will fail while this policy is in place, because update servers are usually not on 44Net. Update a device from the home LAN, or add a temporary, narrow firewall rule, and remove that rule afterward.

## 14. Troubleshooting

| Symptom | Check |
|---|---|
| No WireGuard handshake | Peer public key, endpoint, port, keep-alive, and that the Connect tunnel lists the pfSense public key. **Status > System Logs > Firewall** for blocked UDP. |
| Handshake worked, then stopped after the routes were added | The endpoint is inside 44Net and the `/32` WAN route is missing or points at the old address. |
| Home internet stopped | Default gateway is still the WAN gateway. The 44Net routes use `NET44_GW`, not the default route. |
| Test device gets `192.168.10.x` or `169.254.x.x` | It is on the wrong port or VLAN, or DHCP on LAN44 is off. |
| Device has a 44Net address but cannot ping the gateway | Cable or VLAN, and the ICMP rule on LAN44. |
| Gateway answers, 44Net hosts do not | Rule 6 on LAN44 uses gateway `NET44_GW`. Both static routes exist. **Do not NAT** is enabled on NET44. |
| 44Net hosts cannot start a connection to the device | Rule 3 is on the **NET44** tab, the source is `NET44_NETS`, and the WireGuard group tab has no rule that matches first. |
| Some sites or sessions hang | MTU. Use the Connect MTU, or `1380` if none was given, on both the tunnel and NET44. |
| Device can reach `1.1.1.1` | Rule 7 on LAN44 is missing, or it is above the pass rule. Check **Diagnostics > States**. |
| 44Net traffic still works when the tunnel is down | A LAN44 packet is leaving through WAN. Recheck the floating rules and the gateway on the LAN44 pass rule. |

## 15. Undo

1. Disable DHCP on LAN44.
2. Disable the LAN44 and NET44 interfaces, or remove those assignments.
3. Remove the two 44Net static routes, and the endpoint `/32` route if you added one.
4. Disable the WireGuard tunnel.
5. Remove the floating rules and the **Do not NAT** rules. Outbound NAT can go back to **Automatic** if nothing else needs Hybrid mode.
6. Set **Default Gateway IPv4** back to the WAN gateway if you changed it.

The home LAN is unaffected if those steps are done in this order and the WAN default route is left in place.

## 16. Sources

- [44Net Connect on pfSense](https://wiki.ampr.org/wiki/44Net_Connect/pfSense)
- [44Net Connect pfSense quick start](https://wiki.ampr.org/wiki/44Net_Connect/Quick_Start/PFsense)
- [44Net Connect routed subnet](https://wiki.ampr.org/wiki/44Net_Connect/Routed_Subnet)
- [44Net Connect user guide](https://connect.44net.cloud/help/)
- [ARDC: 44Net address ranges](https://www.ardc.net/44net/)
- [pfSense: assign a WireGuard interface](https://docs.netgate.com/pfsense/en/latest/vpn/wireguard/assign.html)
- [pfSense: WireGuard rules and NAT](https://docs.netgate.com/pfsense/en/latest/vpn/wireguard/rules.html)
- [pfSense: outbound NAT](https://docs.netgate.com/pfsense/en/latest/nat/outbound.html)
