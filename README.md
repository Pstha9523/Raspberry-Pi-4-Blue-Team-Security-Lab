# Raspberry-Pi-4-Blue-Team-Security-Lab
This project sets up a Raspberry Pi 4 Model B as a mini blue-team security lab. It is designed for learning network monitoring, host security, log analysis.

Hardware
•	Raspberry Pi 4 Model B
•	4 GB+ RAM recommended
•	254 GB microSD (SanDisk Ultra recommended)
•	USB-C power source (5 V, 3 A recommended; Dell dock 19.5 V cannot be used directly)
•	Monitor, keyboard, and mouse (optional, SSH can be used)
 
Operating System
•	Raspberry Pi OS (64-bit recommended)
•	Lite version recommended for minimal overhead
 
Setup Steps
1. Initial OS Setup
1.	Flash Raspberry Pi OS Lite (64-bit) to SD card using Raspberry Pi Imager.
2.	Boot the Pi, configure Wi-Fi, and change the default password.
3.	Update OS:
sudo apt update && sudo apt upgrade -y
2. Install Essential Tools
•	Network Monitoring & IDS:
sudo apt install suricata tcpdump iftop nmap -y
•	Host Security:
sudo apt install htop auditd fail2ban rkhunter -y
•	Logging & Analysis:
sudo apt install logwatch logrotate goaccess -y
•	Utilities:
sudo apt install git curl vim python3 python3-pip -y
 
4. Secure the Pi
•	Enable firewall and allow SSH:
sudo ufw allow ssh
sudo ufw enable
•	Check Fail2ban:
sudo systemctl status fail2ban
 
5. Monitor the System
Network Monitoring
•	Suricata logs:
sudo tail -f /var/log/suricata/fast.log
•	TCP/IP packet capture:
sudo tcpdump -i wlan0 -n
•	Bandwidth monitoring:
sudo iftop -i wlan0
•	Network scanning:
sudo nmap -sP 192.168.1.0/24
Host Monitoring
•	System processes:
htop
•	Audit login events:
sudo ausearch -m LOGIN
•	Check rootkits:
sudo rkhunter --check
Log Analysis
•	Summarize logs:
sudo logwatch --detail High --service All --range today
 
6. Monitor Storage
•	Check free space:
df -h
•	Real-time monitoring:
watch -n 2 df -h /
•	Monitor specific log folders:
watch -n 2 du -sh /var/log/suricata
watch -n 2 du -sh ~/cowrie/log
 
Recommended Workflow
1.	Run Suricata to monitor network traffic.
2.	Capture packets with tcpdump for analysis.
3.	Review logs with logwatch daily.
4.	Use htop and auditd to monitor system health.
5.	Optionally, run Cowrie honeypot to observe attack attempts.
6.	Monitor storage to ensure logs do not fill your SD card.
 
 
7️⃣ Automated Setup Script
This script will:
1.	Update the system
2.	Install all essential tools (network, host, logging, utilities)
3.	Enable firewall and configure Fail2ban
4.	Set up Suricata
Create the script
#!/bin/bash

# ------------------------------
# Raspberry Pi Blue-Team Setup
# ------------------------------

echo "Updating system..."
sudo apt update && sudo apt upgrade -y

echo "Installing network monitoring tools..."
sudo apt install suricata tcpdump iftop nmap -y

echo "Installing host security tools..."
sudo apt install htop auditd fail2ban rkhunter -y

echo "Installing logging & analysis tools..."
sudo apt install logwatch logrotate goaccess -y

echo "Installing utilities..."
sudo apt install git curl vim python3 python3-pip -y

# Firewall setup
echo "Configuring UFW firewall..."
sudo ufw allow ssh
sudo ufw enable

# Enable Fail2ban
echo "Starting Fail2ban..."
sudo systemctl enable fail2ban
sudo systemctl start fail2ban

# Enable Suricata
echo "Starting Suricata IDS..."
sudo systemctl enable suricata
sudo systemctl start suricata

echo "Setup complete!"
echo "Check Suricata logs: sudo tail -f /var/log/suricata/fast.log"

