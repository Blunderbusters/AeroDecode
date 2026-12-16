# CargoDecode ↔ Crew Pay Decoder — how the two apps fit together

Two apps, two repos, two Claude chats, one set of users. The chats cannot talk to each
other, so this file is the contract. **Read it before editing either app.**

Last verified: 2026-12-16, against AeroDecode v24.4 and Pay Decoder build 138.

---

## 1. They are the same origin

```
https://blunderbusters.github.io/AeroDecode/
https://blunderbusters.github.io/Aero-Pay-Decoder/
```

Same scheme, host and port — so **they share one localStorage**. That is deliberate and it
is what makes single sign-in work, but it also means a key collision in one app corrupts
the other.

**Rule: namespace every key.** CargoDecode owns `ad_*`. Pay Decoder owns `adp_*`.
The only key either may read or write outside its own prefix is `ad_unlock`.

Verified today: 35 `ad_*` keys in CargoDecode, and the only key both apps touch is
`ad_unlock`. That is correct. Keep it that way.

## 2. Sign-in is shared, and must stay shared

Both apps carry the same gate: same salt, the same 2,701 allowlist hashes, and the same
`ad_unlock` key. Sign into either and you are signed into both — which is what the banner
promises.

**Rule: the allowlist changes in both repos in the same push, or in neither.** If one app
regenerates `allow.json` from a newer seniority list and the other does not, the same
employee number is accepted by one app and refused by the other. CargoDecode's allowlist is
currently 30 hashes ahead of the October seniority list; Pay Decoder matches it exactly.

Only CargoDecode carries the owner master hashes. Pay Decoder has none, so the owner signs
in there with an employee number like anyone else.

## 3. Usage reporting is shared, and already correct

Both report to `cargodecode.aeroscribe.workers.dev/hit`, so the owner Usage card shows
people from both apps in one table.

They are told apart by the version string: CargoDecode sends `v24.4 · 2026-12-15`,
Pay Decoder sends `build 137`.

They are counted separately because the throttle keys are namespaced — `ad_b*` against
`adp_b*`. If those were shared, whichever app you opened first each day would claim the
day and swallow the other's opens. They are not shared. **Do not "simplify" them.**

**Consequence worth knowing:** the Usage card's person count is the union of both apps.
A row is one person, not one app. As of today no row reports `build 137`, because the
Pay Decoder link never reached anyone's phone (see §5).

## 4. Pay Decoder has no offline support — its service worker never registers

Pay Decoder builds its worker as a string and registers it from a `blob:` URL:

```js
navigator.serviceWorker.register(URL.createObjectURL(new Blob([sw],{type:'text/javascript'})))
```

Browsers reject this. Tested in Chromium today:

```
TypeError: Failed to register a ServiceWorker:
The URL protocol of the script ('blob:...') is not supported.
```

It is wrapped in `.catch(function(){})` inside a `try`, so it fails **silently**. The app
looks fine and has no offline capability at all. The repo has no `sw.js`, no `version.txt`
and no manifest.

That matters because CargoDecode's whole promise is "works with no signal", and the banner
hands crew straight from one to the other.

**Fix:** ship a real `sw.js` at `/Aero-Pay-Decoder/sw.js` registered with `{scope:'./'}`.
Scope keeps it clear of CargoDecode's worker, which is scoped to `/AeroDecode/`.
CargoDecode's `sw.js` is a working reference — it already handles the cases that matter
(cache-first with background revalidate, required-entry install, a `?fresh=1` escape hatch,
and separate deadlines for a first load and a background refresh).

## 5. The version string is the deploy mechanism — never edit a built page without it

Three things must move together, or an update reaches nobody:

| | |
|---|---|
| `var BUILD='…'` in `index.html` | what the running app believes it is |
| `version.txt` | what the updater compares against |
| `V='cargodecode-vNN-N'` in `sw.js` | the cache name; unchanged means the old page keeps being served |

This already bit once. The Crew Pay Decoder banner was added to CargoDecode's `index.html`
without bumping any of the three. GitHub Pages served the new file for weeks; every
installed app compared `version.txt` to its own `BUILD`, saw the same string, concluded it
was current, and never fetched. The banner was live and invisible.

**Rule: any edit to a built `index.html` bumps `BUILD` in the same edit.** CargoDecode's
`build.js` derives the other two from `BUILD` automatically — editing the built file by
hand bypasses that, so do it by hand too.

Pay Decoder has no `version.txt` at all, so it has no update path. Adding one is part of §4.

## 6. Editing the same folders from two chats

Both repos are connected to both chats. Two chats writing the same file will clobber each
other, and the loser never knows.

**Rule: one app per chat.** The CargoDecode chat edits `AeroDecode/`. The Pay Decoder chat
edits `Aero Pay Decoder/`. A change that spans both — the allowlist, the shared gate, the
beacon — gets written by one chat and announced here.

**Rule: read before you write.** Stage the file from disk, confirm the byte count matches
what the stage reported, and only then edit. A copy taken before the bridge finished
writing is short and looks complete — that happened today, and a 1.35 MB page came back
15 KB truncated.

## 7. Open items

- ~~Pay Decoder: real service worker, `version.txt`, manifest, offline.~~ **Done, build 138.**
  It now registers `./sw.js` at scope `./`, caches its shell and the cdnjs pdf.js/xlsx
  libraries, and survives a reload with the network down. `version.txt` and
  `manifest.webmanifest` added. Its updater was rebuilt to match CargoDecode's: it reads
  `version.txt` rather than re-downloading 550 KB to find one string, it downloads the
  replacement BEFORE discarding the cache, every fetch is time-boxed, and the loop guard is
  a counter rather than a look at the address bar — the old `?v=` sniff would have frozen
  updates permanently once that query got baked into an installed app's start URL.
- `bump.js` added to the Pay Decoder repo. Run `node bump.js 139` instead of editing the
  three version places by hand; it refuses to write a page with a syntax error or a
  duplicate element id. CargoDecode has `build.js` for the same reason.
- CargoDecode `allow.json` is 30 hashes ahead of the October seniority list. Regenerating
  revokes access for anyone who has left. Owner's call — and both repos change together.
- Cross-links exist both ways: CargoDecode -> `../Aero-Pay-Decoder/` (banner under the
  header), Pay Decoder -> `../AeroDecode/` (back-link under its nav). An earlier draft of
  this file said the promotion was one-way; that was wrong.
- Pay Decoder footer now carries the same support route as CargoDecode (Report an issue,
  Suggest a feature, Sign out, build stamp, CargoAeroData@gmail.com) as of build 138.
  Its footer "Report an issue" drives the app's OWN reporter, which can attach audit data.
