# Automated Quote Follow-Up System

An automated sales follow-up system that helps service businesses track outstanding quotations, re-engage potential customers and reduce missed sales opportunities.

[▶ Watch Video Demonstration](https://hassanbacha-ai.github.io/3.mp4) | [Try Interactive Demo](https://hassanbacha-ai.github.io/)

---

## The Business Problem

Service businesses regularly send quotations to potential customers but often struggle to follow up consistently.

A customer might be interested but forget to respond, need additional information or simply get distracted.

Without a reliable follow-up process, valuable sales opportunities can disappear.

## The Solution

I built an automated quotation follow-up system using n8n, Gmail and Airtable that monitors outstanding estimates, sends personalized reminders and tracks customer responses.

## Workflow Architecture

```mermaid
flowchart TD
    A[Hourly Trigger] --> B[Check Airtable Records]
    B --> C{Follow-Up Due?}
    C -->|No| D[Skip Record]
    C -->|Yes| E[Check Gmail Conversation]
    E --> F{Customer Replied?}
    F -->|Yes| G[Stop Automated Follow-Ups]
    G --> H[Flag for Human Review]
    F -->|No| I[Prepare Personalized Email]
    I --> J[Send Email Through Gmail]
    J --> K[Update Airtable]
    K --> L[Schedule Next Follow-Up]
```

## How It Works

### 1. Automated Quote Monitoring

The workflow runs hourly and checks Airtable for outstanding quotations that require follow-up.

### 2. Customer Reply Detection

Before sending a reminder, the system checks the existing Gmail conversation for customer responses.

### 3. Personalized Email Generation

The workflow prepares a relevant follow-up using the customer's name, quotation details and project information.

### 4. Email Delivery

Gmail sends the follow-up email, allowing customers to respond directly.

### 5. Automatic CRM Updates

Airtable records the follow-up activity and schedules the next eligible reminder.

### 6. Human Handoff

When a customer responds, automated reminders stop and the conversation is flagged for human review.

---

## Real-World Example

A roofing company sends a roof replacement estimate to a potential customer.

| Field | Details |
|-------|---------|
| Business | Ridgeway Roofing |
| Customer | Maya Bennett |
| Service | Roof Replacement |
| Quote Value | $8,750 |
| Estimate Sent | October 12 |
| First Follow-Up | October 15 |
| Next Follow-Up | October 19 |
| Status | Follow-Up Sent |

## Example Automated Email

**Subject — Your roof replacement estimate**

> Hi Maya,
>
> Did you get a chance to look over the $8,750 roof replacement estimate I sent on Monday?
>
> I’m happy to walk you through the materials or timing. Would a quick call tomorrow help?
>
> Thanks,  
> Jordan  
> Ridgeway Roofing

## Airtable CRM Tracking

The system maintains a centralized record of:

- Customer contact information
- Quotation details
- Gmail conversation IDs
- Follow-up counts
- Previous communication activity
- Upcoming follow-up dates
- Customer replies
- Follow-up status

## Technology Stack

| Technology | Purpose |
|------------|---------|
| n8n | Workflow orchestration |
| Gmail API | Email delivery and reply detection |
| Airtable API | CRM and quotation tracking |
| JavaScript | Business logic and data processing |
| Scheduled Triggers | Hourly monitoring |
| REST APIs | Integration between services |

## Reliability Features

- Reply detection before sending
- Scheduled execution
- API request pacing
- Retry and backoff handling
- Follow-up activity tracking
- Execution summaries
- Human review for customer responses

## Business Benefits

- Reduce missed sales opportunities
- Eliminate repetitive manual follow-ups
- Maintain consistent customer communication
- Improve quotation visibility
- Reduce unnecessary reminders
- Allow sales teams to focus on interested customers

## Suitable Industries

- Roofing companies
- Home improvement contractors
- HVAC businesses
- Solar installation companies
- Construction companies
- Digital marketing agencies
- B2B service providers

---

## Want to Convert More Outstanding Quotes?

I build customized sales automation systems that help businesses follow up consistently and manage their sales pipeline.

[View Full Portfolio](https://hassanbacha-ai.github.io/) · [Email Me](mailto:hshah2113@gmail.com) · [WhatsApp](https://wa.me/923102300629)
