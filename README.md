# 🔥 Week 2: Firewall Fundamentals with pfSense

## 🎯 Lab Objectives
- Understand firewall concepts (rules, NAT, ACL)
- Install and configure pfSense firewall
- Implement security policies and NAT
- Test and verify firewall functionality

## 🛠️ Lab Environment
- **Firewall:** pfSense 2.6.0 CE
- **Virtualization:** Oracle VirtualBox 7.0
- **Network Topology:**
  - WAN Interface: NAT (10.0.2.15/24)
  - LAN Interface: Internal Network (192.168.1.1/24)
- **Client:** Kali Linux VM (192.168.1.100/24)

## 📋 Configuration Summary

### 1. Firewall Rules Configuration
- **ICMP Block:** Deny all ICMP traffic from LAN to WAN
- **HTTP Allow:** Permit TCP port 80 traffic
- **HTTPS Allow:** Permit TCP port 443 traffic
- **Rule Order:** ICMP block → HTTP allow → HTTPS allow

### 2. NAT Configuration
- **Mode:** Hybrid Outbound NAT
- **Rule:** 192.168.1.0/24 → WAN Interface Address
- **Purpose:** Enable internal network internet access

### 3. Testing & Verification
- ✅ ICMP traffic blocked (ping failed)
- ✅ HTTP/HTTPS traffic allowed (web access functional)
- ✅ NAT working (internal → external translation)
- ✅ Logs documented for audit trail

## 📸 Screenshots

| Screenshot | Description |
|------------|-------------|
| ![Default Rules](screenshots/01-default-lan-rules.png) | Default LAN rules before configuration |
| ![Delete Rule](screenshots/02-delete-default-rule.png) | Deleting default allow-all rule |
| ![ICMP Block](screenshots/03-icmp-block-rule.png) | ICMP block rule configuration |
| ![HTTP Allow](screenshots/04-http-rule-config.png) | HTTP allow rule configuration |
| ![HTTPS Allow](screenshots/05-https-rule-config.png) | HTTPS allow rule configuration |
| ![Final Rules](screenshots/06-final-rules-table.png) | Final firewall rules table |
| ![Wireshark ICMP](screenshots/07-wireshark-icmp-block.png) | Wireshark showing blocked ICMP |
| ![HTTP Test](screenshots/08-http-test-success.png) | Successful HTTP test (301 response) |
| ![ICMP Logs](screenshots/09-firewall-logs-icmp.png) | Firewall logs showing ICMP blocks |
| ![HTTP Logs](screenshots/10-firewall-logs-http.png) | Firewall logs showing HTTP passes |
| ![NAT Hybrid](screenshots/11-hybrid-mode-selected.png) | Hybrid NAT mode selection |
| ![NAT Rule](screenshots/12-outbound-nat-rule.png) | Outbound NAT rule configuration |
| ![NAT Table](screenshots/13-nat-rules-table.png) | Complete NAT rules table |
| ![Changes Applied](screenshots/14-applied-changes.png) | Configuration changes applied successfully |

## 🎓 Skills Demonstrated
- ✅ Enterprise firewall deployment and configuration
- ✅ Network segmentation (WAN/LAN architecture)
- ✅ Security policy implementation
- ✅ Network Address Translation (NAT)
- ✅ Traffic analysis with Wireshark
- ✅ Firewall log analysis and interpretation
- ✅ Professional documentation and reporting

## 🔧 Technologies Used
- **pfSense 2.6.0** - Enterprise firewall distribution
- **VirtualBox** - Virtualization platform
- **Kali Linux** - Security testing client
- **Wireshark** - Network protocol analyzer
- **Git/GitHub** - Version control and documentation

## 📚 Lessons Learned
1. **Firewall processes rules top-to-bottom** - Rule order matters
2. **Stateful firewalls manage connection states** - TCP sessions vs stateless ICMP
3. **NAT enables private network internet access** - Essential for network design
4. **Testing is critical before deployment** - Verify deny and allow rules
5. **Documentation ensures reproducibility** - Screenshots and notes are essential

## 🚀 How to Reproduce This Lab
1. Download pfSense CE 2.6.0 ISO
2. Create VirtualBox VM with 2 network adapters (NAT + Internal)
3. Install pfSense and configure WAN/LAN interfaces
4. Set LAN IP to 192.168.1.1/24
5. Configure firewall rules as documented
6. Configure NAT for internet access
7. Test with client machine

## 📊 Future Enhancements
- Implement VLAN segmentation
- Configure VPN access (OpenVPN/WireGuard)
- Set up intrusion detection (Snort)
- Implement web filtering and proxy
- Configure high availability (CARP)

## 👨‍💻 Author
**Your Name**  
Cybersecurity Student | Network Security Enthusiast  
[LinkedIn Profile](#) | [GitHub Profile](#)

---
*This lab was completed as part of cybersecurity skill development. All configurations are for educational purposes.*

