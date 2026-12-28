Future Interns — Cyber Security Internship (2026)
This repository documents my work for the Future Interns — Cyber Security Internship track (CS), focused on client-ready security consulting, clear risk communication, and verifiable lab documentation.

•	Intern: Murtallis Marcus Roux
•	Track Code: CS (Cyber Security)
•	Repository: Murtallis101/FUTURE_CyberSecurity_Internship-

Task 1 — Vulnerability Assessment Report (FUTURE_CS_01)
Read-only vulnerability assessment for Mediroza General Hospital (medirozahospital.com, 199.188.201.16), combining the full technical/business-friendly report, Canva executive deck, submission brief, and cross-referenced lab evidence.

•	Submission Brief: FUTURE_CS_01/Task_1_Submission_Brief.html
•	Task 1 README: FUTURE_CS_01/README.md
•	Full Report PDF: FUTURE_CS_01/reports/Future Interns Task 1 — Vulnerability Assessment Report.pdf
•	Canva Executive Deck PDF: FUTURE_CS_01/reports/Report - Vulnerability Assessment.pdf
•	Evidence Packet: FUTURE_CS_01/evidence/Mediroza_General_Hospital_Pentest_Report_Murtallis_Marcus_Roux_Evidence _2.pdf
•	Redacted Screenshots: FUTURE_CS_01/evidence/screenshots/ (FIG-01 through FIG-04)

Key Findings Snapshot
•	CRITICAL — Exposed Backup (/old/): Directory indexing exposed mediroza_db_backup_2019.sql (staff and shareholders schemas/records).
•	HIGH — Weak PDF Encryption: Three pathology PDFs (patient_report_1.pdf–3.pdf) succumbed to dictionary/password recovery.
•	HIGH (Needs Validation) — Patient Reports Dashboard: Requires controlled two-account authorization verification.
•	MEDIUM — Error Disclosure: Login input (admin'--) triggered a verbose mysqli_query() syntax warning.
•	LOW / INFO — Surface & Mail Hygiene: 11 open TCP ports, LiteSpeed WAF detected, and DMARC configured to p=none.

Repository Structure
FUTURE_CyberSecurity_Internship-/
├── README.md
└── FUTURE_CS_01/
    ├── README.md
    ├── Task_1_Submission_Brief.html
    ├── reports/
    │   ├── Future Interns Task 1 — Vulnerability Assessment Report.pdf
    │   └── Report - Vulnerability Assessment.pdf
    └── evidence/
        ├── Mediroza_General_Hospital_Pentest_Report_Murtallis_Marcus_Roux_Evidence _2.pdf
        └── screenshots/
        
Scope, Ethics & Privacy Redaction
•	Assessments follow a read-only consulting scope, separating verified evidence from items requiring controlled validation.
•	Before publishing publicly, verify that patient identifiers, clinical results, national IDs, contact details, and ZAR salary figures are redacted.


