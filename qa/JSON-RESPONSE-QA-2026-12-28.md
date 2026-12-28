# JSON response QA

iOS Synthetiq Player 9.0.112+292 user screenshot confirmed `Anime-Dunya returned malformed JSON` during search. It does not establish whether source returned HTML, an empty body or invalid JSON. beta.9 prefers the documented native JSON method for catalogue metadata, accepts a single leading BOM, and classifies invalid responses without exporting body, URL, headers or credentials. Existing status, response size, redirect and exact-resource checks remain in place; no additional requests or access-control workarounds. The previous beta remains immutable. AniZone beta.6 unchanged.

PASS: 9 focused Home/JSON tests (native JSON method, BOM, HTML/empty response no automatic retry) and 28 mocked/receipt regression tests, package integrity and hashes. Device import/search/Home and native playback are unverified. If HTML response persists, stop and inspect authorized provider interface; do not bypass site protections.
