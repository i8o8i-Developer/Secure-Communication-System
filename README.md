# i8o8i Secure Communications System 💚
**Enterprise-Grade Encrypted Communication Platform**

📞 i8o8i Agent Command Reference System Is A Military-Grade, Purpose-Built Communication Platform Designed For High-Security Operations, Field Agents, Intelligence Teams, And Command Centers. This Advanced System Features End-To-End Encrypted Voice Communications, Secure Real-Time Messaging, Mission-Critical Conferencing, Self-Destructing Message Capabilities, And A Hardened SIP Infrastructure — All Built On Top Of A Fortified Asterisk PBX Core.

## 🥬 Advanced Features Overview

### 🔐 Security & Encryption
- **Military-Grade Voice Encryption** (SRTP + TLS 1.3)
- **Certificate-Based Authentication** With Multi-Factor Support
- **End-To-End Message Encryption** With Perfect Forward Secrecy
- **Intrusion Detection & Prevention** System Integration
- **Automated Security Monitoring** And Threat Response

### 🗨️ Communication Capabilities
- **Secure Real-Time Messaging** With Audit Logging
- **Self-Destructing Mission Messages** For Sensitive Operations
- **Group Broadcasting System** For Mass Notifications
- **Encrypted File Transfer** Support
- **Voice Message Recording** With Secure Storage

### 📞 Advanced Conferencing
- **Multi-Level Conference Rooms** (Secure, Emergency, Command)
- **PIN-Protected Access Control** With Time-Based Tokens
- **Conference Recording** With Encrypted Storage
- **Real-Time Participant Management** And Monitoring
- **Emergency Override Capabilities** For Critical Situations

### 🛠️ System Architecture
- **Role-Based Access Control** (Field Agents, Command Center, Administrators)
- **Scalable Infrastructure** Supporting Multiple Deployment Scenarios
- **High-Availability Configuration** With Automatic Failover
- **Custom Audio Prompts** For Enhanced User Experience
- **Comprehensive Logging** And Forensic Capabilities

---

## 🏗️ i8o8i System Architecture

```
┌─────────────────────┐         ┌─────────────────────┐         ┌─────────────────────┐
│   Field Agents      │         │  Command Center     │         │  Administration     │
│                     │         │                     │         │                     │
│ ┌─────────────────┐ │         │ ┌─────────────────┐ │         │ ┌─────────────────┐ │
│ │ Secure SIP      │ │         │ │ Command Console │ │         │ │ Management UI   │ │
│ │ Clients         │ │         │ │ & Monitoring    │ │         │ │ & Analytics     │ │
│ │ (TLS/SRTP)      │ │         │ │ Dashboard       │ │         │ │ Dashboard       │ │  
│ └─────────────────┘ │         │ └─────────────────┘ │         │ └─────────────────┘ │
└──────────┬──────────┘         └──────────┬──────────┘         └──────────┬──────────┘
           │                               │                               │
           │ Encrypted SIP/RTP (TLS 1.3)   │                               │
           │                               │                               │
           └───────────────┬───────────────┘                               │
                           │                                               │
                           ▼                                               │
    ┌─────────────────────────────────────────────────────────────────────┴──────────┐
    │                          i8o8i SECURE ASTERISK CORE                            │
    │────────────────────────────────────────────────────────────────────────────────│
    │  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐             │
    │  │ PJSIP Security  │    │ Dialplan Engine │    │ Conference      │             │
    │  │ & Encryption    │    │ & Call Logic    │    │ Management      │             │
    │  └─────────────────┘    └─────────────────┘    └─────────────────┘             │
    │                                                                                │
    │  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐             │
    │  │ Secure          │    │ Voicemail &     │    │ Logging &       │             │
    │  │ Messaging       │    │ Recording       │    │ Audit System    │             │
    │  └─────────────────┘    └─────────────────┘    └─────────────────┘             │
    │                                                                                │
    │  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐             │
    │  │ Authentication  │    │ Custom Audio    │    │ Security        │             │
    │  │ & Authorization │    │ & Prompts       │    │ Monitoring      │             │
    │  └─────────────────┘    └─────────────────┘    └─────────────────┘             │
    └────────────────────────────────────────────────────────────────────────────────┘
                           │                                               │
                           ▼                                               ▼
    ┌──────────────────────────────────────┐         ┌──────────────────────────────────────┐
    │     Encrypted Storage Layer          │         │       Security & Compliance          │
    │                                      │         │                                      │
    │ • Voice Recordings                   │         │ • Fail2Ban Protection                │
    │ • Message Archives                   │         │ • Firewall Rules (UFW/IPTables)      │
    │ • Call Detail Records                │         │ • SSL/TLS Certificates               │
    │ • Configuration Backups              │         │ • Intrusion Detection                │
    │ • Audit Logs                         │         │ • Log Rotation & Analysis            │
    └──────────────────────────────────────┘         └──────────────────────────────────────┘
```

### 🔧 Technical Specifications

**Core Technology Stack:**
- **PBX Engine**: Asterisk 22.x LTS With Security Hardening
- **SIP Stack**: PJSIP With Advanced Security Features  
- **Transport Protocols**: UDP, TCP, TLS 1.3, WebSocket Secure
- **Media Protocols**: RTP, SRTP With AES-256 Encryption
- **Messaging Framework**: PJSIP Messaging With End-To-End Security
- **Database Backend**: SQLite/PostgreSQL With Encryption At Rest
- **Operating System**: Ubuntu Server 22.04 LTS (Hardened Configuration)

---

## 📋 Comprehensive Setup Guide

### 1. 🏗️ Infrastructure Preparation
**Complete System Configuration**: [Complete_System_Configuration.md](Complete_System_Configuration.md)
This Comprehensive Guide Includes:
- Ubuntu Server 22.04 LTS Installation And Hardening
- Essential Package Installation And Dependency Management
- System Security Configuration And Network Hardening
- User Account Setup And Permission Management

### 2. 🔧 i8o8i Core Installation
**Asterisk Installation & Configuration**:
- Automated Asterisk 22.x LTS Compilation With Security Modules
- i8o8i-Specific PJSIP Endpoint Configuration
- Advanced Dialplan Logic For Secure Communications
- Encrypted Messaging Routes And Protocol Handlers
- Voicemail System Configuration With Security Features
- Conference Bridge Setup With Access Control

### 3. 🔒 Security Implementation
**Multi-Layer Security Architecture**:
- **Network Security**: UFW Firewall Configuration, Fail2Ban Intrusion Prevention
- **Application Security**: TLS/SRTP Encryption, Certificate Management
- **Access Control**: Role-Based Permissions, Multi-Factor Authentication
- **Monitoring**: Real-Time Threat Detection, Automated Response Systems
- **Compliance**: Audit Logging, Forensic Capabilities

Review The Complete [Security Policy](SECURITY_POLICY.txt) For Detailed Hardening Procedures.

### 4. ⚖️ Legal & Compliance Framework
**Regulatory Compliance**: [Legal Notice](LEGAL_NOTICE.txt)
- **Data Protection**: GDPR, CCPA, And Regional Privacy Law Compliance
- **Telecommunications**: FCC, TRAI, And International Telecom Regulations
- **Security Standards**: ISO 27001, NIST Cybersecurity Framework Alignment
- **Audit Requirements**: Comprehensive Logging For Legal Discovery

### 5. 🎯 Advanced Configuration Options
**Enterprise Features**:
- **High Availability**: Cluster Configuration With Automatic Failover
- **Load Balancing**: Multiple Server Deployment Strategies
- **Integration APIs**: Third-Party System Integration Capabilities
- **Custom Development**: SDK And Development Framework Access

---

## 📖 i8o8i Agent Command Reference

### 👥 User Accounts & Access Levels

| Role                      | Extension  | Access Level      | Capabilities                           |
|---------------------------|------------|-------------------|----------------------------------------|
| **i8o8i Agent Alpha**     | `10765432` | Field Operative   | Full Voice/Message + Conference Access |
| **i8o8i Agent Beta**      | `24567890` | Field Operative   | Full Voice/Message + Conference Access |
| **i8o8i Command Center**  | `99887766` | Command Authority | All System Functions + Broadcasting    |

### 🎯 System Functions & Service Codes

| Function                 | Extension  | Access Requirements  | Description                          |
|--------------------------|------------|----------------------|--------------------------------------|
| **Secure Conference**    | `80085000` | PIN: `4721`          | Encrypted Multi-Party Communications |
| **Emergency Conference** | `80086000` | No Authentication    | Instant Crisis Communications        |
| **Voicemail Access**     | `82000000` | PIN: `5309`          | Secure Message Retrieval System      |
| **Mission Messages**     | `86000000` | Agent Authentication | Self-Destructing Secure Messages     |
| **Group Alert System**   | `88000000` | Command Authority    | Broadcast To All Active Agents       |
| **Mass Notification**    | `88000001` | Command Authority    | System-Wide Announcements            |

### 🔐 Security Features

| Feature                 | Status     | Implementation                 |
|-------------------------|------------|--------------------------------|
| **Voice Encryption**    | ✅ Active | SRTP + TLS 1.3                  |
| **Message Encryption**  | ✅ Active | End-To-End AES-256              |
| **Authentication**      | ✅ Active | Multi-Factor + Certificates     |
| **Audit Logging**       | ✅ Active | Comprehensive Activity Tracking |
| **Intrusion Detection** | ✅ Active | Real-Time Threat Monitoring     |

---

## 🧪 System Testing & Validation

### 📞 Communication Flow Testing

#### Voice Communication Verification
```
        ╔════════════════════════════════════════════════════════════════╗
        ║          i8o8i SECURE VOICE COMMUNICATION FLOW                ║
        ╚════════════════════════════════════════════════════════════════╝

    ┌─────────────────────┐                    ┌─────────────────────┐
    │  Agent Alpha        │                    │  Agent Beta         │
    │  Extension: 10765432│                    │  Extension: 24567890│
    │  Status: ONLINE     │                    │  Status: ONLINE     │
    └──────────┬──────────┘                    └──────────┬──────────┘
               │                                          │
               │           ENCRYPTED SIP INVITE          │
               ├─────────────────────────────────────────>│
               │        [TLS 1.3 | Auth: DIGEST]         │
               │                                          │
               │            100 TRYING (Server)          │
               │<─────────────────────────────────────────┤
               │                                          │
               │             180 RINGING                 │
               │<─────────────────────────────────────────┤
               │                                          │
               │          User Accepts Call              │
               │                                          │
               │   200 OK (SDP + SRTP Parameters)        │
               │<─────────────────────────────────────────┤
               │                                          │
               │         ACK (Confirm Receipt)           │
               ├─────────────────────────────────────────>│
               │                                          │
               ╔══════════════════════════════════════════╗
               ║   ENCRYPTED VOICE STREAM (SRTP/AES-256)   ║
               ║        ◄─────────────────────────────►   ║
               ║  [Real-Time Audio | Voice Activity Det.]  ║
               ╚══════════════════════════════════════════╝
               │                                          │
               │  ✅ TLS 1.3 Handshake Verified           │
               │  ✅ SRTP Encryption Active              │
               │  ✅ Audio Quality: EXCELLENT             │
               │  ✅ Call Detail Record Created           │
               │  ✅ Security Audit Log Updated           │
               │                                          │
```

#### Secure Messaging Validation
```
        ╔════════════════════════════════════════════════════════════════╗
        ║         i8o8i SECURE MESSAGE DELIVERY FLOW                    ║
        ╚════════════════════════════════════════════════════════════════╝

    ┌─────────────────┐         ┌──────────────────────┐        ┌─────────────────┐
    │ Sender Agent    │         │  i8o8i Message      │        │ Recipient Agent │
    │ (Agent Alpha)   │         │  Router & Security  │        │ (Agent Beta)    │
    │                 │         │  Enforcement        │        │                 │
    └────────┬────────┘         └──────────┬──────────┘        └────────┬────────┘
             │                             │                            │
             │  MESSAGE (Encrypted)        │                            │
             │  + Authentication Token     │                            │
             ├────────────────────────────>│                            │
             │   [AES-256 | HMAC-SHA256]   │                            │
             │                             │                            │
             │                     ✓ Validate Sender                    │
             │                     ✓ Decrypt Header                     │
             │                     ✓ Verify Signature                   │
             │                             │                            │
             │        202 Accepted         │                            │
             │<────────────────────────────┤                            │
             │   (Message Queued)          │                            │
             │                             │                            │
             │                             │  MESSAGE (Re-Encrypted)   │
             │                             ├───────────────────────────>│
             │                             │  [E2E Encryption + Auth]   │
             │                             │                            │
             │                             │     ✓ Decrypt Message      │
             │                             │     ✓ Verify Authenticity  │
             │                             │     ✓ Update User Display   │
             │                             │                            │
             │                             │  200 OK (Delivery Confirmed)
             │                             │<───────────────────────────┤
             │                             │                            │
             │  ✅ Message Encrypted       │                            │
             │  ✅ Delivery Confirmed      │                            │
             │  ✅ Audit Trail Created     │                            │
             │  ✅ Context Routed          │                            │
             │  ✅ Security Compliance OK  │                            │
             │                             │                            │
```

#### Conference System Testing
```
        ╔════════════════════════════════════════════════════════════════╗
        ║      i8o8i SECURE CONFERENCE BRIDGE INITIALIZATION            ║
        ╚════════════════════════════════════════════════════════════════╝

                          CONFERENCE: 80085000
                             PIN: 4721 ✓
                    Status: ACTIVE | Security: ENFORCED

        ┌──────────────────┐    ┌──────────────────┐    ┌──────────────────┐
        │  Agent Alpha     │    │  Agent Beta      │    │  Command Center  │
        │  Ext: 10765432   │    │  Ext: 24567890   │    │  Ext: 99887766   │
        │  Role: Field Ops │    │  Role: Field Ops │    │  Role: Authority │
        │  Status: ACTIVE  │    │  Status: ACTIVE  │    │  Status: ACTIVE  │
        └────────┬─────────┘    └────────┬─────────┘    └────────┬─────────┘
                 │                       │                       │
                 │       TLS/SRTP        │       TLS/SRTP        │
                 │     (Encrypted)       │     (Encrypted)       │
                 └───────────┬───────────┴───────────┬───────────┘
                             │                       │
                    ┌────────▼──────────────────────▼────────┐
                    │                                        │
                    │  🔐 SECURE CONFERENCE BRIDGE           │
                    │  ┌──────────────────────────────────┐  │
                    │  │ Audio Mixing & Encryption Engine │  │
                    │  │ • Real-Time Audio Processing     │  │
                    │  │ • SRTP Decryption/Encryption     │  │
                    │  │ • Participant Monitoring         │  │
                    │  │ • Recording (Encrypted)          │  │
                    │  │ • Access Control & Auth          │  │
                    │  └──────────────────────────────────┘  │
                    │                                        │
                    └────────┬───────────────────────────────┘
                             │
                ┌────────────┼────────────┐
                ▼            ▼            ▼
            [Agent 1]   [Agent 2]   [Authority]
            Encrypted   Encrypted    Encrypted
            Monitoring  Monitoring   Full Access

        ✅ PIN Authentication: VERIFIED
        ✅ Participant Management: 3 Active
        ✅ Recording Capabilities: ENABLED
        ✅ Emergency Override: AVAILABLE
        ✅ Session Security Logs: RECORDING
```

### 🔍 Security Validation Checklist

| Test Category        | Validation Points                                          | Status       |
|----------------------|------------------------------------------------------------|--------------|
| **Network Security** | Firewall Rules, Port Security, Network Segmentation        | ✅ Verified |
| **Encryption**       | TLS Certificates, SRTP Keys, Message Encryption            | ✅ Verified |
| **Authentication**   | User Credentials, Multi-Factor Auth, Session Management    | ✅ Verified |
| **Logging**          | Audit Trails, Security Events, Compliance Records          | ✅ Verified |
| **Access Control**   | Role Permissions, Endpoint Security, Command Authorization | ✅ Verified |

---

## 🛠️ System Administration & Maintenance

### 🖥️ i8o8i Command Center Operations

#### Real-Time System Monitoring
```bash
# Access i8o8i System Console
sudo asterisk -rvvv

# System Status Dashboard
core show uptime
core show calls  
core show channels verbose
pjsip show endpoints
confbridge list
```

#### Configuration Management
```bash
# Reload i8o8i Configurations
core reload
pjsip reload
dialplan reload
voicemail reload
confbridge reload

# Verify Configuration Integrity
dialplan show
pjsip show transports
pjsip show auths
```

#### Security Monitoring
```bash
# Real-Time Security Logs
tail -f /var/log/asterisk/i8o8i_secure_messages.log
tail -f /var/log/asterisk/security
fail2ban-client status

# System Health Checks
systemctl status asterisk
ufw status numbered
```

### 🔧 Automated Maintenance Scripts

#### Daily Operations
```bash
# i8o8i System Health Check
/usr/local/bin/i8o8i_health_check.sh

# Security Audit Scan  
/usr/local/bin/i8o8i_security_audit.sh

# Configuration Backup
/usr/local/bin/i8o8i_backup.sh
```

#### Performance Optimization
```bash
# System Resource Monitoring
htop
iotop  
netstat -tuln
ss -tuln

# i8o8i Specific Performance Metrics
asterisk -rx "core show taskprocessors"
asterisk -rx "core show locks"
```

---

## 📊 Advanced Communication Flows

### 🔐 Encrypted Call Establishment
```
i8o8i Agent Alpha          i8o8i Core System          i8o8i Agent Beta
      │                           │                           │
      │──── SIP INVITE (TLS) ───▶│                           │
      │     [Encrypted Headers]   │                           │
      │                           │──── SIP INVITE (TLS) ───▶│
      │                           │     [Encrypted Headers]   │
      │◀── 100 Trying ───────────│                           │
      │                           │◀── 180 Ringing ──────────│
      │◀── 180 Ringing ──────────│                           │
      │                           │◀── 200 OK (SDP/SRTP) ────│
      │◀── 200 OK (SDP/SRTP) ────│                           │
      │──── ACK ────────────────▶│                           │
      │                           │──── ACK ────────────────▶│
      │                                                       │
      │◀════════════ Encrypted Voice Stream (SRTP) ═════════▶│
      │                    [AES-256 Encryption]               │
```

### 💬 Secure Message Protocol Flow
```
Sender Agent              i8o8i Message Router              Recipient Agent
     │                           │                               │
     │── MESSAGE (Encrypted) ──▶│                               │
     │   [Authentication Token]  │                               │
     │                           │── Validate Sender ──────────┐ │
     │                           │                             │ │
     │                           │◀─ Authentication OK ─────────┘
     │◀─── 202 Accepted ─────────│                              │
     │                           │                               │
     │                           │── MESSAGE (Encrypted) ──────▶│
     │                           │   [End-To-End Encryption]     │
     │                           │                               │
     │                           │◀─── 200 OK ──────────────────│
     │                           │                               │
     |                           │── Log Security Event ──────┐
     |                           │   [Audit Trail Creation]   │
     |                           │◀──────────────────────────┘
```

### 🎯 Mission Message Self-Destruct Protocol
```
Mission Sender           i8o8i System Core           Target Recipient
      │                        │                           │
      │── Record Message ─────▶│                          │
      │   [Voice/Text]         │                           │
      │                        │── Encrypt & Store ──────┐ │
      │                        │   [Temporary Storage]   │ │
      │                        │◀────────────────────────┘│
      │                        │                           │
      │── Target Agent ID ───▶│                           │
      │                        │                           │
      │                        │── Locate Target ────────▶│
      │                        │                           │
      │                        │                           │
      │                        │◀─ Agent Available ───────│
      │                        │                           │
      │                        │── Deliver Message ──────▶│
      │                        │   [Play Once Only]        │
      │                        │                           │
      │                        │── Auto-Delete ──────────┐ │
      │                        │   [Secure Wipe]         │ │
      │                        │◀────────────────────────┘ │
```

---

## 🎨 System Customization & Extension

### 🎧 Custom Audio Prompts & Voice Engineering
**Location**: `/var/lib/asterisk/sounds/custom/`
**Development Tools**: 
- **Text-To-Speech**: `espeak`, `festival`, `mary-tts`
- **Audio Processing**: `sox`, `audacity`, `ffmpeg`
- **Voice Synthesis**: Custom Neural Voice Models

**i8o8i Custom Audio Files**:
- `i8o8i-agent-connecting.wav` - Agent Connection Establishment
- `i8o8i-command-connecting.wav` - Command Center Access
- `i8o8i-emergency-conf.wav` - Emergency Conference Alert
- `i8o8i-mission-record.wav` - Mission Message Recording
- `i8o8i-conf-authenticated.wav` - Conference Authentication Success
- `i8o8i-security-alert.wav` - System Security Notification

### 🔐 Agent Expansion & Management
**Adding New i8o8i Agents Requires Updates To**:
1. **PJSIP Configuration** (`/etc/asterisk/pjsip.conf`)
   - Endpoint Definition With Security Parameters
   - Authentication Credentials With Strong Passwords
   - AOR (Address Of Record) Configuration
2. **Dialplan Logic** (`/etc/asterisk/extensions.conf`)
   - Extension Pattern Matching
   - Context Assignment For Role-Based Access
3. **Voicemail System** (`/etc/asterisk/voicemail.conf`)
   - Mailbox Creation With Security Settings
4. **Security Certificates** (Optional For Certificate-Based Auth)

### 🔧 Integration Capabilities
**Third-Party System Integration**:
- **REST API Endpoints** For External Application Integration
- **Database Connectors** (PostgreSQL, MySQL, MongoDB)
- **LDAP/Active Directory** Authentication Integration
- **SNMP Monitoring** Interface For Network Management Systems
- **Webhook Support** For Real-Time Event Notifications

---

## �️ Security Framework Summary

### 🔒 Core Security Principles
- **Defense In Depth**: Multiple Security Layers From Network To Application
- **Zero Trust Architecture**: Verify Everything, Trust Nothing Approach
- **Principle Of Least Privilege**: Minimal Access Rights For Each Role
- **Continuous Monitoring**: Real-Time Threat Detection And Response

### 🚨 Critical Security Requirements
- **Deployment Environment**: Secured LAN, VPN, Or Air-Gapped Networks Only
- **Port Exposure**: Never Expose SIP/RTP Ports To Public Internet
- **Access Control**: Implement Fail2Ban + Advanced Firewall Rules
- **Administrative Security**: Disable Root SSH, Use Certificate Authentication
- **Maintenance**: Regular Security Updates For OS And Asterisk Components

**📖 Complete Security Documentation**: [SECURITY_POLICY.txt](SECURITY_POLICY.txt)

---

## ⚖️ Legal Framework & Compliance

### 🏛️ Intellectual Property & Licensing
**i8o8i Secure Communications System** Is Protected By:
- **Copyright**: © 2025 i8o8i Technologies & Durgaai Solutions
- **Trademark Protection**: i8o8i®, Durgaai Solutions® Registered Marks
- **Patent Applications**: Filed For Core Security And Communication Technologies
- **International Protection**: Rights Reserved Under International IP Treaties

### 🌍 Jurisdiction & Governing Law
- **Primary Jurisdiction**: Republic Of India, Uttar Pradesh Courts
- **Regulatory Compliance**: TRAI (Telecom Regulatory Authority Of India)
- **Data Protection**: IT Act 2000, Personal Data Protection Bill Compliance
- **International Standards**: ISO 27001, NIST Cybersecurity Framework Aligned

**📋 Complete Legal Documentation**: [LEGAL_NOTICE.txt](LEGAL_NOTICE.txt)
**📧 Legal Inquiries**: [legal@i8o8i.com](mailto:legal@i8o8i.com)

---

## 🤝 Development & Collaboration

### 🔬 Research & Development
This i8o8i Project Represents Cutting-Edge Research In:
- **Secure Communications Technology**
- **Military-Grade Encryption Implementation**  
- **Real-Time Voice Processing**
- **Advanced Threat Detection Systems**

### 🌐 Open Source & Community
**Controlled Access Development Model**:
- **Internal Development**: Core Security Features Remain Proprietary
- **Community Contributions**: Selected Non-Security Components May Be Open-Sourced
- **Academic Partnerships**: Collaboration With Research Institutions
- **Security Research**: Responsible Disclosure Program For Vulnerability Research

**📧 Development Inquiries**: [development@i8o8i.com](mailto:development@i8o8i.com)
**🔒 Security Research**: [security@i8o8i.com](mailto:security@i8o8i.com)

---

## 📋 Document Information

**System Version**: i8o8i v2.1.0  
**Documentation Version**: 2.1.0  
**Last Updated**: October 6, 2025  
**Classification**: Internal Use - Security Sensitive  
**Approved By**: i8o8i Security Committee & Technical Review Board

---

*🔐 This Documentation Contains Proprietary Information Of i8o8i Technologies. Unauthorized Distribution Is Prohibited.*