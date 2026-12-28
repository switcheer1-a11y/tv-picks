# tv-picks

`picks.json` is the list a TV app reads. The app checks it every 90 seconds while it is on screen. Everything here is public, so keep it to titles: no names, tastes or other personal details.

## Rules for picks.json

If any rule is broken, the TV ignores the whole file and keeps its last good list.

- File name `picks.json`, in the top folder of the `main` branch. Valid JSON, UTF-8, under 200 KB.
- `updated`: the date, like `28 December 2026`.
- `rows`: 1 to 8 rows. Each has a `title` (up to 80 characters) and `items` (1 to 20).
- Every item needs all of these, none empty:
  - `name` (up to 120 characters)
  - `where`: exactly `Netflix`, `JioHotstar`, `Prime Video`, `ZEE5`, `Sony LIV` or `Cinemas`
  - `date` (up to 40), `kind` (up to 120), `about` (up to 400), `why` (up to 200)
  - `netflix`: only on Netflix items, and required there. It is the number in the title's address, `netflix.com/in/title/<number>`, as text of 5 to 10 digits. Check that the page is the right title before using it. Leave the field out of all other items.
  - `link`: required on Prime Video, ZEE5 and Sony LIV items, optional on JioHotstar, never on Netflix or Cinemas. One wrong or extra character makes the TV ignore the whole list. Exact forms:
    - JioHotstar: `hotstar://content/<number>`
    - Prime Video: `https://app.primevideo.com/detail?gti=amzn1.dv.gti.<id>`. The id is in the source of the title's primevideo.com page, not the short code in its address.
    - ZEE5, films only: `https://www.zee5.com/movies/details/<name>/0-0-<id>`
    - Sony LIV: `https://www.sonyliv.com/shows/<name>-<number>` or `https://www.sonyliv.com/movies/<name>-<number>`
  - `art` (optional): `{ "hero": "<address>", "card": "<address>", "x": 0.68 }`, all three together. `hero` is the large background, `card` the small tile, and `x` is where the main face sits, a number from 0 to 1 without quotes (0.68 if unknown). Anything else is dropped and the title shows the app's own scene; it never makes the list fail. Link to pictures, don't copy them here. Allowed addresses:
    - TMDB: `https://image.tmdb.org/t/p/<size>/<file>.jpg`, size `w300`, `w500`, `w780` or `w1280` only (use `w1280` for `hero`, `w780` for `card`)
    - Netflix: `https://<host>.nflxso.net/dnm/api/v6/<code>/<code>.jpg`, optionally ending `?r=<code>`

## Opening a title on the TV

Add this next to `updated`, using the current UTC time:

```json
"open": { "name": "Ray Gunn", "at": "2026-12-28T14:55:00Z" }
```

- `name` must match an item in the list exactly. Cinema titles can't be opened. JioHotstar items without a `link` open the app, not the title.
- It works only while the app is on screen, within 10 minutes of `at`, and once for each `at`.
- An old `open` does nothing, so it can stay in the file.
