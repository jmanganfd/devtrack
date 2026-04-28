# DevTrack — Pre-Development Entitlement Management Platform

> **Replacing spreadsheets and email chains with a purpose-built 
> platform for managing municipal development approvals in Canada.**

🔗 [Live Application](https://id-preview--dfa5fbad-384b-43e3-8a71-9d29e49cc57f.lovable.app)

---

## The Problem

Getting a development approved in Canada is one of the most 
complex coordination challenges in the built environment. A single 
rezoning or site plan application requires:

- 8–12 external consultants (planners, engineers, architects, 
  environmental, heritage, traffic, arborist, and more)
- 9–11 sequential process stages spanning 12–24 months
- Dozens of required studies and reports, each with its own 
  deadline and responsible party
- Multiple rounds of city comment letters requiring coordinated 
  responses across all disciplines
- Final approval from planning committee and city council

Before DevTrack, this entire process was managed through 
spreadsheets, email threads, and shared folders — with no single 
source of truth, no visibility into what was missing, and no way 
to see the full portfolio at a glance.

---

## The Solution

DevTrack is a full-stack web application that digitizes the entire 
pre-development entitlement workflow. It gives development teams 
one place to track every project, every stage, every deliverable, 
and every consultant — from pre-consultation through approval.

---

## Key Features

### Portfolio Dashboard
- All active projects visible at a glance with status, 
  risk flags, and submission dates
- At-risk flagging: automatically surfaces projects with 
  upcoming deadlines and low completion rates
- "Waiting on city" vs "Action required — us" split panel 
  showing where each project is blocked
- Gantt-style timeline across the full portfolio

### Entitlement Process Tracker
Two purpose-built process templates:
- **Zoning By-law Amendment / OPA** — 10 stages from 
  pre-consultation through council decision
- **Site Plan Application** — 9 stages through to 
  site plan agreement execution

Each stage tracks:
- Actor assignment (City Action / Our Action / Both Parties)
- Date received and date responded
- Stage-specific submission checklist with completion gating
- Notes and document location references
- Cannot be marked complete until all checklist items 
  are resolved

### AI-Powered PDF Import
Upload the city's study identification list PDF from your 
pre-consultation meeting. The Anthropic Claude API reads the 
document, identifies every Required (R) study, and 
auto-populates the project checklist — eliminating manual 
data entry after every pre-consultation meeting.

### Stage-Specific Checklists
Every process stage has its own checklist pre-populated with 
items typical for that stage:
- Pre-Application Consultation → meeting notes, study list, 
  key issues log
- Submission → planning rationale, traffic study, shadow study, 
  arborist report, servicing report, and more
- Comment Responses → response letter, revised drawings, 
  resubmission confirmation

Each item is assignable to a project contact with status 
tracking (Not started → In progress → Ready for review → 
Approved / Submitted / N/A).

### Consultant & Contact Management
- Log all firms and contacts per project with name, firm, 
  discipline, email, and phone
- Assign consultants directly to checklist items
- One-click "Draft email" button per item to generate a 
  follow-up to the assigned consultant

### Role-Based Access Control
- **Internal team** — full create, edit, delete access 
  across all projects
- **Consultants** — view assigned projects and update 
  their deliverable status
- Invite-only access via Supabase Auth

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React |
| Database | Supabase (PostgreSQL) |
| Authentication | Supabase Auth (RBAC) |
| AI / PDF Parsing | Anthropic Claude API |
| Development | Lovable |
| Deployment | Vercel |

---

## Architecture Notes

**PDF parsing** is handled server-side via a Supabase Edge 
Function that receives the uploaded PDF, sends it to the 
Anthropic API with instructions to extract Required (R) 
studies, and returns a structured JSON list to populate 
the checklist. This keeps the API key secure and the 
parsing logic off the client.

**Document storage** is intentionally excluded. DevTrack 
is a coordination and tracking layer — actual project 
documents remain in the team's existing secure file 
system (SharePoint, network drives). Each process stage 
includes a "Document location" text field for logging 
where files are stored, without the security and 
governance risk of storing sensitive development 
documents in a third-party application.

**Data model** — core entities: Projects, Process Stages, 
Checklist Items, Contacts, Activity Log. All scoped to 
the authenticated user's organization via Supabase 
Row Level Security.

---

## Background

DevTrack was built by Jack Mangan, a pre-development 
manager with 6 years of experience coordinating 
entitlement applications across Ontario municipalities 
including Kingston and Ottawa. The platform emerged 
directly
