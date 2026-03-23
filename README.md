# Operation Hidden Door: Incident Response & Network Recovery

## 📌 Project Overview
This project documents a successful forensic investigation and network recovery mission within a compromised Linux environment. The goal was to identify a hidden service while navigating intentional network sabotage designed to prevent data egress.

## 🛠️ Technical Challenges & Solutions

### 1. Service Enumeration (The Hidden Door)
* **Challenge:** Standard Nmap scans and Curl requests to port `40825` were rejected or returned `SSL_ERROR_SYSCALL`.
* **Solution:** Performed a raw Netcat connection (`nc -v localhost 40825`), identifying the target as a **Silent TCP Service** that only accepts specific, non-standard triggers.

### 2. DNS Blockade & Sabotage
* **Challenge:** The adversary dropped all outgoing traffic on **Port 53**, causing `SERVFAIL` and `Temporary failure in name resolution` errors.
* **Solution:** Bypassed the blockade by using a hardcoded, verified public IP (**142.250.190.46**) to confirm external connectivity.

### 3. Network Restoration
* **Challenge:** A corrupted VirtualBox VGA unit and malicious `iptables` rules prevented system access and GitHub synchronization (Port 443).
* **Solution:** * Recovered the VM by discarding saved states and adjusting the graphics controller.
    * Flushed malicious firewall rules using `sudo iptables -F`.
    * Restored DNS by manually configuring `/etc/resolv.conf` with Google's nameservers (`8.8.8.8`).

## 📁 Artifacts
* **[protocol_audit.txt](./protocol_audit.txt)**: Contains the final forensic evidence, including the bypass IP and service header identification.

## 🚀 Skills Demonstrated
* **Linux Systems Administration**: `/etc/hosts` and `/etc/resolv.conf` configuration.
* **Network Security**: Firewall management with `iptables` and port enumeration.
* **Troubleshooting**: VirtualBox environment recovery and Git version control.
