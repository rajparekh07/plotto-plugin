# Plotto

**What this plugin can do.** This plugin connects Claude to the Plotto server (`https://api.getplotto.app/mcp`). Its tools can create, change and delete your trips in your Plotto account, and undo those changes.

- **Delete:** yes. One tool deletes a trip. It can be undone for 30 days.
- **Change access:** yes, only by deleting. Deleting a trip you own and have shared removes it for everyone on it, so they lose access. Deleting a trip someone shared with you takes only you off it. No tool invites anyone or shares a trip; invite links are made only in the Plotto iPhone app.
- **Send:** no tool sends email, chat messages or invites. When a trip changes, the server sends a silent push notification to the Plotto app on the iPhones of the people on that trip so the app can refresh. It carries only the trip's id and version and shows nothing on screen.
- **Publish:** no. Nothing is posted or made public.
- **Pay:** no. Nothing is bought, booked or paid for.

Plan trips with Claude and keep them in Plotto. Claude turns a trip idea into a day-by-day plan with a stay for each night, places to visit, travel between cities and what to book ahead, then saves it to your Plotto account. The Plotto iPhone app shows the same trip on a map and a timeline, and Claude can design custom screens for it, such as a packing or shopping checklist.

## Use it

1. Add the plugin, then connect the Plotto connector from the plugin's Connectors tab and sign in to Plotto. Plotto is in a private beta, so new accounts made with a passkey need an invite code; Sign in with Apple needs none.
2. Ask Claude to plan a trip, for example: "Plan 3 days in Rome in Plotto, staying near Termini."
3. Ask for changes in the same way ("swap day 2 and day 3", "what do I still need to book?", "put this trip in my calendar", "save these places to Google Maps"). Changes you make in the app, such as ticking an item as booked, are kept when Claude edits the trip. If a change goes wrong, ask Claude to undo it.

The plugin has five skills:

- **plotto-planner** plans a trip and saves it, and designs custom screens.
- **trip-sync** has the rules for reading and saving trips safely, exporting a calendar file or Google Maps links, and deleting a trip.
- **advance-booking-check** marks the sights that need a ticket booked ahead, and by when.
- **transport-selector** chooses how to get between cities and between stops in a day.
- **booking-discovery** finds bookings you already made in your own mailbox, only when you ask or agree.

## What the server's tools can do

The Plotto server has ten tools. They work only on your own Plotto trips and on trips someone shared with you.

- **Read only, change nothing:** `plotto_list_trips`, `plotto_get_trip`, `plotto_get_history` (a trip's earlier versions), `plotto_optimize_day` (proposes a shorter order for one day's stops without saving it) and `plotto_get_ui_schema` (the layout format for custom screens).
- **Export:** `plotto_export` gives a trip as a calendar file for you to import yourself, or as links that save its places to a list in Google Maps, which you open and save yourself. For the Google Maps links it looks each place up with Google (see Data) and keeps the place IDs it found in the trip, as a new version in its history; nothing else in the trip changes.
- **Create:** `plotto_create_trip` makes a new trip in your account.
- **Change:** `plotto_update_trip` changes a trip: its title, dates, days, places, stays, travel legs, booking statuses, notes and custom screens. On a shared trip, everyone on it sees the change.
- **Undo:** `plotto_undo` puts a trip back to an earlier version, or brings back a trip deleted in the last 30 days.
- **Delete:** `plotto_delete_trip` deletes a trip. It can be brought back with `plotto_undo` for 30 days; after that it is erased. Deleting a trip you own that you have shared deletes it for everyone on it, so they lose access to it, and an undo brings back the trip but not them. On a trip someone shared with you, it only takes you off the trip; the trip stays for everyone else.

The plugin's skills tell Claude to delete a trip only when you ask, and to name the trip first. None of the tools pay for anything, book anything, send email or messages, or publish anything. None of them invite anyone or share a trip: invite links are made only in the Plotto iPhone app. The only change to who can see a trip that a tool can make is the delete described above. When a trip changes, the server sends a silent notification to the iPhones of everyone on that trip so the app can refresh; it shows nothing on screen.

## Data

The plugin connects Claude to Plotto's server at `https://api.getplotto.app/mcp`. It sends that server the trips you plan: their title, dates, places with coordinates, the categories places are sorted into (a name and an emoji each), stays, travel legs, booking statuses and references, notes and any custom screens. Plotto stores them in your Plotto account so you can see them in the app, and keeps earlier versions of each trip (the last 50, and a deleted trip's for 30 days) so a change can be undone.

The server keeps a log line for each request: which tool was called, whether it worked, how long it took, the answer's size and your Plotto user id, never trip content or your IP address. Log files are deleted after 180 days. Each account and each sign-in address has a request limit, held in memory only.

You sign in to Plotto with Sign in with Apple or a passkey. Your account keeps your Apple account id and the email Apple shares (which can be a private relay address), or your passkey's public key and the name or email you gave it.

When you ask for Google Maps links (in Claude, or Save to Google Maps in the app), Plotto's server sends each place's name, address and an area of about 1 km around its coordinates to Google's Places API to find its Google place ID, asking Google for nothing but that ID. It sends nothing about you or the rest of the trip, only does this when you ask, and keeps the IDs it found in the trip so the next time only new or changed places are looked up. The links themselves open in Google Maps, where saving the places to a list is between you and Google.

When a trip changes, the server sends your iPhone a silent notification through Apple's push service. It carries only the trip's id and version number. A custom screen can show a picture from a web address Claude has seen, such as a museum's page; the app loads it directly from that site, without cookies, so that site sees an ordinary image request from your phone.

Plotto never reads your mail. When you ask Claude to look for bookings, Claude searches your mailbox with the mail connector you already have in Claude, and saves only booking fields to Plotto (reference, provider, times, places, and the mail's id so it can be found again). Mail text, payment details, ID numbers and other travellers' details are never saved.

The owner of a trip can share it with an invite link. Up to 7 people can join with one link, within 7 days, and a trip can have up to 11 people. Everyone on a shared trip sees and changes the whole trip, in the app or with their own Claude, sees who made the latest change, and sees the others' names (a passkey's name, or the email Apple shares). People who join see its earlier versions only from when they joined. Anyone who has a link can see the trip's title and dates until it is used up, withdrawn or expires, and whoever opens it signed in also sees the owner's name.

Plotto gives each trip a readable name made from its title and dates, such as `rome-oct-3-5-2026`, which Claude uses to refer to the trip and to find it when a chat names it. A trip gets a new name when its title or dates change and keeps its 10 most recent earlier ones, so older chats still find it; a deleted trip's names are kept for 30 days, then deleted (at once if a new trip is made with its id). Someone a trip is shared with has names of their own for it.

Invite links, the trip links Claude gives you after a save, and the sign-in pages are at `https://link.getplotto.app`, served by the same Plotto server. A trip link holds only the trip's id; its page shows nothing of the trip, and Plotto keeps no record of anyone opening it. Removing someone, or deleting the trip, takes it away from them.

The plugin runs no code on your computer and contains only skills and the connector address.

The full privacy policy, including how to delete your account, is at https://getplotto.app/privacy.

## License

Apache License 2.0. See [LICENSE](LICENSE).
