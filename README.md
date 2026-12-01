# MusicInfoLookup

This is the contact page for `MusicInfoLookup/1.0`, a small background job that looks up facts about music on
Wikipedia and Wikidata. There's no code here.

## What it does

- **Wikipedia:** reads the pages of artists and albums for their genres and the influences artists have cited.
- **Wikidata:** reads artists' influences and movements.
- **It only reads.** It uses the public API, never edits anything, and doesn't sign in.
- It keeps short facts (a genre, a name) with a link to the page each came from, not the text of articles.

## How often

- It sends one request at a time, at least a second apart, with `maxlag=5`.
- After a `429`, a `503` or a `maxlag` or `ratelimited` error, it sends nothing more until `Retry-After` has passed, and
  for at least a minute. Without a `Retry-After`, it waits five minutes.
- Each page is normally checked again after about six months.

## Contact

If it's causing a problem, or you'd like it to slow down or stop, please
[open an issue](https://github.com/calvinv/music-info-lookup/issues/new).
