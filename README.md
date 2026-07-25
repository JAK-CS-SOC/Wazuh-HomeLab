# Wazuh Home Lab 🔐

## 🔍 What is Wazuh?

Wazuh is an open-source security platform designed for threat detection, monitoring, and incident response. It collects and analyzes logs from systems, applications, and network devices to identify suspicious activities and potential security threats.

Wazuh provides key capabilities such as:
- Log analysis
- Intrusion detection
- File Integrity Monitoring (FIM)
- Vulnerability detection
- Security event correlation

---

## 🎯 Project Focus

This project focuses on simulating and detecting a **Brute Force attack** using Wazuh.

The attack is performed using **Hydra** from a Kali Linux machine, targeting an SSH service. The goal is to generate repeated failed login attempts and observe how Wazuh detects and alerts on this activity.

---

## 🌐 Lab Environment

- **Wazuh Server (Dashboard):** 192.168.64.3  
- **Wazuh Client (Host/Target):** 192.168.64.4
- **Target User Account:** `labtest`  
- **Adversary Machine:** Kali Linux (Hydra)  
- **Target Service:** SSH  

---

## ⚔️ Attack Overview

A brute force attack is a technique where an attacker attempts to gain unauthorized access by trying multiple username and password combinations.

In this lab:
- Hydra is used to automate login attempts
- The SSH service logs authentication failures
- Wazuh monitors these logs and detects suspicious behavior
- Email alerts are configured to notify when suspicious activity is detected

---

## 🧪 Lab Setup

1. Installed and configured Wazuh server on **192.168.64.3**
2. Installed Wazuh agent on **192.168.64.4**
3. Enabled SSH service on the target machine
4. Created a test user account: `labtest`

---

## ⚡ Attack Simulation





## 📌 Notes:

- `labtest` → target user account  
- `passwordlist.txt` → a **dummy collection of passwords used for testing purposes only**  
- The command performs repeated SSH login attempts against the target system
- hydra -l labtest -P passwordlist.txt 192.168.64.4 ssh

<img width="634" height="272" alt="Kalicmd" src="https://github.com/user-attachments/assets/f7d0263c-f115-47e3-bdd8-466a1512093b" />

## 📊 Detection & Results

- Multiple failed login attempts are generated on the target system
 <img width="1440" height="900" alt="Threathunting" src="https://github.com/user-attachments/assets/e9734e36-ca9b-4ee8-8409-0bd328500e56" />
 
- Wazuh collects and analyzes authentication logs.
- Logs show repeated login failures targeting the `labtest` account
  
  <img width="1440" height="900" alt="Alertlogs" src="https://github.com/user-attachments/assets/8e01b4f0-3760-4b88-a72a-f386e79db16b" />

  
- Alerts are triggered indicating possible brute force activity
  <img width="1440" height="900" alt="Inspectdetails" src="https://github.com/user-attachments/assets/2de86104-5f53-4c7c-baa1-4a79b6f55be0" />
  <img width="1440" height="900" alt="Inspectdetails2" src="https://github.com/user-attachments/assets/ad7c0f24-6813-4b99-bc97-b0fabf69dbc2" />

  ## 🧬 MITRE ATT&CK Mapping

* **T1110 – Brute Force**
* **T1110.001 - Password Guessing**



## ✅ Conclusion

This lab demonstrates how Wazuh can effectively detect brute force attacks by monitoring authentication logs and identifying suspicious patterns such as repeated failed login attempts.

The addition of email alerting enhances real-time monitoring by notifying administrators immediately when suspicious activity occurs.

Using Hydra allows simulation of real-world attack behavior in a controlled home lab environment, helping improve detection and analysis skills.

---
**Author:** [Akhil Koundinya Janga]
**Role:** SOC Analyst
