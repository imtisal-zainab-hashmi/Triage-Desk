<div align="center">

<img src="TriageDesk%281%29/banner.png" alt="TriageDesk" width="100%" />

<br />

### Report campus issues in seconds.
**Multi-campus complaint routing, AI priority triage, and a live ops digest, built on fastn's Platform Agent.**

<br />

![Built on fastn](https://img.shields.io/badge/Built%20on-fastn%20Platform%20Agent-0B0C0E?style=for-the-badge&labelColor=2F7BFF)
![Google Sheets](https://img.shields.io/badge/Synced%20with-Google%20Sheets-0B0C0E?style=flat-square&logo=googlesheets&logoColor=34A853&labelColor=0B0C0E)
![AI Triage](https://img.shields.io/badge/AI-Priority%20Triage-0B0C0E?style=flat-square&labelColor=2F7BFF)
![Duplicate Merge](https://img.shields.io/badge/Duplicate-Merging-0B0C0E?style=flat-square&labelColor=34D399)

<sub>
<a href="#overview">Overview</a> &nbsp;|&nbsp;
<a href="#product-tour">Product Tour</a> &nbsp;|&nbsp;
<a href="#features">Features</a> &nbsp;|&nbsp;
<a href="#how-it-works">How It Works</a> &nbsp;|&nbsp;
<a href="#fastn-connectors">Fastn Connectors</a> &nbsp;|&nbsp;
<a href="#documentation">Documentation</a>
</sub>

</div>

<br />

<img src="TriageDesk%281%29/flow.svg" alt="Report it. Route it. Resolved." width="100%" />

<br />

## Overview

**TriageDesk is a campus complaint platform where students report a problem in seconds and the system takes it from there.**

Each report is routed to the right department, and duplicate reports are merged so nothing gets lost. Admins get a live dashboard to track, filter, and resolve cases, while students can follow the status of everything they have submitted.

<br />

<table align="center">
  <tr>
    <td align="center" width="25%">
      <h2>Seconds</h2>
      <sub>for a student to file a report</sub>
    </td>
    <td align="center" width="25%">
      <h2>Auto-routed</h2>
      <sub>to the right department</sub>
    </td>
    <td align="center" width="25%">
      <h2>Merged</h2>
      <sub>duplicate reports grouped together</sub>
    </td>
    <td align="center" width="25%">
      <h2>Synced</h2>
      <sub>live with Google Sheets</sub>
    </td>
  </tr>
</table>

<br />

## Product Tour

A walkthrough of both sides of the app, student and admin.

### Step 1: Choose your role

<table>
  <tr>
    <th align="left">Landing page</th>
  </tr>
  <tr>
    <td><img src="TriageDesk%281%29/01-landing.png" alt="TriageDesk landing page with Student and Admin entry points" width="100%" /></td>
  </tr>
  <tr>
    <td><sub>"Report it. Route it. Resolved." Pick <b>I'm a Student</b> to log in and submit a complaint, or <b>I'm an Admin</b> to open the dashboard and track, filter, and resolve cases.</sub></td>
  </tr>
</table>

### Step 2: The student experience

<table>
  <tr>
    <th width="50%" align="left">Student login</th>
    <th width="50%" align="left">Report an Issue</th>
  </tr>
  <tr>
    <td><img src="TriageDesk%281%29/02-student-login.png" alt="Student login screen" width="100%" /></td>
    <td><img src="TriageDesk%281%29/03-report-issue.png" alt="Report an Issue form and My complaints list" width="100%" /></td>
  </tr>
  <tr>
    <td><sub>Students sign in with their email. In demo mode, any email and any password works.</sub></td>
    <td><sub>Choose a campus and location, then describe the problem. The category is optional: leave it on <i>Let TriageDesk decide</i>. Submitted reports appear under <b>My complaints</b> with a live status.</sub></td>
  </tr>
</table>

### Step 3: The admin experience

<table>
  <tr>
    <th width="50%" align="left">Admin login</th>
    <th width="50%" align="left">Complaints overview</th>
  </tr>
  <tr>
    <td><img src="TriageDesk%281%29/04-admin-login.png" alt="Admin login screen" width="100%" /></td>
    <td><img src="TriageDesk%281%29/05-dashboard.png" alt="Complaints overview dashboard with KPI cards" width="100%" /></td>
  </tr>
  <tr>
    <td><sub>Admins sign in to open the dashboard.</sub></td>
    <td><sub>Five KPI cards: total tickets, resolved (with resolution rate), open, duplicates merged, and students reporting. A <b>Synced with Google Sheet</b> badge shows the live connection.</sub></td>
  </tr>
</table>

### Step 4: Insights and ticket tracking

<table>
  <tr>
    <th width="50%" align="left">Complaints by hour and status split</th>
    <th width="50%" align="left">Recent complaints</th>
  </tr>
  <tr>
    <td><img src="TriageDesk%281%29/06-analytics.png" alt="Complaints by hour chart and status split donut" width="100%" /></td>
    <td><img src="TriageDesk%281%29/07-recent-complaints.png" alt="Recent complaints table with search" width="100%" /></td>
  </tr>
  <tr>
    <td><sub>See when complaints come in across the day, and how tickets split between resolved and open.</sub></td>
    <td><sub>A searchable table of tickets with campus, location, category, description, and status. Shown with sample data.</sub></td>
  </tr>
</table>

<br />

## Features

| Area | Capability |
| --- | --- |
| Entry | Two roles from one landing page: Student and Admin |
| Login | Email and password sign-in (demo mode accepts any credentials) |
| Reporting | Report an Issue form: campus, location, optional category, and description |
| Categorization | Optional category with a "Let TriageDesk decide" setting |
| Student tracking | My complaints list showing each report's status, campus, building, and department |
| Routing | Each report is routed to the right department |
| Duplicates | Duplicate reports are merged so nothing gets lost |
| AI triage | AI priority triage of incoming complaints |
| Ops digest | Live ops digest built on fastn's Platform Agent |
| Dashboard | KPIs, complaints by hour, status split, and a searchable recent complaints table |
| Integration | Live sync with Google Sheets |
| Ticket IDs | Every report gets a ticket ID in the form `TCK-######-###` |

<br />

## How It Works

At a high level, a student's report goes to fastn's Platform Agent, which handles triage, routing, and duplicate merging, and the result shows up for admins.

```mermaid
flowchart LR
    S([Student<br/>logs in with campus email]) --> R[Report an Issue<br/>campus, location, description]
    R --> A{{fastn Platform Agent}}
    A --> T[AI priority triage]
    A --> D[Route to the right department]
    A --> M[Merge duplicate reports]
    T --> G[(Google Sheet<br/>live sync)]
    D --> G
    M --> G
    G --> AD([Admin dashboard<br/>track, filter, resolve])
```

### Roles

| Role | Signs in to | Can do |
| --- | --- | --- |
| Student | Student login | Submit a complaint, follow the status of their reports |
| Admin | Admin login | Open the dashboard, track, filter, and resolve cases |


## Documentation

| Document | Description |
| --- | --- |
| [Project README (PDF)](TriageDesk_README.pdf) | Printable project overview |
| [Project Documentation (PDF)](TriageDesk_Document%20%281%29.pdf) | Full project documentation |

<br />

## Try It

TriageDesk runs in demo mode: log in as a **Student** or **Admin** with any email and any password.

<br />

---

<div align="center">

**TriageDesk** &nbsp;/&nbsp; Report it. Route it. Resolved.
<br />
Built on fastn's Platform Agent

</div>
