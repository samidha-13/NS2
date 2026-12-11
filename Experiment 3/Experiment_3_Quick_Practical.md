# Experiment 3 -- Static Routing (Quick Practical Sheet)

## Aim

Connect three departmental LANs using routers and configure static
routes so that PCs in different LANs can communicate.

## Short theory

A **router** connects different networks. A **switch** connects devices
within one LAN. A **static route** is a route manually added by the
administrator. The **next-hop IP** is the neighbouring router address to
which packets are forwarded.

## 1. Connections

**Router ↔ Router:** Copper Cross-Over

  From   Port   To   Port
  ------ ------ ---- ------
  R1     G0/1   R2   G0/0
  R2     G0/2   R3   G0/0

**Router ↔ Switch:** Copper Straight-Through

  Router   Port   Switch   Port
  -------- ------ -------- -------
  R1       G0/0   S1       Fa0/1
  R2       G0/1   S2       Fa0/1
  R3       G0/1   S3       Fa0/1

**PC ↔ Switch:** Copper Straight-Through

  PC    Switch port
  ----- -------------
  PC0   S1 Fa0/2
  PC1   S1 Fa0/3
  PC2   S2 Fa0/2
  PC3   S2 Fa0/3
  PC4   S3 Fa0/2
  PC5   S3 Fa0/3

## 2. IP addresses for PCs

Set these under **PC → Desktop → IP Configuration → Static**.

  PC    IP address     Subnet mask     Default gateway
  ----- -------------- --------------- -----------------
  PC0   192.168.1.10   255.255.255.0   192.168.1.1
  PC1   192.168.1.11   255.255.255.0   192.168.1.1
  PC2   192.168.2.10   255.255.255.0   192.168.2.1
  PC3   192.168.2.11   255.255.255.0   192.168.2.1
  PC4   192.168.3.10   255.255.255.0   192.168.3.1
  PC5   192.168.3.11   255.255.255.0   192.168.3.1

## 3. Router commands

Enter the relevant block in each router's **CLI**. If the initial setup
dialog appears, enter `no`, then press Enter.

### R1

``` text
enable
configure terminal
hostname R1
interface gigabitEthernet 0/0
ip address 192.168.1.1 255.255.255.0
no shutdown
exit
interface gigabitEthernet 0/1
ip address 10.0.12.1 255.255.255.252
no shutdown
exit
ip route 192.168.2.0 255.255.255.0 10.0.12.2
ip route 192.168.3.0 255.255.255.0 10.0.12.2
end
copy running-config startup-config
```

### R2

``` text
enable
configure terminal
hostname R2
interface gigabitEthernet 0/0
ip address 10.0.12.2 255.255.255.252
no shutdown
exit
interface gigabitEthernet 0/1
ip address 192.168.2.1 255.255.255.0
no shutdown
exit
interface gigabitEthernet 0/2
ip address 10.0.23.1 255.255.255.252
no shutdown
exit
ip route 192.168.1.0 255.255.255.0 10.0.12.1
ip route 192.168.3.0 255.255.255.0 10.0.23.2
end
copy running-config startup-config
```

### R3

``` text
enable
configure terminal
hostname R3
interface gigabitEthernet 0/0
ip address 10.0.23.2 255.255.255.252
no shutdown
exit
interface gigabitEthernet 0/1
ip address 192.168.3.1 255.255.255.0
no shutdown
exit
ip route 192.168.1.0 255.255.255.0 10.0.23.1
ip route 192.168.2.0 255.255.255.0 10.0.23.1
end
copy running-config startup-config
```

## 4. Verify the network

On each router:

``` text
show ip interface brief
show ip route
```

-   `up/up` means the interface and line protocol are working.
-   `C` = directly connected route.
-   `L` = local interface IP route.
-   `S` = static route.

From **PC0 → Desktop → Command Prompt**:

``` text
ping 192.168.1.1
ping 192.168.2.10
ping 192.168.3.10
```

From PC2:

``` text
ping 192.168.1.10
ping 192.168.3.10
```

A `Reply from ...` message means the destination responded. `bytes=32`
is the data size, `time` is the response time, and `TTL` is the
remaining time-to-live value. The first ping may time out while ARP
resolves the destination MAC address; repeat the ping.

## 5. Important command meanings

-   `enable` -- enter privileged mode.
-   `configure terminal` -- enter configuration mode.
-   `hostname` -- set the router name.
-   `interface` -- select a router port.
-   `ip address` -- assign an IP address and subnet mask.
-   `no shutdown` -- enable the interface.
-   `ip route` -- add a static route to a remote network.
-   `end` -- leave configuration mode.
-   `copy running-config startup-config` -- save the configuration.

## Conclusion / What we learned

We connected three departmental LANs using three routers and switches.
We assigned IP addresses to router interfaces and PCs, enabled the
interfaces, and configured static routes so that routers knew how to
reach remote LANs. Finally, we verified end-to-end connectivity using
`ping` and checked interface and routing information using
`show ip interface brief` and `show ip route`.

**Remember:** If your Packet Tracer router uses different interface
names or ports, replace the interface names in the commands with the
ports actually used in your topology.
