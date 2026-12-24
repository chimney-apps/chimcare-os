# Workiz replacement: first discovery call

- **Date:** 2026-11-19
- **Length:** about 91 min
- **Attendees:** Eli Perez (owner, Chimcare LLC); Mendy Landa (ZL Tech Solutions); Shlomi (ZL Tech Solutions)
- **Source:** Video recording, transcribed with ElevenLabs Scribe (speaker diarization). Speakers were matched to names by hand, and some answers are attributed to the wrong person (for example, several of Eli's answers around 29:00 are labelled Mendy). Brand names are often garbled in the transcript.

[Full transcript](transcript.md) · [Audio recording](recording.ogg)

## Summary

First discovery call about replacing Workiz. Mendy and Shlomi walked Eli through a screen-by-screen map of one Workiz account (Safe Chimney) and marked each feature must, nice or not needed. The feature-by-feature verdicts are listed at the end.

### Online booking and Google Local Services
- The Workiz booking widget is basic: customers cannot manage their own booking.
- Capacity is capped per time window, not per technician. Example: if 8 jobs are allowed from 8 to 10, the next customer is pushed to a later window. Techs are assigned the day before, not weeks ahead.
- The widget runs on the brand websites.
- Google Local Services booking (pay-per-lead ads) is a must. It needs an integration through a partner that Google already works with.

### Payments, fees and processors
- Tap to Pay on the tech's phone is a must, with no physical card reader. Eli sees it as safer against disputes than keyed cards.
- Mendy warned that a company smaller than Workiz may not get access to integrations like Tap to Pay. Eli wants to choose the processor later and expects their volume to help.
- Fees on this account: about $87k on $3.3M processed. Total volume is about $4.4M, but much of it is paid by check. About $23k is lost to chargebacks. A better processing rate is worth more than the chargebacks.
- No processor is chosen. Shlomi suggested Sola Payments (formerly Cardknox) and will send an introduction.
- Keep the 3% card surcharge, with the option to raise it to 3.5%. Eli wants an option that pushes customers to ACH; Stripe ACH (about 0.8%, capped at $5) and Plaid came up.
- Hosting is estimated at about $100 a month at most.
- Consumer financing is a must. Wisetack is used today and is preferred.
- Zelle is recorded by hand, with proof attached by whoever handles closings. Check payment is a must, and Eli can introduce a check-integration provider.

### Brands, lead sources and accounts
- About 7 brands. The job's brand sets the logo and details on estimates. Eli called this one of the most important features, and said Workiz does it poorly.
- The marketing channel (for example Google Ads or Google Business Profile, per brand) is the lead source. It is used to compare spend with return, and each channel belongs to one brand. Dispatch sets it, and has entered it in more detail since last month.
- Parent account, sub-accounts and an account switcher are a must. Separate job numbering per account is important. Service areas are used.

### Leads
- Website forms send email to a Workiz address that creates a lead. The full Workiz web form was never used.
- Lead statuses: must. AI email parsing: nice. The legacy email parser: not needed.

### Monday, internal tools and QuickBooks
- Monday is used only for tickets: 20 to 40 email addresses feed one board for customer service and complaints. The office is building a replacement, and Eli suggested ZL take it over. The same applies to reports. Eli offered access to the internal tools spread across Vercel and GitHub.
- QuickBooks is used to write checks, and the Workiz sync adds nothing. Eli wants parts and labor costs per job, entered by the production manager. QuickBooks sync: nice, pending the accountant.

### Phone and messaging
- All customer service runs in AirCall. Keep it and integrate through its API.
- Must: number masking, smart callback, voicemail and alerts, call recordings, two-way SMS, an inbox with quick replies, appointment reminders.
- Not needed: missed-call text back, call groups, revenue per call. Call tracking per ad group is not used.
- Mendy is building his own AI phone answering; the Workiz one was stopped.

### Jobs and schedule
- Must: job list and statuses (more statuses needed), sub-statuses, several techs per job, tags, photos, activity timeline, schedule and timeline views, drag to reschedule, unscheduled pane, filters, business hours, and a map that jobs can be assigned from.
- The commission always goes to one person, the salesperson. Others follow the job. Installation crews see the job without prices.
- Nice: recurring jobs, time in status, payment plans (handled today with a tag and a phone call), a custom-field builder, route planning, AI slot suggestions by zip code, clock in/out.
- Tasks sit on jobs (for example "collect money"). Checklists are used. Time off is used for vacations and holidays.

### Clients, estimates and invoices
- Clients, the client page and multiple addresses: needed. Parent clients, billing flags, saved cards and client custom fields: nice.
- Estimates are a must: good/better/best options, sending, a client portal to approve and pay a deposit, converting to a job, and deposit settings of 30% to 50%.
- Workiz's estimate follow-up does not work for them: a job marked done goes into that week's payroll and disappears for the tech, and reopening it moves the payment. Marked nice.
- Invoices: list, partial payments and disputes are a must. Refunds: yes. Tips: nice.

### Price book and tax
- Items, item details and item custom fields: must. Bulk price and cost adjust, and discounts: yes. Categories: nice. Inventory, truck stock and purchase orders are not used.
- Tax today: a default rate (10.2%) is applied and lowered when a customer objects (for example to 8.2%), then remitted monthly. Eli asked for rates by county or zip code. Shlomi noted that a zip code alone is not accurate enough and described caching a paid tax lookup by 9-digit zip.

### Automations, reports and integrations
- The automation-builder screen moves to a later phase. First come an API, webhooks, and an MCP server so automations can be set up with an AI agent. Tom already fires webhooks from tags (for example, "estimate approved" sends an email to order parts).
- Wanted automations: estimate follow-up after a week and unpaid-invoice reminders. The collect-payment SMS to the tech, triggered by a tag, runs today.
- Reports: dashboard, current reports and export are needed. A report builder is not needed in the first stage, but Eli wants full insight into the business.
- Not needed: Zapier, Mailchimp, CompanyCam, QuickBooks Desktop.

### Users and technician app
- Users, subcontractor users, permissions and data scoping: needed. User skills, areas and availability: not needed.
- Techs work only in the app, so the app is a must. The inspection-report app will be merged into it: one app with role-based views, built offline-first.
- GPS check-in, "on my way" texts, checklists, on-site estimates, signatures and collecting payment are needed.

### Not used today
- Review requests, email and SMS campaigns, Google reviews, the lead funnel dashboard, equipment tracking and support chat.
- Memberships: Eli first said they are needed (24:01). They were later marked as a draft (75:39) without his confirmation, so this is still open.

### Open questions
- What happens to the roughly 60% of inbound calls that are missed? Eli is checking.
- What reads the task emails sent from Tom's address?
- Which payment processor, and whether it supports Tap to Pay.
- How the office is organised, the job lifecycle, and which outside systems depend on Workiz. These were left for the session with the office team.
- Whether ZL takes over the office's Monday replacement and the internal report tools.
- Whether a detailed QuickBooks sync would help or hurt the accountant.

### Next Steps
- Send an introduction to Sola Payments (Shlomi).
- Send Eli the link to the feature map so he can answer the remaining items (Shlomi).
- Check how missed inbound calls are handled (Eli).
- Give access to the internal tools: the ticketing replacement and reports (Eli).
- Introduce the check-payment provider (Eli).
- Hold a session with Ben, Liza, Tommy and the office team on daily workflow and Workiz dependencies (all).

### Decisions Made
- Two phases: first move to a system as close to Workiz as possible, then add features.
- Keep AirCall and integrate with it.
- Tap to Pay on the phone only, with no card hardware. The processor is chosen later.
- One role-based technician app, built offline-first, with the inspection app merged in.
- Automations come through the API and webhooks first, and the builder screen later.

## Feature verdicts

Times point into the transcript (minutes:seconds).

| Area | Feature | Verdict | Time |
|---|---|---|---|
| Booking | Online booking widget, capacity per time window | must | 2:17, 57:12 |
| Booking | Google Local Services booking | must (needs a Google partner) | 15:20, 57:14 |
| Leads | System-created jobs | needed (not answered clearly) | 57:14 |
| Leads | AI email parsing | nice | 57:36 |
| Leads | Lead list and pipeline | needed | 57:58 |
| Leads | Lead statuses | must | 58:32 |
| Leads | Legacy email-to-lead parser | not needed | 58:46 |
| Leads | Workiz web form | not needed | 59:03 |
| Leads | Ad groups / lead sources | needed | 59:06 |
| Payments | Tap to Pay | must | 4:19, 52:15 |
| Payments | Physical card reader | not needed | 52:14 |
| Payments | Card surcharge 3%, up to 3.5% | wanted | 20:25 |
| Payments | Option that pushes customers to ACH | wanted | 21:30 |
| Payments | Consumer financing (Wisetack) | must | 48:23 |
| Payments | Check payment | must | 49:57 |
| Payments | Refunds | yes | 50:52 |
| Payments | Disputes | must | 50:55 |
| Payments | Payout timing control, instant payout | not needed | 51:46 |
| Payments | Card expenses | not used | 52:23 |
| Commissions | Performance pay / commission report | keep | 6:02, 69:54 |
| Commissions | One commission owner, others follow the job | wanted | 30:41 |
| Commissions | Installation crews see no prices | wanted | 31:14 |
| Phone | Business phone numbers in the system | yes | 53:01 |
| Phone | Call flow | nice (AirCall at the start) | 53:35 |
| Phone | Number masking | must | 53:54 |
| Phone | Smart callback, voicemail and alerts, call recordings | must | 54:13 |
| Phone | Call log from AirCall | yes | 54:35 |
| Phone | Revenue per call, call groups | no | 54:39, 55:15 |
| Phone | Call tracking per ad group | not used now | 55:05 |
| Phone | Blocked callers | nice | 55:20 |
| Phone | AI call insights | not now | 55:27 |
| SMS | Two-way SMS, inbox, quick-reply templates | must | 55:34 |
| SMS | AI smart compose, team group chat | nice | 55:46 |
| SMS | SMS compliance, notification rules | yes | 56:12 |
| SMS | Client appointment reminders | must | 56:34 |
| SMS | Missed-call text back | no | 56:46 |
| SMS | AI receptionist | unclear | 56:53 |
| Jobs | Job record, list and statuses (more needed) | must | 28:22, 29:43 |
| Jobs | Bulk actions | used | 28:58 |
| Jobs | Job quick view, duplicate job | used | 29:10 |
| Jobs | Recurring jobs | nice | 29:31 |
| Jobs | Sub-statuses | used | 30:11 |
| Jobs | Time in status | nice | 30:21 |
| Jobs | Multiple techs per job | must | 30:27 |
| Jobs | Tags, photos and attachments | very important | 31:35 |
| Jobs | Activity timeline | important | 31:47 |
| Jobs | Internal notes | not necessarily | 32:20 |
| Jobs | Job types | yes | 32:37 |
| Jobs | Printed documents with brand details | yes, redesigned for brands | 32:42 |
| Jobs | Custom field builder | nice | 35:07 |
| Jobs | Equipment | not relevant | 33:47 |
| Jobs | Payment schedule / plans | nice | 34:05 |
| Schedule | Schedule, timeline view, drag to schedule, unscheduled pane, filters | must | 35:49 |
| Schedule | Schedule settings, business hours, quick view | must | 37:22 |
| Schedule | Time off | used | 37:46 |
| Schedule | Route planning | nice | 38:24 |
| Schedule | Map, assign jobs from the map | must | 38:43 |
| Schedule | Tech GPS | depends on the app | 39:05 |
| Schedule | AI scheduling suggestions by zip code | nice | 39:19 |
| Schedule | Tasks on jobs, checklists | used | 39:55, 40:32 |
| Schedule | Clock in/out | nice | 40:46 |
| Schedule | Workiz Projects | not used | 41:09 |
| Clients | Clients, client page, multiple addresses | must | 41:30 |
| Clients | Parent clients, billing flags, saved cards, custom fields | nice | 42:23 |
| Clients | Duplicate merge | not needed at the start | 43:42 |
| Estimates | Estimates, options per job, good/better/best | must | 44:22, 45:57 |
| Estimates | Saved templates | unclear | 46:13 |
| Estimates | Send, client portal approve and deposit, convert to job | must | 46:56 |
| Estimates | Status and reminders | used | 47:46 |
| Estimates | Standalone estimate | nice | 47:58 |
| Estimates | Deposit settings 30% to 50% | must | 48:09 |
| Invoices | List and KPIs, partial payments and balance | must | 49:18 |
| Invoices | Tips | nice | 49:35 |
| Price book | Items, item details, item custom fields | must | 59:13, 60:06 |
| Price book | Bulk price and cost adjust, discounts | yes | 59:21, 60:26 |
| Price book | Categories | nice | 59:37 |
| Price book | Groups and bundles | not really used | 59:49 |
| Price book | Tax rates by zip code or county | yes | 60:31, 62:17 |
| Price book | Inventory, truck stock, purchase orders | no | 62:34 |
| Automations | Automation builder screen | nice, later phase | 63:42 |
| Automations | Estimate follow-up, post-payment review text | nice | 67:00 |
| Automations | Collect-payment SMS to the tech | keep | 67:28 |
| Automations | Webhooks | needed | 67:56 |
| Reports | Home dashboard, current reports, export | yes | 68:26 |
| Reports | AR aging | nice, not now | 69:13 |
| Reports | Report builder | not in the first stage | 69:36 |
| Integrations | QuickBooks Online | nice | 70:43 |
| Integrations | QuickBooks Desktop, Zapier, Mailchimp, CompanyCam | not needed | 70:48 |
| Team | Users, subcontractor users, permissions, data scoping | needed | 71:26 |
| Team | User skills, area, availability | no | 71:50 |
| Team | API access | needed | 72:09 |
| Accounts | Parent account, sub-accounts, switcher, company profile | must | 72:16 |
| Accounts | Service areas | used | 72:51 |
| Accounts | Job numbering per account | important | 73:15 |
| Navigation | Global search, create menu | yes | 73:38 |
| Navigation | Support chat, what's new | not needed | 74:14 |
| Documents | Document templates, e-signature | needed | 74:36 |
| Marketing | Review requests, lead funnel, campaigns, Google reviews | not used | 6:08, 76:11 |
| Memberships | Service plans and memberships | open (needed at 24:01, draft at 75:39) | 24:01 |
| Mobile | Technician app | must | 41:25 |
| Mobile | GPS check-in, "on my way", checklists, on-site estimates | yes | 76:46 |
| Mobile | Signature on the device | yes | 77:16 |
| Mobile | Collect payment (Tap to Pay only) | needed | 77:21 |
| Mobile | Personal timesheet, send job to a tech from the app | nice | 77:41 |
| Mobile | Office lists in the app, by role | yes | 79:10 |
| Mobile | Works offline | must | 80:30 |
| Mobile | Inspection app merged in | agreed | 26:12 |
