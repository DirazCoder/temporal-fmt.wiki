# Welcome to the temporal-fmt wiki!

# Roadmap & Known Issues

This page tracks the gaps and open questions in `temporal-fmt` — the stuff that's honest to call out but doesn't belong in the README. If you're looking for a way to contribute, this is the place to start.

Everything here falls into one of four buckets, and the bucket matters more than the description: it tells you whether there's a PR waiting to happen, a design conversation to have first, something already settled, or nothing to do at all.

## 🟡 Open design questions — needs discussion before a PR

These are real gaps worth closing, but the fix changes what a function *is*, not just what it does. Open an issue and propose an approach before sending a PR — otherwise you're guessing at a decision nobody's made yet.

*(nothing open right now — check back or file one if you've found a gap)*

## ✅ Resolved

### `parse` throws on format strings that mix 24-hour and 12-hour tokens

`resolveHour()` used to check `fields.hour` (from `HH`/`H`) first and return it if present, silently ignoring anything captured into `fields.hour12`/`isPM`. A format string like `'HH h a'` — plausibly a copy-paste leftover from editing an example — parsed without complaint, with the 24-hour value winning and the 12-hour value dropped on the floor unread.

That stood out as the one ambiguity `parse` didn't already reject. Missing `a` on a 12-hour token throws, an incomplete date throws, a mismatched weekday throws — but two hour tokens disagreeing, or even agreeing, passed silently.

Fixed: `resolveHour()` now throws whenever both `fields.hour` and `fields.hour12` are set, before either resolution branch runs — so it doesn't matter whether the two values agree. `parse` won't pick a winner between two tokens that shouldn't both be in the format string to begin with. See the README for the exact error message and examples.

### `Intl`/`Temporal` interop gap in `format()` on polyfilled environments

On Node < 26 without native `Temporal`, locale-aware tokens (`MMMM`, `EEEE`, `a`, etc.) used to throw `Cannot use valueOf` when calling `format()`. The cause: `Intl.DateTimeFormat` reads fields directly off a native `Temporal` object, and a userland polyfill isn't one, so the read failed.

Fixed by detecting native support once (`intlSupportsNativeTemporal()`, memoized) and falling back to the polyfill's own `Temporal.prototype.toLocaleString()` when it's missing — that method is part of the Temporal spec itself, so polyfills implement the formatting internally without needing the engine to recognize the object. Verified this produces identical output to the native path across the README's own examples (French, Arabic, Japanese, and Hebrew-calendar cases), running on Node 22 with no native `Temporal`.

Correction to how this was previously described here: this page used to say `parse` shared the same failure mode via `getLocaleVocab()`. That was wrong even before this fix — `getLocaleVocab()` builds its month/weekday/day-period vocabulary from plain `Date` objects and native `Intl.DateTimeFormat`, never from a `Temporal` object, so it was never subject to the interop gap. `parse`'s only `Temporal` dependency is needing *some* global `Temporal` (native or polyfilled) to construct its result — a separate, unrelated requirement that was always true and still is.

### `matchesFormat` replaced by `parse`

`matchesFormat` only checked shape and vocabulary — two digits for `MM`, a real month name for `MMMM` — not whether the date could actually exist. `matchesFormat('yyyy-MM-dd', '2026-02-30')` used to return `true`, because February never having 30 days wasn't something the function could know without real calendar math.

The open question this page used to track was whether that calendar math should get bolted onto `matchesFormat` directly, or live in a separate export. It ended up being neither: `matchesFormat` is gone, replaced by a `parse` function that builds a real `Temporal` object and lets `Temporal` itself reject invalid dates via `overflow: 'reject'`. `parse('yyyy-MM-dd', '2026-02-30')` now throws instead of silently matching.

`parse` also validates weekday tokens against the date they're paired with, and matches locale-aware vocabulary (month/weekday names, AM/PM) the same way `format` does. See the README for full usage and error cases.

## 🟢 Intentional — not a bug, won't change

Listed here so nobody spends a PR "fixing" a decision that was made on purpose. If you disagree with the reasoning, that's a fine thing to raise as an issue, but it's a request to revisit a decision, not a bug report.

### Numeric fields always render in Western digits

`yyyy`, `MM`, `dd`, `HH`, `mm`, `ss`, `SSS` come out as `0-9` regardless of locale. Named fields (`MMMM`, `EEEE`, `a`) do localize, since those go through `Intl.DateTimeFormat`. The split is deliberate: most consumers of formatted output — logs, APIs, filenames — want predictable ASCII digits, and the library's zero-padding logic isn't built to handle non-Latin numeral systems like Arabic-Indic or Devanagari. If you need localized digits, run the numeric pieces through `Intl.NumberFormat` yourself.

### `parse`'s 2-digit year resolution is POSIX-style, not reference-date-based

Given a `yy` token, `parse` resolves `00–68` to `2000–2068` and `69–99` to `1900–1999` — the same convention POSIX `strptime` uses. This was a deliberate choice over the date-fns approach of picking the closest century to a caller-supplied reference date: a fixed rule keeps `parse` stateless and its output independent of when you happen to call it, at the cost of being a fairly arbitrary cutoff. If your use case needs unambiguous years, use `yyyy` instead of `yy` — that's the actual fix, not a different pivot point. See the README for the full writeup.

## Want to help?

- **Open design questions**: start an issue proposing an approach before writing code.
- **Found something new?** If it's not listed above, it's not a known issue yet — open one.