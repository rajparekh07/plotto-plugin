---
name: trip-sync
description: Rules for reading and saving Plotto trips so the assistant and the Plotto iPhone app never overwrite each other. Use whenever you call any plotto_ tool. Covers the tools that change a trip (plotto_update_trip), restore an earlier version (plotto_undo) and delete a trip (plotto_delete_trip); deleting a trip the user owns and has shared also removes everyone else's access to it. Also covers exporting a Plotto trip to a calendar or saving its places to a Google Maps list (plotto_export).
---

# Trip sync

The trip lives on the Plotto server. Two writers edit it: you (through the plotto_ tools) and the user in the Plotto app (marking things booked or done, adding notes, changing times). Every trip carries a `version`, and every write must say which version it builds on.

## Reading

- Call `plotto_get_trip` before you change a trip you have not read in this conversation, and again whenever the user says they changed something in the app.
- A message that names a Plotto trip by its slug (like `lisbon-dec-14-17-2026`), possibly with a day or a place, is about that trip: call `plotto_get_trip` with the slug first, then answer.
- Every `trip_id` argument takes the trip's id, a shared trip's `sh_` id, or any of its slugs, current or earlier, except `plotto_create_trip`'s, which is the new trip's own id. Every answer about a trip gives its `trip_id` and current `slug`; use those in later calls. A rename or a date change gives the trip a new slug, and its 10 most recent earlier slugs still find it.
- If an answer has `matched_earlier_slug` set to true, the slug you sent is an earlier name: the trip was renamed or its dates changed since. Tell the user its current title and dates before you answer.
- Remember the `version` it returns.
- Never send the whole trip back to change it: name the changes (below).

## Changing a trip

- A new trip: `plotto_create_trip` with the whole trip. It refuses a `trip_id` that already exists; then read that trip and change it instead. It also refuses a `trip_id` that is already one of the user's slugs (of another trip, or of a recently deleted one): pick another `trip_id`, or change the trip the refusal names if that is the one the user meant.
- An existing trip: `plotto_update_trip` with `expected_version` set to the version from your last `plotto_get_trip` or write, and a list of `changes`, one per thing that changes. Anything you don't name stays exactly as it is, so a change can never drop an item by leaving it out.
  - Items, legs and stays are named by `id`; days by `date`. Item and leg ids are unique across the trip.
  - `update_item`, `update_leg`, `update_stay` (every night of that stay) and `update_day` take `set`: only the fields that change. A field set to `null` is cleared; a nested object such as `ticket` keeps the fields you don't name. `update_day` with a `base` whose `id` another night already uses joins that stay: the night takes its `ref`, `status` and address, so a `base` holding only that stay's `id` is enough to extend a stay by a night. The exception is a `base` with an `id` new to the trip (or no `id` on a day that had no stay): it replaces that night's stay whole, so send the whole stay with its `id` and `name`; nothing of the old hotel (`ref`, `status`, address) is kept. To change the hotel itself on every night, use `update_stay`.
  - `add_item` takes `date`, the whole `item` and `after`: the id of the item to follow, `null` to go first, or leave it out to go last. `move_item` takes `id`, and `date`, `after` or both. A move to another day clears `transport_from_prev` on the moved item and on the items that then follow where it was and where it went: set those hops again with `update_item` after the move.
  - `remove_item`, `remove_leg`, `remove_day` remove one thing each. `remove_day` refuses a day that still has items unless you set `with_items` to true; move the items first when they should stay.
  - `add_day`, `add_leg`, `update_trip` (title, timezone, currency, country, notes), `set_ui`, `clear_ui`.
  - Categories: give every stop a category. Make a small set per trip, about 3 to 8, each a short name and one emoji that says what kind of place it is (Food 🥐, Shopping 🛍️, Culture 🏛️, Parks 🌳, Nightlife 🍸), and fit them to the trip, like Christmas 🎅 for a December trip with markets. Reuse the trip's categories before making a new one, never one per stop, and keep each emoji different so the map reads at a glance. An item names one by id in `category` (set it in `add_item`, or with `update_item`; `null` clears it), and the trip's `categories` change only through three changes:
    - `add_category` takes the whole `category`: its `id`, `name` and `emoji` (for example the id food, the name Food and the emoji 🥐). Put it before the items that use it; one update can add a category and then the items in it. A trip has at most 12.
    - `update_category` takes `id` and `set` with `name`, `emoji` or both. The `id` never changes, so its stops keep it.
    - `remove_category` takes `id`. It is refused while any item uses that category, unless you pass `reassign_to`: another category's id moves those items to it, `null` leaves them without one.
  - A trip with no `country` yet, or one the user replans to another country, gets it with `update_trip`: the ISO 3166-1 alpha-2 code of the main destination in capitals (`GB`, `IN`).
- The changes apply in order, all or nothing, and the reply gives the new `version` and a one-line summary ("changed 1 item, added 1 item"). Use that version for your next write. Changes that leave the trip as it was write nothing: `saved` and `changed` are `false`, the version stays the same and the summary says no change, so don't tell the user anything was saved.
- Read before you write: build your changes from the latest trip you read, not from an older draft in the conversation.
- `google_place` on an item or stay is filled by Plotto when the user asks for Google Maps links: leave it as you read it. Never set, change or copy it; a set that names it is refused, and a place whose name, address or coordinates change is looked up again on its own.
- Keep each existing item's `status`, `ref` and `notes` unless the user asked you to change them. Never move an item from `booked`, `confirmed`, `done` or `skipped` back to `planned` or `needs_booking` on your own; the user may have set it in the app without a reference. The one exception is a cancellation (a cancellation mail, or the user says it was cancelled): confirm it with the user, then set it back to `needs_booking` (or remove it) and clear its `ref` and the `ref` inside its `ticket`, as booking-discovery says.
- The order of a day's items may be the user's: the app lets them drag a day into the order they'll do it (it saves as `move_item` changes, an `app` entry in `plotto_get_history`). Keep a day's order unless they ask for a new one, and never reorder a day as a side effect of another change (add a new item with `after` where it belongs, not by moving the rest). Before an optimization or a replan changes the order, show the new order and say it replaces theirs.
- Write after every change the user accepts, not only at the end. Small updates are cheap.
- On a `version_conflict` error, the trip changed since you read it. Call `plotto_get_trip`, check your changes still make sense on what you got, and send them again with the new version. Never resend an old copy of the trip.
- A save can come back with `warnings`: what it stored but should still be fixed, each with a `path` and a fix (a place saved with coordinates but no `address`, or a stop on the map without a `category`). The save went through, so use its new version; fix the warnings with another `plotto_update_trip` before you move on, and don't report them to the user as a failure.
- A rejected update stores nothing and keeps the version. Errors under `changes[i]` name a change that can't apply (an unknown id, a missing day, a field the schema doesn't have); other paths point into the changed trip. Fix those and send all the changes again with the same `expected_version`.
- After writing, tell the user in one line what changed. Report what the tool returned, not what you meant to write. A write that saved returns `trip_url`, a link that opens the trip in the Plotto app on the user's iPhone: end that line with it, as a link, exactly as returned (never build one yourself or change any part of it).

## Undo

Every write keeps the trip's earlier version: the last 50 per trip, and a deleted trip's versions for 30 days.

- When a change went wrong (the user says something disappeared or changed by mistake, or your own update did more than intended), offer to undo it. `plotto_get_history` lists the versions with who made each (`assistant`, with the assistant's name when known; `app`; `undo`; or `seed` for a sample trip) and a summary.
- `plotto_undo` with `expected_version` (the current version) restores the version before it, or `to_version`. It writes a new version, so it can itself be undone. Changes the user made in the app after that version are undone too; say so before you undo past an `app` entry.
- A deleted trip shows as `deleted` in `plotto_get_history`; `plotto_undo` with the version it shows brings it back, for 30 days unless a new trip was made with that id since. Use `plotto_undo` rather than recreating a deleted trip: a new trip under the same id erases the deleted one's history.

## What the app shows

The app renders only stored data. Never say "it's in Plotto" unless the save succeeded. If a tool fails, say it failed and what you will do.

## Optimizing a day

`plotto_optimize_day` only proposes: it returns the new order, the minutes saved, the `version` it is based on and the `changes` that would apply it. Show the user the new order. Once they agree, send those `changes` to `plotto_update_trip` with that `version` as `expected_version`. The changes keep any transport mode already chosen for a hop. On a `version_conflict`, ask for a new proposal.

### Replanning a day in progress

When a day is already under way and running late, or the traveller asks what to do with the rest of it, call `plotto_optimize_day` with `from` (the id of the stop they are at) and `start_at` (the time now, `HH:MM`, on the day's clock: its `timezone`, else the trip's, the same clock as the stops' `start`). It plans the rest of the day from that stop, which stays first with its own times (a done or skipped one stays in its slot), and leaves done and skipped stops out and untouched (`untouched`); without `from` it plans from the last done stop. Fixed stops keep their times: `pinned`, or `booked` (or `confirmed`) with a `start`, and legs, which it never changes. Other timed stops it reaches after their start move later, with their new `start` and `end` in `retimed` and in the `changes`; a stop with its own `tz` keeps its zone. A stop without both a `start` and an `end` counts as 30 minutes, as in the app. It never drops a stop: `late` lists each one it reaches too late, once (`closed`: at or after its `closes`; `started`: after a fixed stop's start; `past_midnight`: reached at or after 24:00), with `must_see` when the traveller marked it. Never change a done or skipped stop yourself either. If the day can't fit, drop stops without `must_see` first, and move a dropped stop to another day with `move_item` (with `date`) rather than removing it. Show the new day and what moves before you save, as for any reorder.

## Exports

### Calendar

When the user wants the trip in their calendar, call `plotto_export`. It returns the trip as calendar text (`content`, with a suggested `filename`); give it to the user as a calendar file to open or import in their calendar app. It changes nothing in the trip.

### Google Maps

When the user asks to save or put the trip's places in Google Maps (a Google Maps list), call `plotto_export` with `format` set to `google_maps`. Add `day` (a date, year-month-day) for one day's places, or `category` (one of the trip's category ids) for one kind of place; stays are left out of a category.

- The answer has `parts`, in order, each with a `url` of at most 20 places, its `first_day` and `last_day`, and its `places`; and `list_name`, the name to give the list. Give the user the numbered links in order ("Part 1 of 2, 12–15 Dec"), exactly as returned, and say: open each link, tap Select all, then Save, into the same list each time (suggest `list_name` for a new one).
- `skipped` lists places left out, each with a `reason`: `no_location` (no coordinates: offer to look the place up and add its address, `lat` and `lng`), `not_found` (Google has no such place), `lookup_failed` or `try_later` (ask again later). Mention them briefly; don't present them as an error.
- `available` set to false means Plotto can't reach Google Maps right now: there are no links. Say so, and that the Plotto app can export the places as a KML, GPX or CSV file from trip details, All places.
- To find each place, Plotto sends its name, address and an area around its coordinates to Google's Places API, and keeps the place IDs it found in the trip (`google_place` on items and stays, a new version in the history). Never build or edit these links yourself.

## Deleting

Use `plotto_delete_trip` only when the user asks to delete that trip, and name the trip before you do. Pass the version you read as `expected_version`; a `version_conflict` means the trip changed since, so read it again and check with the user before deleting. A deleted trip can be brought back with `plotto_undo` for 30 days, unless a new trip was made with that id; after that it is gone. Use `plotto_undo` rather than recreating it.

## Privacy

Store booking fields, never mail text. The `message_id` in the item's `source` is enough to find the mail again. Never copy mail text, prices you were not asked to keep, or other travellers' names into `notes`.
