# i8o8i Secure Communications System - Complete Configuration Guide
**Asterisk PBX Implementation With Ubuntu Server Setup And Bug Fixes**

---

## 📋 Table Of Contents

1. [Ubuntu Server Initial Setup](#ubuntu-server-initial-setup)
2. [Asterisk Installation And Configuration](#asterisk-installation-and-configuration)
3. [i8o8i Communication System Configuration](#i8o8i-communication-system-configuration)
4. [Security Hardening And Bug Fixes](#security-hardening-and-bug-fixes)
5. [System Maintenance And Troubleshooting](#system-maintenance-and-troubleshooting)

---

## 🖥️ Ubuntu Server Initial Setup

This Section Covers The Essential Packages And Initial Configuration For A Fresh Ubuntu Server Installation To Support The i8o8i Communications System.

### System Update And Repository Configuration

```bash
# Update System Packages
sudo apt update && sudo apt upgrade -y

# Enable Additional Repositories For Extended Package Access
sudo add-apt-repository universe
sudo add-apt-repository multiverse
sudo add-apt-repository restricted

# Update Package Lists After Repository Changes
sudo apt update
```

### Essential System Tools Installation

```bash
# Core Networking And System Monitoring Tools
sudo apt install -y net-tools curl wget htop iftop iotop lsof unzip zip tar git nano vim ufw tmux screen

# Development And Build Tools Required For Asterisk Compilation
sudo apt install -y build-essential software-properties-common make cmake autoconf automake libtool pkg-config

# Network Utilities And Security Tools
sudo apt install -y iputils-ping traceroute dnsutils tcpdump nmap iproute2 openssh-server openssl

# System Enhancement And Multimedia Support
sudo apt install -y dkms preload build-essential linux-headers-$(uname -r) gdebi neofetch btop clang gcc cmake unrar p7zip-full ntfs-3g exfat-fuse fonts-firacode fonts-roboto fonts-noto default-jdk ubuntu-restricted-extras

# Python Development Environment
sudo apt install -y python3 python3-pip pipx sox alsa-utils ffmpeg

# System Monitoring And Log Management
sudo apt install -y sysstat rsyslog logrotate

# Additional Helpful System Utilities
sudo apt install -y bash-completion debconf-utils lsb-release
```

### SSH Service Configuration

```bash
# Enable SSH Service For Remote Administration
sudo systemctl enable ssh
sudo systemctl start ssh

# Verify SSH Service Status
sudo systemctl status ssh
```

---

## 🔧 Asterisk Installation And Configuration

### Prerequisites Installation

```bash
# Update System Before Asterisk Installation
sudo apt update && sudo apt upgrade -y

# Install Asterisk Build Dependencies
sudo apt install -y build-essential git wget subversion \
  libjansson-dev libxml2-dev uuid-dev libncurses5-dev \
  libssl-dev libedit-dev libsqlite3-dev libsrtp2-dev \
  libspeexdsp-dev libcurl4-openssl-dev libopus-dev \
  libavcodec-dev libavformat-dev libswscale-dev \
  libvpx-dev libspandsp-dev python3-dev lua5.3 \
  liblua5.3-dev libnewt-dev libusb-1.0-0-dev \
  libgmime-3.0-dev libical-dev libneon27-dev \
  libiksemel-dev liburiparser-dev libpq-dev \
  libiksemel-utils cmake cmake-curses-gui \
  libunbound-dev unixodbc-dev uuid uuid-dev
```

### Asterisk Source Download And Compilation

```bash
# Download Latest Asterisk LTS Release
cd /usr/src
sudo wget https://downloads.asterisk.org/pub/telephony/asterisk/asterisk-22-current.tar.gz
sudo tar -xvf asterisk-22-current.tar.gz
cd asterisk-22.* 

# Install Asterisk Prerequisites Using Automated Script
sudo contrib/scripts/install_prereq install

# Configure Build Environment
sudo ./configure

# Access Module Selection Menu
sudo make menuselect
```

### Essential Modules For i8o8i System

In The `menuselect` Interface, Ensure These Modules Are Enabled:

**Core Modules:**
- `res_srtp` - Secure RTP Implementation
- `res_pjsip` - Modern SIP Stack
- `res_pjsip_messaging` - SIP Messaging Support
- `res_crypto` - Cryptographic Functions

**Codec Support:**
- `codec_opus` - High-Quality Audio Codec
- `codec_ulaw` - Standard Audio Codec
- `codec_alaw` - International Audio Codec

**Applications:**
- `app_voicemail` - Voicemail System
- `app_confbridge` - Conference Bridging
- `app_sms` - SMS/Messaging Support
- `app_dial` - Call Routing
- `app_playback` - Audio File Playback

### Compilation And Installation

```bash
# Compile Asterisk (Use All Available CPU Cores)
sudo make -j$(nproc)

# Install Asterisk System Files
sudo make install

# Install Sample Configuration Files
sudo make samples

# Install Asterisk As System Service
sudo make config

# Update System Library Cache
sudo ldconfig

# Create Asterisk User And Set Permissions
sudo groupadd asterisk
sudo useradd -r -d /var/lib/asterisk -g asterisk asterisk
sudo usermod -aG audio,dialout asterisk
sudo chown -R asterisk:asterisk /etc/asterisk
sudo chown -R asterisk:asterisk /var/{lib,log,spool}/asterisk
sudo chown -R asterisk:asterisk /usr/lib/asterisk
```

---

## 🎯 i8o8i Communication System Configuration

### PJSIP Endpoint Configuration

Create `/etc/asterisk/pjsip.conf`:

```ini
[global]
type=global
endpoint_identifier_order=ip,username,anonymous

[transport-udp]
type=transport
protocol=udp
bind=0.0.0.0

[transport-tls]
type=transport
protocol=tls
bind=0.0.0.0
cert_file=/etc/asterisk/keys/asterisk.crt
priv_key_file=/etc/asterisk/keys/asterisk.key
method=tlsv1_2

; i8o8i AGENT ALPHA CONFIGURATION
[10765432]
type=endpoint
context=i8o8i_agents
disallow=all
allow=ulaw,alaw,opus,g722
auth=10765432-auth
aors=10765432
send_rpid=yes
trust_id_outbound=yes
direct_media=no
allow_subscribe=yes
message_context=i8o8i_secure_msgs
outbound_auth=10765432-auth
callerid="i8o8i Agent Alpha" <10765432>
device_state_busy_at=1
user_eq_phone=yes
rtp_symmetric=yes
rewrite_contact=yes
force_rport=yes
media_encryption=sdes
media_encryption_optimistic=yes

[10765432-auth]
type=auth
auth_type=userpass
username=10765432
password=i8o8i_Alpha_Secure_2025!

[10765432]
type=aor
max_contacts=3
qualify_frequency=30
remove_existing=yes

; i8o8i AGENT BETA CONFIGURATION
[24567890]
type=endpoint
context=i8o8i_agents
disallow=all
allow=ulaw,alaw,opus,g722
auth=24567890-auth
aors=24567890
send_rpid=yes
trust_id_outbound=yes
direct_media=no
allow_subscribe=yes
message_context=i8o8i_secure_msgs
outbound_auth=24567890-auth
callerid="i8o8i Agent Beta" <24567890>
device_state_busy_at=1
user_eq_phone=yes
rtp_symmetric=yes
rewrite_contact=yes
force_rport=yes
media_encryption=sdes
media_encryption_optimistic=yes

[24567890-auth]
type=auth
auth_type=userpass
username=24567890
password=i8o8i_Beta_Secure_2025!

[24567890]
type=aor
max_contacts=3
qualify_frequency=30
remove_existing=yes

; i8o8i COMMAND CENTER CONFIGURATION
[99887766]
type=endpoint
context=i8o8i_command_center
disallow=all
allow=ulaw,alaw,opus,g722
auth=99887766-auth
aors=99887766
send_rpid=yes
trust_id_outbound=yes
direct_media=no
allow_subscribe=yes
message_context=i8o8i_secure_msgs
outbound_auth=99887766-auth
callerid="i8o8i Command Center" <99887766>
device_state_busy_at=2
user_eq_phone=yes
rtp_symmetric=yes
rewrite_contact=yes
force_rport=yes
media_encryption=sdes
media_encryption_optimistic=yes

[99887766-auth]
type=auth
auth_type=userpass
username=99887766
password=i8o8i_Command_Secure_2025!

[99887766]
type=aor
max_contacts=5
qualify_frequency=30
remove_existing=yes
```

### Dialplan Configuration For i8o8i System

Create `/etc/asterisk/extensions.conf`:

```ini
[general]
static=yes
writeprotect=no
clearglobalvars=no

[globals]
; i8o8i System Global Variables
i8o8i_EMERGENCY_PIN=4721
i8o8i_VOICEMAIL_PIN=5309
i8o8i_SYSTEM_VERSION=2.1.0

[i8o8i_agents]
; Standard Agent-To-Agent Communication
exten => _10XXXXXX,1,NoOp(i8o8i Agent Call From ${CALLERID(name)} To ${EXTEN})
 same => n,Answer()
 same => n,Wait(0.3)
 same => n,Playback(custom/i8o8i-agent-connecting)
 same => n,Set(CDR(userfield)=i8o8i-AgentCall)
 same => n,Dial(PJSIP/${EXTEN},45,rtT)
 same => n,GotoIf($["${DIALSTATUS}" = "BUSY"]?busy:voicemail)
 same => n(voicemail),Voicemail(${EXTEN}@i8o8i_agents,u)
 same => n,Hangup()
 same => n(busy),Playback(custom/i8o8i-agent-busy)
 same => n,Voicemail(${EXTEN}@i8o8i_agents,b)
 same => n,Hangup()

exten => _24XXXXXX,1,NoOp(i8o8i Agent Call From ${CALLERID(name)} To ${EXTEN})
 same => n,Answer()
 same => n,Wait(0.3)
 same => n,Playback(custom/i8o8i-agent-connecting)
 same => n,Set(CDR(userfield)=i8o8i-AgentCall)
 same => n,Dial(PJSIP/${EXTEN},45,rtT)
 same => n,GotoIf($["${DIALSTATUS}" = "BUSY"]?busy:voicemail)
 same => n(voicemail),Voicemail(${EXTEN}@i8o8i_agents,u)
 same => n,Hangup()
 same => n(busy),Playback(custom/i8o8i-agent-busy)
 same => n,Voicemail(${EXTEN}@i8o8i_agents,b)
 same => n,Hangup()

; Command Center Access
exten => _99XXXXXX,1,NoOp(i8o8i Command Center Call From ${CALLERID(name)})
 same => n,Answer()
 same => n,Wait(0.3)
 same => n,Playback(custom/i8o8i-command-connecting)
 same => n,Set(CDR(userfield)=i8o8i-CommandCall)
 same => n,Dial(PJSIP/${EXTEN},60,rtT)
 same => n,Voicemail(${EXTEN}@i8o8i_command,u)
 same => n,Hangup()

; Secure Conference Room With PIN Authentication
exten => 80085000,1,NoOp(i8o8i Secure Conference Access From ${CALLERID(name)})
 same => n,Answer()
 same => n,Wait(0.5)
 same => n,Playback(custom/i8o8i-conf-welcome)
 same => n,Authenticate(${i8o8i_EMERGENCY_PIN})
 same => n,Set(CDR(userfield)=i8o8i-SecureConf)
 same => n,Playback(custom/i8o8i-conf-authenticated)
 same => n,ConfBridge(i8o8i_secure_mission,i8o8i_bridge,i8o8i_user)
 same => n,Hangup()

; Emergency Conference (No Authentication Required)
exten => 80086000,1,NoOp(i8o8i Emergency Conference From ${CALLERID(name)})
 same => n,Answer()
 same => n,Wait(0.5)
 same => n,Playback(custom/i8o8i-emergency-conf)
 same => n,Set(CDR(userfield)=i8o8i-EmergencyConf)
 same => n,ConfBridge(i8o8i_emergency,i8o8i_bridge,i8o8i_user)
 same => n,Hangup()

; Voicemail Access System
exten => 82000000,1,NoOp(i8o8i Voicemail Access From ${CALLERID(name)})
 same => n,Answer()
 same => n,Wait(0.3)
 same => n,Playback(custom/i8o8i-voicemail-welcome)
 same => n,Authenticate(${i8o8i_VOICEMAIL_PIN})
 same => n,Set(CDR(userfield)=i8o8i-VoicemailAccess)
 same => n,VoiceMailMain(@i8o8i_agents)
 same => n,Hangup()

; Self-Destructing Mission Messages
exten => 86000000,1,NoOp(i8o8i Mission Message From ${CALLERID(name)})
 same => n,Answer()
 same => n,Wait(0.5)
 same => n,Playback(custom/i8o8i-mission-record)
 same => n,Set(MISSION_FILE=/tmp/i8o8i-mission-${CALLERID(num)}-${EPOCH})
 same => n,Record(${MISSION_FILE}.wav,5,45,k)
 same => n,Playback(custom/i8o8i-mission-target)
 same => n,Read(TARGET_AGENT,custom/i8o8i-enter-agent-id,8,,3,10)
 same => n,Set(CDR(userfield)=i8o8i-MissionMsg-${TARGET_AGENT})
 same => n,System(echo "${EPOCH}: i8o8i Agent ${CALLERID(num)} Sent Mission Message To ${TARGET_AGENT}" >> /var/log/asterisk/i8o8i_mission_log)
 same => n,Dial(PJSIP/${TARGET_AGENT},10)
 same => n,GotoIf($["${DIALSTATUS}" = "ANSWER"]?deliver:cleanup)
 same => n(deliver),Playback(custom/i8o8i-mission-incoming)
 same => n,Playback(${MISSION_FILE})
 same => n,Playback(custom/i8o8i-mission-destruct)
 same => n(cleanup),System(rm -f ${MISSION_FILE}.wav)
 same => n,Hangup()

[i8o8i_command_center]
; Command Center Can Access All Agent Functions
include => i8o8i_agents

; Command Center Group Alert Function
exten => 88000000,1,NoOp(i8o8i Group Alert From Command Center)
 same => n,Answer()
 same => n,Wait(0.5)
 same => n,Playback(custom/i8o8i-group-alert)
 same => n,Set(CDR(userfield)=i8o8i-GroupAlert)
 same => n,Page(PJSIP/10765432&PJSIP/24567890,i,180)
 same => n,Hangup()

; Command Center Mass Notification
exten => 88000001,1,NoOp(i8o8i Mass Notification From Command Center)
 same => n,Answer()
 same => n,Wait(0.5)
 same => n,Playback(custom/i8o8i-mass-notification)
 same => n,Record(/tmp/i8o8i-notification-${EPOCH}.wav,3,120)
 same => n,Set(NOTIFICATION_FILE=/tmp/i8o8i-notification-${EPOCH}.wav)
 same => n,System(echo "${EPOCH}: i8o8i Command Center Mass Notification" >> /var/log/asterisk/i8o8i_notifications_log)
 same => n,Originate(PJSIP/10765432,app,Playback,${NOTIFICATION_FILE})
 same => n,Originate(PJSIP/24567890,app,Playback,${NOTIFICATION_FILE})
 same => n,Wait(10)
 same => n,System(rm -f ${NOTIFICATION_FILE})
 same => n,Hangup()

[i8o8i_secure_msgs]
; Secure Messaging Context For All i8o8i Agents
exten => _10XXXXXX,1,NoOp(i8o8i Secure Message From ${MESSAGE(from)} To ${EXTEN})
 same => n,Set(CDR(userfield)=i8o8i-SecureMsg)
 same => n,Set(MESSAGE_LOG=/var/log/asterisk/i8o8i_secure_messages.log)
 same => n,System(echo "${EPOCH}: i8o8i SECURE MSG: ${MESSAGE(from)} -> ${EXTEN}: ${MESSAGE(body)}" >> ${MESSAGE_LOG})
 same => n,MessageSend(pjsip:${EXTEN},${MESSAGE(from)},${MESSAGE(body)})
 same => n,Hangup()

exten => _24XXXXXX,1,NoOp(i8o8i Secure Message From ${MESSAGE(from)} To ${EXTEN})
 same => n,Set(CDR(userfield)=i8o8i-SecureMsg)
 same => n,Set(MESSAGE_LOG=/var/log/asterisk/i8o8i_secure_messages.log)
 same => n,System(echo "${EPOCH}: i8o8i SECURE MSG: ${MESSAGE(from)} -> ${EXTEN}: ${MESSAGE(body)}" >> ${MESSAGE_LOG})
 same => n,MessageSend(pjsip:${EXTEN},${MESSAGE(from)},${MESSAGE(body)})
 same => n,Hangup()

exten => _99XXXXXX,1,NoOp(i8o8i Command Message From ${MESSAGE(from)} To ${EXTEN})
 same => n,Set(CDR(userfield)=i8o8i-CommandMsg)
 same => n,Set(MESSAGE_LOG=/var/log/asterisk/i8o8i_command_messages.log)
 same => n,System(echo "${EPOCH}: i8o8i COMMAND MSG: ${MESSAGE(from)} -> ${EXTEN}: ${MESSAGE(body)}" >> ${MESSAGE_LOG})
 same => n,MessageSend(pjsip:${EXTEN},${MESSAGE(from)},${MESSAGE(body)})
 same => n,Hangup()

; Broadcast Message To All i8o8i Agents
exten => 88000000,1,NoOp(i8o8i Broadcast Message From ${MESSAGE(from)})
 same => n,Set(CDR(userfield)=i8o8i-Broadcast)
 same => n,Set(BROADCAST_LOG=/var/log/asterisk/i8o8i_broadcast_messages.log)
 same => n,System(echo "${EPOCH}: i8o8i BROADCAST: ${MESSAGE(from)} -> ALL AGENTS: ${MESSAGE(body)}" >> ${BROADCAST_LOG})
 same => n,MessageSend(pjsip:10765432,${MESSAGE(from)},${MESSAGE(body)})
 same => n,MessageSend(pjsip:24567890,${MESSAGE(from)},${MESSAGE(body)})
 same => n,MessageSend(pjsip:99887766,${MESSAGE(from)},${MESSAGE(body)})
 same => n,Hangup()
```

### Voicemail Configuration For i8o8i

Create `/etc/asterisk/voicemail.conf`:

```ini
[general]
format=wav49|wav|gsm
maxmsg=200
maxsecs=300
minsecs=2
maxgreet=120
skipms=3000
maxlogins=5
review=yes
saycid=yes
sendvoicemail=yes
forcename=yes
forcegreetings=yes
hidefromdir=no
operator=yes
envelope=yes
sayduration=yes
saydurationm=2
nextaftercmd=yes
externnotify=/usr/local/bin/i8o8i_voicemail_notify.sh
externpass=/usr/local/bin/i8o8i_password_check.sh

[i8o8i_agents]
10765432 => 1234,i8o8i Agent Alpha,alpha@i8o8i.com
24567890 => 3456,i8o8i Agent Beta,beta@i8o8i.com

[i8o8i_command]
99887766 => 9999,i8o8i Command Center,command@i8o8i.com
```

### Conference Bridge Configuration

Create `/etc/asterisk/confbridge.conf`:

```ini
[general]

[i8o8i_bridge]
type=bridge
max_members=20
record_conference=yes
record_file=/var/spool/asterisk/monitor/i8o8i-conf-${CONFBRIDGE_NAME}-${UNIQUEID}
video_mode=follow_talker
sound_join=custom/i8o8i-conf-join
sound_leave=custom/i8o8i-conf-leave
sound_has_joined=custom/i8o8i-conf-user-joined
sound_has_left=custom/i8o8i-conf-user-left
sound_kicked=custom/i8o8i-conf-kicked
sound_muted=custom/i8o8i-conf-muted
sound_unmuted=custom/i8o8i-conf-unmuted
sound_only_person=custom/i8o8i-conf-only-person
sound_get_pin=custom/i8o8i-conf-get-pin
sound_invalid_pin=custom/i8o8i-conf-invalid-pin
sound_locked=custom/i8o8i-conf-locked

[i8o8i_user]
type=user
announce_join_leave=yes
music_on_hold_when_empty=yes
music_on_hold_class=default
announce_user_count=yes
announce_user_count_all=yes
dsp_drop_silence=yes
dsp_talking_threshold=512
dsp_silence_threshold=256
talk_detection_events=yes
denoise=yes
```

### RTP Configuration

Create `/etc/asterisk/rtp.conf`:

```ini
[general]
rtpstart=10000
rtpend=20000
icesupport=yes
stunaddr=stun.i8o8i.com:3478
turnaddr=turn.i8o8i.com:3478
turnusername=i8o8i_rtp_user
turnpassword=i8o8i_rtp_secure_2025!
```

### Messaging Configuration

Create `/etc/asterisk/messaging.conf`:

```ini
[general]
disable_system_mi=no

[pjsip]
accept=yes
default_from=i8o8i-system@localhost
```

---

## 🔒 Security Hardening And Bug Fixes

### Asterisk Log Rotation Fix

Create `/etc/logrotate.d/asterisk`:

```bash
/var/log/asterisk/messages.log
/var/log/asterisk/i8o8i_secure_messages.log
/var/log/asterisk/i8o8i_command_messages.log
/var/log/asterisk/i8o8i_broadcast_messages.log
/var/log/asterisk/i8o8i_mission_log
/var/log/asterisk/i8o8i_notifications_log
/var/log/asterisk/full
/var/log/asterisk/security
{
    daily
    missingok
    rotate 30
    compress
    delaycompress
    notifempty
    create 0640 asterisk asterisk
    sharedscripts
    postrotate
        /bin/systemctl reload asterisk > /dev/null 2>/dev/null || true
    endscript
}
```

### Set Proper Permissions And Ownership

```bash
# Set Asterisk Log Directory Permissions
sudo chown -R asterisk:asterisk /var/log/asterisk/
sudo chmod -R 750 /var/log/asterisk/
sudo chmod 640 /var/log/asterisk/*.log

# Create i8o8i Specific Log Files
sudo touch /var/log/asterisk/i8o8i_secure_messages.log
sudo touch /var/log/asterisk/i8o8i_command_messages.log
sudo touch /var/log/asterisk/i8o8i_broadcast_messages.log
sudo touch /var/log/asterisk/i8o8i_mission_log
sudo touch /var/log/asterisk/i8o8i_notifications_log

sudo chown asterisk:asterisk /var/log/asterisk/i8o8i_*
sudo chmod 640 /var/log/asterisk/i8o8i_*
```

### Test Log Rotation

```bash
# Manually Test Log Rotation
sudo logrotate -f /etc/logrotate.d/asterisk

# Verify Rotated Files Are Created
ls -la /var/log/asterisk/*.gz
```

### Firewall Configuration For i8o8i System

```bash
# Configure UFW For i8o8i Security
sudo ufw --force reset
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Allow SSH (Change Port As Needed)
sudo ufw allow 22/tcp

# Allow i8o8i SIP Ports
sudo ufw allow 5060/udp comment 'i8o8i SIP UDP'
sudo ufw allow 5061/tcp comment 'i8o8i SIP TLS'

# Allow i8o8i RTP Media Ports
sudo ufw allow 10000:20000/udp comment 'i8o8i RTP Media'

# Enable Firewall
sudo ufw --force enable

# Verify Firewall Status
sudo ufw status numbered
```

### Fail2Ban Configuration For Enhanced Security

```bash
# Install Fail2Ban
sudo apt install -y fail2ban

# Create i8o8i Specific Fail2Ban Configuration
sudo tee /etc/fail2ban/jail.d/i8o8i-asterisk.conf << 'EOF'
[asterisk-iptables]
enabled = true
filter = asterisk
action = iptables-allports[name=ASTERISK, protocol=all]
logpath = /var/log/asterisk/security
maxretry = 3
bantime = 86400
findtime = 600

[i8o8i-pjsip]
enabled = true
port = 5060,5061
protocol = udp
filter = i8o8i-pjsip
logpath = /var/log/asterisk/full
maxretry = 5
bantime = 3600
findtime = 300
action = iptables-multiport[name=i8o8i-pjsip, port="5060,5061", protocol=udp]
EOF
```

Create Fail2Ban Filter `/etc/fail2ban/filter.d/i8o8i-pjsip.conf`:

```ini
[Definition]
failregex = ^.*\[.*\] NOTICE.* .*: Registration from '.*' failed for '<HOST>:.*' - Wrong password
            ^.*\[.*\] NOTICE.* .*: Registration from '.*' failed for '<HOST>:.*' - No matching peer found
            ^.*\[.*\] NOTICE.* .*: Registration from '.*' failed for '<HOST>:.*' - Username/auth name mismatch
            ^.*\[.*\] NOTICE.* .*: Registration from '.*' failed for '<HOST>:.*' - Device does not match ACL
            ^.*\[.*\] NOTICE.* .*: Registration from '.*' failed for '<HOST>:.*' - Not a local domain

ignoreregex =
```

```bash
# Restart Fail2Ban Service
sudo systemctl restart fail2ban
sudo systemctl enable fail2ban

# Check Fail2Ban Status
sudo fail2ban-client status
```

### SSL/TLS Certificate Generation For Secure Communications

```bash
# Create SSL Directory
sudo mkdir -p /etc/asterisk/keys

# Generate Private Key
sudo openssl genrsa -out /etc/asterisk/keys/asterisk.key 2048

# Generate Certificate Signing Request
sudo openssl req -new -key /etc/asterisk/keys/asterisk.key -out /etc/asterisk/keys/asterisk.csr -subj "/C=IN/ST=UP/L=YourCity/O=i8o8i Technologies/OU=Security Division/CN=i8o8i.com"

# Generate Self-Signed Certificate (For Internal Use)
sudo openssl x509 -req -days 365 -in /etc/asterisk/keys/asterisk.csr -signkey /etc/asterisk/keys/asterisk.key -out /etc/asterisk/keys/asterisk.crt

# Set Proper Permissions
sudo chown asterisk:asterisk /etc/asterisk/keys/*
sudo chmod 600 /etc/asterisk/keys/asterisk.key
sudo chmod 644 /etc/asterisk/keys/asterisk.crt
```

---

## 🛠️ System Maintenance And Troubleshooting

### Asterisk Service Management

```bash
# Start i8o8i Asterisk System
sudo systemctl start asterisk

# Stop i8o8i Asterisk System
sudo systemctl stop asterisk

# Restart i8o8i Asterisk System
sudo systemctl restart asterisk

# Enable Automatic Startup
sudo systemctl enable asterisk

# Check Service Status
sudo systemctl status asterisk

# View Service Logs
sudo journalctl -u asterisk -f
```

### i8o8i System CLI Management

```bash
# Access Asterisk CLI With Verbose Output
sudo asterisk -rvvv

# Within CLI - Common i8o8i Commands:
# pjsip list endpoints
# pjsip show registrations
# core show channels
# confbridge list
# voicemail show users
# dialplan show
# module show
# core reload
```

### Monitoring And Diagnostics

```bash
# Monitor Real-Time i8o8i Logs
sudo tail -f /var/log/asterisk/i8o8i_secure_messages.log
sudo tail -f /var/log/asterisk/i8o8i_mission_log
sudo tail -f /var/log/asterisk/full

# Check i8o8i System Resources
sudo asterisk -rx "core show uptime"
sudo asterisk -rx "core show calls"
sudo asterisk -rx "core show channels"

# Network Connectivity Tests
ping -c 4 your-i8o8i-server-ip
nmap -p 5060,5061 your-i8o8i-server-ip
```

### Backup And Recovery Procedures

```bash
# Create i8o8i System Backup
sudo mkdir -p /backup/i8o8i/$(date +%Y%m%d)
sudo cp -r /etc/asterisk/ /backup/i8o8i/$(date +%Y%m%d)/
sudo cp -r /var/lib/asterisk/ /backup/i8o8i/$(date +%Y%m%d)/
sudo cp -r /var/log/asterisk/i8o8i_* /backup/i8o8i/$(date +%Y%m%d)/

# Create Compressed Archive
sudo tar -czf /backup/i8o8i-backup-$(date +%Y%m%d-%H%M%S).tar.gz -C /backup/i8o8i/$(date +%Y%m%d) .

# Automated Backup Script (Add To Crontab)
echo '0 2 * * * root /usr/local/bin/i8o8i_backup.sh' | sudo tee -a /etc/crontab
```

---

## 📱 i8o8i Client Configuration Reference

### SIP Client Settings For i8o8i Agents

**Agent Alpha Configuration:**
- **SIP Address**: 10765432@your-i8o8i-server-ip
- **Password**: i8o8i_Alpha_Secure_2025!
- **Transport**: TLS (Preferred) / UDP
- **Proxy**: your-i8o8i-server-ip:5061 (TLS) or :5060 (UDP)

**Agent Beta Configuration:**
- **SIP Address**: 24567890@your-i8o8i-server-ip
- **Password**: i8o8i_Beta_Secure_2025!
- **Transport**: TLS (Preferred) / UDP
- **Proxy**: your-i8o8i-server-ip:5061 (TLS) or :5060 (UDP)

**Command Center Configuration:**
- **SIP Address**: 99887766@your-i8o8i-server-ip
- **Password**: i8o8i_Command_Secure_2025!
- **Transport**: TLS (Preferred) / UDP
- **Proxy**: your-i8o8i-server-ip:5061 (TLS) or :5060 (UDP)

### i8o8i System Speed Dial Reference

| Function              | Extension  | Description                          |
|-----------------------|------------|--------------------------------------|
| Agent Alpha          | `10765432` | Primary Field Agent                  |
| Agent Beta           | `24567890` | Secondary Field Agent                |
| Command Center       | `99887766` | Control And Coordination             |
| Secure Conference    | `80085000` | PIN-Protected Meeting (PIN: 4721)    |
| Emergency Conference | `80086000` | No-PIN Emergency Meeting             |
| Voicemail Access     | `82000000` | System Voicemail (PIN: 5309)         |
| Mission Messages     | `86000000` | Self-Destructing Messages            |
| Group Alert          | `88000000` | Broadcast To All Agents              |
| Mass Notification    | `88000001` | Command Center Announcements         |

---

## 🔍 Troubleshooting Common Issues

### Registration Failures
```bash
# Check PJSIP Endpoint Status
sudo asterisk -rx "pjsip show endpoints"
sudo asterisk -rx "pjsip show registrations"

# Verify Network Connectivity
sudo asterisk -rx "pjsip set logger on"
```

### Audio Problems
```bash
# Check RTP Configuration
sudo asterisk -rx "rtp show settings"

# Verify Codec Negotiation
sudo asterisk -rx "core show codecs"
```

### Message Delivery Issues
```bash
# Check Message Context
sudo asterisk -rx "dialplan show i8o8i_secure_msgs"

# Verify Messaging Module
sudo asterisk -rx "module show like messaging"
```

---

**🔐 This i8o8i Configuration Guide Is Classified As Internal Use Only**  
**📄 Document Version: 2.1.0 | Last Updated: October 6, 2025**  
**🏢 © 2025 i8o8i Technologies & Durgaai Solutions**