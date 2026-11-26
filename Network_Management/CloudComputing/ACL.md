# Create an ACL through the CLI

Open PuTTY and connect to the device.

### Enter configuration mode

```cisco
en
```

Short for `enable`; enters privileged EXEC mode, providing administrative access to the device.

```cisco
conf t
```

Short for `configure terminal`; enters global configuration mode so ACLs and interface settings can be changed.

### Create the ACL

```cisco
access-list inside_access_in deny tcp any any eq telnet
```

Creates or updates the ACL named `inside_access_in`. This rule denies TCP traffic from any source to any destination when the destination port is Telnet (port 23).

```cisco
access-list inside_access_in permit ip any any
```

Adds a permit rule to the same ACL. It allows all remaining IPv4 traffic from any source to any destination. Because ACL processing uses first-match logic, this rule should normally appear after more specific deny rules.

### Apply the ACL to an interface

```cisco
access-group inside_access_in in interface inside
```

Applies `inside_access_in` to the `inside` interface for inbound traffic. Packets entering this interface are checked against the ACL rules.

```cisco
end
```

Exits configuration mode and returns to privileged EXEC mode.

### Verify the ACL

```cisco
show access-list inside_access_in
```

Displays the ACL name, configured rules, match counters, and action for each rule. It is used to confirm the ACL configuration and inspect whether its entries are matching traffic.