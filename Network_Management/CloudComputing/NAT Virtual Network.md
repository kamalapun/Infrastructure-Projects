# NAT Virtual Network

## Hyper-V Virtual Switch

### Create a new virtual switch

```powershell
New-VMSwitch -SwitchName "SwitchName" -SwitchType "Internal"
```

Creates a new Hyper-V internal virtual switch named `SwitchName`. An internal switch allows communication between the host, the virtual machines, and the Hyper-V host network services.

### Get network adapter properties

```powershell
Get-NetAdapter
```

Displays the installed network adapters and their basic properties, such as name, status, link speed, MAC address, and interface index.

### Create a NAT object for the internal network

```powershell
New-NetNAT -Name MyNATnetwork -InternalIPInterfaceAddressPrefix 192.168.137.0/24
```

Creates a NAT network named `MyNATnetwork`. The `-InternalIPInterfaceAddressPrefix` value defines the internal subnet that the NAT gateway will translate; in this example, it is `192.168.137.0/24`.

## DNS

### Get DNS client information

```powershell
Get-DnsClient
```

Displays DNS client configuration and settings for the network interfaces, including interface names and DNS-related properties.

## TCP

### Get local and remote TCP ports

```powershell
Get-NetTCPConnection | Select-Object LocalPort,RemotePort
```

Lists active TCP connections and returns only their local and remote port numbers. `Select-Object` filters the command output to the requested properties.

### Get current TCP connection statistics

```powershell
Get-NetTCPConnection
```

Displays active TCP connections and related information, including local address and port, remote address and port, connection state, and process ID.

### Get TCP configuration settings

```powershell
Get-NetTCPSetting
```

Displays TCP settings for each applicable connection template, such as congestion settings and receive-window configuration.

## UDP

### Get local UDP ports

```powershell
(Get-NetUDPEndpoint).LocalPort
```

Lists the local UDP port number used by each UDP endpoint.

### Get current UDP endpoint statistics

```powershell
Get-NetUDPEndpoint
```

Displays UDP endpoints currently in use, including their local address, local port, process ID, and owning application.

### Get UDP configuration settings

```powershell
Get-NetUDPSetting
```

Displays UDP configuration settings, including receive- and transmit-buffer limits and receive-segment-coalescing options.

## IP

### Get IPv4 protocol settings

```powershell
Get-NetIPv4Protocol
```

Displays global IPv4 protocol configuration, such as forwarding, multicast, and neighbor-cache settings.

### Get IP interface information

```powershell
Get-NetIPInterface | Select-Object InterfaceAlias,AddressFamily
```

Lists network interfaces and their address families. The output is limited to `InterfaceAlias` and `AddressFamily`, such as IPv4 or IPv6.

## Cisco Switch: BPDU Guard

BPDU Guard protects access ports by shutting down or placing a port into an error-disabled state if it receives an unexpected Bridge Protocol Data Unit (BPDU), which usually indicates an unauthorized or misconfigured switch.

```cisco
conf t
```

Short form of `configure terminal`; enters global configuration mode so the switch configuration can be changed.

```cisco
interface e0/2
```

Enters interface configuration mode for Ethernet interface `e0/2`.

```cisco
spanning-tree bpduguard enable
```

Enables BPDU Guard on the selected switch port.

```cisco
end
```

Exits configuration mode and returns directly to privileged EXEC mode.

```cisco
show spanning-tree int e0/2 detail
```

Displays detailed Spanning Tree Protocol information for interface `e0/2`, including its state, role, link type, and BPDU Guard status.

## Cisco Switch: Create a VLAN and Assign a Port

### Enter configuration mode

```cisco
en
```

Short form of `enable`; enters privileged EXEC mode.

```cisco
conf t
```

Short form of `configure terminal`; enters global configuration mode.

### Create VLAN 10

```cisco
vlan 10
```

Creates VLAN 10 and enters VLAN configuration mode.

### Assign Ethernet interface `e0/1` to VLAN 10

```cisco
interface e0/1
switchport mode access
switchport access vlan 10
end
```

- `interface e0/1` enters interface configuration mode for Ethernet interface `e0/1`.
- `switchport mode access` configures the port as an access port instead of a trunk port.
- `switchport access vlan 10` assigns the access port to VLAN 10.
- `end` exits configuration mode and returns to privileged EXEC mode.

### Save and verify the configuration

```cisco
copy running-config startup-config
```

Copies the active configuration (`running-config`) to the startup configuration (`startup-config`) so the settings remain after a reboot.

```cisco
show vlan id 10
```

Displays the configuration and assigned ports for VLAN 10.

```cisco
show interfaces e0/1 switchport
```

Displays the switchport configuration for `e0/1`, including the operating mode, access VLAN, and administrative status.

## SSH Connection

### View active and listening network connections

```text
netstat
```

Displays active network connections, listening ports, and associated network tables. It can be used to check whether SSH is listening, although `netstat -an | findstr 22` is a Windows example for filtering output to port 22. `netstat` itself does not establish an SSH connection; use an SSH client command such as `ssh username@host` to connect to a remote server.

## Generating an RSA Key Pair

Connect to the R1 router terminal and perform the following steps.

### Enter privileged EXEC and configuration modes

```cisco
en
```

Short form of `enable`; enters privileged EXEC mode.

```cisco
conf t
```

Short form of `configure terminal`; enters global configuration mode.

### Configure the SSH domain and local credentials

```cisco
ip domain name cisco.com
```

Sets the router's domain name. An IP domain name is required before generating RSA keys for SSH.

```cisco
username ucertify password ucertify
```

Creates a local user named `ucertify` with the password `ucertify`.

```cisco
username ucertify privilege 15
```

Assigns privilege level 15 to the local user, granting maximum administrative privileges.

```cisco
enable password ucertify
```

Sets the password for entering privileged EXEC mode. `enable secret ucertify` is preferable because it stores an encrypted secret instead of a plain-text password.

### Generate the RSA key pair

```cisco
crypto key generate rsa
```

Generates the RSA public/private key pair used to secure SSH sessions. The router will prompt for the key modulus size.

```cisco
exit
```

Exits global configuration mode and returns to privileged EXEC mode.

## Verify SSH

```cisco
show ip ssh
```

Displays the SSH configuration and status, including the configured SSH version and active sessions.

### Configure SSH version 2

```cisco
conf t
```

Enters global configuration mode.

```cisco
ip ssh version 2
```

Configures the router to use SSH version 2, which is more secure than SSH version 1.

```cisco
exit
```

Exits global configuration mode and returns to privileged EXEC mode.

```cisco
show ip ssh
```

Verifies that SSH version 2 and the updated SSH settings are active.

## Configure SSH access on virtual terminal lines

```cisco
conf t
```

Enters global configuration mode.

```cisco
line vty 0 4
```

Enters configuration mode for virtual terminal lines 0 through 4, providing five simultaneous remote-login sessions.

```cisco
transport input ssh
```

Allows SSH as the only remote transport protocol on these VTY lines.

```cisco
login local
```

Requires remote users to authenticate using a username and password stored in the router's local database.

```cisco
exec-timeout 600
```

Sets the remote session idle timeout to 600 minutes. The first value is minutes and the optional second value would be seconds.

```cisco
exit
```

Exits VTY line configuration mode and returns to global configuration mode.

```cisco
exit
```

Exits global configuration mode and returns to privileged EXEC mode.