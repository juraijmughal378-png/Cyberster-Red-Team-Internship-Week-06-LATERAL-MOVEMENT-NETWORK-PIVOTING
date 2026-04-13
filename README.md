# CYBERSTER – RED TEAM INTERNSHIP REPORT  
## WEEK 06: LATERAL MOVEMENT & NETWORK PIVOTING  

---

## 👨‍💻 Candidate Information

- Name: Juraij Sadaqat  
- Roll Number: CSI-B1-617  
- Internship Program: Cybersecurity Internship – Red Team Track  
- Organization: Cyberster  
- Week: 06  
- Submission Date: 13-04-2026  

---

## 🎯 Objective

The objective of this internship task was to simulate a real-world **penetration testing and red team engagement** in a controlled lab environment.  

The assessment focused on:

- Network reconnaissance and host discovery  
- Exploitation of vulnerable services  
- Gaining remote shell access  
- Privilege escalation to root/SYSTEM level  
- Credential dumping (SAM, LSA, NTLM hashes)  
- Password cracking using offline attacks  
- Network pivoting and lateral movement  

---

## 🛠 Tools & Technologies Used

- Nmap – Network scanning and service enumeration  
- Metasploit Framework – Exploitation and payload delivery  
- Meterpreter – Post-exploitation control shell  
- Impacket – SMB/WMI based execution  
- Evil-WinRM – Remote Windows access  
- xfreerdp – RDP testing and access validation  
- Proxychains – Traffic routing for pivoting  
- SOCKS Proxy – Internal network tunneling  
- Hashcat – Password cracking  
- John the Ripper – Offline hash analysis  

---

## 📌 TASK SUMMARY

---

## TASK 01: Initial Access & System Compromise

A vulnerable Linux-based system (Metasploitable2) was identified through network scanning. Exploitation was performed using known vulnerabilities in Samba services.

### Outcome:
- Remote shell access obtained  
- Root-level privileges achieved  
- Full system compromise confirmed  

📸 Evidence: See attached screenshots in report  

---

## TASK 02: Pivoting & Network Tunneling

A compromised system was used as a pivot point to access internal network resources. A SOCKS proxy was configured to forward traffic through the compromised host.

### Outcome:
- Internal network access achieved  
- Traffic successfully routed via proxy  
- HTTP traffic intercepted using Burp Suite  

📸 Evidence: See attached screenshots in report  

---

## TASK 03: Credential Dumping & Password Recovery

Post-exploitation techniques were used to extract sensitive credentials from compromised systems.

### Extracted Data:
- NTLM password hashes  
- SAM database credentials  
- LSA secrets  
- Stored configuration credentials  

Offline password cracking was performed using Hashcat and John the Ripper.

### Outcome:
- Credentials successfully extracted  
- Password cracking successfully demonstrated  
- Credential reuse concept validated  

📸 Evidence: See attached screenshots in report  

---

## TASK 04: Windows Exploitation & Hash Extraction

A Windows 7 machine was targeted and exploited using Metasploit Framework. SYSTEM-level access was achieved.

### Outcome:
- Full SYSTEM privileges obtained  
- Local user password hashes extracted  
- System enumeration completed  

📸 Evidence: See attached screenshots in report  

---

## 📊 FINAL RESULTS

- Full network compromise simulated successfully  
- Privilege escalation achieved on multiple systems  
- Credential harvesting completed  
- Pivoting and lateral movement demonstrated  
- Attack chain successfully executed end-to-end  

---

## 📁 EVIDENCE / REPORT FILE

📄 Full detailed report (Proof Document):

👉 [Download Full Report (PDF/DOCX)](https://github.com/juraijmughal378-png/Cyberster-Red-Team-Internship-Week-06-LATERAL-MOVEMENT-NETWORK-PIVOTING/blob/main/Juraij%2006.docx)

---

## 🧠 KEY LEARNINGS

- Real-world penetration testing methodology  
- Exploitation of vulnerable network services  
- Post-exploitation and credential extraction techniques  
- Importance of system hardening and patch management  
- Network segmentation and lateral movement risks  

---

## ⚠️ DISCLAIMER

This project was conducted strictly in a **controlled lab environment** for educational and cybersecurity training purposes only. No unauthorized systems were targeted.

---

## 🏁 CONCLUSION

This internship task demonstrates a complete **red team attack lifecycle**, starting from initial access and ending with full system compromise and credential extraction. It highlights critical security weaknesses in outdated systems and the importance of proper defensive measures.

---

## 🔥 STATUS: COMPLETED SUCCESSFULLY
