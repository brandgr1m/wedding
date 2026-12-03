# Wedding HQ

## Wedding at a Glance

| Field | Value |
|---|---|
| Couple | Anthony Beherya + TBD |
| Date | TBD — targeting September or October 2027 |
| Venue | TBD |
| City | Chicago, IL |
| Guest count | 70–120 |
| Total budget | $40,000–$50,000 |
| Style / vibe | TBD |

---

## Skills Routing Guide

| I want to… | Command |
|---|---|
| Build a 12-month planning timeline + push milestones to Google Calendar | `/wedding-planner` |
| Track spending, scan Gmail for invoices, update the budget tracker | `/wedding-finance` |
| Find and vet vendors (photographer, florist, DJ, etc.) + draft outreach emails | `/wedding-vendor-scout` |
| Scan vendor Gmail threads, see who owes a reply, draft follow-ups | `/wedding-inbox` |
| Build the visual brand (colors, fonts, mood board) + design stationery/signage | `/wedding-creative-director` |

---

## Data & System

All live wedding data lives in this GitHub repo: **https://github.com/brandgr1m/wedding**

| File | What it tracks |
|---|---|
| `data/wedding.json` | Core details — date, venue, city, budget, style |
| `data/vendors.json` | Full vendor roster — status, pricing, contract, deposit, contact info |
| `data/budget.json` | Budget allocation + payment log |
| `data/guests.json` | Guest list + RSVP status |
| `drafts/` | Outreach emails staged for review before sending |
| `templates/vendor-outreach.md` | Base email templates per vendor category |

When running any skill, always read the relevant data files first so responses reflect current state. After taking actions (adding vendors, logging payments, updating statuses), write back to the data files and commit.

---

## Vendor Roster

| Vendor | Category | Contract | Deposit | Balance Due | Notes |
|---|---|---|---|---|---|
| — | — | — | — | — | No vendors booked yet |

*(This table is a quick-reference summary. The authoritative source is `data/vendors.json`.)*

---

## Key Decisions Log

| Date | Decision | Notes |
|---|---|---|
| — | — | — |

---

## Weekly Automations

Every **Monday at 8 AM**, two cloud agents run automatically:

1. **Wedding Inbox Scan** — checks Gmail for all vendor threads, flags unanswered messages and missing contracts/deposits, creates a Google Calendar status event for the week
2. **Wedding Finance Scan** — checks Gmail for invoices, receipts, and deposits from the past 7 days, summarizes new payments and upcoming balances

Results land in Google Calendar each Monday. Check the calendar event description for that week's summary.

---

## Autonomy Rules

Agents follow these rules when deciding whether to send immediately or save a draft:

| Action | Rule |
|---|---|
| First outreach to a new vendor | **Draft only** — save to `drafts/` for Anthony to review and send |
| Contract or payment discussion | **Draft only** |
| Follow-up to a vendor who hasn't replied in 7+ days | **Auto-send** |
| RSVP reminder to guests | **Auto-send** |
| Weekly status update to ssalib30@gmail.com | **Auto-send** |
| Any email involving a dollar amount | **Draft only** |
