# LAN44 traffic flow to a hosted host

Example of a remote browser reaching one host on LAN44. This uses the assumed 44Net Connect subnet `44.27.10.192/28`. It has not been applied to a router.

## Address assignment

`44.27.10.192/28` covers `44.27.10.192` through `44.27.10.207`. The mask is `255.255.255.240`.

| Address | Use |
|---|---|
| `44.27.10.192` | Network address |
| `44.27.10.193` | pfSense LAN44 gateway, and the DNS server given to LAN44 devices |
| **`44.27.10.194`** | **This LAN44 host** |
| `44.27.10.195` - `44.27.10.206` | Other LAN44 devices |
| `44.27.10.207` | Broadcast address |

The host uses mask `255.255.255.240`, gateway `44.27.10.193`, and DNS `44.27.10.193`. It can receive `44.27.10.194` from DHCP or from a reservation. The tunnel's own `/32` address is separate and is not this host address.

## Traffic from the browser to pfSense

Assume the remote user opens `http://44.27.10.194`.

1. The browser sends a TCP connection to destination `44.27.10.194`, port 80. The source address is the remote user's own address.
2. That destination is inside the subnet 44Net Connect routes to this tunnel. Internet routers deliver the packet to the 44Net Connect endpoint. They do not deliver it to the Cox WAN address.
3. Connect places the original packet inside a WireGuard packet and sends that across the internet to the public address of the pfSense WAN. The outer packet is UDP. The inner packet still has destination `44.27.10.194`.
4. The Cox Panoramic gateway is in bridge mode, so it passes that UDP to the pfSense WAN port.
5. pfSense receives the UDP on WAN, decrypts WireGuard, and the original packet appears on the **NET44** interface. At that point the packet has reached the router. Its destination is still `44.27.10.194`.

## What pfSense does with it

The NET44 firewall rule allows the packet only if the source is in `44.0.0.0/9` or `44.128.0.0/10`. If the remote user is browsing from an ordinary internet address, pfSense drops the packet here, and it never reaches the LAN44 host.

If the source is a 44Net address, pfSense forwards the packet out LAN44 to `44.27.10.194`. The reply returns through the same tunnel. The host address is not translated to the Cox address.

A browse aimed at the Cox public address does not reach this host. WAN has no rule that forwards internet traffic to LAN44.
