# Networking Fundamentals Assignment

**Course:** Cloud Computing  
**Student:** [Your Name]  
**Date:** March 2026

---

## Assignment Overview

This repository contains comprehensive documentation on fundamental networking concepts including:
1. OSI Model with real-world examples
2. IP addressing and subnetting calculations
3. TCP/IP protocol analysis using a real-world web page loading scenario

---

## Repository Contents

### 📄 Main Documents

1. **[OSI_Model.md](OSI_Model.md)** - Complete explanation of the 7-layer OSI Model
   - Detailed description of each layer
   - Real-world examples for every layer
   - Data flow (encapsulation and de-encapsulation)
   - Troubleshooting guide
   - Memory aids and analogies

2. **[Subnetting_Calculations.md](Subnetting_Calculations.md)** - Comprehensive subnetting guide
   - Understanding IP addresses and subnet masks
   - Step-by-step subnetting calculations
   - Basic subnetting example (dividing network into 4 subnets)
   - VLSM (Variable Length Subnet Masking) example
   - Subnet mask reference table
   - Practice problems with solutions

3. **[TCP_IP_Analysis.md](TCP_IP_Analysis.md)** - TCP/IP in action
   - Complete analysis of loading a web page
   - 10-step detailed process from URL entry to rendered page
   - Protocol interactions across all layers
   - Performance metrics and optimization techniques
   - Security considerations
   - Troubleshooting network issues

---

## Quick Summary

### OSI Model

The OSI Model divides network communication into 7 layers:

| Layer | Name | Function | Example |
|-------|------|----------|---------|
| 7 | Application | User interface & network services | Web browser (HTTP), Email (SMTP) |
| 6 | Presentation | Data formatting, encryption | SSL/TLS encryption, JPEG images |
| 5 | Session | Session management | Video conference connection |
| 4 | Transport | Reliable delivery, ports | TCP (web pages), UDP (streaming) |
| 3 | Network | Routing, IP addressing | Internet routing, routers |
| 2 | Data Link | MAC addressing, switching | Ethernet, Wi-Fi, switches |
| 1 | Physical | Physical transmission | Cables, radio waves, hubs |

**Memory Aid**: "Please Do Not Throw Sausage Pizza Away"

---

### Subnetting Example

**Problem**: Divide `192.168.1.0/24` into 4 equal subnets

**Solution**:
- Borrowed bits: 2 (because 2² = 4)
- New subnet mask: /26 (255.255.255.192)
- Hosts per subnet: 62 usable hosts
- Block size: 64

**Resulting Subnets**:

| Subnet | Network | First Host | Last Host | Broadcast | Hosts |
|--------|---------|------------|-----------|-----------|-------|
| 1 | 192.168.1.0/26 | .1 | .62 | .63 | 62 |
| 2 | 192.168.1.64/26 | .65 | .126 | .127 | 62 |
| 3 | 192.168.1.128/26 | .129 | .190 | .191 | 62 |
| 4 | 192.168.1.192/26 | .193 | .254 | .255 | 62 |

**Key Formulas**:
- Number of subnets: 2^n (n = borrowed bits)
- Hosts per subnet: 2^h - 2 (h = host bits)
- Block size: 256 - subnet mask value

---

### TCP/IP: Loading a Web Page

When you type `https://www.example.com`:

1. **DNS Resolution** (~50ms) - Convert domain to IP address (93.184.216.34)
2. **TCP Handshake** (~100ms) - Establish reliable connection (SYN, SYN-ACK, ACK)
3. **TLS Handshake** (~200ms) - Secure the connection with encryption
4. **HTTP Request** (~10ms) - Send "GET /" request
5. **Packet Routing** (~100ms) - Travel through 10-20 routers across Internet
6. **Server Processing** (~150ms) - Generate HTML response
7. **HTTP Response** (~50ms) - Send HTML content back
8. **Additional Resources** (~1500ms) - Load CSS, JavaScript, images
9. **Page Rendering** (~400ms) - Browser displays the page

**Total Time**: Typically 1-3 seconds

**Protocols Used**:
- **Application Layer**: HTTP/HTTPS, DNS
- **Transport Layer**: TCP (reliable), UDP (for DNS)
- **Internet Layer**: IP (routing), ICMP
- **Network Access**: Ethernet/Wi-Fi

---

## Key Learning Outcomes

### ✅ OSI Model Understanding
- Each layer has a specific function
- Data encapsulation (adding headers) going down
- Data de-encapsulation (removing headers) going up
- Troubleshooting starts from Physical layer and moves up

### ✅ Subnetting Skills
- Convert between decimal and binary
- Calculate subnet masks and host ranges
- Efficiently allocate IP addresses using VLSM
- Design network topologies for real-world scenarios

### ✅ TCP/IP Protocol Knowledge
- How multiple protocols work together
- Difference between TCP (reliable) and UDP (fast)
- Security through TLS/SSL encryption
- Performance optimization techniques

---

## Practical Applications

### 1. Network Design
Understanding subnetting allows you to:
- Divide a company network into departments
- Isolate guest Wi-Fi from corporate network
- Plan IP address allocation efficiently

**Example**: For a company with 200 employees:
- Management (20 devices): 192.168.1.0/27
- Engineering (60 devices): 192.168.1.32/26
- Sales (40 devices): 192.168.1.96/26
- Guest Wi-Fi (80 devices): 192.168.1.160/25

### 2. Troubleshooting
Using the OSI Model systematically:
- **Problem**: Cannot access website
- **Step 1**: Check Physical (cables plugged in?)
- **Step 2**: Check Data Link (Wi-Fi connected?)
- **Step 3**: Check Network (have IP address? can ping router?)
- **Step 4**: Check Transport (firewall blocking ports?)
- **Step 5**: Check Application (website down? DNS issue?)

### 3. Performance Optimization
Understanding TCP/IP helps optimize:
- **DNS**: Use fast DNS servers (1.1.1.1, 8.8.8.8)
- **Connections**: Enable keep-alive, use HTTP/2
- **Content**: Compress files, use CDN, cache aggressively
- **Security**: Implement HTTPS everywhere

---

## Tools and Resources

### Online Calculators
- [Subnet Calculator](https://www.subnet-calculator.com/)
- [IP Address Calculator](https://jodies.de/ipcalc)
- [Visual Subnet Calculator](https://www.davidc.net/sites/default/subnets/subnets.html)

### Command-Line Tools
```bash
# Check connectivity
ping google.com

# Trace route to destination
traceroute google.com  # Linux/Mac
tracert google.com     # Windows

# DNS lookup
nslookup google.com
dig google.com         # Linux/Mac

# View network configuration
ipconfig /all          # Windows
ifconfig               # Linux/Mac
ip addr show           # Modern Linux

# View routing table
route print            # Windows
netstat -r             # Linux/Mac

# View active connections
netstat -an

# Network packet analysis
tcpdump -i eth0        # Linux
```

### Learning Resources
- **Books**:
  - "Computer Networking: A Top-Down Approach" by Kurose and Ross
  - "TCP/IP Illustrated" by W. Richard Stevens
  - "Network Warrior" by Gary A. Donahue

- **Online Courses**:
  - Cisco CCNA Certification
  - CompTIA Network+
  - Coursera: Computer Networks

- **Practice**:
  - [Packet Tracer](https://www.netacad.com/courses/packet-tracer) - Cisco network simulator
  - [GNS3](https://www.gns3.com/) - Network emulator
  - [Subnet Practice](https://subnettingpractice.com/)

---

## Document Structure

```
networking-fundamentals/
├── README.md                      ← This file (summary)
├── OSI_Model.md                   ← Complete OSI Model explanation
├── Subnetting_Calculations.md     ← Subnetting guide with examples
├── TCP_IP_Analysis.md             ← Web page loading analysis
└── images/                        ← (Optional) Diagrams and screenshots
    ├── osi-model-diagram.png
    ├── tcp-handshake.png
    ├── subnetting-example.png
    └── webpage-loading-flow.png
```

---

## Conclusion

This assignment demonstrates comprehensive understanding of:

1. **OSI Model**: How network communication is structured into 7 layers, each with specific responsibilities

2. **Subnetting**: How to efficiently divide networks using subnet masks and CIDR notation, including practical VLSM applications

3. **TCP/IP**: How real-world Internet communication works, from typing a URL to seeing a rendered web page

These networking fundamentals are essential for:
- Cloud computing and DevOps
- Network administration and security
- Software development and API design
- System architecture and troubleshooting

Understanding these concepts provides a solid foundation for working with modern networked applications and cloud infrastructure.

---

## References

- ISO/IEC 7498-1: OSI Model Standard
- RFC 791: Internet Protocol (IP)
- RFC 793: Transmission Control Protocol (TCP)
- RFC 1918: Private IPv4 Address Space
- RFC 2616: HTTP/1.1 Protocol
- RFC 5246: TLS 1.2 Protocol
- RFC 8446: TLS 1.3 Protocol

---

**GitHub Repository**: https://github.com/YOUR-USERNAME/networking-fundamentals

---

*This documentation was created as part of the Cloud Computing course networking fundamentals assignment, demonstrating practical understanding of core networking concepts.*
