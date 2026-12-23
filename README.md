# 🚨 Task 03: Triage Simulated Incident

**Swynex Technologies | Cyber Security Internship | Curriculum V2, Task 03**

**Cyber Security Analyst:** Olaniyan Olusegun Olalekan

> ⚠️ **All data in this project is synthetic.** No real systems, accounts or customer records were used.

---

## 📌 Overview

This project **prioritises 24 synthetic alerts** from a simulated incident response lab using a documented scoring rule, then writes **triage notes** that give the evidence for each decision and state what is still uncertain. It builds on the Task 02 working sheet.

## 🧰 Tools

| Tool | Purpose |
|---|---|
| Google Sheets | Scoring formulas, pivot tables, triage notes and testing |
| GitHub | Submission and version history |

## 📂 Files in this repository

| File | Description |
|---|---|
| `practice-data.csv` | Original synthetic input (24 alerts, 6 fields), unchanged |
| `Task03_Triage_Simulated_Incident.xlsx` | Working output: `Triage` and `Triage notes` tabs plus test copies |
| `validation-template.csv` | Validation record (expected, observed, evidence) |
| `T01.png`, `T02.png`, `T03.png` | Screenshot evidence for each test |
| `README.md` | This document |

## 🔄 Workflow: original input to output

```
practice-data.csv  →  Task 02 working sheet
      ▼
Triage tab: severity_pts + event_pts = score → priority
      ▼
Pivot tables (by priority and by asset)  →  Triage notes
      ▼
Validation tests (T01, T02, T03)
```

## 🎯 Scoring rule

| Component | Values |
|---|---|
| Severity points (`severity_pts`) | low = 1, medium = 2, high = 3 |
| Event points (`event_pts`) | health_check = 0, policy_denied = 1, login_failed = 2 |
| **Score** | severity points + event points |
| **Priority** | **P1** = score 5 or more, **P2** = 3 to 4, **P3** = below 3 |

A missing or invalid severity or event shows `CHECK` in the points columns and `UNSCORED` as the priority. It is **never silently replaced**.

## 📈 Results

| Priority | Alerts |
|---|---|
| **P1** | 2 (ALERT-0014, ALERT-0016) |
| **P2** | 10 |
| **P3** | 12 |

| Asset | Total score |
|---|---|
| LAB-03 | 25 |
| LAB-01 | 22 |
| LAB-02 | 20 |

## 🔍 Triage notes

| Alert | Asset | Priority | Evidence | Uncertainty | Next step |
|---|---|---|---|---|---|
| ALERT-0014 | LAB-01 | P1 | login_failed, severity high, 21:00 UTC, source lab-gateway; LAB-01 had another login_failed at 00:00 | No source IP, user or baseline of normal failures, so an attack cannot be told from a mistake | Review the LAB-01 gateway logs in the lab |
| ALERT-0016 | LAB-02 | P1 | login_failed, severity high, 23:00 UTC, source lab-endpoint | No context on who or what generated the failures | Review the LAB-02 endpoint logs and look for related alerts |

### Uncertainty and open questions
- Two LAB-01 health checks (ALERT-0011 and ALERT-0023) are rated high with no explanation.
- The scoring weights are my own choice and a different rule would change some priorities.
- LAB-03 has the highest total score even though the P1 alerts are on LAB-01 and LAB-02, so ranking by single alert and ranking by asset give different answers.

## ✅ Validation

| ID | Test case | Change made | Expected | Observed | Result | Evidence |
|---|---|---|---|---|---|---|
| T01 | Normal input | None | P1 = 2, P2 = 10, P3 = 12 | P1 = 2, P2 = 10, P3 = 12 | ✅ PASS | `T01.png` |
| T02 | Missing input | Cleared severity (E15) for ALERT-0014 | Priority = UNSCORED; P1 = 1 | Priority showed UNSCORED; P1 = 1 | ✅ PASS | `T02.png` |
| T03 | Constraint violation | Typed `critical` in E17 (ALERT-0016 severity) | Priority = UNSCORED; P1 = 1 | Priority showed UNSCORED; P1 = 1 | ✅ PASS | `T03.png` |

## 🧩 Challenges and how I solved them

| Challenge | Solution |
|---|---|
| The `severity_pts` formula was not filled down, so every row showed 2 | Refilled the formula from the first row so each row reads its own severity |
| The `priority` field did not appear when building the pivot table | Removed the empty columns and set the pivot range to include the priority column |

## 📝 Assumptions and decisions

- Timestamps are in UTC.
- The scoring weights and priority thresholds are my own choices for the exercise.
- All data is synthetic.

## 🚧 Limitations

- No source IPs, user names or baseline of normal activity, so priorities are indicative only.
- The scoring rule is simple and ignores patterns across alerts.
- Results do not confirm that an incident occurred.

## 🔐 Submission hygiene

- [x] No passwords, API keys, real customer or student records or confidential files
- [x] All sample data labelled synthetic
- [x] Input, working output and evidence files are identifiable

---

*Part of the Swynex Technologies Cyber Security Internship (Curriculum V2).*
