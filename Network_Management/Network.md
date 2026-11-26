# Troubleshooting IP

## Ping

```text
C:\>ping 127.0.0.1
```

Pings the IPv4 loopback address `127.0.0.1`. A successful reply confirms that the TCP/IP protocol stack is installed and operating locally, but it does not confirm that the network adapter or external network is working.

Example output:

```text
Pinging 127.0.0.1 with 32 bytes of data:
Reply from 127.0.0.1: bytes=32 time<1ms TTL=128
Reply from 127.0.0.1: bytes=32 time<1ms TTL=128
Reply from 127.0.0.1: bytes=32 time<1ms TTL=128
Reply from 127.0.0.1: bytes=32 time<1ms TTL=128
Ping statistics for 127.0.0.1:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
```

## Verify the IP configuration

```text
ipconfig /all
```

Displays detailed Windows network configuration, including the active IP address, subnet mask, default gateway, DNS servers, DHCP status, and MAC address.

```text
ipconfig /flushdns
```

Clears the Windows DNS resolver cache. This can help after DNS records or server mappings change.

```text
ipconfig /release
```

Releases the currently assigned IPv4 configuration, commonly returning DHCP-assigned address information to the DHCP server.

```text
ipconfig /renew
```

Requests a new IPv4 configuration from a DHCP server, including an IP address, subnet mask, default gateway, and DNS settings.

## Configure static NAT

```cisco
configure terminal
```

Enters global configuration mode on the Cisco device.

```cisco
ip nat inside source static 10.0.0.2 122.1.1.1
ip nat inside source static 10.0.0.3 122.1.1.2
```

Creates static one-to-one NAT mappings:

- `10.0.0.2` is translated to public address `122.1.1.1`.
- `10.0.0.3` is translated to public address `122.1.1.2`.

```cisco
end
```

Exits configuration mode and returns to privileged EXEC mode.

## Display active NAT translations

```cisco
show ip nat translations
```

Displays current NAT mappings, including the original private address, translated address, protocol, port information, and whether the mapping is static or dynamic.

```cisco
configure terminal
```

Enters global configuration mode.

## Enable NAT on router interfaces

```cisco
interface e0/1
ip nat inside
```

Configures Ethernet interface `e0/1` as the NAT inside interface. Traffic entering this interface is eligible for outbound address translation.

```cisco
interface e0/0
ip nat outside
```

Configures Ethernet interface `e0/0` as the NAT outside interface. This is normally the interface connected to the public or external network.

```cisco
end
```

Exits configuration mode and returns to privileged EXEC mode.

## Show NAT configuration

```cisco
show ip nat translations
```

Displays active NAT translations and confirms whether the configured mappings are being used.

## Configure dynamic NAT with overload (PAT)

```cisco
configure terminal
```

Enters global configuration mode.

```cisco
access-list 1 permit 192.168.1.0 0.0.0.255
```

Creates standard ACL 1 and permits traffic sourced from the `192.168.1.0/24` network. The wildcard mask `0.0.0.255` represents all host addresses in that subnet.

```cisco
ip nat pool uc 192.168.3.50 192.168.3.50 netmask 255.255.255.0
```

Creates the NAT pool named `uc` using `192.168.3.50` as both the starting and ending address. This creates a pool containing one public address.

```cisco
ip nat inside source list 1 pool uc overload
```

Associates ACL 1 with the `uc` NAT pool and enables overload (PAT). Multiple private hosts can share the same public IP address using different port numbers.

```cisco
interface e0/1
ip nat inside
interface e0/0
ip nat outside
end
```

- `interface e0/1` selects the LAN-facing interface and marks it as inside.
- `interface e0/0` selects the WAN-facing interface and marks it as outside.
- `end` exits configuration mode and returns to privileged EXEC mode.

## IP routing

```cisco
en
```

Short for `enable`; enters privileged EXEC mode.

```cisco
show ip route
```

Displays the router's IPv4 routing table, including connected, static, and dynamically learned routes.

## Check static routing

```cisco
show ip route
```

Displays the routing table so the configured static route and its destination can be verified.

```cisco
ping 192.168.1.2
```

Tests IP reachability to `192.168.1.2` and helps verify that the static route and destination network are working.

## Configure a static route

```cisco
configure terminal
```

Enters global configuration mode.

```cisco
ip route 192.168.1.0 255.255.255.0 192.168.0.2
```

Creates a static route to network `192.168.1.0/24`. Packets destined for that network are forwarded through the next-hop address `192.168.0.2`.

```cisco
end
```

Exits configuration mode.

## Verify the static route

```cisco
show ip route
```

Displays the routing table and confirms whether the static route is present.

```cisco
ping 192.168.1.2
```

Tests reachability of a host in the remote network.

## Create a GRE tunnel on the first router

```cisco
configure terminal
interface tunnel 1
```

Enters global configuration mode and creates or selects Tunnel interface 1.

```cisco
ip address 40.0.0.1 255.0.0.0
```

Assigns `40.0.0.1/8` as the tunnel interface address.

```cisco
 tunnel source e0/0
```

Specifies Ethernet interface `e0/0` as the physical source of GRE tunnel traffic.

```cisco
tunnel destination 192.168.1.2
```

Specifies `192.168.1.2` as the remote tunnel endpoint.

```cisco
end
```

Exits configuration mode.

## Create a GRE tunnel on the second router

```cisco
configure terminal
interface tunnel 1
```

Enters configuration mode and creates or selects Tunnel interface 1.

```cisco
ip address 40.0.0.2 255.0.0.0
```

Assigns `40.0.0.2/8` as the tunnel interface address on the second router.

```cisco
tunnel source e0/0
```

Uses `e0/0` as the physical interface from which tunnel packets are sent.

```cisco
tunnel destination 192.168.0.1
```

Sets `192.168.0.1` as the remote tunnel endpoint.

```cisco
end
```

Exits configuration mode.

## Observe the tunnel

```cisco
show interface tunnel 1
```

Displays Tunnel 1 status, IP configuration, line protocol state, encapsulation type, counters, and source/destination settings.

```cisco
ping 40.0.0.1
```

Tests connectivity across the GRE tunnel to the tunnel address on the first router.

# Trunking and switch configuration

The following commands configure basic switch access, security, management, and connection settings.

```text
Switch>enable
Switch#configure terminal
Switch(config)#hostname S1
```

- `enable` enters privileged EXEC mode.
- `configure terminal` enters global configuration mode.
- `hostname S1` changes the switch name to `S1`.

```text
S1(config)#enable secret todd
```

Configures an encrypted enable secret named `todd` for privileged mode access.

```text
S1(config)#interface f0/15
S1(config-if)#description 1st connection to S3
S1(config)#interface f0/16
S1(config-if)#description 2nd connection to S3
```

Selects FastEthernet interfaces `f0/15` and `f0/16` and adds descriptive labels identifying the links to switch S3.

```text
S1(config-if)#speed 1000
S1(config-if)#duplex full
```

Sets a Gigabit interface speed and forces full-duplex operation. Speed and duplex should match the settings of the connected device.

```text
S1(config)#line console 0
S1(config-line)#password console
S1(config-line)#login
```

Protects console access with the password `console` and enables login authentication on the console line.

```text
S1(config)#line vty 0 15
S1(config-line)#password telnet
S1(config-line)#login
```

Configures virtual terminal lines 0 through 15 for remote access, sets the Telnet password to `telnet`, and enables login authentication.

```text
S1(config)#interface vlan 1
S1(config-if)#ip address 192.168.10.17 255.255.255.240
S1(config-if)#no shutdown
```

Configures the management VLAN interface with IP address `192.168.10.17/28` and activates it.

```text
S1(config)#ip default-gateway 192.168.10.30
```

Configures `192.168.10.30` as the default gateway for switch management traffic.

```text
S1(config)#banner motd #this is my S1 switch#
```

Creates a Message of the Day banner with `#` as the beginning and ending delimiter.

```text
S1(config)#exit
S1#copy running-config startup-config
Destination filename [startup-config]? [Enter]
Building configuration...
[OK]
```

- `exit` leaves configuration mode and returns to privileged EXEC mode.
- `copy running-config startup-config` saves the active configuration so it remains after reboot.
- Press Enter to accept the default startup-config filename.