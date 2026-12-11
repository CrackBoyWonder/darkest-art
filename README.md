# darkest-art

The backdrop picture for a Discord bot's daily card.

- `backdrop.json` says which picture is current: `{ "day": "YYYY-MM-DD", "image": "https://..." }`. `day` is the UTC date the picture was made for.
- `backdrops/` holds the pictures, one per day, named by date. Only the last week is kept.

Both are rewritten once a day by an automated task.
