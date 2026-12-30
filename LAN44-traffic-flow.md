# LAN44 traffic flow to a hosted host

Procedure for a remote browser reaching one host on LAN44. This uses the assumed 44Net Connect subnet `44.27.10.192/28`. It has not been applied to a router.

The tunnel address, the Connect endpoint, the WAN address, and the WAN gateway are assigned later. This procedure writes them as `<tunnel /32>`, `<endpoint>`, `<WAN address>`, and `<WAN gateway>`.

## 1. Address assignment

`44.27.10.192/28` covers `44.27.10.192` through `44.27.10.207`. The mask is `255.255.255.240`.

| Address | Use |
|---|---|
| `44.27.10.192` | Network address |
| `44.27.10.193` | pfSense LAN44 gateway, and the DNS server given to LAN44 devices |
| **`44.27.10.194`** | **This LAN44 host** |
| `44.27.10.195` - `44.27.10.206` | Other LAN44 devices |
| `44.27.10.207` | Broadcast address |

The host uses mask `255.255.255.240`, gateway `44.27.10.193`, and DNS `44.27.10.193`. It can receive `44.27.10.194` from DHCP or from a reservation. The tunnel address is separate and is not this host address.

## 2. Interfaces

| Interface | Address | Upstream gateway on the interface | Role in this browse |
|---|---|---|---|
| WAN | `<WAN address>` from Cox, by DHCP | `<WAN gateway>` | Receives the outer WireGuard packet |
| LAN | `192.168.10.1/24` | None | Not used by this browse |
| LAN44 | `44.27.10.193/28` | None | Delivers the packet to `44.27.10.194` |
| NET44 | `<tunnel /32>` | `NET44_GW` | Receives the decrypted 44Net packet |

## 3. Gateways

| Gateway | Address | Use |
|---|---|---|
| `<WAN gateway>` | Supplied by Cox | Default route for pfSense, and the path for the outer WireGuard packets |
| `NET44_GW` | Tunnel address without `/32` | Sends 44Net destinations into the tunnel. Gateway monitoring is disabled. |
| LAN44 gateway | `44.27.10.193` | Default gateway of host `44.27.10.194` |
| Home gateway | `192.168.10.1` | Home devices only. This browse does not use it. |

**Default Gateway IPv4** on pfSense stays `<WAN gateway>`.

## 4. Routes

### 4.1 Routes on pfSense

| Destination | Next hop | Kind |
|---|---|---|
| `0.0.0.0/0` | `<WAN gateway>` | Default route |
| WAN subnet | WAN, connected | Reach the Cox gateway |
| `192.168.10.0/24` | LAN, connected | Home network |
| `44.27.10.192/28` | LAN44, connected | Reach `44.27.10.194` |
| `<tunnel /32>` | NET44, connected | WireGuard interface |
| `44.0.0.0/9` | `NET44_GW` | Static route |
| `44.128.0.0/10` | `NET44_GW` | Static route |
| `<endpoint>/32` | `<WAN gateway>` | Static route, only if `<endpoint>` is inside `44.0.0.0/9` or `44.128.0.0/10` |

44Net Connect routes `44.27.10.192/28` to this tunnel. That is why the browse arrives at Connect, and not at the Cox address.

### 4.2 Routes on host `44.27.10.194`

| Destination | Next hop |
|---|---|
| `44.27.10.192/28` | Directly on LAN44 |
| Every other address, including the remote 44Net user | `44.27.10.193` |

### 4.3 Route on the remote computer

| Destination | Next hop |
|---|---|
| `44.27.10.194` | The remote computer's own default gateway |

## 5. Firewall and NAT rules

Aliases: `NET44_NETS` is `44.0.0.0/9` and `44.128.0.0/10`. `LAN44_NET` is `44.27.10.192/28`.

### 5.1 LAN44

| Order | Action | Protocol | Source | Destination | Gateway |
|---|---|---|---|---|---|
| 1 | Pass | UDP | `44.27.10.192/28` | `44.27.10.193`, port 67 | Default |
| 2 | Pass | TCP/UDP | `44.27.10.192/28` | `44.27.10.193`, port 53 | Default |
| 3 | Pass | ICMP | `44.27.10.192/28` | `44.27.10.193` | Default |
| 4 | Block | Any | `44.27.10.192/28` | `44.27.10.193` | Default |
| 5 | Block | Any | `44.27.10.192/28` | `192.168.10.0/24` | Default |
| 6 | Pass | Any | `44.27.10.192/28` | `NET44_NETS` | `NET44_GW` |
| 7 | Block | Any | `44.27.10.192/28` | Any | Default |

Rule 6 is the rule the host's reply uses when the remote user is a 44Net address.

### 5.2 NET44

Place these on the NET44 tab, not on the WireGuard group tab.

| Order | Action | Protocol | Source | Destination |
|---|---|---|---|---|
| 1 | Block | Any | Any | `192.168.10.0/24` |
| 2 | Block | Any | Any | This Firewall |
| 3 | Pass | Any | `NET44_NETS` | `44.27.10.192/28` |
| 4 | Block | Any | Any | Any |

Rule 3 is the rule that admits the browse. Rule 4 drops a browse whose source is not a 44Net address. A pass rule on the NET44 tab sends the reply back out the same tunnel.

### 5.3 WAN and floating rules

| Where | Action | Direction | Source | Destination |
|---|---|---|---|---|
| WAN | No pass rule to LAN44 | In | Any | `44.27.10.192/28` |
| WAN | No WireGuard pass rule | In | Any | `<WAN address>` |
| Floating | Block | Out on WAN | `44.27.10.192/28` | Any |
| Floating | Block | Out on WAN | Any | `NET44_NETS` |
| Floating, only if `<endpoint>` is inside 44Net | Pass, above the 44Net block | Out on WAN | Any | `<endpoint>/32`, UDP, Connect port |

The home LAN keeps its rule that allows `192.168.10.0/24` to reach the internet. It has no rule that passes home traffic to LAN44.

### 5.4 Outbound NAT

Hybrid mode.

| Interface | Source | Action |
|---|---|---|
| WAN | `192.168.10.0/24` | Translate to the WAN address |
| NET44 | `44.27.10.192/28` | Do not NAT |
| WAN | `44.27.10.192/28` | Do not NAT |

## 6. Traffic from the browser to pfSense

Assume the remote user opens `http://44.27.10.194`.

1. The browser sends a TCP connection to destination `44.27.10.194`, port 80. The source address is the remote user's own address. The remote computer sends that packet to its default gateway.
2. 44Net Connect's route for `44.27.10.192/28` delivers the packet to the Connect endpoint. Internet routers do not deliver it to `<WAN address>`.
3. Connect places the original packet inside a WireGuard packet and sends that to `<WAN address>`. The outer packet is UDP and follows the default route through the internet. The inner packet still has destination `44.27.10.194`.
4. If `<endpoint>` is inside 44Net, pfSense uses the endpoint `/32` route through `<WAN gateway>` so the tunnel packets do not match the 44Net static routes.
5. The Cox Panoramic gateway is in bridge mode, so it passes that UDP to the pfSense WAN port.
6. pfSense receives the UDP on WAN, decrypts WireGuard, and the original packet appears on NET44. Its destination is still `44.27.10.194`.

## 7. What pfSense does with it

1. NET44 rule 3 passes the packet only when the source is in `NET44_NETS` and the destination is in `44.27.10.192/28`.
2. If the remote user is browsing from an ordinary internet address, NET44 rule 4 drops the packet. It never reaches the LAN44 host.
3. If the source is a 44Net address, the connected route for `44.27.10.192/28` forwards the packet out LAN44 to `44.27.10.194`.
4. The host replies to the remote 44Net address. That address is outside `44.27.10.192/28`, so the host sends the reply to `44.27.10.193`.
5. LAN44 rule 6 passes the reply and sets the gateway to `NET44_GW`. The static routes for `44.0.0.0/9` and `44.128.0.0/10` also point at `NET44_GW`.
6. The do-not-NAT rule on NET44 leaves the source address as `44.27.10.194`. The reply returns through the same tunnel.
7. The floating WAN rules drop the reply if it tries to leave through Cox.

A browse aimed at `<WAN address>` does not reach this host. WAN has no rule that forwards internet traffic to LAN44.
