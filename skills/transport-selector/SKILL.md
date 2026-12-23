---
name: transport-selector
description: Choose how to get between places in a trip saved in Plotto (city-to-city legs, hops within a day, and step-by-step routes for transfers such as airport to hotel), with durations, lines, stations and the local cab apps to use, and save them as legs, transport_from_prev and route. Use when a Plotto trip has more than one city, has an airport or station transfer or a stop reached by transit or cab, when the user asks how to get between places on a Plotto trip, or after plotto_optimize_day proposes a new order for a day. It changes the trip with plotto_update_trip; it never books or pays for transport.
---

# Transport selector

## City-to-city legs (`legs`)

For each move between cities, compare the realistic options (flight, high-speed rail, regional rail, coach, ferry, car; leg `type` is `flight`, `train`, `bus` for coaches, `ferry`, `car` or `other`) on door-to-door time, not just ride time: getting to the airport, security, transfers.

Pick one and save it as a leg. `dep` and `arr` are local times where each happens; set `dep_tz` or `arr_tz` (IANA names) for any end whose zone differs from the trip's `timezone`. For example, a leg with the id `leg-rome-naples`, `type` train, `from` Roma Termini, `to` Napoli Centrale, `dep` 5 October 2026 at 10:00 and `arr` the same day at 11:10, `status` `needs_booking`, `platform` the operator's own site, and the note: High-speed, book ahead for lower fares; regional trains take 2h+ and need no booking.

Rules of thumb to verify, not to assert:
- High-speed and long-distance trains and most flights get dearer closer to the date: `needs_booking` with a note.
- Regional trains, metros and city buses are usually bought on the day: leave them `planned` (don't use `walk_in`).
- Ferries in peak season and night trains sell out: `needs_booking`.

Check timetables and operators by searching; do not quote a departure time you have not seen.

## Hops within a day (`transport_from_prev`)

For every item with coordinates, set `transport_from_prev` (for the first item of the day it is the trip from that night's stay): its `mode`, one of `walk`, `transit`, `drive`, `bike` or `taxi`, and its `minutes`.

- Under about 20 minutes on foot: `walk`.
- Otherwise the local metro, tram or bus: `transit`.
- `drive` only if they have a car; `taxi` for late nights or luggage days.

`plotto_optimize_day` returns rough straight-line estimates. Treat them as a floor; adjust when you know better and say so. Its proposed changes keep a mode you already set on a hop and only refresh its minutes. A replan (`from` and `start_at`) plans the hops from the stop the traveller is at, and leaves the hops of done and skipped stops, and of that stop itself, as they are.

## Transfers, step by step (`route`)

Every transfer (airport or station to the stay, the stay to the airport, any `transport` item) and every stop reached by transit or cab gets a `route`, so the app can show it as a map with one row per step. Never put the way in `notes` as a paragraph instead.

- A transfer at the other end of a leg, in another zone than its day's (the cab from home to the airport on the morning of the flight out), sets the item's `tz` (IANA) and gives `start` and `end` in that zone's local time.
- `from` and `to`: the real places, by their own names ("Heathrow Terminal 2", "Citadines Trafalgar Square"), with `address`, `lat` and `lng` looked up, not guessed.
- `steps`, in order, one per ride or walk. Each has `mode` (`walk`, `subway`, `train`, `tram`, `bus`, `ferry`, `taxi`, `drive`, `bike`; `transit` only when the vehicle isn't known), `minutes`, and `to` (the station or stop to get off at, or the place walked to). For rides add:
  - `line` as signed ("Elizabeth line", "Northern line", "Bus 73", "Heathrow Express") and `line_color`, the line's official colour as a six-digit hex colour, when it has one;
  - `from` (the station or stop boarded) and `direction` (the terminus or heading on the signs: "towards Abbey Wood");
  - `stops` when known;
  - `notes` for what matters at that step: which terminal station, platform, which exit, "change here", "tap in with contactless", the last train.
- `lat` and `lng` on every station and stop you can look up, so the map draws each ride in its line's colour; a stretch with no coordinates shows only as a plain grey line. Always on a taxi step's `from` (pickup) and `to` (drop-off).

Check lines, stations and times against the operator or a journey planner; do not give a line, exit or time you have not seen.

Example, Heathrow to Trafalgar Square. `from` is Heathrow Terminal 2 (lat 51.4713, lng -0.4527); `to` is Citadines Trafalgar Square, address 18-21 Northumberland Ave, London (lat 51.5069, lng -0.1254). The `steps`, in order:

1. `walk`, 5 minutes, to Heathrow Terminals 2 & 3 station (lat 51.4713, lng -0.4547), with the note: Follow the purple Elizabeth line signs from arrivals.
2. `train`, `line` Elizabeth line, its purple `line_color` (hex 6950A1), `direction` towards Abbey Wood, `from` Heathrow Terminals 2 & 3 (lat 51.4713, lng -0.4547) `to` Tottenham Court Road (lat 51.5165, lng -0.1308), 8 `stops`, 30 minutes.
3. `subway`, `line` Northern line, its black `line_color` (hex 000000), `direction` southbound, Charing Cross branch, `from` Tottenham Court Road (lat 51.5165, lng -0.1308) `to` Charing Cross (lat 51.508, lng -0.1247), 5 minutes, with the note: Change here.
4. `walk`, 4 minutes, to Citadines Trafalgar Square, with the note: Trafalgar Square exit.

### Cab steps (`ride_apps`)

For a `taxi` step, recommend the ride apps that actually operate in that city, best first, each with a one-line `reason` from current information (reliability at that airport, price, a dedicated pickup zone, licensed taxis). For example, `ride_apps` lists first `provider` uber with the reason Most reliable at T2 arrivals, then `provider` ola with the reason Often cheaper.

- `provider` is one of `uber`, `lyft`, `bolt`, `ola`, `rapido`, `grab`, `careem`, `freenow`; leave out apps that aren't on that list or don't run there.
- Name the provider only. Never give a URL: the app builds the link from the step's pickup and drop-off and opens the cab app, or its App Store page.
- Booking and paying stay in the cab app; say so if the user asks Plotto to book a ride.

## Save

Write them with `plotto_update_trip` per the `trip-sync` skill: `add_leg` or `update_leg` for legs, and `update_item` with `transport_from_prev` in its `set` for hops, or `route` in its `set` for routes (a route replaces the old one whole, so send all of it; `route` set to null removes one). Tell the user only the choices that cost money or need booking.
