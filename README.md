# 📱 SBSN live relay

`worker.js` is a small Cloudflare Worker with one Durable Object. On Air (private kit) sends it a snapshot of the
broadcast every few seconds (score bar, line score, box score, open Dinger lines); the SBSN Companion at
**smallball.club/sbsnlive/** reads it and draws them natively, so phone viewers don't have to read the overlay.

- `GET /state`: the latest snapshot (cached 2 seconds per Cloudflare location), or `{"live":false}` after 2 quiet minutes.
- `POST /state` `{ key, state }`: only with the `SBSN_KEY` secret.
- Memory only, no storage. Free plan: Durable Objects (SQLite-backed) are included; one call per update and at most one
  read per Cloudflare location every 2 seconds.

## Putting it live (Slip, once, about 5 minutes, no code)
[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/slipnsliders/smallball-tools/tree/main/sbsn-live)

1. Click the **Deploy to Cloudflare** button above (it opens
   https://deploy.workers.cloudflare.com/?url=https://github.com/slipnsliders/smallball-tools/tree/main/sbsn-live ).
2. Sign in to Cloudflare and, if asked, connect GitHub (it makes a small copy of this folder in your GitHub account).
3. Keep the name **`sbsn-live`** (the address has to be `sbsn-live.bamafan425.workers.dev`, because On Air and the
   companion use that name). If it asks for **SBSN_KEY**, paste the same admin key you pasted in the Producer Desk's
   🔴 Tell the Club Kits box. Click **Create and deploy** and wait for the green check (a minute or two).
4. If it didn't ask for SBSN_KEY: the Worker's **Settings** → **Variables and Secrets** → **Add** → type **Secret**, name
   `SBSN_KEY`, value = that admin key → **Deploy**.
5. Open https://sbsn-live.bamafan425.workers.dev/state : it should say `{"live":false,...}`.
6. On the Producer Desk, switch on **📱 Live companion feed** (or type `!onair pub on` in chat). Within a few seconds
   the companion's 📺 Game tab shows the score.

Why a button and not the dashboard: the Cloudflare dashboard can't create a Durable Object on its own; the button sets
it up from `wrangler.json` here (Durable Object `SbsnLive`, binding `LIVE`, free-plan SQLite class).

Updating later: the button made a copy of this folder in Slip's GitHub; change `worker.js` there and Cloudflare redeploys it by itself (or delete the Worker and press the button again).

## 📈 Viewership history (Dec 21, 2026)
- A cron (`triggers` in `wrangler.json`, every 2 minutes) samples how many Club Kits are watching the Community Channel
  and asks Twitch (public lookup, no key) for SBSN's live viewers and followers. Kept in the `room` object's storage.
- `GET /views?d=60&h=48`: daily peaks/averages (`days`), 2-minute points for the last `h` hours (`pts`), Twitch streams,
  records and goals. Cached 60 s. The page is **smallball.club/sbsn/viewers/**.
- `POST /views { do:'goals', k, goals:{ ch, tw, twPeak, fol, by } }`: change the goals (Slip's mod key).
- New records and reached goals post a line from 📈 SBSN in the Community Channel chat (each kind at most every 6 hours).

## 📣 "I could use some SBSN right now" (Dec 22, 2026)
- The button at **smallball.club/sbsn/want/** (linked from the Discord posts with `?from=hill`, `farm` or `tourney`).
- `POST /want { v, from }`: one ask per person every 2 hours, only while Twitch is off (`counted` says if it went in). At most
  4 people per internet address in 2 hours.
- `GET /want`: `live`, `now` (people asking in the last 2 hours), `today`, `people`, and `heat[day][hour]` (Eastern, 0 = Sunday)
  for the last 8 weeks, and `daily` (people per day, 15 days; Tournament Central's ecosystem report reads it). Cached 20 s. Kept in the `want` object's storage for 400 days.
- `from` is `hill`, `farm`, `tourney`, `site`, `kit`, or in the Club Kit `gpro`/`ghill` (the button on a live ProLeague / Hill game's page) and `npro`/`nhill` (the "Would you watch this on Twitch right now?" nudge). `POST /want { do:'no', v, from }` keeps a No to a nudge; `GET` returns them as `no`.
- `POST /want { do:'note', v, p, x, n }`: what they'd like from SBSN (picks, up to 300 characters, optional name). Not public:
  `POST /want { do:'notes', key }` with SBSN_KEY reads them, for Slip's ecosystem report.
- When 3 people are asking at once, the bot posts a heads-up for Slip (`/sbsn/want` over the BOT binding), at most every 6 hours.

## 🚨 Stream-down alerts (Dec 24, 2026)
- The same 2-minute cron watches Twitch (`ripWatch`). Two misses in a row, or On Air going quiet while Twitch is live, sends
  `{ down }` to the bot's `/sbsn/want` over the BOT binding: one alert per drop and one when it's back (within 3 hours).
- The bot sends it to the one SB Alerts address set on smallball.club/cards/fixes/ (admin key), by email if no phone takes it,
  and to Discord during the Rip Party only. Test: `node tools/stream-down-test.mjs` in smallball-tools.

## 📺 /shelf: the Rip Break shelf

Cards SBSN rips on the air wait here until an owner claims them (page: smallball.club/claim, screen: smallball.club/cards/ripbreak/).

- `GET /shelf`: the cards, how many are left, and whether new ones are about to open.
- `POST /shelf { do: 'me' | 'tap', e, k, m }`: signed-in owners. First tap gets the card, one claim per owner per pack.
- `POST /shelf { air, do: 'rip' | 'open' | 'set', every, force, off }`: On Air only, with its key.

Six spots. A new pack needs three free spots and 90 minutes since the last one. A card nobody claims in 24 hours comes back in a later pack.
Nothing is ripped until `CARDS_ONAIR_ON` is on in the Discord bot. Test: `tools/shelf-test.mjs` in smallball-tools, which keeps a copy of `worker.js`.
