# Daily Inbox Summary (n8n)

**The problem:** Busy clients don't want to open their inbox to find out what needs them. They want one short message at the end of the day.

**What this does:** Every weekday at 17:00 it reads the day's emails, groups them using the labels from my [Inbox Management SOP](../../Inbox_Management_SOP.md), and emails a clean summary.

## How it works

1. A schedule trigger fires at 17:00, Monday to Friday (South African time).
2. n8n pulls the inbox's labels so it can match label names.
3. It gets every email from the last 24 hours, skipping promotions and social.
4. A code step sorts them into:
   - 🔴 Needs your input today (`Action: Client` + `Today`)
   - 🟡 Needs your input this week (`Action: Client` + `This week`)
   - ✅ Handled today (`Action: VA` or `Archive`)
   - ⏳ Waiting on (`Waiting on Reply`)
   - plus a warning if anything is still unsorted
5. The summary is emailed, ready to check and forward to the client.

```
17:00 weekdays → Get labels → Get today's emails → Build summary → Email it
```

## Setup

1. In n8n, go to **Workflows → Import from file** and choose `daily-inbox-summary.json`.
2. In Gmail, create the labels: `Action: Client`, `Action: VA`, `Waiting on Reply`, `Archive`, `Today`, `This week`.
3. Open the **Settings** node and set `sendTo` to the address that should receive the summary. Label names can be changed there too.
4. Connect your Gmail credential on the three Gmail nodes.
5. Run it once manually to test, then turn it on.

## Testing checklist

- [ ] Label a few test emails and run the workflow manually
- [ ] Each email lands in the right section
- [ ] The unsorted warning shows when an email is left in the inbox
- [ ] Summary arrives at 17:00 on a weekday

---
Built by Sa'eed Adams · [LinkedIn](https://www.linkedin.com/in/saeedadams)
