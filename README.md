# 🛡️ CYBERSECURITY HOME LAB  
### ⚔️ Offensive Security Practice Environment  

---

## 🚀 PROJECT OVERVIEW

This repository documents the complete setup of my personal cybersecurity home lab, built to simulate real-world attack scenarios inside a safe and isolated virtual environment.

This lab was designed to gain hands-on experience in:

- Reconnaissance  
- Vulnerability Scanning  
- Exploitation  
- Reverse Shell Access  
- Basic Post-Exploitation  

All testing was performed in a fully isolated internal virtual network.

---

## 🏗️ LAB ARCHITECTURE

    ┌────────────────────────────┐
    │      Host Machine          │
    │        (Windows)           │
    └──────────────┬─────────────┘
                   ↓
    ┌────────────────────────────┐
    │     Oracle VirtualBox      │
    └──────────────┬─────────────┘
                   ↓
        ┌───────────────────────┐
        │   Kali Linux          │
        │   (Attacker Machine)  │
        └───────────┬───────────┘
                    │ Internal Network
        ┌───────────┴───────────┐
        │  Metasploitable 2     │
        │  (Target Machine)     │
        └───────────────────────┘

Both virtual machines were configured on the same Internal Network to ensure safe and completely isolated communication.

---

## 🛠️ TOOLS & TECHNOLOGIES USED

- Oracle VirtualBox  
- Kali Linux  & Windows Machines 
- Metasploitable 2  
- Nmap  
- Metasploit Framework  
- Linux Command Line  
- Basic Networking Concepts  

---

## ⚙️ ENVIRONMENT SETUP

### Step 1: Virtualization Setup

- Installed Windows ISO file into the Oracle VirtualBox  
- Created Internal Network  
- Configured both VMs on same network
- (Dont forget to take the snapshots of the versions!)

  
  <img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/768ce734-4dee-48d9-9043-0bc24c6c59a9" />



---

### Step 2: Attacker Machine (Kali Linux)

Verified IP address configuration:

    ip a


    
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/bd7c8bb8-9c08-454e-9841-01828119221b" />


---

### Step 3: Target Machine (Metasploitable 2)

Verified connectivity between attacker and target:

    ping <target-ip>


  <img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/e3bb99fa-4681-4c09-b7e9-cbc04909c0b3" />



---

## 🔎 RECONNAISSANCE PHASE

Performed TCP SYN scan with service version detection:

    nmap -A <target-ip> -Pn


<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/57c2343d-ba8c-4cb0-b5ab-f962887c9207" />



Identified:

- Open ports  
- Running services  
- Service versions  
- Potential vulnerabilities   

---

## 💥 EXPLOITATION PHASE

Used Metasploit Framework to exploit discovered vulnerabilities.


<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/ba5b49ca-724a-4577-8d92-093c9a7ae980" />



Workflow:

1. Launch Metasploit  
2. Search exploit module  
3. Set RHOST  
4. Set LHOST  
5. Select payload

   
  <img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/11e60c9b-53e3-4e56-81c5-1312923fe985" />


7. Execute exploit  
8. Gain reverse shell  

Starting up on the MSFCONSOLE for payload


 <img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/3c3a08e0-3ee6-4f5d-89c9-8ff544cc0eea" />


 Setting Up Metasploit Console

 
 <img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/83a37ac8-1f3a-4b1e-9499-308a226a954d" />


 <img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/3bf79924-1b55-4dde-9bb6-a00aa2294620" />



Finding the payload (Resume.pdf.exe) which we got from the attacker! 


<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/77e2b7c7-329a-4715-8d6a-1ab67c28b29b" />


Trying the input on the Metasploit Console using commands such as ipconfig, net user, net local group etc.




---

## 🖥️ REVERSE SHELL ACCESS

Successfully gained remote shell access to the target machine and performed basic enumeration.


<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/2c59c97f-d24a-4ebf-9863-a2830c54e352" />


<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/ff3d2618-8827-438e-9509-fdd7beb23147" />


---

## 🧠 KEY CONCEPTS STRENGTHENED

### Networking
- Internal vs NAT networking  
- IP addressing  
- Port scanning methodology  
- Service enumeration  

### Offensive Security
- Vulnerability discovery  
- Exploit selection  
- Payload configuration  
- Reverse shell execution  
- Basic post-exploitation techniques  

### Troubleshooting
- Network adapter misconfiguration  
- Incorrect LHOST configuration  
- Payload connection failures  
- VM communication debugging  

---

## 🚧 CHALLENGES FACED

- Initial internal network setup errors  
- Reverse shell not connecting due to incorrect IP configuration  
- Understanding Nmap output properly  
- Debugging VM communication  

These issues significantly improved my real-world troubleshooting skills.

---

## 🚀 FUTURE ENHANCEMENTS

- Active Directory Lab Environment  
- SIEM Implementation (Splunk)  
- IDS/IPS Deployment (Snort / Suricata)  
- Automated scanning scripts  
- Blue Team monitoring scenarios  

---

## 📈 PROJECT OUTCOME

Successfully built a fully functional cybersecurity home lab capable of simulating real-world penetration testing scenarios inside a controlled environment.

This project strengthened my understanding of:

- Networking fundamentals  
- Attack lifecycle methodology  
- Exploitation workflow  
- Hands-on penetration testing practices  

---

## ⚠️ DISCLAIMER

This lab was built strictly for educational purposes.  
All activities were performed in an isolated virtual environment.  
No real-world systems were targeted.

---
