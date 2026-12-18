# Concard — Spec Sheet

Written Dec 18, 2026, from this repo, the `concard` web repo, `docs/design-bible.md`, and Oskar's answers to the questions on the design board. The screens to review live on the **Concard — App Mockups** canvas: https://claude.ai/artifact/TxrXrKtKB9eHyZRkXGih9B (the rows marked Dec 18 are new).

This file is the plan: what Concard is, what's decided, and the roadmap through release. `CLAUDE.md` and `ARCHITECTURE.md` still say how the code works and how to work in it. When they disagree with this file about _what_ to build, this file wins, and the other two get corrected in the same PR.

## What Concard is

Concard is an app for meeting people at conventions. Your profile is a collectible trading card. Someone collects it by scanning the QR code on your phone, so only the collector needs the app open. Meeting the same person again upgrades their card in your binder. It's "Facebook for cons", not a dating app.

### Design principles

From the design bible, with Oskar's later calls marked.

1. **The card is the star.** Every screen exists to make, show, collect or admire cards. (Decided)
2. **Meeting in person is the only way to collect.** No remote collecting, no follower counts, no feed. (Decided)
3. **Cute, maximalist, a little old-web.** The chrome is a dark velvet display case so the cards glow; it avoids neon, purple-to-blue gradients and glassmorphism. (Decided in the design bible)
4. **No casino energy.** No random paid packs, no streaks, no XP, no leaderboards. (Decided)
5. **Works with bad con Wi-Fi.** Scans queue on the phone and sync later; the card's front is revealed when it syncs. (Decided)
6. **Short, casual copy.** "Nice pull." "You got a sticker!" "Someone collected you." (Decided)
7. **Safe to be found.** Anyone can block, remove or report a card, and nobody is told who did. (Proposed: the App Store requires this, see Safety)

### How to read this doc

- **Decided**: a call Oskar has made.
- **Proposed**: a suggestion. Keep, change or cut it.
- **Open**: needs a decision before that part gets built.

## Oskar's answers (Dec 18)

From the questions on the design board.

1. **Sign-in:** an emailed code by default, with an optional password, the same as Planit. (Decided)
2. **Cooldown:** 24 hours before you can collect the same person again. The code says 72 hours today, in two places (see Collecting). (Decided)
3. **Cards:** only one on display at a time. 2 cards on a free account, 5 with Plus (see Money). (Decided)
4. **Paid things:** decided later the same day, after talking through each Shop option. See Money. (Decided)
5. **concard.me:** just a landing page plus each person's `/username` page. More can be added later. (Decided)
6. **Database changes:** once the Supabase project is restored, they're saved into this repo so the database can be rebuilt from it. (Decided)

## Where it stands (Dec 18)

Phase 2 of the old 7-phase plan, plus the card editor and the meet loop. From `CLAUDE.md` → Status, and the screen map on the board.

- **Built:** Home, My card, Scan, Stickers, Binder; the card renderer and foil; the card editor (text in place, style, photo, links, affiliation); stickers (deco and fandom, placement, grants on collect).
- **Built, never tried against the live database:** sign-in (email and password), picking a username, making the first card, offline scans syncing through `collect_card`, the reveal. Nobody has run scan → collect → binder between two real accounts on a phone.
- **Not built:** sign-in with a code, the card switcher, a collected card's own screen, Activity, Settings, remove/block/report, the Shop. Sign out sits on Home because there's no Settings screen yet.
- **Behind the scenes:**
  - The Supabase project `concard` is **paused**, so nothing can sign in.
  - The web repo holds 18 migrations; this repo holds 4 more that were applied to the live project by hand and never copied over. Nobody can rebuild the database from either repo alone.
  - No tests and no automatic checks on pull requests.
  - Expo SDK 57; the newest is 58.
  - The concard.me site still draws the old card, not the card spec.
  - The domain concard.me isn't registered yet.

## Backend

Concard has its own Supabase project, `concard`, and never shares an account system with Oskar's other apps. (Decided, Dec 17)

### Getting it running again

- **Restoring the paused project needs Oskar's yes** and a free slot: Supabase's free plan allows two active projects. Planit uses one; Flossfolio's project is being paused to free the other. (Decided, Dec 17)
- **The database lives in this repo from now on (Decided, Dec 18).** After the restore, the live schema is saved as one starting migration in `supabase/migrations/`, checked against the web repo's 18 files and this repo's 4. From then on every database change is a migration here first. The web repo stops owning migrations, and `CLAUDE.md` and `ARCHITECTURE.md` get corrected to match.
- **Keys:** the app and the site hold only the publishable key. The service-role key never goes in an `EXPO_PUBLIC_*` variable, the repo or a chat. Supabase's security advisor runs after every change to the database.

### Costs

- **Building and testing:** free, through Expo Go and EAS Update.
- **Supabase:** free while building. Free projects pause after a week without activity. Once real people rely on it, plan on Supabase Pro (from $25 a month; check what a second project adds then, since Planit may be on Pro too).
- **Email:** Supabase's built-in sender only mails the project's own team, 2 emails an hour, and its emails can't be changed to hold a code (Planit found this, Dec 18). A free email service such as Resend gets plugged in before anyone else signs up.
- **Apple Developer Program:** $99 a year, shared with Planit. Bought the first time an app needs a build of its own, no sooner. (Decided, Dec 16)
- **The domain:** concard.me, a yearly fee. Oskar's purchase.
- **Apple's cut:** 15% of each sale under the Small Business Program.

## Signing in (Decided, Dec 18)

The same as Planit's.

- **An emailed 6-digit code is the default.** Type your email, type the code. New people get an account the same way, then pick a username and make their first card.
- **A password for anyone who prefers one.** Settings → Account → **Add a password** (needs a fresh code first). After that, the sign-in screen takes either.
  - (Proposed) At least 10 characters, no other rules. Leaked-password checks on where Supabase's plan allows it.
  - (Proposed) No reset link: forgot your password, sign in with a code and set a new one.
- **Accounts made with a password today keep working.**
- **Until Concard has its own email sender,** password sign-in stays as it is now, and the code screens switch on once the sender exists.
- **Later, with the $99 account:** Sign in with Apple, as an extra choice.

## Cards (Decided, Dec 18)

- **2 cards free, 5 with Plus, one on display.** Your QR code always shows the card on display. Everyone gets 5 while Concard is being tested. (Decided, Dec 18)
- **A card is a role, not a look.** A plain card, a cosplay card and a shop card are separate cards with separate tiers. Restyling one card for a new cosplay keeps its tier, because it's still the same card. The owner decides what counts as one card by making separate ones. (Decided, Dec 18)
- **The card switcher** (board: "Card switcher") is a sheet from My card listing your cards, with **New card** and **Edit**. Press and hold a card to rename, copy or delete it. (Proposed)
- **Collected cards are snapshots.** A collected card keeps how it looked when you last met, even if its owner edits or deletes it. Your `/username` page shows your card as it is now. (Decided)
- **Card fields:** photo, display name, username, pronouns, bio, links, affiliation. (As built)

## Collecting

- **24 hours between collects of the same person (Decided, Dec 18).** The 72 hours lives in two places today, and both change together in one PR:
  - the database: `collect_cooldown()` in the web repo's `20260911000000_init.sql`, which becomes a migration here;
  - the app: `COLLECT_COOLDOWN_MS` in `src/lib/collect.ts`.
- **Offline first:** a scan shows the card's back straight away and queues. When the phone is back online the scan syncs, and the new card waits face down in the binder to be flipped (board: "New card reveal"). (As built)
- **Tiers:** Plain → Glitter → Cosmic → Mosaic, earned by meeting again. Separate from the edge colour, which the owner picks. (Decided)
  - **Per card, not per person (Decided, Dec 18).** Meeting someone's cosplay card three times upgrades only that card; a different card of theirs starts again at Plain. It counts for whatever they're at the con as that time. PR #30 changes the code to match, and the binder shows one entry per card.
  - The 24 hours stays per person, so switching cards can't be used to collect someone again early.
- **Trades:** a trade is two people collecting each other, with no separate trade step. (Decided in `DESIGN.md`) Both cards get a Traded badge. (Proposed)
- **A collected card's screen** (board: "A card in your binder") shows the tier, how many times you've met, first and last met, the next upgrade, and a link to their card today. The overflow menu holds remove, block and report.

## Activity and notifications

- **Activity** (board: "Activity") lists who collected you, cards waiting to be flipped, stickers you got, fandom approvals, and who you can collect again. It's inside the app, so it works in Expo Go. (Proposed)
- **Phone notifications** for "Someone collected you" need push notifications from a server, which need the $99 account and Concard's own build. Each kind can be turned off in Settings. (Decided that it's toggleable; timing Proposed)

## Settings

From the board's "Settings" screen. (Proposed)

- **Account:** email, how you sign in, add a password.
- **Notifications:** one switch per kind.
- **Privacy and safety:** whether your `/username` page is public, blocked people, download my data.
- **About:** help, terms and privacy.
- **Sign out** (moves off Home) and **Delete account**. The App Store requires that people can delete their account inside the app.

## Safety

Apple's rules for apps where people share content (guideline 1.2) require a way to report content, to block people, and a published contact. Concard needs these before anyone else uses it.

- **Remove from binder:** only you see it. (Proposed)
- **Block:** neither of you can collect the other or see the other's cards. (Proposed)
- **Report:** a reason (photo, harassment, pretending to be someone, spam, might be under 13, something else). Reports land in a table Oskar reviews in Supabase. The person reported isn't told who reported them. (Proposed)
- **Fandom stickers** stay approved by hand, as built.
- **Sign-up limits:** Supabase's rate limits on codes and new accounts, so nobody can make accounts in bulk. (Proposed; the open question in the web repo's `DESIGN.md`)
- **(Open) Minimum age.** Proposed: 13 and up, asked at sign-up, with "might be under 13" as a report reason.

## concard.me (Decided, Dec 18)

- **Just a landing page plus each person's `/username` page,** which shows their card on display and their links underneath, so it can double as a link page. More can be added later.
- **The web card is ported to the card spec** so it matches the app exactly (`CLAUDE.md` → "The web card must be ported to the spec too").
- **Stays in the `concard` repo** (SvelteKit). (Proposed: Oskar's earlier notes said Next.js, but the site is already built in SvelteKit and works.)
- **The domain matters early.** Every QR code points at the site's address, so concard.me should be bought before anyone else prints or shares a code. Then the app's links to `/username` open in the app. (Proposed)

## Stickers

As built: see `docs/stickers/HANDOFF.md` (the sticker spec) and `docs/stickers/PROGRESS.md`. Waiting on Oskar: applying the migrations (now part of Phase 1), uploading the art, checking on a phone, and the two web decisions listed there.

## Money (Decided, Dec 18)

Free for everyone while Concard is being tested. Later, Oskar's plan for his apps: a cheap, unobtrusive subscription and a pricier one-time purchase. (Decided, Dec 17)

The aim (Oskar, Dec 18): the free account stays fully usable, since paying for the database is his cost, not the user's. Plus is there for flexibility, like subscribing only for con season, and there should be a clear reason to stay subscribed, not a loophole of subscribing for a month and leaving.

Rules for every option (Decided): nothing paid changes how collecting works; plain cards, earned stickers and the 24 hours stay free; no random paid packs, ever; nothing cosmetic is exclusive, so anyone can get everything by earning, buying or subscribing. The one exception is collab stickers, which can be limited to the collab's run.

1. **Concard Plus:** the cheap subscription, monthly. What it gives:
   - 5 cards instead of 2.
   - Animated foil on your concard.me page.
   - Extra sticker draws each month, on top of the ones earned by meeting people.
   - Early access to new sticker sets, before they open to everyone.
   - The last two need a steady flow of new stickers. Oskar draws them, maybe with a commissioned artist later.
2. **Founder pack:** the pricier one-time purchase. Plus for good. No exclusive edge. (Decided)
3. **Sticker sets:** buy a fixed set, seeing every sticker first. A set is a shortcut: every sticker in it can also come from a free draw. For people who'd rather pay for something they're sure to like than draw for it. (Decided)

### When Plus ends (Decided, Dec 18)

- Nothing is deleted. The person picks which 2 cards stay active. The screen says plainly that the other cards are frozen, not deleted, and come back if they subscribe again.
- **Frozen cards** are greyed out. They can be viewed but not edited or put on display, and there's no swapping a frozen card for an active one while unsubscribed.
- Getting around the limit should take a second account, not subscribing once and leaving.
- Copies of their cards already in other people's binders don't change, since collected cards are snapshots.
- **(Proposed, later) Snapshot history:** save a card's look (face, stickers, settings) as a snapshot, as many as you like, and put any snapshot back onto one of your active cards. The card keeps its own tier, so a snapshot brings back a look, not a card's meetings. That keeps it generous for someone with one card and many cosplays, without undoing the limit: separate tiers stay the Plus perk. Worth building after the first release, not before.

Purchases go through RevenueCat, which needs Concard's own build, so they come with the App Store phase.

## Roadmap

Each phase ends in something Oskar can try. Each step is its own pull request for him to merge and try in Expo Go. (Proposed)

0. **Groundwork**
   - This spec.
   - Upgrade to Expo SDK 58. Expo Go only runs the newest SDK, so this comes before anything else gets built.
   - Lint and type checks on every pull request (GitHub Actions), plus the first tests for the code that matters most: `collect.ts`, the scan queue and the card layout.
   - Gate: Concard opens in Expo Go on SDK 58, and the checks pass.
1. **The backend, back**
   - Restore the `concard` Supabase project (needs Oskar's yes and a free slot).
   - Save the live schema into this repo as migrations, then apply what's still pending (sticker migrations included).
   - The 24-hour cooldown, in the database and the app together.
   - Security advisor clean.
   - Gate: Oskar collects a second test account on his iPad with his iPhone, both ways; the cards show up in each binder, flip, and give stickers.
2. **Signing in and your account**
   - Settings (moves sign out off Home; delete account).
   - Activity.
   - An email sender, then sign-in with a code and the optional password.
   - Gate: a new account made with a code reaches its first card without help.
3. **More than one card**
   - Tiers per card (PR #30).
   - The card switcher: one card on display (5 for everyone during testing).
   - A collected card's own screen; reveal polish.
   - Gate: switching cards changes what a scan collects, and old collects keep their snapshot.
4. **Safety**
   - Remove from binder, block, report, and the reports table.
   - Sign-up limits, the age question, a contact address.
   - Gate: a blocked account can't collect or see the other.
5. **concard.me**
   - Trim the site to the landing page and `/username` pages.
   - Port the web card to the spec.
   - Oskar buys the domain; links to `/username` open in the app.
   - Gate: a QR code scanned with the iPhone's own camera opens the right page.
6. **Security stress test (before testing with real people; Dec 17, Oskar)**
   - Tries to get at someone else's data the way an outsider would:
     - a second account reading, changing or deleting the first one's cards, collections, stickers and placements;
     - calling `collect_card` directly to skip the 24 hours, collect yourself, collect someone who blocked you, or collect with a made-up id;
     - uploading to or reading someone else's files in the `card-art` storage bucket;
     - `/username` pages leaking an email or anything private;
     - guessing usernames in bulk; old, reused and guessed codes and passwords; signed-out requests; spamming fandom submissions and reports;
     - searching the published app, the site and both repos for keys.
   - Supabase's security advisor, every library checked for known security problems, and a full security review of the code.
   - Everything it finds is fixed and tried again before Phase 7.
7. **Testing with real people, then the App Store**
   - The $99 account, Concard's own build, TestFlight testers.
   - Phone notifications; Sign in with Apple.
   - Purchases: Plus and the Founder pack, then sticker sets. The 2-card free limit, and freezing cards when Plus ends.
   - Privacy policy, age rating, store listing.
   - Check the name on the App Store first, since app names get crowded.

## Decisions and gaps

- **Decided:** tiers build per card (Collecting).
- **Decided:** Money, including what happens when Plus ends.
- **Proposed, later:** snapshot history (Money).
- **Open:** minimum age (Safety).
- **Proposed:** keep the site in SvelteKit.
- **Proposed:** buy concard.me before anyone else shares a QR code.
- **Later, not v1:** events, friends, messages. (Decided in `DESIGN.md`)

## Working with Claude Code

The same hand-off as Planit. Tasks build Concard step by step and open pull requests. Oskar answers design questions, merges, and tries each one in Expo Go. Libraries not already in `package.json` get his yes before they're installed. Board changes come before spec changes, and spec changes before code.
