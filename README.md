# tv-picks

`picks.json` is the list a TV app reads. The app checks it every 75 seconds while it is on screen. Everything here is public, so keep it to titles: no names, tastes or other personal details.

## Rules for picks.json

If any rule is broken, the TV ignores the whole file and keeps its last good list.

- File name `picks.json`, in the top folder of the `main` branch. Valid JSON, UTF-8, under 200 KB.
- `updated`: the date, like `28 December 2026`.
- `rows`: 1 to 8 rows. Each has a `title` (up to 80 characters) and `items` (1 to 20).
- Every item needs all of these, none empty:
  - `name` (up to 120 characters)
  - `where`: exactly `Netflix`, `JioHotstar` or `Cinemas`
  - `date` (up to 40), `kind` (up to 120), `about` (up to 400), `why` (up to 200)
  - `netflix`: only on Netflix items, and required there. It is the number in the title's address, `netflix.com/in/title/<number>`, as text of 5 to 10 digits. Check that the page is the right title before using it. Leave the field out of all other items.

## Opening a title on the TV

Add this next to `updated`, using the current UTC time:

```json
"open": { "name": "Ray Gunn", "at": "2026-12-28T14:55:00Z" }
```

- `name` must match an item in the list exactly. Cinema titles can't be opened. JioHotstar items open the app, not the title.
- It works only while the app is on screen, within 10 minutes of `at`, and once for each `at`.
- An old `open` does nothing, so it can stay in the file.
