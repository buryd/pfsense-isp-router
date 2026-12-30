# Network logic diagram

Labeled paths for the home LAN and the LAN44 44Net network. The LAN44 subnet is `44.x.y.0/zz` because 44Net Connect issues the real block.

Solid lines are working paths. Dashed lines are traffic the firewall drops.

```mermaid
flowchart TB
    Internet["Internet"]
    Cox["Cox Panoramic gateway<br/>Bridge mode, modem only<br/>Private Wi-Fi off"]
    Connect["44Net Connect endpoint<br/>WireGuard"]
    Net44["44Net<br/>44.0.0.0/9 and 44.128.0.0/10"]

    subgraph PF["pfSense"]
        WAN["WAN<br/>Public IPv4 from Cox by DHCP<br/>Default gateway for the firewall"]
        Core["Firewall, DHCP, DNS resolver<br/>Home LAN: outbound NAT<br/>LAN44: no NAT"]
        LAN["LAN<br/>192.168.10.1/24"]
        LAN44["LAN44<br/>Gateway: first usable address<br/>of the routed subnet 44.x.y.0/zz"]
        NET44["NET44<br/>WireGuard tunnel address /32<br/>Gateway NET44_GW"]
    end

    Switch["Home switch"]
    AP["Wi-Fi access point<br/>192.168.10.2"]
    HomeDev["Home devices<br/>DHCP 192.168.10.100-249<br/>Reservations 192.168.10.10-99"]
    Lan44Dev["LAN44 devices<br/>44Net addresses from DHCP<br/>DNS and gateway: LAN44 address"]

    Internet --- Cox
    Cox -->|"Coax in, Ethernet to WAN"| WAN
    WAN --- Core
    Core --- LAN
    Core --- LAN44
    Core --- NET44

    LAN --- Switch
    Switch --- AP
    Switch --- HomeDev
    AP --- HomeDev
    LAN44 --- Lan44Dev

    WAN -->|"WireGuard UDP to the Connect endpoint"| Connect
    NET44 -->|"Inner traffic: 44Net destinations only"| Connect
    Connect --- Net44

    HomeDev -->|"Allowed: internet, translated to the WAN address"| Core
    Lan44Dev -->|"Allowed: DHCP, DNS, and ping to the LAN44 address"| LAN44
    Lan44Dev -->|"Allowed: 44.0.0.0/9 and 44.128.0.0/10 only"| NET44

    Lan44Dev -.->|"Blocked: home LAN, pfSense web page, public internet"| Core
    Net44 -.->|"Blocked: home LAN and pfSense services"| Core
    Internet -.->|"Blocked: unsolicited inbound to LAN or LAN44"| WAN
```

- Home devices use `192.168.10.1` and leave through WAN, with their addresses translated to the Cox address.
- LAN44 devices use the first usable address of the Connect subnet. Their 44Net traffic is forced onto `NET44_GW` and leaves unchanged through the tunnel.
- The tunnel itself rides over WAN as WireGuard, then carries only 44Net traffic inside.
- LAN44 may be a spare pfSense port, or VLAN 44 on the LAN port if the firewall has only two ports.
