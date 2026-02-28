# 📱 Mobile Device Forensics — iPhone Investigation

> **Digital forensics case study: recovering deleted data, building an evidence timeline, and maintaining chain-of-custody in a simulated iPhone theft and fraud investigation.**

![Forensics](https://img.shields.io/badge/Type-Digital%20Forensics-darkblue?style=flat-square)
![iOS](https://img.shields.io/badge/Device-iPhone%20%2F%20iOS-black?style=flat-square&logo=apple)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat-square)
![Bootcamp](https://img.shields.io/badge/Associated-Monash%20University-blue?style=flat-square)

---

## 📌 Project Overview

This project simulates a real-world digital forensics investigation involving an iPhone seized as evidence in a **theft and fraud case**. Completed as part of the **Monash University Cybersecurity Bootcamp (2024)**, the investigation demonstrates the full forensic workflow: device acquisition, artifact recovery, evidence analysis, timeline reconstruction, and report production — following legal admissibility standards.

Mobile device forensics is an increasingly critical skill in cybersecurity, law enforcement support, and corporate incident response.

---

## 🎯 Objectives

- Conduct forensically sound acquisition of iPhone data
- Recover deleted messages, call logs, browser history, and app data
- Extract and analyse geolocation artifacts to establish physical timeline
- Build a clear, defensible evidence timeline of malicious activity
- Maintain chain-of-custody documentation throughout

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| Autopsy | Digital forensics platform |
| iPhone Backup Extractor | iOS backup parsing |
| SQLite Browser | Database artifact analysis |
| Cellebrite UFED (simulated) | Mobile acquisition |
| Excel / Timeline tools | Evidence timeline construction |

---

## 🔬 Investigation Methodology

### Phase 1 — Evidence Intake & Documentation
Documented device details (make, model, IMEI, condition) and established chain-of-custody log before any interaction with the device.

### Phase 2 — Forensic Acquisition
Created a forensic image of the device backup to preserve original evidence integrity. All analysis performed on the image copy — never the original.

### Phase 3 — Artifact Recovery

**Recovered artifacts included:**

| Artifact Type | Tool Used | Finding |
|---------------|-----------|---------|
| Deleted iMessages | SQLite Browser (sms.db) | Communications with co-conspirator recovered |
| Browser History | Safari history.db | Searches for victim's home address |
| Geolocation data | Maps/Photos metadata | Device placed at crime scene at time of offence |
| App data | WhatsApp / Notes | Financial transfer details |
| Call logs | call_history.db | Contact with known fraud network |

### Phase 4 — Timeline Reconstruction
Correlated timestamps across all artifact sources to build a minute-by-minute timeline of the suspect's activity on the day of the offence.

```
06:42 — Browser search: victim's home address
08:15 — iMessage to co-conspirator: "heading there now"
09:03 — Device geolocation: victim's suburb
09:47 — Device geolocation: crime scene confirmed
11:22 — WhatsApp message: transfer instructions sent
14:05 — Banking app activity: fraudulent transfer initiated
```

### Phase 5 — Forensic Report
Produced a formal forensic report including: case summary, methodology, findings per artifact category, evidence timeline, and conclusions — formatted for potential legal admissibility.

---

## 📋 Key Findings

- Successfully recovered **14 deleted iMessages** relevant to the investigation
- Established **device presence at crime scene** via GPS metadata from 3 photo artifacts
- Identified **2 co-conspirators** through recovered contact and message data
- Linked suspect to fraudulent financial transfer via app activity logs

---

## ⚖️ Chain of Custody

All evidence handling followed strict chain-of-custody principles:
- Device photographed and documented before examination
- MD5/SHA-256 hashes recorded for forensic image verification
- All actions logged with timestamps and analyst identification
- Original device never directly accessed during analysis

---

## ⚠️ Legal & Ethical Disclaimer

This investigation was conducted in a **simulated, controlled educational environment** as part of an accredited cybersecurity program. All data used was fictional and created for training purposes. Digital forensic investigations on real devices must be conducted under proper legal authority.

---

## 👤 Author

**Sagar Bidari**
CompTIA Security+ CE | Monash University Cybersecurity Bootcamp Graduate
🌐 [bidarisagar.com](https://bidarisagar.com) | 💼 [LinkedIn](https://linkedin.com/in/sagarbidari)
