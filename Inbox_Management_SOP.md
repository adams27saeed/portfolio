# Inbox Management SOP
**Prepared by:** Sa'eed Adams, Operations & Project Support
**Purpose:** A standard process for managing a client's inbox so replies go out faster, nothing gets dropped, and the inbox stays clean and easy to act on.

---

## 1. Objective

Keep the inbox at or near zero unsorted emails, make sure nothing time-sensitive is missed, and give the client a quick, clear summary of what needs their attention and what has already been handled.

---

## 2. Label Structure

Every inbox is organised into five working labels:

| Label | Purpose |
|---|---|
| **Action: Client** | Only the client can respond (decisions, approvals, personal replies) |
| **Action: VA** | I can handle it directly (scheduling, routine replies, data entry) |
| **Waiting on Reply** | Sent, waiting for a reply from someone else |
| **FYI** | No action needed, kept for reference |
| **Archive** | Fully resolved, kept for search only |

---

## 3. Daily Triage

1. **Check the inbox at least every 2 business hours.** Every new email is sorted within 2 business hours of arriving.
2. **Sort straight away** into one of the five labels. Nothing stays in the main inbox once it has been read.
3. **Tag urgency:** 🔴 Today / 🟡 This week / 🟢 No rush.
4. **Clear everything under "Action: VA" the same day.** Draft replies, book meetings, forward to the right person, update trackers.
5. **Draft replies for "Action: Client" emails** where possible, so the client only has to check and send.

---

## 4. Daily Summary to Client

At the end of each working day the client gets a short summary on Slack, WhatsApp or email (whichever they prefer):

> **Inbox Summary, [Date]**
> - 🔴 Needs your input today: [one line each]
> - 🟡 Needs your input this week: [list]
> - ✅ Handled today: [count and short description]
> - ⏳ Waiting on: [replies still outstanding from others]

The client stays up to date without having to open the inbox.

---

## 5. Response Times

| Type | Target |
|---|---|
| Sorting new email | Within 2 business hours |
| Urgent or time-sensitive email | Actioned within 1 business hour of being spotted |
| Replies sent on the client's behalf | Drafted within 4 business hours, sent within 1 business day |
| Follow-up on "Waiting on Reply" | After 3 business days with no response |

If I'm unavailable (exams, leave), the client is told in advance and the summary notes anything that will be slower than usual.

---

## 6. Escalation

Send straight to the client, outside the normal queue, if an email involves:
- Legal, contract or money commitments
- Anyone on the client's VIP list (agreed during onboarding)
- Anything the sender marked as urgent
- Anything I'm not sure how to handle. I never guess on the client's behalf.

---

## 7. Automations

Simple rules that take the repetitive sorting off the table:

- **Auto-labelling filters:** emails from known senders or with set keywords (invoices, bookings, newsletters) are labelled automatically in Gmail or Outlook.
- **Newsletter and promo filter:** marketing emails skip the inbox and go straight to FYI.
- **Daily summary draft:** an n8n workflow pulls the day's labelled emails and builds the summary in section 4, ready for me to check and send.
- **Follow-up reminder:** anything in "Waiting on Reply" for 3 business days is flagged automatically.

Everything automated is still checked by me. Automation handles the sorting, not the judgement.

---

## 8. Weekly Review

Every Friday:
- Archive everything resolved that week
- Follow up on anything still in "Waiting on Reply"
- Check the labels and filters are still working for this client, and adjust if their inbox has changed

---

## 9. Access and Privacy

- I use delegated access or a shared login set up by the client. I never ask for or store their main password in chats or documents.
- Client emails are never forwarded to personal accounts or shared outside the agreed tools.
- Access is removed the day the work ends.

---

## 10. Tools

- Gmail or Outlook labels and filters (the client's existing setup, no new software forced on them)
- A shared tracker (Google Sheet or Notion) for anything that needs follow-up beyond today
- Calendar access for booking meetings
- n8n for the summary and follow-up automations

---

*This SOP is a template. It's adjusted for each client during onboarding based on their email volume, industry and how they like to communicate.*
