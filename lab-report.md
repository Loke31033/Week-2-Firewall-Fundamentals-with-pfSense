# Week 2 Firewall Fundamentals - Detailed Lab Report

## Lab Information
- **Date:** December 2024
- **Duration:** 6 hours
- **Objective:** Master firewall concepts with pfSense
- **Environment:** VirtualBox, pfSense 2.6.0, Kali Linux

## Phase 1: Setup & Installation

### 1.1 Software Preparation
- Downloaded pfSense CE 2.6.0 ISO (732MB)
- Installed VirtualBox 7.0
- Prepared Kali Linux VM

### 1.2 Virtual Machine Creation

VM Name: pfSense-Firewall
Type: FreeBSD (64-bit)
Memory: 1024 MB
Storage: 8 GB (VDI, Dynamic)
Network Adapters:

Adapter 1: NAT (WAN interface)

Adapter 2: Internal Network (LAN interface)


### 1.3 pfSense Installation
- Booted from ISO, selected Quick/Easy Install
- Partitioning: Auto (UFS) BIOS
- Installation completed in 8 minutes
- Removed ISO before reboot

## Phase 2: Initial Configuration

### 2.1 Console Configuration

Interface Assignment:

WAN: em0

LAN: em1
IP Configuration:

LAN IP: 192.168.1.1/24

DHCP Range: 192.168.1.100-200
Admin Password: [Set secure password]


### 2.2 Web Interface Access
- Client IP: 192.168.1.100/24
- Web Interface: https://192.168.1.1
- Completed setup wizard

## Phase 3: Firewall Rules Configuration

### 3.1 Default Rules Analysis
- Default LAN rule: Allow all IPv4 traffic
- Security principle: Start with deny, then allow specific

### 3.2 Rule Implementation

#### Rule 1: ICMP Block

Action: Block
Interface: LAN
Protocol: ICMP
Source: LAN net (192.168.1.0/24)
Destination: Any
Description: Block ICMP traffic


#### Rule 2: HTTP Allow

Action: Pass
Interface: LAN
Protocol: TCP
Destination Port: 80 (HTTP)
Description: Allow HTTP traffic


#### Rule 3: HTTPS Allow

Action: Pass
Interface: LAN
Protocol: TCP
Destination Port: 443 (HTTPS)
Description: Allow HTTPS traffic


### 3.3 Rule Order Importance
- ICMP Block → HTTP Allow → HTTPS Allow
- Firewall processes rules top-to-bottom
- Critical for security policy enforcement

## Phase 4: Testing & Verification

### 4.1 ICMP Block Testing
**Method:** Wireshark capture + ping test

Command: ping 8.8.8.8
Result: Request timed out (100% packet loss)
Wireshark: ICMP packets sent, no replies received
Conclusion: ICMP block rule working correctly


### 4.2 HTTP/HTTPS Testing
**Method:** curl with IP addresses (avoid DNS issues)

Command: curl -I http://142.250.74.206
Result: HTTP/1.1 301 Moved Permanently
Conclusion: HTTP allow rule working correctly

Command: curl -k -I https://142.250.74.206
Result: HTTP/1.1 301 Moved Permanently
Conclusion: HTTPS allow rule working correctly


### 4.3 Firewall Logs Analysis
**ICMP Block Logs:**

Dec 2 04:58:11 filterlog: 86,,,0,em1,match,block,in,4,0x0,,64,0,0,ICMP,192.168.1.100,8.8.8.8,8,0,

- Action: block
- Protocol: ICMP
- Source: 192.168.1.100 (client)
- Destination: 8.8.8.8 (Google DNS)

**HTTP Pass Logs:**
- Note: pfSense doesn't log passed traffic by default
- Enabled logging per rule for verification

## Phase 5: NAT Configuration

### 5.1 NAT Mode Selection
- **Automatic:** System-generated rules only
- **Hybrid:** Manual + automatic rules (SELECTED)
- **Manual:** Full manual control

### 5.2 NAT Rule Configuration

Interface: WAN
Source: Network 192.168.1.0/24
Translation: Interface address
Description: LAN to WAN NAT


### 5.3 NAT Testing

Command: curl http://icanhazip.com
Result: 10.0.2.15 (VirtualBox NAT IP)
Conclusion: NAT working correctly


## Technical Challenges & Solutions

### Challenge 1: DNS Resolution Issues
**Problem:** curl with domain names failed
**Root Cause:** Client DNS not configured properly
**Solution:**
1. Configured pfSense DNS Resolver
2. Set client DNS to 192.168.1.1
3. Tested with IP addresses as workaround

### Challenge 2: WiFi Host Network Limitations
**Problem:** VirtualBox Internal Network issues with WiFi
**Root Cause:** WiFi virtualization limitations
**Solution:**
1. Used dual-interface approach in Kali
2. eth0: NAT for internet
3. eth1: Internal network for pfSense lab

### Challenge 3: Firewall Logging Behavior
**Problem:** Passed traffic not logged
**Root Cause:** pfSense default behavior (performance optimization)
**Solution:**
1. Enabled logging per rule
2. Understood stateful vs stateless protocol differences
3. Used Wireshark for packet-level verification

## Key Learnings

### 1. Firewall Architecture
- Stateful vs stateless filtering
- Rule processing order (top-to-bottom)
- Interface-based rule application

### 2. Network Security Principles
- Least privilege access
- Explicit deny, then allow
- Defense in depth

### 3. Practical Skills
- Virtual network design
- Traffic analysis with Wireshark
- Firewall log interpretation
- Troubleshooting methodology

### 4. Professional Practices
- Documentation importance
- Testing before deployment
- Change management

## Security Insights

### 1. ICMP Security Implications
- ICMP can be used for reconnaissance
- Blocking reduces attack surface
- Balance between security and diagnostics

### 2. NAT Security Benefits
- Hides internal network structure
- Provides basic "hide" security
- Not a replacement for firewall

### 3. Rule Design Best Practices
- Specific over general rules
- Clear descriptions for audit trails
- Regular rule review and cleanup

## Verification & Validation

### Comprehensive Test Results
| Test | Expected Result | Actual Result | Status |
|------|----------------|---------------|--------|
| ICMP Block | Ping timeout | Ping timeout | ✅ PASS |
| HTTP Allow | 200/301 response | 301 response | ✅ PASS |
| HTTPS Allow | 200/301 response | 301 response | ✅ PASS |
| NAT Functionality | Internet access | Internet access | ✅ PASS |
| Rule Order | ICMP block first | ICMP block first | ✅ PASS |
| Logging | ICMP blocks logged | ICMP blocks logged | ✅ PASS |

## Conclusion

This lab successfully demonstrated:
1. ✅ Complete pfSense firewall deployment
2. ✅ Effective security policy implementation
3. ✅ Proper NAT configuration
4. ✅ Comprehensive testing methodology
5. ✅ Professional documentation practices

The hands-on experience with enterprise firewall configuration provides practical skills directly applicable to network security roles. The lab emphasized not just configuration, but verification, troubleshooting, and documentation - all critical skills for cybersecurity professionals.

## Future Learning Path
1. **Week 3:** VPN Configuration (OpenVPN/WireGuard)
2. **Week 4:** Intrusion Detection (Snort/Suricata)
3. **Week 5:** Web Filtering & Proxy
4. **Week 6:** High Availability & Load Balancing

---
*Report generated as part of cybersecurity skills development program.*
*All configurations tested in isolated lab environment.*
