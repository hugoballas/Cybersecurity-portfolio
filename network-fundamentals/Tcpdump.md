#### commands
* -i INTERFACE
* ip address show/ip a s (list of available network interfaces)
* tcpdump -i INTERFACE (Captures packets on a specific network interface)
* tcpdump -w FILE	(Writes captured packets to a file)
* tcpdump -r FILE	(Reads captured packets from a file)
* tcpdump -c COUNT	(Captures a specific number of packets)
* tcpdump -n	(Don’t resolve IP addresses)
* tcpdump -nn	(Don’t resolve IP addresses and don’t resolve protocol numbers)
* tcpdump -v	(Verbose display; verbosity can be increased with -vv and -vvv)
    * i.e: sudo tcpdump -i ens5 -c 5 -n (sudo means "superuser do"; ens5 is the network interface)
    * tcpdump -i eth0 -c 50 -v (captures and displays 50 packets by listening on the eth0 interface, which is a wired Ethernet, and displays them verbosely)
    * tcpdump -i wlo1 -w data.pcap (captures packets by listening on the wlo1 interface (the WiFi interface) and writes the packets to data.pcap. It will continue till the user interrupts the capture by pressing CTRL-C)
    * tcpdump -i any -nn (captures packets on all interfaces and displays them on screen without domain name or protocol resolution)

### Saving Captured packets
* -w FILE (save the captured packets into a file) - extension of the file is most commonly set to .pcap

### Read Captured Packets from a file
* -r FILE (read packets from file)
* very useful for learning about protocol behaviour
* You can capture network traffic over a suitable time frame to inspect a specific protocol, then read the captured file while applying filters to display the packets you are interested in

### Limit the number of captured packets
* -c COUNT (specify the number of packets to capture)
* Without specifying a count, the packet capture will continue till you interrupt it (CTRL+C)

### Dont resolve IP Addresses and Port Numbers
* Tcpdump will resolve IP addresses and print friendly domain names where possible
* -n (if you dont want IP Addresses to be resolved) - to avoid making such DNS lookups
* -nn (if you dont want port numbers to be resolved) - port 80 being resolved to http

### Produce Verbose Output
* -v (produce a slightly more verbose output) - will print “the time to live, identification, total length and options in an IP packet” among other checks
* -vv (will produce more verbose output)
* -vvv (will provide even more verbosity)


## Filtering Expressions

### Filtering by host
* host IP/host HOSTNAME (limit the captured packets to specific host)
* sudo tcpdump host example.com -w http.pcap (capture all the packets exchanged with example.com and save them to http.pcap)
* src host IP/src host HOSTNAME (limit packets to those from a particular source IP or hostname)
* dst host IP/dst host HOSTNAME (limit packets to those sent to a specific destination)

### Filtering by port
* sudo tcpdump -i ens5 port 53 -n (limit the captured packets to those on port 53, DNS traffic)
* sudo tcpdump src port 53 (limit the packets to those from a particular source port number)
* sudo tcpdump dst port 53 (limit the packets to those to a particular destination port number)

### Filtering by protocol
* sudo tcpdump -i ens5 icmp -n (protocol filtered is icmp. other protocols: ipmip6,udp,tcp)
* sudo tcpdump -r traffic.pcap -n arp (shows only ARP requests and replies)
* tcpdump PROTOCOL (filters packets by protocol - ip, ip6, icmp)

### Logical operators
* 3 logical operators: and, or, not
      * and: captures packets where both conditions are true (tcpdump host 1.1.1.1 and tcp - captures tcp traffic with host 1.1.1.1)
      * or: captures packets when either one of the conditions is true (tcpdump udp or icmp - captures UDP or ICMP traffic)
      * not: captures packets when the condition is not true (tcpdump not tcp - captures all packets except TCP segments; expect to find UDP, ICMP and ARP)

#### examples
* tcpdump -i any tcp port 22 (listens on all interfaces and captures tcp packets to or from port 22, i.e, SSH traffic)
* tcpdump -i wlo1 port 123 (listens on the wifi network card and filters udp traffic to port 123 - Network Time Protocol, NTP)
* tcpdump -i eth0 host example.com and tcp port 443 -w hhtps.pcap (listens on eth0, wired ethernet interface and filter traffic exchanged with example.com that uses tcp and port 443)
