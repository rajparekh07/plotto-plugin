---
name: transport-selector
description: Choose how to get between places in a trip saved in Plotto (city-to-city legs and hops within a day), with durations and whether to buy in advance, and save them as legs and transport_from_prev. Use when a Plotto trip has more than one city, when the user asks how to get between places on a Plotto trip, or after plotto_optimize_day proposes a new order for a day.
---

# Transport selector

## City-to-city legs (`legs`)

For each move between cities, compare the realistic options (flight, high-speed rail, regional rail, coach, ferry, car; leg `type` is `flight`, `train`, `bus` for coaches, `ferry`, `car` or `other`) on door-to-door time, not just ride time: getting to the airport, security, transfers.

Pick one and save it as a leg. `dep` and `arr` are local times where each happens; set `dep_tz` or `arr_tz` (IANA names) for any end whose zone differs from the trip's `timezone`:
`{ "id": "leg-rome-naples", "type": "train", "from": "Roma Termini", "to": "Napoli Centrale", "dep": "2026-10-05T10:00", "arr": "2026-10-05T11:10", "status": "needs_booking", "platform": "operator site", "notes": "High-speed, book ahead for lower fares; regional trains take 2h+ and need no booking." }`

Rules of thumb to verify, not to assert:
- High-speed and long-distance trains and most flights get dearer closer to the date: `needs_booking` with a note.
- Regional trains, metros and city buses are usually bought on the day: leave them `planned` (don't use `walk_in`).
- Ferries in peak season and night trains sell out: `needs_booking`.

Check timetables and operators by searching; do not quote a departure time you have not seen.

## Hops within a day (`transport_from_prev`)

For every item with coordinates, set `transport_from_prev` (for the first item of the day it is the trip from that night's stay): `{ "mode": "walk" | "transit" | "drive" | "bike" | "taxi", "minutes": n }`.

- Under about 20 minutes on foot: `walk`.
- Otherwise the local metro, tram or bus: `transit`.
- `drive` only if they have a car; `taxi` for late nights or luggage days.

`plotto_optimize_day` returns rough straight-line estimates. Treat them as a floor; adjust when you know better and say so. Its proposed changes keep a mode you already set on a hop and only refresh its minutes.

## Save

Write them with `plotto_update_trip` per the `trip-sync` skill: `add_leg` or `update_leg` for legs, and `update_item` with `set: { "transport_from_prev": ... }` for hops. Tell the user only the choices that cost money or need booking.
