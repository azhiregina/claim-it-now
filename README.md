# Claim It Now

**Parcel marked delivered but never arrived? Write the claim letters.**

**Live**: https://azhiregina.github.io/parcel-claim/
**Source**: a single HTML file. Download it, double-click it. No build step, no dependencies, no server.

---

## What it does

When a courier marks a parcel delivered and you never got it, you have to deal with three parties at once:

```
Seller     → ask for a refund or a replacement
Carrier    → ask for the POD, the GPS scan, and the claim deadline
Card issuer → chargeback, if the first two stall
```

Writing all three by hand takes an evening, and the first draft always leaves out the parts that matter.

This tool takes two steps and produces four ready-to-send things:

```
① Seller letter       replies fastest — they hate refunds
② Carrier letter      asks for the POD, the driver's GPS scan, the deadline in writing
③ Chargeback letter   with the timeline already laid out
④ Phone script        what to say, plus what to say back when they stall
```

---

## The one idea behind it

Most people's problem isn't "no evidence". It's that **the evidence looks like it's against them.** So the tool's core branch is not "do you have a photo" but **"what does the photo show"**:

```
Shared public area    → your best evidence: they didn't leave it securely
Someone else's door   → even better: wrong address
No photo at all       → also evidence: they broke their own policy
On the ground         → didn't secure it
Photo looks right     → the argument shifts to "removed after the photo"
Too dark / unreadable → doesn't establish delivery to your address
```

Six situations, six different letters. That distinction is the whole product.

---

## Two things the letters ask that most first drafts miss

**1. "Please confirm whether your delivery standard permits parcels to be left unattended in a shared area."**

Forces a binary answer: either their standard is the problem, or they didn't follow it.

**2. "The driver's GPS scan location."**

Drivers scan parcels on the phone; it records coordinates. If the coordinates aren't at your building, the case is closed. Almost nobody knows to ask.

Plus: **the claim deadline in writing** — otherwise a delay becomes "you filed too late".

---

## Design decisions, and why

### English interface, default. Chinese available.

The letters are in English because Canadian support desks and banks work in English. An English interface is the default because that's the language the counterparties and most of the audience use. `中文` is one click away in the top-right corner, and the browser language is detected on first load.

### Each letter's subject line and body are separate

Copy separately, paste into the email subject and body. No manual splitting.

### Edits survive tab switching

Change a paragraph, switch to another letter, switch back — your edit is still there, marked `edited`, with a `Reset my edits` button. An earlier version silently lost edits, which is worse than not having the feature.

### The "see a filled-in example" button explains the product faster than any copy

Showing the output before asking for input. But it fills the form with *someone else's* order, so a blue banner appears: *"This is a filled-in example. Clear it and start mine."* Without that, people send a letter signed with a placeholder name.

### Leftover placeholders get flagged

Before sending, anything still reading `[AMOUNT]` or `[SELLER]` is highlighted in an orange box above the letter. The letters never silently contain a placeholder.

### Courier rating at the end

Five stars, stored in `localStorage`. **It is not uploaded anywhere** — there is no server, and that's the point: nobody hands an order number to a page they don't trust.

So the rating is a personal record ("I rated Intelcom 2/5"), not a public league table. A public leaderboard needs a backend, which would break the only promise this tool makes. If it ever gets one, it will be an opt-in submission on top of the local one — not a replacement.

Low scores (1–2) surface a "pass it on" line with a copy-link button. People who just got burned are the ones most likely to warn someone else.

### No connection, no upload, no analytics

Every field stays in the browser tab. Close the tab and it's gone. The footer says this plainly, and it's checkable: view source, there is no `fetch`, no `XMLHttpRequest`, no analytics script.

---

## What it deliberately does not do

```
✗ Send the letters for you      — you read and send them, you're the one signing
✗ Scrape your email              — you type what happened
✗ Store anything remotely        — no server exists
✗ Give legal advice              — it's a letter generator, not a lawyer
✗ Average your case               — the letters state facts you confirm, and
                                   nothing you didn't tick
```

That last one matters: an earlier version inferred things the user hadn't said (like "two notifications within the same minute"). If the carrier checks their records and it doesn't match, the whole letter is worthless. Now every claim in the letter traces back to a field the user filled in.

---

## Known limits

```
· One order at a time. Losing three parcels means three rounds.
· No PDF export (print → save as PDF works, but the layout isn't tuned).
· No auto-fill from a tracking page or email — you type it.
· Courier rating is local only (see above).
· French interface not done yet — matters for Quebec.
```

---

## Origin

Built from a real case in November 2026:

```
Stallion (forwarder) → Intelcom / Dragonfly (last mile)
Tracking said: "left in your mailbox or mail slot"
The driver's own photo showed: the countertop above the mailboxes,
next to the building notice board — a public space

Two parcels in that photo. One was collected. The other was gone.
Four notifications arrived. Not one contained a photo.
```

Evidence kept in `D:\Desktop\沙卒\work\Stallion-POD\`.

The four evenings spent writing those letters by hand are the reason this exists.
