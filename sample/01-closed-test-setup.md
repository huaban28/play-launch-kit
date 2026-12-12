# Ch.1 Closed Test Setup — the 12×14 gate

> Sample chapter. Based on PocketDesk (track live Nov 24, 2026; 12 opted in
> Nov 25) and SolarDesk (≥12 since Dec 6, 2026).

## The rule (personal developer accounts)
Before you can apply for production access, Google requires a closed test with
**at least 12 testers opted in continuously for 14 days**. The clock is about
opted-in testers, not installs, not group members, not downloads.

Three numbers people confuse:
| Number | What it means | Counts toward 12? |
|---|---|---|
| Group members | People in your Google Group | ❌ |
| Opted in | Clicked "Become a tester" on the opt-in link with that Google account | ✅ |
| Installed/opened | Actually ran the app | ❌ (but you need real feedback later) |

Real lesson: on Nov 25, 2026 our tester group had 10 members but only
**2 opted in**. Group membership ≠ opt-in. Every tester must personally open
the opt-in link while signed into the Google account they'll install with.

## Setup order (do not recruit before the link works)
1. Developer account identity verification approved.
2. Phone verification (contact phone + developer phone — two codes).
3. Signed AAB uploaded to a **closed testing** track. (Internal testing does
   NOT count toward the 12×14 gate.)
4. Tester list: choose **Google Group** (anyone-can-join, lowest friction —
   no collecting emails) or email list. You pick one per track.
5. Publish the track changes and wait for review of the release.
6. Get the opt-in link: `https://play.google.com/apps/testing/<your.package>`
7. **Test it yourself first** with a non-developer Google account: join group →
   open link → Become a tester → install. Only then recruit.
   (Recruiting before the link works wastes your warmest contacts — we
   deliberately waited, Nov 23 decision.)
8. Recruit to **15+**, not 12. People drop, forget to opt in, or use the
   wrong account. Buffer is the whole game.

## Keeping the clock alive
- Check opted-in count in Play Console, not group size. Screenshot it weekly.
- Closed-track updates do **not** reset the 14-day clock. Ship fixes during
  the test — it also becomes production-application material (ch. 5).
- If count dips below 12, recruit immediately; continuity is the requirement.
- Nudge template (day 7 / day 12): see `templates/recruitment-en-zh.md`.

## Reciprocal testing etiquette (exchange communities)
- Install theirs the same day, keep 14 days, open it, send screenshot proof.
- Keep/quit triage: keep partners whose link works and who reply; quit
  no-link / no-reply partners early instead of carrying dead weight.
  (Our Nov 26 triage cut 5 dead exchanges and kept the working ones.)
- Never promise daily use you won't do; "open occasionally + report crashes"
  honestly stated beats fake enthusiasm — Google reads the application, and
  your answers must match what actually happened.

## Verify in Console
- [ ] Track is Closed testing (not Internal)
- [ ] Opted-in count ≥12 today, and date it first hit 12 (clock start)
- [ ] Opt-in link works from a fresh account
- [ ] Expected application date = clock start + 14 days (estimate, Console decides)
