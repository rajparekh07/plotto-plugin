---
name: booking-discovery
description: Find the user's existing bookings for a trip saved in Plotto in their own connected mailbox (via the assistant's Gmail or Outlook connector) and attach them to that trip. Use when planning a Plotto trip whose dates are known, when the user says they booked something for a Plotto trip, or asks what they have booked for it. It only reads the mailbox, never sends mail, and changes the trip with plotto_update_trip.
---

# Booking discovery

Plotto never reads mail itself. You search the user's mailbox with the mail connector the user has already enabled in this assistant, extract a few fields, and save only those fields to Plotto.

## When to run

- At the start of planning once dates and places are known, after asking the user once: "Should I look through your email for bookings in that window?"
- When the user says they booked something new.
- Never run it without a mail connector; if none is enabled, say so in one line and continue without it.

## How to search

Bookings are often made many months ahead, so search mail sent from about 12 months before the trip start up to the trip end. Run several narrow searches rather than one broad one, in the search syntax of the connector you have (the examples are Gmail's; in Outlook, filter by the date the mail was received instead):

- Each city with the trip's dates or month: `"Rome" "October 2026"`, or the city with Gmail's `after` filter set to the search start date.
- Booking words: `booking confirmation`, `reservation`, `e-ticket`, `itinerary`, `boarding pass`, `your stay`, `order confirmation`.
- Known platforms: airlines, rail operators, hotel booking platforms, Airbnb, GetYourGuide, Tiqets, official museum sites, Trainline, Omio, FlixBus.

Open each candidate and read it. A subject line is not enough: confirm the date, the place, and that it is a confirmation (not a marketing mail, a quote, an abandoned cart, or a cancellation).

## What to save

For each confirmed booking, map it to the trip and save only:

- `status`: `booked`. Don't use `confirmed`; the app shows a booking the same way either way.
- `ref`: the booking reference exactly as written. For a timed ticket also set `ticket` to `{ "required": true, "ref": "<same reference>" }`, keeping any ticket fields already there (`book_by`, `platform`, `url`).
- `platform`: who it was booked with.
- Times, dates, places and coordinates that the mail states.
- `source`: `{ "kind": "email", "message_id": "<id from the connector>" }`.

Never store mail bodies, and never copy mail text into `notes`. No prices you were not asked to keep, payment details, passenger ID numbers, or other travellers' names or details.

Cancellations are the one exception to never downgrading: if a later mail cancels a booking, tell the user and, once they confirm, set the item back to `needs_booking` (or remove it), and clear its `ref` and the `ref` inside its `ticket`.

## Report back

End with a count against what the plan expects, in one or two lines:
"Found 5 of 7 bookings: both flights, 3 hotel nights. Still not found: the Naples hotel and the Vatican tickets."

Then write what you found with `plotto_update_trip` per the `trip-sync` skill: `update_item` or `update_leg` for a booking the plan already has, `update_stay` for a hotel (it changes every night of that stay), and `add_item` or `add_leg` for a booking the plan doesn't have yet. Only upgrade statuses (for example `needs_booking` to `booked`); never downgrade one the trip already has.
