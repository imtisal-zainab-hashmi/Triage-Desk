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
<a href="#escalation-system">Escalation System</a> &nbsp;|&nbsp;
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

<br />

## Escalation System

**An automated escalation system, built on fastn's Slack connector, makes sure no ticket is ignored or forgotten.**

When a student submits an issue from the campus portal, a ticket is created automatically and synced to Google Sheets and to the Admin Portal for analysis. At the same time, an escalation notification is sent to the Admin on Slack.

Each Slack notification carries the key details of the ticket: student email, department, issue type, issue description, and the ticket ID and status.

### Escalation rules

| Scenario | What happens |
| --- | --- |
| New issue | A ticket is created, synced to Google Sheets and the Admin Portal, and announced to the Admin on Slack |
| Duplicate report | The repeat report is merged into the existing ticket, and Slack shows the duplicate count |
| Unresolved issue | The system re-escalates automatically: a Level 1 reminder goes to the department (2 minute SLA), then a Level 2 escalation goes to the admin channel (5 minute SLA). A reminder is repeated every 5 minutes until the ticket is marked Resolved |
| Critical or safety issue | If the issue type is Safety (for example fire, a chemical blast in a lab, or any life-threatening hazard), the escalation becomes Critical. A Critical Alert is sent on Slack immediately and repeated at short intervals until an Admin marks the ticket Resolved |
| Resolution | When a ticket is resolved in the portal, the Google Sheet is updated automatically through the fastn workflows, with no manual work for the Admin |
| Periodic summary | Every 10 to 15 minutes, a summary is posted to Slack with open and resolved ticket counts, tickets past SLA, and the top campus by volume, generated directly from Google Sheets data |

### Escalation flow

```mermaid
flowchart LR
    A([Student submits issue]) --> B[Ticket created]
    B --> C["Synced to Google Sheets<br/>and Admin Portal"]
    B --> D["Slack notification<br/>sent to Admin"]
    D --> E{Resolved?}
    E -- "No, normal issue" --> F["Re-escalation<br/>every 5 minutes"]
    E -- "No, safety issue" --> G["Continuous<br/>critical alerts"]
    F --> E
    G --> E
    E -- "Yes" --> H[Sync updated]
    C --> I["Periodic summary<br/>every 10 to 15 minutes"]
```

### Slack alerts in action

<sub>Personal email addresses in the screenshots are blurred.</sub>

<table>
  <tr>
    <th width="50%" align="left">New incident ticket</th>
    <th width="50%" align="left">Duplicate incident</th>
  </tr>
  <tr>
    <td><img src="TriageDesk%281%29/10-slack-new-ticket.png" alt="Slack message: New Incident Ticket Created" width="100%" /></td>
    <td><img src="TriageDesk%281%29/11-slack-duplicate.png" alt="Slack message: Duplicate Incident Reported with count" width="100%" /></td>
  </tr>
  <tr>
    <td><sub>A new ticket is announced with its ticket ID, campus, location, category, status, description, reporter, and the department it was routed to.</sub></td>
    <td><sub>A repeat report of the same issue is merged into the existing ticket, and the alert shows the duplicate count (here, 2).</sub></td>
  </tr>
</table>

<table>
  <tr>
    <th width="50%" align="left">Critical emergency alert</th>
    <th width="50%" align="left">Level 2 admin escalation</th>
  </tr>
  <tr>
    <td><img src="TriageDesk%281%29/12-slack-critical.png" alt="Slack message: Critical emergency incident reported with admin escalation" width="100%" /></td>
    <td><img src="TriageDesk%281%29/13-slack-escalation.png" alt="Slack message: Critical incident escalation, Level 2 admin notice" width="100%" /></td>
  </tr>
  <tr>
    <td><sub>A Safety report (fire and heavy smoke near a chemical storage unit) is marked Critical and escalated immediately to the admin channel.</sub></td>
    <td><sub>A ticket that stays open past the limit is escalated to admins, showing the elapsed time (6.7 minutes, over the 5 minute limit) and its status.</sub></td>
  </tr>
</table>

<table>
  <tr>
    <th width="50%" align="left">Periodic summary</th>
    <th width="50%" align="left">Tickets sheet in Google Sheets</th>
  </tr>
  <tr>
    <td><img src="TriageDesk%281%29/14-slack-summary.png" alt="Slack periodic summary of ticket counts" width="100%" /></td>
    <td><img src="TriageDesk%281%29/15-google-sheet.png" alt="Tickets sheet in Google Sheets" width="100%" /></td>
  </tr>
  <tr>
    <td><sub>Total open tickets, total resolved tickets, tickets past SLA, and the top campus by ticket volume, posted automatically to Slack.</sub></td>
    <td><sub>Every ticket and its status lives in the Tickets sheet, which stays in sync with the portal and feeds the summary.</sub></td>
  </tr>
</table>

<br />

## Fastn Connectors

The ticketing and escalation logic runs as fastn workflows on a **CampusFix** connector that links Slack and Google Sheets.

<table>
  <tr>
    <th width="50%" align="left">CampusFix connector setup</th>
    <th width="50%" align="left">Running a workflow</th>
  </tr>
  <tr>
    <td><img src="TriageDesk%281%29/16-connector-setup.png" alt="CampusFix connector with Slack and Google Sheets connections" width="100%" /></td>
    <td align="center"><img src="TriageDesk%281%29/17-run-workflow.png" alt="Executing the Deduplicate or Create Ticket workflow with a payload" width="80%" /></td>
  </tr>
  <tr>
    <td><sub>One active setup, <i>Campus Complaint Submission Form setup</i>, with Slack and Google Sheets as the primary connections, and the workflows listed underneath.</sub></td>
    <td><sub>Pick the setup, set the payload, then Execute. The payload is passed to the workflow as <code>ctx.input</code>.</sub></td>
  </tr>
</table>

### Workflows

| Workflow | Slug | What it does |
| --- | --- | --- |
| Deduplicate or Create Ticket | `deduplicate-or-create-ticket` | Filters the Tickets sheet for open tickets matching `campus_id`, `location`, and `category`. If one exists it increments `duplicate_count` and updates `last_seen`; otherwise it creates a new ticket |
| Classify Complaint Category | `classify-complaint` | Classifies an incoming complaint description into one of the campus's allowed categories using AI/LLM, with a semantic fallback |
| Lookup Campus Config | `lookup-campus-config` | Looks up campus configuration from the CampusConfig Google Sheet |
| Escalate Open Tickets | `escalate-open-tickets` | Checks open tickets in the Tickets sheet and sends a Level 1 reminder to the department (2 minute SLA) or a Level 2 escalation to the admin channel (5 minute SLA) |
| Ticket Counts Slack Summary | `ticket-counts-slack-summary` | Reads the Tickets sheet and posts a Slack message with open and resolved totals, tickets past SLA, and the top campus by volume |

<table>
  <tr>
    <th align="left">Workflows in fastn</th>
  </tr>
  <tr>
    <td><img src="TriageDesk%281%29/08-workflows.png" alt="fastn workflows list: Ticket Counts Slack Summary, Escalate Open Tickets, Deduplicate or Create Ticket" width="100%" /></td>
  </tr>
  <tr>
    <td><img src="TriageDesk%281%29/09-workflows-more.png" alt="fastn workflows list: Escalate Open Tickets, Deduplicate or Create Ticket, Classify Complaint Category, Lookup Campus Config" width="100%" /></td>
  </tr>
  <tr>
    <td><sub>All workflows are Active, each with its own slug, version, and execution history.</sub></td>
  </tr>
</table>

**Example payload** for Deduplicate or Create Ticket:

| Key | Example value |
| --- | --- |
| `description` | Emergency exit light is unlit in the gym court |
| `location` | Sports Complex |
| `campus_id` | CAMPUS_01 |
| `student_email` | student4@campus.edu |
| `category` | Safety |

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

## Contributors

<p align="center">
  <img src="TriageDesk%281%29/contributors.svg" alt="Contributors: Aiman Ali and Syeda Imtisal Zainab Hashmi" width="100%" />
  <br />
  <a href="https://github.com/aemi6296-crypto">@aemi6296-crypto</a> &nbsp;|&nbsp; <a href="https://github.com/imtisal-zainab-hashmi">@imtisal-zainab-hashmi</a>
</p>
