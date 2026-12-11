# Guide Dog — the light road into mocgoogle.com

The Guide Dog is a lightweight bridge site for Rick's 2012 Chromebook
(Chrome 53, end-of-life) and any other old browser or slow connection.
The main store at mocgoogle.com is built with modern page machinery that
a 2016 browser loads but cannot run, so it shows a white page. The Guide
Dog carries the same goods down a light road: every page is one plain,
self-contained HTML file with no external stylesheets, no external
fonts, no images, and no JavaScript at all — except the notes box,
which uses a small piece of old-style inline JavaScript (XMLHttpRequest,
ES5) that Chrome 53 can run.

Look: deep navy (#070913), large white bold text, one column. These
pages are a reading bridge, so they scroll like normal pages.

## File map

- `index.html` — the door: a short explanation and big links to the
  podcasts, the readings, the notes box, and the full store.
- `podcasts.html` — all 60 podcast episodes in order, each with an
  audio player (streamed from mocgoogle.com) and a Download video link.
- `readings.html` — the index of all 153 readings, grouped by the
  store's four categories: Physics & Science (38), The Dictionary (3),
  Stories & Pieces (111), Transcripts (1).
- `readings/<slug>.html` — one plain page per reading, full text,
  extracted from the store's reading-room build with the pagination
  furniture (counters, arrows, back links) stripped out.
- `notes.html` — the shared notes box: one text box that can be typed
  in on the laptop and read on the phone, or the other way round.

## The notes box shelf

The notes box talks over plain REST to Rick's existing Firebase
Realtime Database (the moc-arcade database):

- Database: https://moc-arcade-default-rtdb.firebaseio.com
- Node path: /guide-dog-notes-8f3k2.json
- Shape: {"text": "...", "updated": "..."}

On load it GETs the node and fills the box; Save PUTs the box's text
with the current time. A park bench, not a safe: anyone with the page's
address can read the box, so keep private things out of it.

Built 2026-12-11 as a local package, ready to upload to its own small
GitHub repo.
