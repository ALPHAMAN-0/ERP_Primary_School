# C4 Level 1: System context, School ERP

This diagram shows the School ERP as one box, the people who use it and the external systems it touches. It is for everyone, including people who have never seen the code.

```mermaid
flowchart TB
    staff(["<b>Staff</b><br/>[Person]<br/>Admin, Teacher, Accountant and other staff roles"])
    parent(["<b>Parent</b><br/>[Person]<br/>Views linked children's results, attendance and dues"])
    student(["<b>Student</b><br/>[Person]<br/>Student role; partial access"])
    visitor(["<b>Visitor</b><br/>[Person]<br/>Explores the demo with no login"])

    erp["<b>School ERP</b><br/>[Software System]<br/>Admissions, attendance, exams, fees, notices, backups, and a browser demo"]

    smtp["<b>SMTP Relay</b><br/>[External System]<br/>Delivers notice emails"]
    drive["<b>Google Drive</b><br/>[External System, planned]<br/>Off-site backup target, not wired"]
    sms["<b>SMS Gateway</b><br/>[External System, planned]<br/>SMS provider, not wired"]
    fonts["<b>Google Fonts</b><br/>[External System]<br/>Serves the Bengali font used by the demo"]

    staff -->|"Runs admissions, marks, registers and fee collection using<br/>[HTTPS forms]"| erp
    parent -->|"Views children's records using<br/>[HTTPS forms]"| erp
    student -->|"Views own records using<br/>[HTTPS forms]"| erp
    visitor -->|"Explores the demo using<br/>[HTTP static files]"| erp
    erp -->|"Sends notice emails using<br/>[SMTP]"| smtp
    erp -.->|"Uploads backups using<br/>[planned]"| drive
    erp -.->|"Sends SMS using<br/>[planned]"| sms
    erp -->|"Loads the demo font using<br/>[HTTPS]"| fonts

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class staff,parent,student,visitor c4person
    class erp c4system
    class smtp,drive,sms,fonts c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Staff | Person | Web browser | Runs daily office work: admissions, registers, marks, fees and notices |
| Parent | Person | Web browser | Reads results, attendance and dues of linked children |
| Student | Person | Web browser | Signs in to read own records; the code links records to guardian accounts only (inferred) |
| Visitor | Person | Web browser | Explores the demo with a role switcher and no real login |
| School ERP | Software system | ASP.NET MVC 5, JavaScript, SQL Server | The production system and its browser demo |
| SMTP Relay | External system | SMTP through System.Net.Mail | Delivers emails queued by the notice drain |
| Google Drive | External system | Not wired | Planned backup target. The upload throws today |
| SMS Gateway | External system | Not wired | Planned SMS provider. SMS rows are set to Held |
| Google Fonts | External system | HTTPS | Serves the font that the demo loads |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Staff | School ERP | Runs daily office work | HTTPS forms |
| Parent | School ERP | Reads linked children's records | HTTPS forms |
| Student | School ERP | Reads own records (partial) | HTTPS forms |
| Visitor | School ERP | Explores the demo | HTTP static files |
| School ERP | SMTP Relay | Sends notice emails | SMTP |
| School ERP | Google Drive | Uploads backups (planned) | Not implemented |
| School ERP | SMS Gateway | Sends SMS (planned) | Not implemented |
| School ERP | Google Fonts | Loads the demo font | HTTPS |

Scope: the School and College ERP for one institution, about 3,000 students according to `README.md`. The web app is meant to run on the institution's own host (`school_college_erp_requirements.md`, section 3).

**Evidence:** `src/SchoolErp.Web/Web.config`, `src/SchoolErp.Web/Services/SupportServices.cs`, `src/SchoolErp.Web/Services/BackupService.cs`, `src/SchoolErp.Web/Controllers/RemainingControllers.cs`, `docs/index.html`
