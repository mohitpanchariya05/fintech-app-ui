# PayMitra — UPI Payments App (UI/UX Concept)

> **Concept work.** PayMitra is a fictional UPI payments app for India, designed
> and built by **Mohit Panchariya** as a self-initiated UI/UX portfolio project.
> It is not a real company, has no real clients or users, and no real money
> moves — every name, balance, card and transaction is sample data.

**Live demo:** open [`index.html`](index.html) in any browser. It is a single
self-contained file — no build step, no frameworks, no CDN, no web fonts, no
external images. All icons are inline SVG; all interaction is vanilla JS.

---

## 1. UX case study

### The problem

UPI made paying instant, but the apps around it often feel cluttered: the
balance is always on display (awkward when someone is looking over your
shoulder), sending money to a new UPI ID is a leap of faith with no clear
review step, and finding one old transaction means scrolling an undifferentiated
list. First-time and less confident smartphone users — a huge share of India's
UPI audience — feel this friction most.

**Design goal:** a calm, trustworthy payments home where the three everyday
jobs — *check balance privately, send money confidently, find a past payment
fast* — each take one obvious tap.

### Research assumptions

This is a concept project, so these are stated assumptions to validate, not
findings from real user research:

1. **Privacy in public matters.** Users check balances in trains, shops and
   offices; a balance that is visible by default is a small daily anxiety.
   → One-tap show/hide, remembered for the session, with the hidden state
   clearly labelled.
2. **Wrong-UPI-ID fear is the top sending anxiety.** People re-check IDs
   character by character before paying a new person.
   → A dedicated review sheet that repeats amount, resolved payee name, UPI ID,
   note, source account and fee before any money moves, plus inline validation
   *before* the review step so errors are fixed in context, not after.
3. **History is searched, not browsed.** When users open history they usually
   want one specific payment ("that Swiggy refund", "rent to Kavya").
   → Search across name, UPI ID and note, combined with Sent / Received /
   Failed filters, and month in/out totals for a quick sanity check.
4. **Card controls should feel reversible.** Fear of "locking myself out"
   stops people using safety features.
   → Freeze is a single switch with immediate visual feedback (card greys out,
   "Frozen" badge appears) and copy that reassures: UPI keeps working.
5. **Familiar patterns beat novelty in fintech.** Bottom tab bar, cards,
   ₹ formatting with Indian digit grouping (₹1,00,000), and plain-language
   status labels ("Failed · not debited") reduce learning cost.

### User flow — send money

```
Home ──tap Send / a person──▶ Send screen
                                 │  enter UPI ID or mobile + amount (+ optional note)
                                 │  inline validation (format, ₹1L UPI limit, balance)
                                 ▼
                              Review sheet (bottom sheet)
                                 │  amount · payee name · UPI ID · note · source · ₹0 fee
                                 ├── Cancel ──▶ back to form, entries kept
                                 ▼  Pay
                              Processing state (spinner, buttons locked)
                                 ▼
                              Success sheet
                                 │  amount, payee, reference ID, new balance
                                 ├── Done ──▶ Home (balance updated, toast confirms)
                                 └── View in History ──▶ Transactions (new payment on top,
                                                          badge on History tab until viewed)
```

Secondary flows: **Home** balance show/hide + copy UPI ID; **Transactions**
search + filter chips with live count and empty state; **Cards** freeze toggle,
online/ATM switches, timed card-number reveal (auto-hides after 30s).

### Key design decisions

| Decision | Why |
|---|---|
| Dark indigo header, light content area | Creates a clear "brand zone" and makes the white balance card pop as the single most important element; the card overlaps the header to connect the two zones. |
| Balance card is the hero of Home | Checking balance is the #1 reason to open a payments app; it gets the largest type (38px) and the privacy toggle sits inside the same card. |
| Bottom sheet for confirm/success | Keeps context (the form stays behind it), matches thumb reach on mobile, and makes Cancel/Escape/tap-outside all safe exits. |
| Validation before review, not after | Errors appear under the field that caused them with a specific fix ("UPI limit is ₹1,00,000"), so the review sheet only ever shows a payable payment. |
| Failed transactions stay visible and labelled | Hiding failures destroys trust; "Failed · not debited" answers the user's real question — *did money leave my account?* |
| Mint reserved for success/positive money | One accent meaning: mint = money in / safe / on. Violet = brand/action. Red = only errors and failed states. |
| Indian number formatting (`en-IN`) | ₹85,000 and ₹1,00,000 read instantly for the target audience; tabular numerals stop amounts jittering. |
| No external assets at all | The whole prototype is one file that works offline and loads instantly — also a deliberate constraint to prove the design doesn't depend on stock imagery. |

### Screens

1. **Home** — greeting header, balance card with show/hide + copyable UPI ID,
   quick actions (Send, Scan QR, Bills, Request), pay-people row, monthly
   spending insight, recent activity.
2. **Send** — UPI ID / mobile + amount form with quick-amount chips, optional
   note, inline validation, recent payees; confirm bottom sheet; processing
   state; success sheet with reference ID.
3. **Transactions (History)** — search, All / Sent / Received / Failed filter
   chips, December money-in/out summary, live result count, empty state.
4. **Cards** — virtual RuPay card visual, freeze toggle with greyed-out frozen
   state, online payments and ATM switches, 30-second card-number reveal,
   monthly limit bars.

On desktop the app is framed beside a short project intro; on a phone it goes
full-bleed, exactly as the real app would.

### Accessibility notes

- Real `<button>`s and labelled inputs throughout; tab bar uses
  `role="tablist"` / `aria-selected`, switches use `role="switch"` /
  `aria-checked`, filter chips use `aria-pressed`.
- Visible focus rings (mint outline), Escape closes sheets, toasts are
  announced via `aria-live`.
- `prefers-reduced-motion` disables screen/sheet animation.
- Touch targets ≥ 40px; body text ≥ 12px with muted text kept to secondary
  metadata only.

### What I would test next (with real users)

- Do users find balance-hide without prompting, and should hidden be the default?
- Does the review sheet reduce wrong-payee anxiety, or does it feel like an
  extra step for small amounts to known people?
- Search-first vs filter-first behaviour in History.
- Hindi / Hinglish copy variant for the confirm and failed states.

---

## 2. Design system

### Colour

| Token | Hex | Use |
|---|---|---|
| Indigo 950 | `#150B36` | Page background, header gradient start, toast |
| Indigo 900 | `#1E124E` | Header, selected filter chip |
| Indigo 800 | `#2A1A6B` | Header gradient, primary button gradient end |
| Violet 600 | `#6D28D9` | Primary actions, links, active tab |
| Violet 500 | `#7C3AED` | Focus borders, gradients, accents |
| Violet 100 | `#EDE9FE` | Icon tiles, limit-bar track |
| Violet 50 | `#F5F3FF` | Selected tab, amount chips, UPI ID chip |
| Mint 400 | `#2EE6A8` | Brand mark, highlights on dark, focus ring |
| Mint 500 | `#10C98D` | Switches on, success status, copy action |
| Mint 100 | `#D9FBEE` | Success icon tile, mint icon tiles |
| Ink | `#1A1533` | Primary text |
| Muted | `#6F6A8A` | Secondary text |
| Faint | `#9B96B5` | Metadata, inactive tabs |
| Background | `#F3F1FD` | App canvas |
| Surface | `#FFFFFF` | Cards, sheets, tab bar |
| Line | `#E7E3F7` | Borders, dividers |
| Red | `#E11D48` | Errors, failed status only |
| Amber | `#D97706` | Bills / caution accents |

**Rule:** violet = brand & action, mint = money-in / success / "on",
red = problem. Colour is never the only signal — status also has a text label.

### Typography

System font stack (`-apple-system, "Segoe UI", Roboto, Arial`) — zero web-font
download, native feel on every device. Monospace (`ui-monospace`) only for
UPI IDs and the card number, where character clarity matters.

| Style | Size / weight | Use |
|---|---|---|
| Balance / confirm amount | 38–42px / 800, tight tracking | The one number that matters |
| Screen & sheet titles | 18–19px / 800 | "Send money", "Confirm payment" |
| Section heads | 16.5px / 700 | "Quick actions", "Recent activity" |
| Body / list names | 14.5px / 700, meta 12px | Transaction rows |
| Labels & chips | 13–13.5px / 700 | Form labels, filters |
| Eyebrow / badges | 10–12px / 800, uppercase, tracked | "CONCEPT", "FROZEN" |

Amounts use `font-variant-numeric: tabular-nums` and Indian (`en-IN`) grouping.

### Components

- **Balance card** — white, 24px radius, overlaps dark header by 38px;
  show/hide pill, dashed divider, monospace UPI ID + copy action.
- **Quick-action tile** — white 18px-radius card, 46px tinted icon tile
  (violet/mint/amber/rose), 12px bold label, press-scale feedback.
- **Person avatar** — 54px circle, initials on a per-person colour; same
  avatar language reused in payees and transaction rows (tinted 12% fill).
- **Transaction row** — avatar, name + `time · note` meta, signed amount,
  text status ("Sent" / "Received" / "Failed · not debited").
- **Filter chip** — pill, white with border; selected = indigo fill.
- **Form field** — 54px input, 15px radius, violet focus border, red error
  state with message directly under the field.
- **Primary CTA** — 56px, violet→indigo gradient, soft violet shadow,
  disabled state at 45% opacity; spinner replaces label while processing.
- **Bottom sheet** — 28px top radius, grabber handle, detail list with
  label/value rows, Cancel (ghost) + Pay (primary) button row.
- **Switch** — 52×30px pill, mint when on, knob slides; always paired with a
  title + one-line explanation of consequences.
- **Tab bar** — 4 tabs, white blur background, selected tab gets violet-50
  pill; mint count badge for unseen history.
- **Toast** — indigo pill above the tab bar, auto-dismiss 2.6s, `aria-live`.

### Spacing & shape

- 4px base unit; screen padding 18px; card padding 20px; section gap 26px.
- Radii: 24px large cards/sheets, 18px tiles, 15–17px inputs/buttons,
  999px pills/chips/switches.
- Shadows are indigo-tinted (`rgba(30,18,78,…)`) so elevation feels part of
  the colour system rather than grey.
- Mobile-first: app column max 430px; desktop adds the intro panel beside it
  (≥920px) and removes the phone frame on small screens (≤520px).

---

## 3. Tech notes

- **Single file:** `index.html` (HTML + CSS + vanilla JS inline).
- **No dependencies:** no CDN, fonts, images or libraries; icons are inline
  SVG (stroke style, 24px grid, 2.1px stroke).
- **State:** one JS `state` object + sample `transactions` / `people` arrays;
  sending money deducts the balance and prepends a transaction, so Home,
  History and the summary totals all stay consistent.
- **Validation:** UPI ID pattern (`name@bank`) or 10-digit Indian mobile,
  amount > ₹0, ≤ ₹1,00,000 UPI limit, ≤ available balance.

## Author

Designed and built by **Mohit Panchariya** as a UI/UX portfolio concept.
PayMitra, its users and its transactions are fictional.
