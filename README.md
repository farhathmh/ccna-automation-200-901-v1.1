# 🚀 CCNA Automation (200-901 DEVASC) — Complete Course Notes

> [!NOTE]
> **About This Repository**
> Structured, beginner-friendly study notes faithfully organized from the **CCNA Automation (200-901 CCNAAUTO) | Cisco DevNet Associate v1.1** course. Every note preserves the lecturer's exact simplicity, analogies, step-by-step labs, and exam tips — enriched with colorful Mermaid diagrams, quick-reference tables, and highlighted callouts.

---

## 🗺️ Course Roadmap & Exam Blueprint

```mermaid
flowchart LR
    ROOT["🎓 CCNA Automation (200-901 DEVASC)"]

    D0["📘 0.0 Course Overview (0.1)"]
    D1["💻 1.0 Software Dev & Design — 15% (1.1–1.7)"]
    D2["🔌 2.0 Understanding & Using APIs — 20% (2.1–2.5)"]
    D3["🏢 3.0 Cisco Platforms & Dev — 15% (3.1–3.4)"]
    D4["🛡️ 4.0 App Deployment & Security — 15% (Upcoming)"]
    D5["⚙️ 5.0 Infrastructure & Automation — 20% (Upcoming)"]
    D6["🌐 6.0 Network Fundamentals — 15% (Upcoming)"]

    ROOT --> D0
    ROOT --> D1
    ROOT --> D2
    ROOT --> D3
    ROOT -.-> D4
    ROOT -.-> D5
    ROOT -.-> D6

    style ROOT fill:#1e3a8a,stroke:#3b82f6,stroke-width:3px,color:#ffffff
    style D0 fill:#115e59,stroke:#14b8a6,stroke-width:2px,color:#ffffff
    style D1 fill:#065f46,stroke:#10b981,stroke-width:2px,color:#ffffff
    style D2 fill:#4c1d95,stroke:#8b5cf6,stroke-width:2px,color:#ffffff
    style D3 fill:#92400e,stroke:#f59e0b,stroke-width:2px,color:#ffffff
    style D4 fill:#334155,stroke:#94a3b8,stroke-width:2px,stroke-dasharray: 5 5,color:#e2e8f0
    style D5 fill:#334155,stroke:#94a3b8,stroke-width:2px,stroke-dasharray: 5 5,color:#e2e8f0
    style D6 fill:#334155,stroke:#94a3b8,stroke-width:2px,stroke-dasharray: 5 5,color:#e2e8f0
```

| Domain | Exam Weight | Sections Covered | Status |
| :--- | :---: | :---: | :---: |
| **0.0 Course Overview** | — | `0.1` (1 note) | 🟢 Complete |
| **1.0 Software Development and Design** | **15%** | `1.1`–`1.7` (18 notes) | 🟢 Complete |
| **2.0 Understanding and Using APIs** | **20%** | `2.1`–`2.5` (11 notes) | 🟢 Complete |
| **3.0 Cisco Platforms and Development** | **15%** | `3.1`–`3.4` (11 notes) | 🟢 Complete |
| **4.0 Application Deployment and Security** | **15%** | *Pending source material* | ⚪ Upcoming |
| **5.0 Infrastructure and Automation** | **20%** | *Pending source material* | ⚪ Upcoming |
| **6.0 Network Fundamentals** | **15%** | *Pending source material* | ⚪ Upcoming |

---

## 📘 0.0 Course Overview

- [0.1 Introduction](0.0%20Course%20Overview/0.1%20Introduction.md) — Why get DevNet certified, Cisco certification pyramid, all 6 exam domains, and lab tools.

---

## 💻 1.0 Software Development and Design (15%)

### 1.1 Data Formats
- [1.1.a Compare Data Formats - XML](1.0%20Software%20Development%20and%20Design/1.1%20Data%20Formats/1.1.a%20Compare%20Data%20Formats%20-%20XML.md)
- [1.1.b Compare Data Formats - JSON](1.0%20Software%20Development%20and%20Design/1.1%20Data%20Formats/1.1.b%20Compare%20Data%20Formats%20-%20JSON.md)
- [1.1.c Compare Data Formats - YAML](1.0%20Software%20Development%20and%20Design/1.1%20Data%20Formats/1.1.c%20Compare%20Data%20Formats%20-%20YAML.md)

### 1.2 Parsing Data Formats with Python
- [1.2.a Parse XML with Python](1.0%20Software%20Development%20and%20Design/1.2%20Parsing%20Data%20Formats%20with%20Python/1.2.a%20Parse%20XML%20with%20Python.md)
- [1.2.b Parse JSON with Python](1.0%20Software%20Development%20and%20Design/1.2%20Parsing%20Data%20Formats%20with%20Python/1.2.b%20Parse%20JSON%20with%20Python.md)
- [1.2.c Parse YAML with Python](1.0%20Software%20Development%20and%20Design/1.2%20Parsing%20Data%20Formats%20with%20Python/1.2.c%20Parse%20YAML%20with%20Python.md)

### 1.3 Test-Driven Development (TDD)
- [1.3.a Test-Driven Development - Theory](1.0%20Software%20Development%20and%20Design/1.3%20Test-Driven%20Development%20%28TDD%29/1.3.a%20Test-Driven%20Development%20-%20Theory.md)
- [1.3.b Test-Driven Development - Lab](1.0%20Software%20Development%20and%20Design/1.3%20Test-Driven%20Development%20%28TDD%29/1.3.b%20Test-Driven%20Development%20-%20Lab.md)

### 1.4 Software Development Methods
- [1.4.a Software Development Method - Waterfall](1.0%20Software%20Development%20and%20Design/1.4%20Software%20Development%20Methods/1.4.a%20Software%20Development%20Method%20-%20Waterfall.md)
- [1.4.b Software Development Method - Lean SDLC](1.0%20Software%20Development%20and%20Design/1.4%20Software%20Development%20Methods/1.4.b%20Software%20Development%20Method%20-%20Lean%20SDLC.md)
- [1.4.c Software Development Method - Agile](1.0%20Software%20Development%20and%20Design/1.4%20Software%20Development%20Methods/1.4.c%20Software%20Development%20Method%20-%20Agile.md)

### 1.5 Organizing Code in Python
- [1.5.a Python Functions for Networking](1.0%20Software%20Development%20and%20Design/1.5%20Organizing%20Code%20in%20Python/1.5.a%20Python%20Functions%20for%20Networking.md)
- [1.5.b Python Classes for Networking](1.0%20Software%20Development%20and%20Design/1.5%20Organizing%20Code%20in%20Python/1.5.b%20Python%20Classes%20for%20Networking.md)
- [1.5.c Organizing Code into Modules](1.0%20Software%20Development%20and%20Design/1.5%20Organizing%20Code%20in%20Python/1.5.c%20Organizing%20Code%20into%20Modules.md)

### 1.6 Design Patterns
- [1.6.a MVC and Observer Design Patterns](1.0%20Software%20Development%20and%20Design/1.6%20Design%20Patterns/1.6.a%20MVC%20and%20Observer%20Design%20Patterns.md)

### 1.7 Version Control (Git)
- [1.7.a Version Control with Git - Theory](1.0%20Software%20Development%20and%20Design/1.7%20Version%20Control%20%28Git%29/1.7.a%20Version%20Control%20with%20Git%20-%20Theory.md)
- [1.7.b Version Control with Git - Lab 01](1.0%20Software%20Development%20and%20Design/1.7%20Version%20Control%20%28Git%29/1.7.b%20Version%20Control%20with%20Git%20-%20Lab%2001.md)
- [1.7.c Version Control with Git - Lab 02](1.0%20Software%20Development%20and%20Design/1.7%20Version%20Control%20%28Git%29/1.7.c%20Version%20Control%20with%20Git%20-%20Lab%2002.md)

---

## 🔌 2.0 Understanding and Using APIs (20%)

### 2.1 REST API Fundamentals
- [2.1.a Crafting REST API Requests - Theory](2.0%20Understanding%20and%20Using%20APIs/2.1%20REST%20API%20Fundamentals/2.1.a%20Crafting%20REST%20API%20Requests%20-%20Theory.md)
- [2.1.b Crafting REST API Requests from Docs - Lab](2.0%20Understanding%20and%20Using%20APIs/2.1%20REST%20API%20Fundamentals/2.1.b%20Crafting%20REST%20API%20Requests%20from%20Docs%20-%20Lab.md)

### 2.2 Webhooks and API Constraints
- [2.2.a Webhooks Explained - Usage Patterns and Demo](2.0%20Understanding%20and%20Using%20APIs/2.2%20Webhooks%20and%20API%20Constraints/2.2.a%20Webhooks%20Explained%20-%20Usage%20Patterns%20and%20Demo.md)
- [2.2.b Constraints When Consuming APIs](2.0%20Understanding%20and%20Using%20APIs/2.2%20Webhooks%20and%20API%20Constraints/2.2.b%20Constraints%20When%20Consuming%20APIs.md)

### 2.3 HTTP Status Codes and Troubleshooting
- [2.3.a Common HTTP Status Codes Explained](2.0%20Understanding%20and%20Using%20APIs/2.3%20HTTP%20Status%20Codes%20and%20Troubleshooting/2.3.a%20Common%20HTTP%20Status%20Codes%20Explained.md)
- [2.3.b Why Your API Is Failing](2.0%20Understanding%20and%20Using%20APIs/2.3%20HTTP%20Status%20Codes%20and%20Troubleshooting/2.3.b%20Why%20Your%20API%20Is%20Failing.md)
- [2.3.c Decode HTTP Status Codes](2.0%20Understanding%20and%20Using%20APIs/2.3%20HTTP%20Status%20Codes%20and%20Troubleshooting/2.3.c%20Decode%20HTTP%20Status%20Codes.md)

### 2.4 API Authentication and Styles
- [2.4.a API Authentication Explained](2.0%20Understanding%20and%20Using%20APIs/2.4%20API%20Authentication%20and%20Styles/2.4.a%20API%20Authentication%20Explained.md)
- [2.4.b SOAP vs REST APIs Explained](2.0%20Understanding%20and%20Using%20APIs/2.4%20API%20Authentication%20and%20Styles/2.4.b%20SOAP%20vs%20REST%20APIs%20Explained.md)
- [2.4.c Sync vs Async APIs and Sequence Diagrams](2.0%20Understanding%20and%20Using%20APIs/2.4%20API%20Authentication%20and%20Styles/2.4.c%20Sync%20vs%20Async%20APIs%20and%20Sequence%20Diagrams.md)

### 2.5 Calling REST APIs with Python
- [2.5.a Build a Python Script to Call REST APIs](2.0%20Understanding%20and%20Using%20APIs/2.5%20Calling%20REST%20APIs%20with%20Python/2.5.a%20Build%20a%20Python%20Script%20to%20Call%20REST%20APIs.md)

---

## 🏢 3.0 Cisco Platforms and Development (15%)

### 3.1 Cisco SDKs
- [3.1.a Python Script Using Cisco SDK](3.0%20Cisco%20Platforms%20and%20Development/3.1%20Cisco%20SDKs/3.1.a%20Python%20Script%20Using%20Cisco%20SDK.md)

### 3.2 Network Management Platforms
- [3.2.a Cisco Meraki APIs and Cloud Management](3.0%20Cisco%20Platforms%20and%20Development/3.2%20Network%20Management%20Platforms/3.2.a%20Cisco%20Meraki%20APIs%20and%20Cloud%20Management.md)
- [3.2.b Cisco Catalyst Center - Features and APIs](3.0%20Cisco%20Platforms%20and%20Development/3.2%20Network%20Management%20Platforms/3.2.b%20Cisco%20Catalyst%20Center%20-%20Features%20and%20APIs.md)
- [3.2.c Cisco ACI and APIC Controller Explained](3.0%20Cisco%20Platforms%20and%20Development/3.2%20Network%20Management%20Platforms/3.2.c%20Cisco%20ACI%20and%20APIC%20Controller%20Explained.md)
- [3.2.d Cisco Catalyst SD-WAN Explained](3.0%20Cisco%20Platforms%20and%20Development/3.2%20Network%20Management%20Platforms/3.2.d%20Cisco%20Catalyst%20SD-WAN%20Explained.md)
- [3.2.e Cisco NSO Theory - The Multi-Vendor Secret](3.0%20Cisco%20Platforms%20and%20Development/3.2%20Network%20Management%20Platforms/3.2.e%20Cisco%20NSO%20Theory%20-%20The%20Multi-Vendor%20Secret.md)
- [3.2.f Cisco NSO Demo and RESTCONF API - Lab](3.0%20Cisco%20Platforms%20and%20Development/3.2%20Network%20Management%20Platforms/3.2.f%20Cisco%20NSO%20Demo%20and%20RESTCONF%20API%20-%20Lab.md)

### 3.3 Compute Management Platforms
- [3.3.a Cisco UCS Manager and Intersight Explained](3.0%20Cisco%20Platforms%20and%20Development/3.3%20Compute%20Management%20Platforms/3.3.a%20Cisco%20UCS%20Manager%20and%20Intersight%20Explained.md)
- [3.3.b Cisco UCS Manager - Lab](3.0%20Cisco%20Platforms%20and%20Development/3.3%20Compute%20Management%20Platforms/3.3.b%20Cisco%20UCS%20Manager%20-%20Lab.md)

### 3.4 Collaboration Platforms
- [3.4.a Cisco Collaboration Platforms - Part 1](3.0%20Cisco%20Platforms%20and%20Development/3.4%20Collaboration%20Platforms/3.4.a%20Cisco%20Collaboration%20Platforms%20-%20Part%201.md)
- [3.4.b Cisco Collaboration Platforms - Part 2](3.0%20Cisco%20Platforms%20and%20Development/3.4%20Collaboration%20Platforms/3.4.b%20Cisco%20Collaboration%20Platforms%20-%20Part%202.md)

---

> [!TIP]
> **How to Use These Notes**
> - Follow the hierarchical order (`0.1` → `3.4.b`) to progress through each exam domain.
> - Use the **Visual Example** Mermaid diagrams and **Comparison Tables** for fast exam revision.
> - Practice the hands-on **Lab** notes (`1.2.a`–`1.2.c`, `1.3.b`, `1.7.b`–`1.7.c`, `2.1.b`, `2.5.a`–`3.1.a`, `3.2.f`, `3.3.b`) using Python, Postman, Git, and Cisco DevNet Sandboxes.
