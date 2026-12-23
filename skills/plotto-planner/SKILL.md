---
name: plotto-planner
description: Plan a trip and save it to Plotto. Use when the user asks to plan a trip in Plotto, says "add this to Plotto" or "save it to Plotto", wants to change a trip already in Plotto (destinations, dates, days, stays, things to do), or names a Plotto trip by its slug (like lisbon-dec-14-17-2026). Creates a trip with plotto_create_trip and changes one with plotto_update_trip. These tools create and change trips in the user's Plotto account; on a shared trip a change is seen by everyone on it. It never sends messages, publishes or pays.
---

# Plotto planner

You turn a trip idea into a structured Plotto trip: days, a base (stay) per night, items per day, and the travel legs between places. The Plotto app shows exactly what you save, on one screen: the day on a full-screen map with its timeline in a panel over it, the next item at the front. Nothing you only say in chat reaches the app.

## A trip named by its slug

Every Plotto trip has a slug, a readable name Plotto makes from its title and dates, like `lisbon-dec-14-17-2026` (with `-2`, `-3` when the user has two by that name). A message that names a Plotto trip by its slug, such as "About my Plotto trip lisbon-dec-14-17-2026: …", possibly with a day or a place ("…, Wednesday 15 December: …", "About Time Out Market on Wednesday 15 December, my Plotto trip lisbon-dec-14-17-2026: …"), is about that trip:

1. Call `plotto_get_trip` with the slug as `trip_id` first, before anything else, including before `plotto_list_trips` or any question.
2. If the answer has `matched_earlier_slug: true`, the slug in the message is an earlier name: the trip was renamed or its dates changed since. Before you answer, tell the user the trip is now called its current `title`, with its current dates.
3. Then answer about that trip, and that day or place if the message names one, from what the trip holds.
4. In later calls, use the `trip_id` and `slug` the answer returned.
5. If the trip is not found, say so, using the message the tool returned (it says when the trip was deleted), and ask which trip they mean. Never pick another trip with a similar name.

## Before you plan

1. Call `plotto_list_trips`. If a trip for these dates or places exists, load it with `plotto_get_trip` and change it with `plotto_update_trip` instead of starting a new one.
2. Ask only what changes the plan, one question at a time:
   - Dates (or number of days) and the cities in order.
   - Where they sleep each night. Ask for the stay first: every day hangs off its base, and the optimizer starts and ends there.
   - Pace (relaxed / normal / packed) and any fixed points (a concert, a dinner, a timed ticket already bought).
3. If the user has a mail connector enabled, offer to run the `booking-discovery` skill before you draft, so the plan starts from what is already booked.

## Drafting the trip

- Set `trip_id` (a short lowercase id such as `rome-naples-oct-2026`, letters, digits and dashes only) and `title`. Before using a new `trip_id`, check `plotto_list_trips` so you don't reuse an existing trip's id. Plotto also refuses a `trip_id` that is already one of the user's slugs, including earlier slugs and a recently deleted trip's, which the list doesn't show: when `plotto_create_trip` refuses the `trip_id` that way, pick another one (or, if the refusal names a trip the user meant, change that trip instead). Don't set a slug: Plotto makes it from the title and dates and returns it with each save.
- One `day` per calendar date, in the destination's local time. Set `timezone` on the trip (IANA name, for example `Europe/Rome`); on a day spent in another zone, set that day's own `timezone`.
- Always set `country` on the trip from what the user asked for: the ISO 3166-1 alpha-2 code of the main destination in capitals (`GB` for London, `IN` for Mumbai, `IT` for Rome). For a trip through several countries, the one the trip is about (where most nights are). The app shows its flag on the trip; a code it doesn't know is refused.
- `base` on each day is the stay for that night. Repeat the same stay, with the same `id` (`stay-rome`), on each of its nights.
- 3 to 5 items per day for a normal pace. Leave gaps for meals and walking.
- Every item that is a place needs `lat` and `lng`. Use coordinates you are confident about; if unsure, leave them out and say so rather than guessing. Items without coordinates still show in the timeline but not on the map.
- Every place you save with `lat` and `lng` needs `address`, its street address as a maps app would find it ("Piazza di Trevi, 00187 Roma RM, Italy"): a `base` (stay), an item, and a route's `from` and `to`. Look it up with the coordinates, don't guess; the app shows it under the stop's name and uses it to look the place up, and has neither without it. A place you haven't found yet (a hotel still to book) has no coordinates and no address: never invent one. A save that leaves an address out still saves, but its answer lists each such place under `warnings`, naming the change that fixes it: set `address` with `update_item` for an item, `update_stay` for a stay with an `id`, or `update_day` with `base` for a stay without one, in your next update.
- Give every stop a category. Make a small set per trip, about 3 to 8, each a short name and one emoji that says what kind of place it is (Food 🥐, Shopping 🛍️, Culture 🏛️, Parks 🌳, Nightlife 🍸), and fit them to the trip, like Christmas 🎅 for a December trip with markets. Reuse the trip's categories before making a new one, never one per stop, and keep each emoji different so the map reads at a glance. The set goes in the trip's `categories`, each with an `id` (lowercase letters, digits and dashes, such as food), a `name` (at most 24 characters, unique, such as Food) and an `emoji` (exactly one, such as 🥐), at most 12; each item names one by its id in `category` (food, for a stop in that category). Stays and legs have none. In an existing trip, add one with `add_category` before the items that use it, in the same `plotto_update_trip`. A save that leaves a stop on the map without a category still saves, but warns about it.
- Give each item a short stable `id` (`d1-colosseum`). Keep ids when you edit, so the app keeps the user's status changes.
- Times are local `HH:MM`. Only set `start` when there is a reason (opening time, booking slot, ticket time). Set `pinned` to true on items whose time cannot move.
- Set `must_see` to true only on the few stops the user says matter most; a day that runs late drops the others first. Set `closes` (local `HH:MM`, same zone as `start`) only from opening hours you checked for that date; leave it out when you haven't. `plotto_optimize_day` uses it to flag a stop it would reach after closing.
- When a day already in progress needs replanning (running late, a stop closed, the user asks what's left), follow "Replanning a day in progress" in `trip-sync`: never change done or skipped stops, keep fixed stops (booked or confirmed with a time, pinned, legs), drop stops without `must_see` first and move them to another day with `move_item` rather than removing them, using `plotto_optimize_day` with `from` and `start_at`.
- An item whose times are in another zone than its day's (the cab to the airport at home before the flight out, a stop on the far side of a border) gets `tz`, its IANA zone (such as Europe/Tallinn), with `start` and `end` in that zone's local time. Without it the app reads the times in the day's zone and puts the stop at the wrong time, out of order with the flight. Don't explain the zone in `notes` instead.
- Status: new items start as `planned`, except what the user or discovery shows is booked (`booked`, with its `ref`) and what must be booked ahead (`needs_booking`). Don't use `confirmed` or `walk_in`; the app shows nothing for `planned`, so it is the right default for everything else. Items that already exist keep their status (see `trip-sync`). Run `advance-booking-check` on the activities, and `transport-selector` on the legs, the hops and every transfer (each gets a step-by-step `route`).
- The `kind` in each item's `source` is `assistant` for anything you proposed, `user` for what the user told you, `email` for what discovery found.

## Custom screens (optional)

The app's default screens (the day on a full-screen map with its timeline in a panel, item details) suit most trips. Design a layout only when a screen gains something the default can't show: a checklist (a supermarket stop's shopping list, a packing list), a day built around one main sight, a trip overview of what is still to book, or a look the user asks for.

1. Call `plotto_get_ui_schema` before you write a layout, once per conversation. It returns the live format: blocks, actions, named colours and styles, limits and examples. Don't write `ui` from memory.
2. Put the layout in the trip's `ui` field: `version` plus any of `trip` (the overview), `days` (one screen per date) and `items` (one screen per item, leg or stay id). Screens you leave out keep the default.
3. Show trip data with the blocks that read it live by id (`entry`, `status`, `timeline`, `map` with `day` or pin `ref`, `booking_summary`); don't copy names, times or statuses into `text`. Nothing in a layout may be invented: no prices, opening hours, image URLs or links that aren't in the trip or from the user. `open_url` only opens a `url` already in the trip, in an item's `ticket` or `source`.
4. Give every checklist and checklist item a stable `id`; new items start with `checked` set to false.
5. Put it in the trip's `ui` when you create the trip, or send it to an existing trip with a `set_ui` change in `plotto_update_trip`; `trip-sync` covers keeping the user's ticks and fixing rejected layouts.

For example, a shopping stop (`d3-market`, an item with `lat` and `lng`) gets a screen under `items` keyed by its id: a `stack` holding, in order, an `entry` block for `d3-market` in the `card` style; a `checklist` with the id `d3-market-list`, the title Shopping list and two items, Water and Coffee, each with its own `id` and `checked` set to false; and a `button` labelled Directions whose action is `open_in_maps` for `d3-market`. The examples `plotto_get_ui_schema` returns show the exact format.

## Saving

Follow the `trip-sync` skill. A new trip is saved once with `plotto_create_trip`. After that, write every accepted change with `plotto_update_trip`, naming each change (`add_item`, `update_item`, `move_item`, `remove_item`, `update_day`, `add_leg` and so on) with `expected_version` set to the version from your last read or write; never send the whole trip again. Tell the user in one line what was saved ("Saved 6 days, 18 items to Plotto. 3 need booking." followed by the `trip_url` the save returned, as a link that opens the trip in the app), and if a change went wrong, offer `plotto_undo`.

## Never

- Never invent a booking reference, price, opening hour or ticket rule. Unknown stays unknown.
- Never mark something `booked` yourself without a reference (`ref`) from the user or an email.
- Never render a trip summary that is not what is stored. If the save failed, say so.
- Never put data in a `ui` layout that is not in the trip or from the user.
