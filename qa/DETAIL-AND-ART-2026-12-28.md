# Detail and artwork QA

Owner confirmed source-backed Anime-Dunya Home renders on iOS Player 9.0.112+292; cards lack artwork and the title screen has no prepared episodes. AniZone reports temporarily unavailable. The cloud browser received an explicit regional access denial (403) for Anime-Dunya; no further source requests or circumvention. No live AniZone metadata was verified this turn.

beta.11 preserves V4 and adds source-backed Explore Popular Anime, strict normalization of legitimate supplied same-origin artwork references (including browser-global-free image parsing), and cached exact-title metadata fallback on successful empty/unreadable HTML only. It never substitutes another title or manufactures episode IDs; access denial remains explicit. beta.8 preserves AniZone behavior and returns coarse failure categories without raw response data. Both playback resolver functions unchanged.

PASS: 28 selected regression checks plus 10 focused native bridge, missing-art, exact cache, denial, Home grid and redacted diagnostic checks; ZIP/manifest/bundle hash integrity. Actual iPhone cover rendering, title metadata, exact episode listing and native playback remain UNVERIFIED. The source's authorized metadata or transport support is required before claiming a complete provider module.
