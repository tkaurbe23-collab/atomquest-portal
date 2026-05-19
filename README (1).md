# AtomQuest Hackathon 1.0 — Goal Setting & Tracking Portal

> **Live Demo**: Open `index.html` in any browser (or deploy via GitHub Pages — instructions below)  
> **Repo**: https://github.com/tkaurbe23-collab  

---

## 🚀 Quick Start

```bash
# No build step needed — pure HTML/CSS/JS
# Just open index.html in a browser
# OR deploy to GitHub Pages (free):
# 1. Push this repo to GitHub
# 2. Settings → Pages → Deploy from main branch → / (root)
```

**Demo Login Credentials:**
| Role | Select on Login Screen |
|------|----------------------|
| Employee | Click "Employee" → Continue |
| Manager (L1) | Click "Manager (L1)" → Continue |
| Admin / HR | Click "Admin / HR" → Continue |

---

## ✅ Features Implemented

### Phase 1 — Goal Creation & Approval
- ✅ Employee goal creation form (Thrust Area, Title, Description, UoM, Target, Weightage)
- ✅ Validation: Total weightage = 100% enforced on submit
- ✅ Validation: Minimum 10% per goal
- ✅ Validation: Maximum 8 goals per employee
- ✅ Goal submission workflow (Draft → Pending → Approved)
- ✅ Manager inline target override during approval
- ✅ Goals locked after approval (edit disabled)
- ✅ Manager can approve or return goals for rework

### Phase 2 — Achievement Tracking & Quarterly Check-ins
- ✅ Q1 check-in interface for employees to log actual vs planned
- ✅ Status selection: Not Started / On Track / Completed
- ✅ System-computed progress scores by UoM type:
  - **MIN**: Achievement ÷ Target (higher is better)
  - **MAX**: Target ÷ Achievement (lower is better)
  - **Timeline**: Date-based
  - **Zero**: 0 = 100%, else 0%
- ✅ Manager check-in module with structured comment logging
- ✅ Check-in schedule enforced (Q1=July, Q2=October, Q3=January, Q4=March)

### User Roles
- ✅ **Employee**: Create, edit, submit goals; log quarterly actuals
- ✅ **Manager (L1)**: Review/approve team goals; inline edit targets; check-in comments
- ✅ **Admin/HR**: View all goals; unlock approved goals; cycle configuration; audit log

### Reporting & Governance
- ✅ Achievement Report (Planned vs Actual) — CSV Export
- ✅ Completion Dashboard (real-time check-in status)
- ✅ Audit Trail (who changed what and when, all post-lock changes)

### Bonus Features
- ✅ Escalation rule configuration (Admin settings panel)
- ✅ Cycle management (Admin can switch phases, set dates)
- ✅ Goal distribution analytics by status (Admin dashboard)

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                   CLIENT (Browser)                       │
│                                                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐  │
│  │  Employee   │  │ Manager(L1) │  │   Admin / HR    │  │
│  │   Portal    │  │   Portal    │  │    Portal       │  │
│  └──────┬──────┘  └──────┬──────┘  └────────┬────────┘  │
│         └────────────────┼──────────────────┘            │
│                          ▼                               │
│              ┌───────────────────────┐                   │
│              │  JavaScript App State │                   │
│              │  (In-memory store)    │                   │
│              │  - Goals []           │                   │
│              │  - AuditLog []        │                   │
│              │  - Cycle config {}    │                   │
│              └───────────────────────┘                   │
└─────────────────────────────────────────────────────────┘

Technology Stack:
─────────────────
• Frontend:  Vanilla HTML5 / CSS3 / JavaScript (ES6+)
• Fonts:     Google Fonts (DM Sans + DM Mono)
• Hosting:   GitHub Pages (free, zero infrastructure cost)
• No build:  Zero dependencies, no npm, no bundler

Production Stack (Recommended for Scale):
──────────────────────────────────────────
• Frontend:  React + TypeScript
• Backend:   Node.js (Express) or Python (FastAPI)
• Database:  PostgreSQL (goals, users, audit log)
• Auth:      Microsoft Entra ID (Azure AD) — SSO
• Hosting:   Azure App Service (aligns with MS ecosystem)
• Cache:     Redis (dashboard queries)
• Export:    Server-side CSV/Excel generation
```

---

## 📋 Validation Rules Implemented

| Rule | Implementation |
|------|---------------|
| Total weightage = 100% | Blocked at submission (real-time meter shown) |
| Min weightage = 10% | Input validation + error message |
| Max 8 goals | Add button disabled when limit reached |
| Goals locked after approval | Edit button hidden for approved goals |
| Manager can override target | Inline input during approval workflow |

---

## 📊 Progress Score Formulas

| UoM | Description | Formula Used |
|-----|-------------|--------------|
| MIN (Numeric/%) | Higher is better | `Achievement ÷ Target × 100` |
| MAX (Numeric/%) | Lower is better | `Target ÷ Achievement × 100` |
| Timeline | Date-based | Completion vs Deadline |
| Zero | 0 = Success | `If 0 → 100%, else → 0%` |

---

## 🗓️ Check-in Schedule

| Period | Window | Status |
|--------|--------|--------|
| Phase 1 — Goal Setting | 1st May | ✅ Completed |
| Q1 Check-in | July | 🟡 **Active** |
| Q2 Check-in | October | ⏳ Upcoming |
| Q3 Check-in | January | ⏳ Upcoming |
| Q4 / Annual | March/April | ⏳ Upcoming |

---

## 📁 File Structure

```
atomquest-portal/
├── index.html      # Complete portal (single file)
└── README.md       # This file
```

---

## 👤 Team

**Tanveer Kaur** — AtomQuest Hackathon 1.0
