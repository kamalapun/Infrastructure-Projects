# Troubleshooting IP
+ Ping
C:\>ping 127.0.0.1
Pinging 127.0.0.1 with 32 bytes of data:
Reply from 127.0.0.1: bytes=32 time<1ms TTL=128
Reply from 127.0.0.1: bytes=32 time<1ms TTL=128
Reply from 127.0.0.1: bytes=32 time<1ms TTL=128
Reply from 127.0.0.1: bytes=32 time<1ms TTL=128
Ping statistics for 127.0.0.1:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

+ Verify the error
 Use ipconfig /all to check the current IP address, subnet mask, and default gateway.

ipconfig /flushdns
ipconfig /release
 ipconfig /renew


+ Configure NAT static IP--
configure terminal
ip nat inside source static 10.0.0.2 122.1.1.1
ip nat inside source static 10.0.0.3 122.1.1.2
end


+ Display active NAT and e

show ip nat translations
configure terminal


+ step3
interface e0/1
ip nat inside
interface e0/0
ip nat outside
end


+ Show NAT Configuration--
show ip nat translations

+ Enable configure mode,configure NAT,enable natting on Intefaces for network translation.

configure terminal
access-list 1 permit 192.168.1.0 0.0.0.255
ip nat pool uc 192.168.3.50 192.168.3.50 netmask 255.255.255.0
ip nat inside source list 1 pool uc overload
int e0/1
ip nat inside
int e0/0
ip nat outside
end


+ IP routing
en
show ip route

+ Checking Static Routing
show ip route
ping 192.168.1.2

+ Configuring Static IP
configure terminal
ip route 192.168.1.0 255.255.255.0 192.168.0.2
end

+ check static Routing
show ip route
ping 192.168.1.2

+ Create Tunnel
conf t
interface tunnel 1
ip address 40.0.0.1 255.0.0.0
tunnel source e0/0
tunnel destination 192.168.1.2
end

+ create tunnel on 2nd machine
conf t
interface tunnel 1
ip address 40.0.0.2 255.0.0.0
tunnel source e0/0
tunnel destination 192.168.0.1
end


+ observe
show int tunnel 1
ping 40.0.0.1