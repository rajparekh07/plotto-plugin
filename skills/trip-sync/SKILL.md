---
name: trip-sync
description: Rules for reading and saving Plotto trips so the assistant and the Plotto iPhone app never overwrite each other. Use whenever you call any plotto_ tool.
---

# Trip sync

The trip lives on the Plotto server. Two writers edit it: you (through the plotto_ tools) and the user in the Plotto app (marking things booked or done, adding notes, changing times). Every trip carries a `version`, and every save must say which version it builds on.

## Reading

- Call `plotto_get_trip` before you change a trip you have not read in this conversation, and again whenever the user says they changed something in the app.
- Remember the `version` it returns.

## Saving

- `plotto_save_trip` always needs `expected_version`:
  - a new trip: `0`;
  - an existing trip: the version from your last `plotto_get_trip`, or the `version` your last successful save returned.
- After every successful save, use the `version` that save returned for the next one.
- Build every save from the latest trip you read, not from an older draft in the conversation. Send the whole trip.
- Keep each existing item's `id`, and keep its `status`, `ref` and `notes` unless the user asked you to change them. Never move an item from `booked`, `confirmed`, `done` or `skipped` back to `planned` or `needs_booking` on your own; the user may have set it in the app without a reference. The one exception is a cancellation (a cancellation mail, or the user says it was cancelled): confirm it with the user, then set it back to `needs_booking` (or remove it) and clear its `ref` and `ticket.ref`, as booking-discovery says.
- Save after every change the user accepts, not only at the end. Small saves are cheap.
- On a `version_conflict` error, the trip changed since you read it. Call `plotto_get_trip`, apply only your change on top of what you got, and save with the new version. Never resend your old copy.
- After saving, tell the user in one line what changed. Report what the tool returned, not what you meant to save.

## Layouts (`ui`)

A trip may carry a custom layout in `ui` (see `plotto-planner`). The user ticks its checklists in the app, and the ticks are stored in `ui`.

- Every save sends the whole trip, so copy `ui` from the trip you last read and change only the screens you mean to. To drop one custom screen, remove its key and send the rest. To drop the whole layout, send `"ui": null`; leaving `ui` out keeps the stored layout.
- Send only Plotto's fields. A field the schema doesn't have (a typo such as `adress`) comes back as `invalid` with its path and the likely name; fix it rather than dropping data. `version`, `start_date`, `end_date` and `updated_at` from a read may be sent back and are ignored.
- Keep block and checklist item `id`s stable and keep every `checked` value from the latest read; never reset ticks the user made.
- When you remove or rename an item, leg, stay or day, remove or update the `ui` blocks that point at it, or the save is rejected.
- If `plotto_save_trip` rejects the layout, nothing was saved and the version did not change. Each error has a `path` (such as `ui.days["2026-10-04"].children[2].pins[0].lat`) and a message saying how to fix it. Fix only those, and resave with the same `expected_version`. If it still fails after two rounds, save without your `ui` change and tell the user the custom screen was not saved.

## What the app shows

The app renders only stored data. Never say "it's in Plotto" unless the save succeeded. If a tool fails, say it failed and what you will do.

## Optimizing a day

Call `plotto_optimize_day` with `apply: false` first and show the new order. Apply it (with `apply: true` and `expected_version`) only after the user agrees. Applying saves the trip and returns its new `version`; use that for your next save. Applying keeps any transport mode already chosen for a hop.

## Calendar export

When the user wants the trip in their calendar, call `plotto_export`. It returns the trip as calendar text (`content`, with a suggested `filename`); give it to the user as an `.ics` file to open or import. It changes nothing in the trip.

## Deleting

`plotto_delete_trip` cannot be undone. Use it only when the user asks to delete that trip, and name the trip before you do. Pass the version you read as `expected_version`; a `version_conflict` means the trip changed since, so read it again and check with the user before deleting.

## Privacy

Store booking fields, never mail text. `source.message_id` is enough to find the mail again. Never copy mail text, prices you were not asked to keep, or other travellers' names into `notes`.
