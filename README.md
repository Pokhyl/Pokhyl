# Hi, I'm Vitalii

Automation / Integration Specialist focused on practical business workflows.

I build automations with **n8n**, APIs, webhooks, Postgres, Google Sheets, Telegram, and AI-assisted workflow logic.  
My focus is on lead intake, email and notification flows, data validation, routing, logging, and reliable process automation for small businesses.

## What I build

- Lead intake and qualification workflows
- CRM and Google Sheets automations
- Telegram and email notification systems
- AI-assisted document and message processing
- Workflow logging, routing, and error handling
- Business process automations with structured data flow

## Featured Projects

### 1. [MCP Business Operations Hub](https://github.com/Pokhyl/mcp-business-operations-hub)

Production-oriented, self-hosted MCP gateway that gives an AI client controlled access to real business systems through explicit read-only tools instead of unrestricted account access. Built with n8n, PostgreSQL, Docker, OAuth2, Google Workspace APIs, GitHub API, and KeyCRM OpenAPI.

**Business value:** creates one secure interface for working with email, files, calendars, CRM data, operational databases, and source control while preserving least-privilege access, auditability, and provider boundaries.

**Highlights:**

- 17 production MCP tools
- Gmail, Google Drive, Google Calendar, GitHub, PostgreSQL, and KeyCRM integrations
- OAuth2-protected MCP gateway
- centralized audit logging with sensitive-field redaction
- read-only PostgreSQL role and least-privilege OAuth scopes
- KeyCRM customer search and manager analytics with synchronized PostgreSQL indexes
- automated validation of exported n8n workflows with GitHub Actions
- documented production acceptance, architecture, and operations runbook

### 2. [Production-Grade B2B Client Onboarding Platform](https://github.com/Pokhyl/b2b-client-onboarding-platform)

Reliable end-to-end client onboarding automation built with n8n, PostgreSQL, Redis, and Docker. The system receives Deal Won events, validates and persists onboarding data, manages client-data collection and manual approval, provisions the client through an external API, creates Google Drive and Calendar resources, sends notifications, retries recoverable failures, and prevents duplicate external operations.

**Business value:** provides a reusable architecture for automating multi-step onboarding while preserving idempotency, auditability, and controlled failure recovery.

**Highlights:**

- 8 coordinated n8n workflows
- PostgreSQL source of truth
- idempotent external operations
- retries and reconciliation
- Gmail, Google Drive, and Google Calendar integrations
- automated SQL and runtime testing

### 3. [n8n-cv-analyzer](https://github.com/Pokhyl/n8n-cv-analyzer)
AI-powered CV intake and evaluation workflow with structured extraction, scoring, routing, shortlist logic, and centralized error handling.

**Business value:** reduces manual CV screening, standardizes candidate evaluation, and creates a repeatable recruitment workflow.

### 4. [ai-admissions-desk-n8n](https://github.com/Pokhyl/ai-admissions-desk-n8n)
AI-assisted admissions workflow for lead intake, validation, deduplication, scoring, auto-reply, notifications, and task creation.

**Business value:** improves lead response speed, reduces manual triage, and supports consistent admissions processing.

### 5. [n8n-order-monitoring-alerts](https://github.com/Pokhyl/n8n-order-monitoring-alerts)
Order monitoring and alerting workflow with SLA tracking, cooldown control, incident key logic, event logging, and centralized error flow.

**Business value:** helps teams detect delayed orders faster, reduce alert noise, and maintain an auditable operations process.

### 6. [n8n-lead-notification-system](https://github.com/Pokhyl/n8n-lead-notification-system)
Lead notification workflow using validation, filtering, Google Sheets trigger logic, and Telegram delivery.

**Business value:** speeds up manager response and reduces missed incoming leads.

## Tech Stack

- **Automation:** n8n, MCP
- **Integrations:** REST APIs, webhooks, HTTP workflows, Gmail, Google Drive, Google Calendar, GitHub, KeyCRM
- **Data:** JSON, structured mapping, validation
- **Storage and queues:** PostgreSQL, Redis, Google Sheets
- **Local infrastructure:** Docker Compose
- **Authentication:** OAuth2, API credentials
- **Notifications:** Telegram, email
- **Reliability:** idempotency, retries, reconciliation, centralized error handling, audit logging
- **Workflow design:** routing, logging, deduplication, structured failure recovery

## What I'm looking for

I am looking for a **trainee / junior role** in:
- Automation
- Integrations
- Workflow support
- Business process automation

I am also open to small freelance tasks and practical automation projects.

## Contact

- Email: **pokhylvitalii@gmail.com**
- GitHub: **https://github.com/Pokhyl**
