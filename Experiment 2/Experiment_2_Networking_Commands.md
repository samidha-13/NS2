# Experiment 2 -- Basic Networking Commands in Linux

## 1. `ping`

**Use:** Checks whether another device or server is reachable over the
network.

``` bash
ping google.com
```

## 2. `traceroute`

**Use:** Displays the path (routers/hops) taken by packets to reach a
destination.

``` bash
traceroute google.com
```

## 3. `nslookup`

**Use:** Finds the IP address associated with a domain name using DNS.

``` bash
nslookup google.com
```

## 4. `netstat`

**Use:** Displays network connections, listening ports and network
statistics.

``` bash
netstat -tuln
```

## 5. `arp`

**Use:** Displays the ARP table, which maps local-network IP addresses
to MAC addresses.

``` bash
arp -a
```

## 6. `rarp`

**Use:** Historically used to obtain an IP address from a device's MAC
address; largely replaced by DHCP.

``` bash
rarp -a
```

## 7. `ip`

**Use:** Displays and manages network interfaces, IP addresses and
routing information.

``` bash
ip addr show
ip route show
```

## 8. `ifconfig`

**Use:** Displays and configures network interfaces.

``` bash
ifconfig
```

To bring an interface up (replace `eth0` with the actual interface
name):

``` bash
sudo ifconfig eth0 up
```

## 9. `dig`

**Use:** Performs detailed DNS queries and displays DNS records.

``` bash
dig google.com
```

## 10. `route`

**Use:** Displays and modifies the system's routing table.

**Display the routing table (Linux):**

``` bash
route -n
```

**Add, delete and display routes (Linux):**

``` bash
sudo ip route add 157.0.0.0/8 via 192.168.1.1
ip route show
sudo ip route del 157.0.0.0/8
```

**Windows equivalents (PowerShell/CMD):**

``` cmd
route print
route ADD 157.0.0.0 MASK 255.0.0.0 157.55.80.1
route DELETE 157.0.0.0
route CHANGE 157.0.0.0 MASK 255.0.0.0 157.55.80.5
```

## Conclusion

In this experiment, we studied and executed basic networking commands
used to check network connectivity, trace packet paths, resolve domain
names, view IP and MAC address information, inspect network connections,
and display or modify routing tables. These commands are useful for
network configuration, monitoring and troubleshooting.
