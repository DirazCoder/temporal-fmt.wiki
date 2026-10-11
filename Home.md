# Welcome to the temporal-fmt wiki!

MESSAGE FROM ME 11/10/2026: This library slowed a lot, I know; I lost massive interest in it and just worked on "What the fuck happens if you do this or make the most complex shit in the world, e.g., a browser engine, possible?" Those types of projects now. This project may not be touched for another month. Best luck, I guess. I hope it gets touched less than that... Also, yeah, the library lost downloads a lot after I slowed down; it's not dead, but fewer people are using it after I release fewer versions. Good luck. Oh yeah, I didn't lose interest in browsers and JS; I still absolutely fucking love them, but I lost interest in the library. Single dev is a pain, bro. I am also very interested in C#. kinda, I am not good at it, so I use AI for it to learn, not for production. I know TypeScript and JS very well, and I still do write myself. I am also very interested in projects like YouMod. Yeah, I like jailbreak tweaks and Objective-C shit at it too. Btw, I always keep track of it. I know this isn't about me, but I'm just letting you know. I will just probably fix whatever you report. Also, yeah, this wiki page hasn't been up to date, so it has stale info in it, and I am bored and not bothered updating it. This is an old wiki now, I guess; that's why ladies and gentlemen only read the readme. You can check out my Rust project "BrainFuck" compilers. It's AI; don't call me for it. It's basically an experiment. Don't take it too seriously. I got Minecraft Java mods; those aren't AI. I just took templates from, don't ask me where I got them from, and smashed them together and edited them to add my own and used a pixel image editor because Minecraft is blocky. ALSO, yeah, I won't shut up, sorry. ALSO, shoutout to @MichaelMJD on YouTube (YouMod). He's genuinely goated, and like every video, I watch him all the time, and it fits my interest. "Did this mf just build this?" a "Wall Socket PC", yeah, pretty interesting videos. You can ignore this line of unnecessary info and read the outdated info below

# Roadmap & known issues

Stuff that's worth writing down but doesn't belong in the README — mostly resolved issues with some backstory, plus a couple of decisions I keep having to re-explain in GitHub issues so I'm putting them here instead.

Nothing's currently blocked or waiting on a design discussion. If you find a real gap, open an issue.

## Resolved

**`parse` threw on format strings mixing 24-hour and 12-hour tokens.** `resolveHour()` checked `fields.hour` first and returned it if present, which meant anything captured into `fields.hour12`/`isPM` just got ignored. So `'HH h a'` — the kind of thing you'd get from copy-pasting an example and half-editing it — parsed fine, silently keeping the 24-hour value and throwing away the 12-hour one. Everything else in `parse` already rejects ambiguity like this (missing `a` on a 12-hour token throws, a bad weekday throws), so this was the one hole.

Fixed now: `resolveHour()` throws the moment both `fields.hour` and `fields.hour12` are set, before it tries to resolve either one. Doesn't matter if they'd have agreed — two hour tokens in one format string isn't something `parse` should be arbitrating. Error message and examples are in the README.

**`Intl`/`Temporal` interop broke `format()` on polyfilled environments.** On Node <26 without native `Temporal`, calling `format()` with locale tokens (`MMMM`, `EEEE`, `a`) threw `Cannot use valueOf`. Root cause: `Intl.DateTimeFormat` reads fields straight off a native `Temporal` object, and a userland polyfill object isn't native, so the read just failed.

Fix was to detect native support once and cache it (`intlSupportsNativeTemporal()`), and fall back to the polyfill's own `Temporal.prototype.toLocaleString()` when native support's missing — that method's part of the spec itself, so the polyfill handles formatting internally without needing the engine to recognize it as a real `Temporal` object. Checked this against the README's French, Arabic, Japanese, and Hebrew-calendar examples on Node 22 without native `Temporal` and got identical output to the native path.

One correction while I'm here: I'd previously written on this page that `parse` had the same failure mode through `getLocaleVocab()`. That was never true — `getLocaleVocab()` builds its month/weekday/day-period lists from plain `Date` objects and `Intl.DateTimeFormat`, not from `Temporal` at all. `parse`'s only actual `Temporal` dependency is needing *some* global `Temporal` (native or polyfilled) to construct the result it returns — unrelated to the interop bug, and it was fine the whole time.

**`matchesFormat` is gone, replaced by `parse`.** `matchesFormat` only checked shape and vocabulary — two digits for `MM`, a real month name for `MMMM` — not whether the resulting date could exist. `matchesFormat('yyyy-MM-dd', '2026-02-30')` returned `true`, because knowing February doesn't have 30 days requires actual calendar math the function never did.

I'd gone back and forth here on whether that math belonged bolted onto `matchesFormat` or in a separate export. Ended up being neither — `parse` builds a real `Temporal` object and lets `Temporal` reject invalid dates itself via `overflow: 'reject'`. Same call now throws instead of matching. It also validates weekday tokens against the date they're paired with, and localizes vocabulary the same way `format` does. Full usage in the README.

## Won't change

**Numeric fields always render in Western digits.** `yyyy`, `MM`, `dd`, `HH`, `mm`, `ss`, `SSS` come out `0-9` no matter the locale — only named fields (`MMMM`, `EEEE`, `a`) go through `Intl.DateTimeFormat` and actually localize. This is on purpose: most things consuming formatted output — logs, API payloads, filenames — want predictable ASCII digits, and the zero-padding logic here was never written to handle Arabic-Indic or Devanagari numerals. Need localized digits? Run the numeric pieces through `Intl.NumberFormat` yourself.

**2-digit year resolution is POSIX-style, not reference-date-based.** Given `yy`, `parse` maps `00–68` to `2000–2068` and `69–99` to `1900–1999` — same rule `strptime` uses. I considered the date-fns approach instead (nearest century to a reference date you pass in), but that makes `parse`'s output depend on when you call it, which felt worse than a fixed, if slightly arbitrary, cutoff. If you need this to be unambiguous, use `yyyy`. That's the real fix — not picking a different pivot year. Full writeup's in the README.

## Want to help?

Found something not listed here? Open an issue. If it looks like it needs a design decision rather than a straightforward fix, say so in the issue and we can hash it out before anyone writes code.