# Reclaiming Our Space

A one-page site with an events calendar. No build step: `index.html` reads `events.csv`.

Run locally: `python3 -m http.server 8741`, then open http://localhost:8741

## Going live
1. Put `events.csv` into a Google Sheet. Format the date, start and end columns as plain text.
2. Use two tabs: **Working** for ideas and drafts, **Public** for approved events only.
3. File > Share > Publish to web > choose the **Public** tab > CSV. Never publish the whole document.
4. In `index.html`, under Settings: set `events` to that link, `whatsapp` to the coordinator's number, `sample` to `false`.
5. Host the folder on any static host. Google can take a few minutes to publish an edit.

## Adding an event (volunteers)
One row per event. Repeat events need a row for each date.

| Column | What to write |
|---|---|
| id | Any unique number. Never change it: shared links depend on it |
| date | 2027-01-09 |
| start, end | 19:30 (7:30 PM also works). Same day only |
| type | circle, books, movement, outdoors, social or learning |
| host | First name only, with her permission |
| area | Neighbourhood only. Leave blank if it gives the venue away |
| newcomers | yes or no |
| rsvp_url | Optional form link. Blank means RSVP by WhatsApp |
| status | confirmed, cancelled or draft |

Add `#check` to the site address to see rows that need fixing.

**Everything in the Public tab can be read by anyone, including draft rows.** Never put addresses, phone numbers or private notes there.
