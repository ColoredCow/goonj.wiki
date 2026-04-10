<html><head></head><body><h1>Goonj CRM — Onboarding Guide</h1>

  |  
-- | --
Project | Goonj CRM (CiviCRM on WordPress)
Client | Goonj (Pan-India NGO)
Prepared by | Tarun (Developer & Technical Lead, ColoredCow)
Purpose | Onboard any new team member joining the Goonj project
Date | April 2026


<blockquote>
<p>The Flow Map you create in Days 5–7 is not just a learning exercise — it becomes documentation that didn't exist before. Share it, refine it, keep it updated.</p>
</blockquote>
<h3>Week 2: First Contribution</h3>
<ol>
<li>Pick up a small, well-defined task from the GitHub board</li>
<li>Build locally, test, deploy to staging, verify, submit for review</li>
<li>Focus on doing it correctly — not quickly</li>
<li>After your first task is merged, pick up a second. Increase complexity gradually</li>
</ol>
<h3>Week 3: Build Depth</h3>
<ol>
<li>Take on progressively more complex tasks</li>
<li>Start observing patterns: which areas generate the most bugs? Which workflows are fragile?</li>
<li>Begin participating in Discord conversations (with review from the technical lead)</li>
<li>Start forming your own view of what the CRM needs — not just what's assigned</li>
<li>Update your Flow Map with anything new</li>
</ol>
<h3>Week 4 and Beyond</h3>
<p>By now you should be handling tasks independently and starting to see the bigger picture. The transition from "doing assigned tasks" to "noticing what needs to be done" is the signal that onboarding is working.</p>
<hr>
<h2>Part 6: What You Are Inheriting</h2>
<p>This project has been run by a single developer handling the entire lifecycle. Here is an honest picture.</p>
<h3>What Is in Good Shape</h3>
<ul>
<li>AWS infrastructure is stable and cost-controlled</li>
<li>The engagement with Goonj is positive — cooperative and adaptive</li>
<li>Core CRM functionality works — contacts, activities, campaigns, contributions</li>
<li>Email campaign management is sorted — batching and scheduling in place</li>
<li>GitHub board is active. Local, staging, and production environments are working</li>
</ul>
<h3>What Needs Attention</h3>
<ul>
<li>Performance: the single biggest issue. You will encounter it with search kits and large datasets</li>
<li>Storage: server is nearly full. Media uploads consume most space</li>
<li>Data quality: duplicates, missing data, incorrectly typed contacts</li>
<li>Some custom code doesn't follow CiviCRM patterns, causing issues during upgrades</li>
<li>Documentation is minimal. As you learn, document what you find</li>
</ul>
<h3>What Has Never Been Done</h3>
<ul>
<li>CRM success metrics: no one has shown Goonj what the CRM has enabled</li>
<li>Consolidated volunteer tracking across all touchpoints</li>
<li>Data archival for old activity logs</li>
</ul>
<blockquote>
<p>Your fresh eyes are an asset. When you find something wrong, inefficient, or confusing — write it down.</p>
</blockquote>
<hr>
<h2>Part 7: How This Role Fits (The E-Myth Principle)</h2>
<p>At ColoredCow, we use a framework from The E-Myth Revisited by Michael Gerber. Every role has three types of work:</p>
<ul>
<li><strong>The Technician:</strong> Writes code, fixes bugs, deploys, configures. Hands-on execution.</li>
<li><strong>The Manager:</strong> Plans work, tracks capacity, reviews code, ensures quality. Coordination.</li>
<li><strong>The Entrepreneur:</strong> Thinks about what the CRM should become, proposes solutions beyond the immediate task. Strategic thinking.</li>
</ul>
<p>You start as a Technician. Over time, you take on Manager responsibilities. Eventually, you develop the Entrepreneur perspective — which is where ColoredCow's partnership role with Goonj comes alive. This onboarding is the first step in separating these roles so the project is never bottlenecked on one person again.</p>
<h3>What This Creates for the Technical Lead</h3>
<p>As you take on Technician work, the technical lead gains room for: performance architecture, CRM success metrics, solution design, and growing the technology partnership with Goonj beyond just CRM maintenance.</p>

<hr>
<p><em>This is a living document. Update it with what was missing, unclear, or what you wish you had known earlier.</em></p>
<p><strong>Prepared by:</strong> Tarun, Developer &amp; Technical Lead (ColoredCow)</p></body></html># Goonj CRM — Onboarding Guide

| | |
|---|---|
| **Project** | Goonj CRM (CiviCRM on WordPress) |
| **Client** | Goonj (Pan-India NGO) |
| **Prepared by** | Tarun (Developer & Technical Lead, ColoredCow) |
| **Purpose** | Onboard any new team member joining the Goonj project |
| **Date** | April 2026 |

This document takes anyone from zero context to independently contributing on the Goonj CRM project.

> No new team member should have to guess what to do next, who to ask, or how things connect. If you have to ask "what should I be doing?" — this document has failed. Read it fully before touching any code.

---

## Part 1: Understand Goonj

Before you write a single line of code, you need to understand the organization you're building for.

### What Goonj Does

Goonj is a pan-India nonprofit working across disaster relief, community development, and material recycling and redistribution. They operate across multiple states with field teams, volunteers, corporate partners, and thousands of community touchpoints.

Their core operations:

- Collecting materials (clothes, household items, stationery, toys, bedding, dry rations) through collection camps and dropping centers
- Coordinating with corporate partners (HSBC, SBI, EY, Barclays, Mastercard, Nykaa) for employee engagement drives
- Managing volunteers who contribute time at Goonj City Offices, collection camps, and dropping centers
- Tracking donations (monetary and material) and issuing receipts for compliance
- Running large-scale campaigns (Joy of Sharing Month, Dignity Diaries, Rahat) reaching hundreds of thousands of contacts

### Why the CRM Exists

Before the CRM, Goonj's operational tracking was manual — spreadsheets, paper records, disconnected systems. As the organization scaled pan-India, this could not keep up. They initially used Salesforce, but the cost was unsustainable.

ColoredCow built the current CRM on CiviCRM — an open-source platform for nonprofits — running on WordPress and hosted on AWS. This gave Goonj automation of processes that were previously manual, and full control over their data. The CRM now holds approximately 4 lakh (400,000) contacts.

### How Goonj Is Structured

Goonj operates through chapter teams across India, each managing a geographic region. A central coordination team manages pan-India operations and corporate partnerships. Goonj City Offices (GCOs) are physical locations where volunteers work, materials are sorted, and planned visits happen.

### ColoredCow's Role

ColoredCow is not just executing requests for Goonj — we are their technology partner. We coordinate with Goonj's team, help them figure out the most effective way to do things, suggest better approaches, and work together toward what's best for their operations. Requirements come from Goonj's team, but we don't just build what's asked — we think through it, refine it, and take it to the best possible outcome together.

This means you are not just a developer taking tickets. You are part of a team that understands Goonj's world, thinks about their problems, and proposes solutions.

### The Key People at Goonj

- **Shivangi:** Technical Project Coordinator. Primary point of contact. Approves tasks, sets priorities, coordinates weekly calls, defines requirements.
- **Anita, Arpita, Harshita:** Operational stakeholders who raise requests — bugs, support queries, admin assistance.
- **Accounts Team:** Depends on the CRM for monetary data — receipts, donation tracking, reconciliation.

> Read the Stakeholder Context and Project Goal documents before your first week ends.

---

## Part 2: Understand the CRM

### The Technical Stack

- **CiviCRM:** Open-source CRM built for nonprofits. Manages contacts, activities, contributions, mailings, campaigns, reports. This is where all of Goonj's operational data lives.
- **WordPress:** The CMS layer. CiviCRM runs as a WordPress plugin with its own admin interface.
- **AWS:** Hosting — EC2 (compute), RDS (MySQL database), SES (email sending), EBS (storage).
- **MySQL:** The database. All contacts, activities, contributions, and search queries run against this. Performance-critical.

### CiviCRM Components

- **Contacts:** ~4 lakh records. Individuals, organizations, households. Types, sub-types, custom fields, groups, tags, relationships.
- **Activities:** Records actions — planned visits, volunteering, collection drives, dispatches.
- **CiviContribute:** Monetary donations. Receipt generation. Critical for accounts and compliance.
- **CiviMail:** Mass email campaigns via AWS SES.
- **CiviCampaign:** Links activities, mailings, and contributions under campaign umbrellas.
- **Search Kit:** Primary querying and reporting tool. 376 active search kits.
- **Groups and Tags:** Organize contacts for email targeting, access control, and reporting.

For the complete list of components, custom extensions, service classes, and how they map to Goonj's operations, refer to the Architecture, Operations & Codebase document.

---

## Part 3: Development Workflow

### Environments

- **Local:** Your dev machine. WordPress + CiviCRM setup. Instructions in the project README.
- **Staging:** Shared environment mirroring production. All changes tested here first.
- **Production:** Live system. 400,000 contacts, real users. Nothing goes here without staging verification.

### The Development Cycle

1. Pick up a task from the GitHub board
2. Understand the requirement fully. If unclear, ask — don't assume
3. Build and test locally
4. Deploy to staging and verify
5. Get confirmation from the technical lead
6. Deploy to production
7. Verify on production

### Code Principles

The Architecture documen contains detailed architecture notes. The essentials:

- Respect CiviCRM's architecture — don't repurpose core modules for edge cases
- Protect data integrity — think about what happens if something runs twice or goes wrong
- Think about performance — every query runs against 400,000 contacts
- Build upgrade-safe code — use CiviCRM's extension framework, hooks, and APIs

---

## Part 4: The People and Communication

### ColoredCow Side

- **Tarun (Technical Lead):** Primary contact for the Goonj project. Reviews work, provides context, handles client communication.
- **PK (Delivery Head):** Strategic oversight. Relationship management, billing, escalations.

### Communication Channels

- **Google Chat (Goonj Channel):** Internal ColoredCow communication about the Goonj project.
- **Discord:** Goonj's communication platform. Bug reports, support queries, feature discussions. You will be added later in your onboarding.
- **Weekly Calls:** Standing call with Shivangi. You will join once you have enough context.
- **GitHub:** All tasks tracked as issues with tags (bug, feature, support). System of record.

### Your Growth Path with the Client

| Phase | Focus | Outcome |
|-------|-------|---------|
| Phase 1 | Learn the system, ask questions internally on Google Chat | Understand how the project works |
| Phase 2 | Join Discord, observe conversations, sit in on weekly calls | Understand how requests arrive and priorities work |
| Phase 3 | Respond to simple queries on Discord (with review) | Start being known to Goonj's team |
| Phase 4 | Handle bug reports and support independently | Goonj's team trusts you for day-to-day issues |
| Phase 5 | Lead parts of the weekly call, propose solutions, handle estimation | Primary operational contact for Goonj |

> Never promise a timeline or solution you haven't verified. "Let me check and get back to you" is always better than a wrong answer.

---

## Part 5: Your First Weeks

### Week 1: Day-by-Day Plan

Week 1 is about building understanding — not writing code. By the end of this week, you should be able to explain Goonj's operations, how the CRM supports them, and how all the flows connect.

| Day | What you do | Outcome |
|-----|------------|---------|
| Day 1 | Read the Stakeholder Context and Project Goal documents. Read this Onboarding Guide end to end. Read the Operational Flows section of the Architecture document. Note every question that comes up — just collect them. | Full project context in your head. A list of questions ready. |
| Day 2 | Read CiviCRM's User Guide (docs.civicrm.org) — focus on Contacts, Activities, CiviContribute, CiviMail, Search Kit, and Extensions. Get access to GitHub and Google Chat (Goonj channel). Bring your Day 1 questions to the technical lead for clarification. | You understand CiviCRM's core concepts. Questions answered. Access to GitHub and Google Chat. |
| Day 3 | Set up the local development environment using the project README (installation.md). Clone the repo, import the database, configure settings. Get the local site running. | Local environment is working. You can log into the CRM. |
| Day 4 | Explore the CRM on your local setup. Browse contacts, create a test contact, register a test activity, open search kits, look at contributions, explore the Campaign Dashboard. Walk through the main flows manually. Read recent closed GitHub issues. | Hands-on familiarity with the CRM. You've seen the data model in action. |
| Day 5 | Start building your Goonj Flow Map — a document (spreadsheet) where you map every operational flow. For each flow (collection camps, dropping centers, institutions, volunteer journey, planned visits, QR codes, contributions, events, campaigns): what triggers it, what steps happen, what CRM entities are created, how they connect to other flows. | You're actively mapping the system. Gaps in understanding become visible. |
| Day 6 | Continue the Flow Map. Explore the codebase — identify custom extensions, match goonjcustom's service classes to the flows you've mapped. Ask the technical lead to walk you through one recent feature or bug fix end-to-end. | Flow Map connects operations to code. You can point to which service handles which flow. |
| Day 7 | Finalize the Flow Map and share with the technical lead for review. Get added to Discord and the weekly client call. Observe how Goonj's team communicates and what their priorities are. | Flow Map reviewed. Validated understanding. Connected to all channels. |

> The Flow Map you create in Days 5–7 is not just a learning exercise — it becomes documentation that didn't exist before. Share it, refine it, keep it updated.

### Week 2: First Contribution

1. Pick up a small, well-defined task from the GitHub board
2. Build locally, test, deploy to staging, verify, submit for review
3. Focus on doing it correctly — not quickly
4. After your first task is merged, pick up a second. Increase complexity gradually

### Week 3: Build Depth

1. Take on progressively more complex tasks
2. Start observing patterns: which areas generate the most bugs? Which workflows are fragile?
3. Begin participating in Discord conversations (with review from the technical lead)
4. Start forming your own view of what the CRM needs — not just what's assigned
5. Update your Flow Map with anything new

### Week 4 and Beyond

By now you should be handling tasks independently and starting to see the bigger picture. The transition from "doing assigned tasks" to "noticing what needs to be done" is the signal that onboarding is working.

---

## Part 6: What You Are Inheriting

This project has been run by a single developer handling the entire lifecycle. Here is an honest picture.

### What Is in Good Shape

- AWS infrastructure is stable and cost-controlled
- The engagement with Goonj is positive — cooperative and adaptive
- Core CRM functionality works — contacts, activities, campaigns, contributions
- Email campaign management is sorted — batching and scheduling in place
- GitHub board is active. Local, staging, and production environments are working

### What Needs Attention

- Performance: the single biggest issue. You will encounter it with search kits and large datasets
- Storage: server is nearly full. Media uploads consume most space
- Data quality: duplicates, missing data, incorrectly typed contacts
- Some custom code doesn't follow CiviCRM patterns, causing issues during upgrades
- Documentation is minimal. As you learn, document what you find

### What Has Never Been Done

- CRM success metrics: no one has shown Goonj what the CRM has enabled
- Consolidated volunteer tracking across all touchpoints
- Data archival for old activity logs

> Your fresh eyes are an asset. When you find something wrong, inefficient, or confusing — write it down.

---

## Part 7: How This Role Fits (The E-Myth Principle)

At ColoredCow, we use a framework from The E-Myth Revisited by Michael Gerber. Every role has three types of work:

- **The Technician:** Writes code, fixes bugs, deploys, configures. Hands-on execution.
- **The Manager:** Plans work, tracks capacity, reviews code, ensures quality. Coordination.
- **The Entrepreneur:** Thinks about what the CRM should become, proposes solutions beyond the immediate task. Strategic thinking.

You start as a Technician. Over time, you take on Manager responsibilities. Eventually, you develop the Entrepreneur perspective — which is where ColoredCow's partnership role with Goonj comes alive. This onboarding is the first step in separating these roles so the project is never bottlenecked on one person again.

### What This Creates for the Technical Lead

As you take on Technician work, the technical lead gains room for: performance architecture, CRM success metrics, solution design, and growing the technology partnership with Goonj beyond just CRM maintenance.

---

**Prepared by:** Tarun, Developer & Technical Lead (ColoredCow)