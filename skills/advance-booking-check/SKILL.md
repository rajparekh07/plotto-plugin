---
name: advance-booking-check
description: For each activity in a trip saved in Plotto, decide whether it needs a ticket booked in advance, by when, and on which official platform, then set the item's ticket fields and status. Use after drafting a Plotto plan, when the user adds a sight to a Plotto trip, or asks what they still need to book for it. It changes the trip's items with plotto_update_trip; it never books, buys or pays for a ticket.
---

# Advance-booking check

The point is that nobody arrives at a sold-out door. For each activity, set `ticket` and `status` honestly.

## For each activity decide

1. **Is a ticket or reservation needed?**
   - No: leave the status `planned` and set `required` in its `ticket` to false. Free entry, or tickets bought at the door without a realistic risk of selling out on that date.
   - Yes: set `required` in its `ticket` to true, with the fields below. Timed entry, frequent sell-outs, mandatory reservation, or the user wants a guaranteed slot.
2. **Book-by date (`book_by` in `ticket`).** The latest date that still leaves a realistic choice of slots. Base it on what the official site says or what you can verify by searching; when you cannot verify, add "book as soon as you can" to the end of `notes`, keeping what is already there, and leave `book_by` empty rather than inventing a lead time.
3. **Platform (`platform` and `url` in `ticket`).** Prefer the official seller. Name resellers only when the official site sends people there, and warn about marked-up resellers.
4. **Status.** `needs_booking` when a ticket is required and the item is still `planned` (or an old `walk_in`). `booked` only when there is a reference (`ref`, and the same `ref` inside `ticket` for the ticket). Leave items that are already `booked`, `confirmed`, `done` or `skipped` as they are.

Look things up rather than relying on memory: opening days, seasonal closures and booking rules change. Say where you checked in one short phrase added to the end of `notes` (for example "official site, checked 6 Dec"); never replace a note the user wrote.

## Output to the user

List only what needs action, soonest book-by first:

- **Colosseum**: book by 27 Sep on the official site, timed entry.
- **Vatican Museums**: book now; Fridays sell out.

Then write the `ticket` and `status` of each item you checked with `plotto_update_trip`, one `update_item` change per item (`set` holds only those fields), per the `trip-sync` skill.

## Never

- Never book or pay for anything from this skill. Link out only.
- Never claim a sight is free or walk-in without checking.
