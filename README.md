# Cisco Packet Tracer: Small Enterprise Network with SSH & Banner Security

## 📌 Project Overview

This project demonstrates the design and configuration of a secure small enterprise network using **Cisco Packet Tracer**. The primary objective is to establish end-to-end connectivity between multiple subnets and implement **SSH (Secure Shell)** as the secure remote management protocol, along with **login banners** for security compliance and legal notifications.

This repository serves as a comprehensive networking portfolio piece, showcasing practical routing, switching, and secure remote administration with access control policies.

---

## 🗺️ Network Topology

The network is organized into two distinct subnets connected via a central Cisco Router (R1), with secure SSH access controls and warning banners implemented across all managed devices.

![Network Topology](images/Network_Topology.PNG)

### IP Addressing Scheme:
| Device / Network | Interface / Role | IP Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| **LAN 1 (Clients)** | Network Address | `192.168.1.0` | `/24` | `192.168.1.1` |
| R1 | Gig0/0/0 | `192.168.1.1` | `/24` | N/A |
| SW1 | Vlan 1 (Management) | `192.168.1.2` | `/24` | `192.168.1.1` |
| **LAN 2 (Servers)** | Network Address | `192.168.2.0` | `/24` | `192.168.2.1` |
| R1 | Gig0/0/1 | `192.168.2.1` | `/24` | N/A |
| SW2 | Vlan 1 (Management) | `192.168.2.2` | `/24` | `192.168.2.1` |
| Web Server | HTTP Service | `192.168.2.4` | `/24` | `192.168.2.1` |
| DNS Server | DNS Service | `192.168.2.3` | `/24` | `192.168.2.1` |

---

## 🔐 Key Technologies & Configurations

### 1. **SSH (Secure Shell) - Remote Management**
   
SSH replaces the insecure Telnet protocol, providing encrypted remote access to network devices:

- **SSH Version 2** configured on all managed devices (Router R1, Switch SW1, Switch SW2)
- **Port 22** used for all SSH connections (industry standard)
- **Key Exchange & Encryption** ensures data confidentiality and integrity
- **Local Authentication** with username/password credentials

**Configured on Router R1:**
```
ip ssh version 2
ip domain-name ssh.org
username admin secret 5 $1$mERr$4oCTDvnC3wfWwW9DDXjYw/
line vty 0 4
  access-class 1 in
  login local
  transport input ssh
```

### 2. **Login Banner - Security & Legal Notification**

A login banner is displayed before authentication occurs. This serves important purposes:
- **Legal Protection**: Notifies users that the network is privately owned and monitored
- **Compliance**: Satisfies security policies and audit requirements
- **Deterrence**: Warns potential intruders of monitoring and logging

**Banner Message Displayed:**
```
This equipment is privately owned.All access to this equipment is logged
```

**Configuration:**
```
banner login ^CThis equipment is privately owned.All access to this equipment is logged^C
```

### 3. **Access Control - ACL-Based SSH Restrictions**

Access Control Lists (ACLs) restrict SSH access to authorized hosts only:

```
access-list 1 permit host 192.168.1.10
```

This ACL restricts SSH access to R1 and SW1 to only users originating from `192.168.1.10` (authorized admin workstation), providing an additional layer of security against unauthorized remote access attempts.

### 4. **Inter-VLAN / Inter-Subnet Routing**

- Cisco Router R1 with configured GigabitEthernet interfaces enables routing between client LAN and server LAN
- Routing table automatically populated for connected networks
- Ping tests confirm end-to-end packet forwarding

### 5. **DNS & Web Services**

- **DNS Server** (192.168.2.3) with A Records for hostname resolution
  - `r1` → 192.168.1.1 (Router)
  - `sw1` → 192.168.1.2 (Switch 1)
  - `sw2` → 192.168.2.2 (Switch 2)
  - `webserver.com` → 192.168.2.4 (Web Server)
- **HTTP Web Server** accessible via domain name `http://webserver.com`

---

## ✅ Testing and Verification

### 1. **Interface Status Verification**
All configured interfaces verified as "up" with proper IP assignments:

- **Router R1:**  
  ![R1 Interfaces](images/R1_Interface_Status.png)
  
- **Switch SW1:**  
  ![SW1 Interfaces](images/SW1_Interface_Status.png)
  
- **Switch SW2:**  
  ![SW2 Interfaces](images/SW2_Interface_Status.png)

### 2. **End-to-End Connectivity (ICMP Ping)**
Successful ping requests across subnets confirm router packet forwarding:

![Ping Results](images/pings.PNG)

**Results:**
- Clients can reach router gateway
- Cross-subnet connectivity verified
- Server accessibility from client LAN confirmed

### 3. **Application Layer Services**

**DNS Resolution:**
![DNS Records](images/DNS-records.png)

**Web Server Access:**
![Web Server](images/webserver.png)

### 4. **SSH Remote Management with Login Banner**

SSH connections from authorized clients display the login banner before prompting for credentials:

![SSH with Banner](images/Banner.PNG)

**Key Observations:**
- Banner message displayed on connection initiation
- User prompted for username after banner
- SSH encryption active for all communications
- Access-list enforcement prevents unauthorized connection attempts

![SSH Connections](images/ssh.PNG)

**SSH Connection Details:**
- Clients successfully authenticate with `admin` credentials
- Multiple SSH sessions established to different devices
- All communication encrypted via SSH protocol
- Sessions properly terminated with `exit` command

---

## 🔑 Security Best Practices Implemented

1. **Protocol Security**: SSH v2 instead of unencrypted Telnet
2. **Strong Authentication**: 
   - Local username/password authentication
   - Encrypted password storage (MD5 hashing)
3. **Access Control**: 
   - ACL restricts SSH access to authorized hosts
   - VTY line configuration limits simultaneous connections
4. **Legal Notifications**: 
   - Login banner provides legal warning
   - Logs all access attempts
5. **Encryption**: 
   - All remote sessions encrypted end-to-end
   - Session keys generated per connection

---

## ⚙️ Device Running Configurations

### Router R1 (R1) Configuration
```text
hostname r1
!
enable secret 5 $1$mERr$GvDaTJK9lhdXRUPWKA74O0
username admin secret 5 $1$mERr$4oCTDvnC3wfWwW9DDXjYw/
!
ip ssh version 2
ip domain-name ssh.org
!
interface GigabitEthernet0/0/0
 ip address 192.168.1.1 255.255.255.0
!
interface GigabitEthernet0/0/1
 ip address 192.168.2.1 255.255.255.0
!
banner login ^CThis equipment is privately owned.All access to this equipment is logged^C
!
access-list 1 permit host 192.168.1.10
!
line vty 0 4
 access-class 1 in
 login local
 transport input ssh
!
line vty 5 15
 access-class 1 in
 login local
 transport input ssh
```

### Switch SW1 Configuration
```text
hostname sw1
!
enable secret 5 $1$mERr$GvDaTJK9lhdXRUPWKA74O0
username admin secret 5 $1$mERr$4oCTDvnC3wfWwW9DDXjYw/
!
ip ssh version 2
ip domain-name ssh.org
!
interface Vlan1
 ip address 192.168.1.2 255.255.255.0
!
ip default-gateway 192.168.1.1
!
access-list 1 permit host 192.168.1.10
!
line vty 0 4
 access-class 1 in
 login local
 transport input ssh
```

### Switch SW2 Configuration
```text
hostname sw2
!
enable secret 5 $1$mERr$GvDaTJK9lhdXRUPWKA74O0
username admin secret 5 $1$mERr$4oCTDvnC3wfWwW9DDXjYw/
!
ip ssh version 2
ip domain-name ssh.org
!
interface Vlan1
 ip address 192.168.2.2 255.255.255.0
!
ip default-gateway 192.168.2.1
!
access-list 1 permit host 192.168.1.10
!
line vty 0 4
 access-class 1 in
 login local
 transport input ssh
```

**Full configuration files available in the `configs/` directory:**
- `router-running-config.txt`
- `switch1-running-config.txt`
- `switch2-running-config.txt`

---

## 🚀 How to Use

### Prerequisites
- Cisco Packet Tracer installed
- The `.pkt` simulation file provided

### Steps to Open & Test

1. **Open Simulation:**
   - Launch Cisco Packet Tracer
   - Open `cisco-small-network-ssh.pkt`
   - Wait for simulation to fully load

2. **Test SSH Connectivity:**
   - Select a client PC (PC0 or Laptop0)
   - Open Command Prompt/Terminal
   - Execute SSH command:
     ```
     ssh -l admin 192.168.1.1
     ```
   - Observe the banner message display
   - Enter password when prompted
   - Access device CLI

3. **Verify Banner Display:**
   - The login banner appears immediately upon connection
   - Message: "This equipment is privately owned.All access to this equipment is logged"
   - Confirms users are aware of monitoring before authentication

4. **Test Access Control:**
   - Attempt SSH from an unauthorized host
   - Connection will be rejected by ACL
   - Only host 192.168.1.10 permitted per configuration

5. **Test DNS & HTTP:**
   - Open Web Browser on client PC
   - Navigate to `http://webserver.com`
   - Verify DNS resolution and web service availability

---

## 📊 Key Differences: SSH vs. Telnet

| Feature | SSH | Telnet |
|---------|-----|--------|
| **Encryption** | ✅ Encrypted | ❌ Plaintext |
| **Security** | ✅ Cryptographically secure | ❌ Vulnerable to sniffing |
| **Default Port** | 22 | 23 |
| **Authentication** | ✅ Secure credentials | ❌ Credentials transmitted in clear |
| **Industry Standard** | ✅ Industry standard since 1995 | ❌ Deprecated & obsolete |
| **Compliance** | ✅ Meets security standards | ❌ Non-compliant |

