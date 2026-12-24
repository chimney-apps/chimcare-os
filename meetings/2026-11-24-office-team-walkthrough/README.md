# Workiz replacement: office team walkthrough

- **Date:** 2026-11-24
- **Length:** about 102 min
- **Attendees:** Eli Perez (owner); Ben (leads and repairs, West Coast); Tomi (repairs manager: crews and materials); Liza (office manager, East Coast: Chicago and Boston); Inbal (permits and property management, did not speak); Mendy Landa and Shlomi (ZL Tech Solutions)
- **Source:** Wispr Flow meeting recorder (automatic transcript, summary and speaker labels).

> The automatic speaker labels are unreliable. Ben's label also covers Tomi, "Speaker 3" and "Speaker 4" are mostly Liza early on and Mendy from about 40:00, and "Mendy Landa" also includes other speakers. The summary below attributes statements from their content.

[Full transcript](transcript.md) · [Audio recording](recording.ogg)

## Summary

ZL Tech walked through Chimcare's daily Workiz workflow with Eli and the office team. Most of the time went to repairs and production, which the team says Workiz covers only 15% to 20% of.

### Statuses and office roles
- Job statuses today (Liza):
  - **Submitted:** scheduled for a future date.
  - **In progress:** assigned to a tech.
  - **Pending:** a repair waiting to be scheduled, typically after the customer left a deposit.
  - **Done pending approval:** work finished, waiting for payment.
  - **Done:** the job goes into the tech's payroll.
- Liza handles users and permissions, customer communication, disputes, complaints and price-book updates.
- Callbacks as tasks exist on Ben's account, but not every Workiz account has tasks.

### Franchises, service areas and tax
- One main account, Chimcare LLC, with a franchise sub-account per region, mostly one per state. Washington, Portland and California were added recently. Chicago covers Wisconsin and Illinois; Boston covers several areas, including Rhode Island and Springfield.
- Service areas are drawn by mileage from a point, and possibly by zip code.
- Techs see only their own franchise. Dispatch and management switch between accounts. Each region's money goes to a different bank account.
- Tax varies inside a franchise (Portland has none; Chicago has restrictions). Whether an item is taxed depends on service vs product and is set on the price-book item.

### Goals and phasing
- Ben: Workiz covers 80% to 90% from marketing to a booked lead, but only about 15% to 20% from sale to collected money. Repair projects reach $30,000 to $50,000 and involve masonry crews plus subcontracted roofers and drywall. Target: 60% to 70% of repairs covered at launch, 90% in the final product.
- Eli: phase 1 copies Workiz one to one, so the system looks like Workiz and the office's process does not change, plus small but necessary improvements, especially for repairs. Phase 2 is a longer list of features.
- Eli: build additions on top of the existing features, and let each manager choose how to work, since Liza works differently from the Seattle team.

### From sale to repair, and matching crews
- A sale closes either on the spot or by follow-up after one to two weeks, then a deposit is taken.
- Simple masonry (crowns, flashing) uses warehouse stock, and about 90% to 95% of it finishes the same day or the next. Workiz handles this well.
- Complex jobs move between an in-house crew, a senior crew or a subcontractor, back to the crew, and then the tech, over two weeks to a month.
- The vision: price-book items are marked in-house, subcontractor or both, by category (gas, brickwork, piping, roof), not item by item. The system then suggests the qualified crew with the earliest opening.
- Crews have no territories; they work all of Washington.
- Assignment stays manual (10 to 20 crews). Sick-day changes are handled by a phone call, usually from the tech who sold the job, never by an automatic email.

### Multiple visits and tasks
- Tomi: Workiz allows only one visit per job, so he opens tasks instead. The job screen then lists everyone without saying who does what, and a crew member who has a task but is not on the job cannot see the address or photos.
- Proposed: a Visits tab with several visits per job, each with its own crew, date and note, and each showing the job's details. Assigning line items to each visit comes later.
- Liza sequences crews by hand, masonry first and then gas, with at most two crews per job. Ben says crews could also work in parallel.
- Loose ends (removing plastic covers, final cleaning) are tracked in Tomi's own tool from the daily photos. Tasks must stay alongside visits.
- Mendy described work that branches and runs in parallel, then rejoins in a final cleanup task.

### Materials
- The flow they want: give the customer an estimated date from known lead times; Tomi's daily ordering pass (2 to 4 pm); the supplier's ETA; then the final install date once every supplier has delivered.
- Per order: order number, pickup or shipped, carrier and tracking number (UPS, XPO), and an alert if a part is not marked as arrived a few days before the job.
- About 4 regular suppliers, 15 to 20 minutes away. Most custom items are in the supplier's stock and picked up by the crew. Routine items come from Amazon and Home Depot. Flue tiles come in pallets of 50 and are reordered about monthly in season.
- The PO sent to the supplier is the job number, and the supplier adds its own order number. A dispatcher attaches supplier invoices from email to jobs by PO, by hand.
- A default ETA per supplier was suggested; predictions can come later from collected data.

### Commissions, payroll and duplicated jobs
- Commission is set per user as a percentage, with bonus tiers, or as a flat amount per job (for example $300 instead of 25%). The team is happy with this.
- The job stays open until the final payment, and only then is commission paid, even for the cleaning.
- Only dispatchers and managers can change job dates or statuses; techs cannot.
- Changing the date of a done job pays the tech again. Workiz recently added a "paid to tech" flag.
- About 90% of duplicated jobs happen because commission was already paid and more work was then approved. Callbacks are the other cause: the original tech is gone, and it is a returning customer, not a new paid lead.
- Eli: duplicates make the numbers lie (10,000 jobs reported against 7,000 real ones) and distort the close rate and the roughly $150 cost of acquiring a customer.
- Proposed: a "commission paid" flag per line item with a pay period. Statistics count per chimney or address, since the warranty is per chimney.

### Customer payments
- Zelle is about 1% to 3% of payments, ACH through the Workiz link 7% to 10%, and checks and cards about 80% to 85%. Liza says the East Coast now mostly pays by Zelle, and many Chicago customers use Apple Pay.
- Customers avoid the 3% card surcharge, which can reach $600 to $800. Chimcare also pays a card fee to Workiz, which the team sees as a major cost.
- There is a single Zelle account, which lands in Boston, so money for other regions is moved by hand. An unfamiliar company name on Zelle ("Capital Local Services") cost Ben a job.
- The check-deposit app is very useful, and its vendor is open to integrating with the new system.

### Reports, Tomi's grid, statuses and tags
- Reports: the main wish is accurate statistics, which depends on clean data entry.
- Tomi's grid reads the Workiz API: a weekly view of all repair crews, with tasks pulled in automatically, and parts and scope of work with who does each piece (crew, subcontractor or salesperson). It imports only pending and in-progress jobs. It is read-only and rate-limited, refreshes every 5 to 10 minutes, and cannot write tags through the API.
- Seattle alone has more than 200 open repairs, handled by three managers through tags of up to 30 characters.
- Permits: three permit jobs last month, each taking one to one and a half months. Tomi, Inbal and Ben each track their own part.
- Workiz Projects is unusable, and custom statuses exist only under Leads.
- Requirement: unlimited status lists ("stations") per manager, including Inbal's property-management lists (measurements only, collecting money only, cleanings and assigning a tech). One job can be in several managers' lists at once. Admins control who sees which lists.
- Liza wants tags kept but limited, with manager approval for new ones.

### Integrations, subcontractors and separating repairs
- Monday turns all email into ticket-style threads (leads, complaints, updates) and works well; it stays.
- Zapier appears unused. Wanted: when a customer texts the Workiz number, text every tech on the job, because dispatchers missed messages in recent weeks.
- Online booking is a Workiz snippet on the websites.
- Subcontractors: field visibility switched on or off per group, not per user. They should see photos, measurements, date and brand, so they can quote faster. Whether they see the address is unresolved: the same speaker said both.
- Liza recalled an old repairs-only Workiz account. Someone proposed separate day-to-day and repair schedules that can also be viewed together. Not decided.

### Technician app
- Price book: today access is all or nothing, with no record of who changed what. Wanted: techs edit images and text only inside an estimate.
- Wanted: a daily route view to cut driving (example: leads at 8 and 12 in one zip code, with a 10 o'clock lead 40 minutes away).
- New techs see repair-crew visits on their own schedule and think they have to go back.
- Liza: the finance screen is clumsy, there is no one-click receipt or invoice, and photo uploads are limited.
- Techs to interview: Yarden, Mikey and Omri.

### Open questions
- What is the "ריפבורד" (repair board or rep board) mentioned at 50:16 as something that should live in the tech app?
- Separate repair schedule, or one schedule with filters and overlapping views?
- Do subcontractors see the job address?
- Keep restricted tags, replace them with status lists, or both?
- What counts as one customer for statistics: chimney, address or customer name? How are callbacks and returning customers counted?
- Should material ETAs be automated or predicted? What happens with routine stock reordering?
- Apple Pay and Tap to Pay depend on the payment processor, which is not chosen.
- Zelle per region or company: outcome of Chimcare's check with the bank.
- Which check-deposit app, and on what integration terms?
- What techs actually see in the Workiz app today; even the admins are not sure.
- Which reports exactly, and what level of user permissions.
- Meeting cadence: monthly (Chimcare) or every two weeks (ZL).

### Next Steps
- Start development with Eli (ZL Tech).
- Interview technicians about the app, then hold a follow-up on what techs should not see (Mendy, with Ben and the team).
- Check Zelle per region or company with the bank (Chimcare office, internally).
- Set up regular meetings; everyone keeps a list of topics for the next one (all).

### Decisions Made
- The inspection report goes inside the same technician app.
- Tasks stay alongside visits.
- Crew assignment and sick-day rescheduling stay manual and personal.
- Phase 1 copies the Workiz workflows, plus the necessary repair improvements.
