* Nmap (Network Mapper) is a free, open-source tool to discover devices on a network, identify open ports, detect running services and gather information about potential vulnerabilities.

## Host discovery
* Nmap uses multiple ways to specify its targets
    * IP range using -: If you want to scan all the IP addresses from 192.168.0.1 to 192.168.0.10, you can write 192.168.0.1-10
    * IP subnet using /: If you want to scan a subnet, you can express it as 192.168.0.1/24, and this would be equivalent to 192.168.0.0-255
    * Hostname: You can also specify your target by hostname, for example, example.thm

### Scanning local network
* scanning the network we are directly connected
* -sn (discover the online hosts on a network, not limited like ping)

### Scanning a remote network
* remote means at least one router separates our system from this network
* all traffic to the target systems must go through one or more routers
* -sL (only lists the targets to scan without actually scanning them, helps confirm the targets before running the actual scan)
     * nmap -sL [IP ADDRESS]/24

## Port scanning
* discover the network services listening on the live hosts

### Scanning TCP ports
* telnet

#### connect scan
* -sT (tries to complete the TCP three-way handshake with every target TCP port

#### SYN scan (stealth)
* -sS (only executes the first step of the three-way handshake, only send a TCP-SYN packet)

### Scammomg UDP ports
* -sU (scan for UDP services)

#### Limiting the target ports
* -F (fast mode, scans the 100 most common ports instead of the 1000)
* -p[range] (allows you to specify a range of ports to scan
     * -p10-1024 (10-1024)
     * -p-25 (1-25)
     * -p- (scans all ports = -p-65535)
* most common services use a port number between 1 and 1024 for UDP and TCP

## Version Detection
