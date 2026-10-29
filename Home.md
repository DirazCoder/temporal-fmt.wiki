# Welcome to the temporal-fmt wiki!

Note: I am kind of bored with this library. Honestly, idk what to add or fix; it's pretty comprehensively tested against anything you could think of, and it had lots of stuff fixed, so idk what to fix now. Updates might be like, idk, 2x or 3x or 4x slower than they used to be. It has lots of features, basically a full kit, so I don't want to add anything like things no one asked for, e.g., CLI or mod system. You should check out my other new project, [nitpicky-md](https://github.com/DirazCoder/nitpicky-md) only if you use md. I hope you do, but it will be the one I might focus more on, probably.

# Roadmap & known issues

Stuff that's worth writing down but doesn't belong in the README — mostly resolved issues with some backstory, plus a couple of decisions I keep having to re-explain in GitHub issues so I'm putting them here instead.

Nothing's currently blocked or waiting on a design discussion. If you find a real gap, open an issue.

## Resolved

**`parse` threw on format strings mixing 24-hour and 12-hour tokens.** `resolveHour()` checked `fields.hour` first and returned it if present, which meant anything captured into `fields.hour12`/`isPM` just got ignored. So `'HH h a'` — the kind of thing you'd get from copy-pasting an example and half-editing it — parsed fine, silently keeping the 24-hour value and throwing away the 12-hour one. Everything else in `parse` already rejects ambiguity like this (missing `a` on a 12-hour token throws, a bad weekday throws), so this was the one hole.

Fixed: `resolveHour()` throws the moment both `fields.hour` and `fields.hour12` are set, before it tries to resolve either one. Doesn't matter if they'd have agreed — two hour tokens in one format string isn't something `parse` should be arbitrating.

**`Intl`/`Temporal` interop broke `format()` on polyfilled environments.** On Node <26 without native `Temporal`, calling `format()` with locale tokens (`MMMM`, `EEEE`, `a`) threw `Cannot use valueOf`. Root cause: `Intl.DateTimeFormat` reads fields straight off a native `Temporal` object, and a userland polyfill object isn't native, so the read just failed.

Fix was to detect native support once and cache it (`intlSupportsNativeTemporal()`), and fall back to the polyfill's own `Temporal.prototype.toLocaleString()` when native support's missing — that method's part of the spec itself, so the polyfill handles formatting internally without needing the engine to recognize it as a real `Temporal` object. Checked against the README's French, Arabic, Japanese, and Hebrew-calendar examples on Node 22 and got identical output to the native path.

One correction: I'd previously written here that `parse` had the same failure mode through `getLocaleVocab()`. That was never true — `getLocaleVocab()` builds its lists from plain `Date` objects and `Intl.DateTimeFormat`, not from `Temporal` at all.

**`matchesFormat` was removed, then restored.** It originally only checked shape and vocabulary — two digits for `MM`, a real month name for `MMMM` — not whether the resulting date could exist. `matchesFormat('yyyy-MM-dd', '2026-02-30')` returned `true`. Removed in favor of `parse()`, which builds a real `Temporal` object and lets `Temporal` reject invalid dates via `overflow: 'reject'`.

Restored in 0.9.80 from the package root and `temporal-fmt/legacy` (also as `legacyMatchesFormat`) for scripts that still depend on it. It still only checks shape and vocabulary — that behavior hasn't changed. New code should use `parse()`.

## Won't change

**2-digit year resolution is POSIX-style, not reference-date-based.** Given `yy`, `parse` maps `00–68` to `2000–2068` and `69–99` to `1900–1999` — same rule `strptime` uses. The date-fns approach (nearest century to a reference date you pass in) makes `parse`'s output depend on when you call it, which felt worse than a fixed cutoff. If you need this to be unambiguous, use `yyyy`. That's the real fix.

## Want to help?

Found something not listed here? Open an issue. If it looks like it needs a design decision rather than a straightforward fix, say so in the issue and we can hash it out before anyone writes code.