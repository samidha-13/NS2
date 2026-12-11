# Experiment 7 -- Network Discovery Using Nmap and MRTG

## Aim

To perform network discovery using Nmap and understand network traffic
monitoring using MRTG.

------------------------------------------------------------------------

# Part A: Nmap (Network Mapper)

**What it is:** Nmap is a network discovery and security-auditing tool.

**What it is used for:** It helps identify active devices, open ports,
running services and, where possible, operating systems on a network.

> Replace the sample IP addresses with the address of a device or
> network you own or are authorized to scan. The examples below use
> `192.168.1.1` as a sample router address and `192.168.1.0/24` as a
> sample local network.

## 1. Install Nmap

``` bash
sudo apt install nmap
```

**Meaning:** Installs Nmap on Debian/Ubuntu Linux.

**Expected output:** Package manager displays installation progress and
a completion message.

## 2. Discover active devices

``` bash
nmap -sn 192.168.1.0/24
```

**Meaning:** Performs host discovery on the sample `/24` network without
a port scan.

**Typical output:**

``` text
Nmap scan report for 192.168.1.1
Host is up

Nmap scan report for 192.168.1.103
Host is up

Nmap done: 256 IP addresses scanned
```

**Output interpretation:** Each `Host is up` entry indicates a device
Nmap found reachable. The actual number of discovered devices can
differ.

## 3. Scan common ports on a device

``` bash
nmap 192.168.1.1
```

**Meaning:** Scans the target's commonly scanned TCP ports.

**Typical output:**

``` text
PORT     STATE    SERVICE
22/tcp   open     ssh
53/tcp   open     domain
80/tcp   closed   http
443/tcp  filtered https
```

**Output interpretation:** - `PORT`: Port number and transport
protocol. - `STATE`: Port state. - `SERVICE`: Service commonly
associated with the port. - `open`: A service is accepting
connections. - `closed`: The target is reachable but no service is
listening on that port. - `filtered`: Nmap cannot determine whether the
port is open because packet filtering prevents a clear response.

## 4. Scan a selected port

``` bash
nmap -p 80 192.168.1.1
```

**Meaning:** Checks TCP port 80 on the target.

**Typical output:**

``` text
PORT   STATE  SERVICE
80/tcp open   http
```

**Output interpretation:** Port 80 is reported as open, closed or
filtered. The example shows it open.

## 5. Scan a port range

``` bash
nmap -p 1-1000 192.168.1.1
```

**Meaning:** Scans TCP ports 1 through 1000 on the target.

**Typical output:**

``` text
PORT    STATE  SERVICE
22/tcp  open   ssh
80/tcp  open   http
443/tcp open   https
```

**Output interpretation:** Lists ports in the scanned range and their
detected states and services. Actual results vary.

## 6. Fast scan

``` bash
nmap -F 192.168.1.1
```

**Meaning:** Performs a faster scan of a smaller set of commonly used
ports.

**Typical output:** A shorter list of detected ports and their states.

**Output interpretation:** Useful for a quick overview; it does not scan
every TCP port.

## 7. Service and version detection

``` bash
nmap -sV 192.168.1.1
```

**Meaning:** Attempts to identify the service and software version
running on detected open ports.

**Typical output:**

``` text
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 9.2
80/tcp open  http    Apache httpd 2.4
```

**Output interpretation:** Shows the detected service and, when
identifiable, its software version. The versions shown are examples
only.

## 8. Operating system detection

``` bash
sudo nmap -O 192.168.1.1
```

**Meaning:** Attempts to identify the target's operating system using
network responses.

**Typical output:**

``` text
OS details: Linux
```

**Output interpretation:** Nmap gives an OS guess when it has enough
information. Detection may require elevated privileges and may be
inconclusive.

## 9. Default script scan

``` bash
nmap -sC 192.168.1.1
```

**Meaning:** Runs Nmap's default set of scripts against the target to
gather additional information.

**Typical output:** May show additional details about detected services,
depending on which ports are available.

**Output interpretation:** Script results provide extra information; the
exact output depends on the target.

## 10. Advanced scan

``` bash
sudo nmap -A 192.168.1.1
```

**Meaning:** Enables several advanced detection features, including OS
detection, version detection, default scripts and traceroute.

**Typical output:** May include open ports, service versions, OS
guesses, script results and route information.

**Output interpretation:** Provides more information than a basic scan
and can take longer. Use only with authorization.

## 11. Save scan results in XML format

``` bash
nmap -oX scan_results.xml 192.168.1.0/24
```

**Meaning:** Saves scan results in XML format to `scan_results.xml`.

**Expected output:** Nmap reports that the scan is complete and writes
the XML results file.

**Output interpretation:** The XML file can be used by other tools for
analysis or visualization.

------------------------------------------------------------------------

# Part B: MRTG (Multi Router Traffic Grapher)

**What it is:** MRTG is a network traffic monitoring tool.

**What it is used for:** It collects traffic statistics from network
devices using SNMP and presents incoming and outgoing traffic as graphs
over time.

## 12. Install MRTG

``` bash
sudo apt install mrtg
```

**Meaning:** Installs MRTG on Debian/Ubuntu Linux.

**Expected output:** Package manager displays installation progress and
completion.

## 13. Generate MRTG configuration

``` bash
cfgmaker public@192.168.1.1 > /etc/mrtg.cfg
```

**Meaning:** - `cfgmaker` generates an MRTG configuration. - `public` is
an example SNMP community string. - `192.168.1.1` is the sample
router/device address. - `>` writes the generated configuration to
`/etc/mrtg.cfg`.

**Expected output:** The command creates or writes the configuration
file. If SNMP is not enabled or the community string is incorrect,
configuration generation can fail.

**Important:** Replace `public` with the authorized SNMP community
string configured on the device. Do not assume `public` will work.

## 14. Generate the MRTG HTML index

``` bash
indexmaker /etc/mrtg.cfg > /var/www/html/mrtg/index.html
```

**Meaning:** Generates an HTML index page from the MRTG configuration so
the graphs can be viewed through a configured web server.

**Expected output:** Creates the `index.html` file if the directory
exists and permissions allow it.

**Output interpretation:** Open the generated page through the web
server to view the available traffic graphs. Graphs appear only after
MRTG is correctly configured and has collected data.

## What MRTG graphs mean

-   **Incoming traffic:** Data received by the monitored network
    interface.
-   **Outgoing traffic:** Data sent by the monitored network interface.
-   **Horizontal axis:** Time.
-   **Vertical axis:** Traffic rate or volume, depending on graph
    settings.

------------------------------------------------------------------------

# Nmap vs MRTG

  -----------------------------------------------------------------------
  Nmap                                MRTG
  ----------------------------------- -----------------------------------
  Network discovery and scanning      Network traffic monitoring

  Finds active hosts                  Collects traffic statistics

  Identifies open ports and services  Displays incoming/outgoing traffic
                                      graphs

  Performs active scans               Uses SNMP polling to collect device
                                      counters
  -----------------------------------------------------------------------

# Nmap vs Netstat

  -----------------------------------------------------------------------
  Nmap                                Netstat
  ----------------------------------- -----------------------------------
  Scans a target device or network    Displays connections and listening
                                      sockets on the local computer

  Can identify remote open ports      Shows local and remote connection
                                      details

  Used for network discovery          Used for local connection
                                      troubleshooting
  -----------------------------------------------------------------------

# AI Use Case Connection: Autonomous Inter-Satellite Data Routing

In an autonomous satellite communication system, network discovery and
monitoring information can help an AI routing system assess
communication links.

-   `nmap -sn` can discover reachable devices in an authorized test
    network.
-   `nmap -sV` can identify services available on a target device.
-   MRTG can monitor incoming and outgoing traffic using SNMP.
-   An AI system could analyse availability and traffic measurements to
    help select a suitable communication route.

These tools provide network information; they do not themselves perform
AI-based route selection.

------------------------------------------------------------------------

# Conclusion

In this experiment, we studied network discovery and network traffic
monitoring using Nmap and MRTG. Nmap (Network Mapper) was used to
discover active devices on a network, scan common and selected ports,
identify open, closed and filtered ports, detect running services and
their versions, and attempt operating system detection. We also learned
how Nmap can run default scripts and save scan results in XML format for
further analysis.

We then studied MRTG (Multi Router Traffic Grapher), which uses SNMP to
collect network traffic statistics from supported routers and devices.
MRTG can represent incoming and outgoing traffic through graphs, helping
administrators observe network usage and identify unusual traffic
patterns or congestion.

Thus, this experiment helped us understand the difference between
network discovery and network monitoring. Nmap helps identify devices,
ports and services, while MRTG helps monitor traffic flowing through
network interfaces. Together, these tools support network
administration, troubleshooting, security auditing and performance
monitoring. The information gathered can also serve as input to AI-based
network management systems, such as autonomous inter-satellite data
routing, where link availability and traffic conditions may help an AI
system evaluate possible routes.

**Practical note:** Actual scan results depend on the target device,
firewall, network configuration, permissions and installed services. Run
scans only on devices and networks you own or are authorized to test.
