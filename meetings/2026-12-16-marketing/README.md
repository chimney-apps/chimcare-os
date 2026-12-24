# Workiz replacement: marketing and attribution

- **Date:** 2026-12-16
- **Length:** about 49 min
- **Attendees:** Dalton (development and marketing, Chimcare); Eli Perez (owner); Mendy Landa (ZL Tech Solutions); Shlomi (ZL Tech Solutions)
- **Source:** Wispr Flow meeting recorder (automatic transcript, summary and speaker labels).

[Full transcript](transcript.md) · [Audio recording](recording.ogg)

## Summary

A phased Workiz replacement is the priority, with two-way sync if feasible. The custom CRM would consolidate tools and tie Aircall bookings to jobs and marketing sources.

### Consolidation and current limits
- The goal is one platform for dispatch, rankings and competitions, technician performance, and marketing KPIs, including profitability.
- Two Workiz accounts have separate limits, and paying for API access was seen as poor long-term value. The replicated technician app still works, but its chain of connections is fragile.

### Dispatch and booking
- Aircall rotates incoming calls among dispatchers. The line name identifies the company, usually Safe Chimney or Chimcare, and sometimes Capital Local Company.
- Dispatchers manually tag Aircall calls and enter jobs in Workiz. Choosing among about 20 sources can lead to the wrong company or source, even with standardized line names such as Capital Local Google Ads.
- The proposed workflow would match existing customers by phone number and surface pending and past jobs, instead of relying on a manual existing-customer tag.
- For new jobs, dispatchers check a separate calendar for capacity by area. The proposed booking screen would suggest available times from the ZIP code without switching screens.
- Aircall transcripts can be pulled and may help automate post-call tagging. Dispatchers appear to use desktop notifications for incoming calls, but that wasn't confirmed.
- The proposed intake would create jobs automatically from emails, voice requests, and calls, leaving dispatchers to verify details, help customers, and reschedule when needed.
- Dispatchers currently call to confirm someone is home or the property is accessible. Automated text, email, or calls were suggested; timing examples varied between one day before, 12 hours before, and two hours before.

### Booking accuracy and marketing attribution
- Dispatch Control shows booking rates by dispatcher and coast using Aircall tags, not verified Workiz jobs. A displayed 65 may miss a job, so the dashboard is directional.
- Company and source are separate: Safe Chimney can be the company and Local Services Ads the source. Search ads and Local Services Ads have separate budgets.
- A chimney job can be $60 or 4,000. Misattributing a hypothetical $10,000 job can materially skew channel performance and where marketing puts its budget.
- The preferred approach is to derive company and source from the standardized Aircall number and verify the call outcome against the CRM, rather than asking dispatchers to reconcile records.
- Reliable attribution would help assess organic growth in two, three years. If over 50% of incoming work is paid, the business may be buying leads rather than building a defensible brand as acquisition costs rise.

### Technician performance
- The technician report uses cookie-based Workiz access to rank monthly sales and reported revenue company-wide or by region, such as Washington.
- Dispatch gets the job to a visit. Technicians get credit for deals closed or upsells at the property, not for scheduling the appointment.

### Custom CRM and migration
- The desired CRM would feel familiar to Workiz users but be easier for future maintainers to extend, with less reliance on recurring maintenance or the original builders.
- Workiz took almost a year to deliver one requested API endpoint after escalation to its CTO and two engineers. The new CRM aims for documented API coverage of everything in the app, plus MCP access for AI agents.
- The proposed rollout starts with one team while the rest stay on Workiz. Syncing changes in both directions adds work but would let teams switch gradually before retiring Workiz.
- A future buyer might be wary of a custom CRM, and certifications were raised as a possibility. Full API coverage was seen as the key to keeping data portable.

### Payment reporting
- The paid-total report pulls amounts by date from both Workiz accounts using cookies. It checked out at about 95%, with roughly 1,000 missing or extra, possibly due to later changes.
- One account would simplify totals, but checks and card payments are split between Workiz and other channels, and some payments may be missing from reporting.

### Lead forms and growth dashboards
- The proposed daily KPI would combine form and Aircall intake to count jobs across the company. Fewer than 10 jobs in one day could trigger a red flag or email to <@speaker:1>.
- Formspree forms are embedded on the website and sometimes Facebook. They capture GCLID, referrer, and session duration for attribution and support webhooks for integration.
- Formspree collects preferred times, usually within 48 hours, rather than booking live slots. Dispatch gets an email, enters the job in Workiz, and calls if the time isn't available.
- The Workiz form used for Local Services Ads shows calendar openings, but they may not reflect real availability because dispatch tries to group jobs in the same area.
- The regional dashboard concept tracks jobs, leads, revenue, completions, cancellations, and sales close rates by state or branch. It broke after a new area was added.
- Massachusetts ranked second in the example, informing budget choices. Wisconsin's nearly equal canceled and completed jobs raised a franchise-readiness concern.
- One Oregon ZIP code showed more jobs than Washington despite Washington being two times as big, illustrating why ZIP-level data matters for ad targeting.
- The dashboard concepts could be added later, but they show which data the CRM needs to capture from the start.

### Next Steps
- (<@speaker:1>) Ask how dispatch manages actual calendar capacity and available slots by area.
- (<@speaker:2>) Try to establish two-way sync for phased migration, subject to Workiz limitations.
