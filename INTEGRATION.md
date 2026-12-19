# CargoDecode ↔ Crew Pay Decoder — how the two apps fit together

Two apps, two repos, one set of users. Sessions editing them cannot talk to each other,
so this file is the contract. **Read it before editing either app.**

Last verified: 2026-12-19, against AeroDecode `v24.6 · 2026-12-17` and Pay Decoder `build 142`.
Both repos clean and in sync with `origin/main` at that time.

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

Verified: the only key both apps touch is `ad_unlock`. Keep it that way.

## 2. Sign-in is shared, and must stay shared

Both apps carry the same gate: the same salt, the same allowlist, the same `masterHashes`,
and the same `ad_unlock` key. Sign into either and you are signed into both — which is what
the cross-link banner promises.

Verified 2026-12-19 by running each app's gate script in an isolated context, not by eye:

```
salt            ADX::roster::795b5bdabcbc29ea   (both)
allowlist       2,671 hashes, sha aa69314dea0c5b61, byte-identical in both
masterHashes    ['585e5d9f71576232','177b8a553d0d2c52']   (both)
idHash('457414')  8a53aa885a4c45bb   in both       validate -> {ok:true} in both
```

### The salt history, so nobody "repairs" the wrong app

**CargoDecode has never been re-salted.** `git log -S"ADX::roster::"` returns exactly one
commit in AeroDecode's entire history — the one that introduced the salt — and it has not
changed since. The divergence was on the Pay Decoder side:

```
CargoDecode  ADX::roster::795b5bdabcbc29ea     always
Pay Decoder  ADX::roster::0bd08bf174ea-2026    through commit cbc4f51
Pay Decoder  ADX::roster::795b5bdabcbc29ea     from commit a4e3ba1 (build 141) onward
```

An earlier version of this file claimed the two salts already matched. That claim came from
comparing only the first eight characters — they share a prefix and diverge after it.
**Rule: compare the whole string, or better, hash the gate block. Never a prefix.**

Sign-in worked in both apps even while the salts differed, because `ad_unlock` stores the
raw employee number and each app re-hashes it locally. What broke was everything downstream
of the hash: one person produced two different ids, so the owner Usage card counted them
twice and could never put a name to a Pay Decoder row. The four rows that reported
`build 137` were hashed with the old salt and are permanently unnameable. Nothing recovers
them; they age out of the 7- and 30-day windows on their own.

### Two things to keep in mind

**The allowlist changes in both repos in the same push, or in neither.** If one app
regenerates from a newer seniority list and the other does not, the same employee number is
accepted by one app and refused by the other. Both were regenerated together on 2026-12-17
and now hold 2,671 hashes, matching the October seniority list. The previous 2,701-entry
list was 30 ahead of that roster; regenerating revoked those 30.

**Still unproven:** the two allowlists are byte-identical, but that was established by
hashing the strings, not by resolving 2,671 hashes back to a roster. Same bytes, yes. Same
people, unverified — and unprovable without the seniority list, which is never committed.

**`masterHashes` is now in the Pay Decoder too**, which it was not before build 141. The
owner code opens both apps, and the Pay Decoder holds pay and audit data. That followed as
a side effect of making the gates identical rather than as a decision; it is worth being a
deliberate one.

## 3. Usage reporting is shared, and already correct

Both report to `cargodecode.aeroscribe.workers.dev/hit`, so the owner Usage card shows
people from both apps in one table. CargoDecode additionally uses `/who` (the owner lookup,
needs the view key) and `/cal`.

They are told apart by the version string: CargoDecode sends `v24.6 · 2026-12-17`,
Pay Decoder sends `build 142`.

They are counted separately because the throttle keys are namespaced — `ad_b*` against
`adp_b*`. If those were shared, whichever app you opened first each day would claim the day
and swallow the other's opens. **Do not "simplify" them.**

Cloudflare KV free tier is 1,000 writes/day and the beacon writes once per person per day,
so the headroom is roughly 1,000 daily actives across both apps combined.

**The Usage card's person count is the union of both apps.** A row is one person, not one
app — but only from build 141 onward, for the salt reason in §2.

## 4. Pay Decoder offline support — fixed at build 138, do not revert it

The original worker was built as a string and registered from a `blob:` URL:

```js
navigator.serviceWorker.register(URL.createObjectURL(new Blob([sw],{type:'text/javascript'})))
```

Browsers reject this outright:

```
TypeError: Failed to register a ServiceWorker:
The URL protocol of the script ('blob:...') is not supported.
```

It sat inside a `try` with an empty `.catch`, so it failed **silently** for the app's entire
life. The app looked fine and had no offline capability at all.

It now registers a real `./sw.js` at scope `./` — scoped so it stays clear of CargoDecode's
worker at `/AeroDecode/` — caches its shell and the cdnjs pdf.js/xlsx libraries, and ships
`version.txt` and `manifest.webmanifest`. Verified: the worker registers, takes control on
reload, the full app renders with the server killed, and it self-updates to the next build.

## 5. The version string is the deploy mechanism — never edit a built page without it

Three things must move together, or an update reaches nobody:

| | |
|---|---|
| `var BUILD='…'` in `index.html` | what the running app believes it is |
| `version.txt` | what the updater compares against |
| `V='…'` in `sw.js` | the cache name; unchanged means the old page keeps being served |

This has bitten twice.

**Once as a silent no-op.** The Crew Pay Decoder banner was added to CargoDecode's
`index.html` without bumping any of the three. GitHub Pages served the new file for weeks;
every installed app compared `version.txt` to its own `BUILD`, saw the same string,
concluded it was current, and never fetched. The banner was live and invisible.

**Once as a near-miss that would have been worse.** The Pay Decoder salt change moved
`BUILD` and `version.txt` to build 140 and left `V='paydecoder-build-138'` in `sw.js`.
Published that way it would have told every phone an update was waiting and then served it
the cached build-138 page forever. It was caught before the push and realigned at 141.

**Rule: bump only through the tooling.** `bump.js` in the Pay Decoder moves all three and
refuses to write a page with a syntax error or a duplicate element id. Run `node bump.js <n>`;
do not edit the three places by hand.

**Gap: AeroDecode has no equivalent that works.** Its `build.js` derived the versions from a
module tree that no longer exists (§8), so AeroDecode's three places are currently moved by
hand on a 1.3 MB built page. Porting `bump.js` to it is the single highest-value piece of
tooling work outstanding.

## 6. One writer at a time

Parallel edits from two sessions produced drifting build numbers, a stale-file rejection,
and two gates that diverged. The agreed arrangement is that **one session holds the pen** on
both repos and makes its edits in sequence; any other session is read-only — it may read,
verify and report, but does not edit, commit or push.

Worth being precise about the cause, because single ownership alone does not fix it: the
collisions came from state living in a working tree and in chat memory instead of in a
commit. Build 140 existed for hours as an uncommitted local edit that everyone believed was
the live build, and it was never a commit at all. One session with one pen reproduces that
failure exactly.

**The discipline that actually prevents it:**

- Never end a session with a dirty tree.
- `git fetch && git status -sb` before the first edit of any session.
- One change, one commit, pushed immediately. The gap between "edited" and "pushed" is
  where both of the failures above lived.
- Re-read before you write. Stage the file, confirm the byte count matches what the stage
  reported, and only then edit — a copy taken before the bridge finished writing came back
  15 KB short and looked complete.
- Publish to Pages only by pushing. Nothing should reach the live site by any other route.
- After every push, verify `raw.githubusercontent.com` first, then the live URL in a real
  browser with a hard refresh.

## 7. Open items

- **Port `bump.js` to AeroDecode** so its three version places cannot drift (§5).
- **AeroDecode's allowlist and the roster** — the two apps match each other, but neither has
  been resolved back to a seniority list (§2).
- **`masterHashes` in the Pay Decoder** — decide whether the owner code should open the pay
  app, rather than leaving it as a side effect (§2).
- Closed 2026-12-17: ULR duty limits (commit `d01441e`) — the app assumed 20 h operational
  for a four-person crew where 12.D.1.c.v allows 22 h; reported by a user by email.
- Closed 2026-12-17: allowlists regenerated to 2,671 in both repos in step.
- Closed at build 138: Pay Decoder service worker, `version.txt`, manifest, offline.
- Cross-links exist both ways: CargoDecode → `../Aero-Pay-Decoder/` (banner under the
  header), Pay Decoder → `../AeroDecode/` (back-link under its nav).
- Pay Decoder's footer carries the same support route as CargoDecode — report an issue,
  suggest a feature, sign out, build stamp, CargoAeroData@gmail.com. Its "Report an issue"
  drives the pay app's own reporter, which can attach audit data.

## 8. Hard-won facts a fresh session will not know

**AeroDecode's module tree is gone.** `index.html` is ~1.3 MB and is now edited as a built
page by hand. `build.js`, `shell.html` and the 13 modules were lost when a container was
replaced, and were not recovered. Anything that reads like "regenerate from source" is not
available; there is no source but the built page.

**Why the v22.7 update button failed for every user.** `fetchNewPage()` is a programmatic
fetch, not a navigation, so it fell to the service worker's catch-all on an 8-second
deadline. Measured: failed at 8,007 ms through the worker, succeeded at 12,024 ms without
it, succeeded at 12,022 ms after the fix. The fix is the line in `sw.js` that lets the app's
own page pass through when it is fetched by script rather than navigated to:

```js
if(!isDoc && (url.pathname===base || url.pathname===base+'index.html')) return;
```

Do not remove it. The failure self-heals on the next open, because `sw.js` itself is always
fetched by the browser and never through the worker.

**The kill switch fails open, by design.** Both apps fetch `kill.txt` on every open and
again on visibility change. A missing file, a non-OK response, or any network error is
treated as *not killed*; only a first line of `on`/`1`/`kill`/`true`/`yes` suspends the app.
Both service workers treat `kill.txt` and `version.txt` as network-only — a cached kill
switch is not a kill switch. Offline devices cannot be reached at all.

**The device bridge silently no-ops on the first write to an existing file.** Proved with a
44-byte probe: a new file lands first time; an existing one gets a fresh mtime and keeps its
old content. A retry lands it. Always commit, re-stage, and compare bytes.

**Line endings differ between the working tree and the blobs.** AeroDecode's `index.html`
has been committed both as LF and checked out as CRLF, which makes the file appear to grow
or shrink by ~15 KB with no content change. Judge changes by `git diff --stat`, never by
file size.

**Automated fetchers can serve stale snapshots of the live Pages URLs.** On 2026-12-19 a
fetch of the CargoDecode page returned an "Access suspended" screen from a period when
`kill.txt` was `on`, while the repo's `kill.txt` read `off`; a fetch of the Pay Decoder page
returned build 140 two days after 141 and 142 shipped. An earlier note in this file inferred
from that that something was publishing to Pages outside of git. There is no evidence for
that in the history, and the stale-snapshot explanation fits everything observed. **Verify
the live site in a real browser, not through a fetching tool.**

**Data handling.** `allow.json` carries salted hashes only — never raw employee numbers. The
seniority list, the CBA, and uploaded crew schedules are never committed and never bundled;
only extracted limit values live in `cba.js`. The owner override is stored as a hash, never
as plaintext. Calendar import reads only entries stamped by the crew app; personal events
never leave the device. Source zips are gitignored and never published.
