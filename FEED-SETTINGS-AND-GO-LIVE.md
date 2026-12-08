# Configurable feeds (migration 0005) and staging go-live checklist

## What is new
- Migration `cloudflare/migrations/0005_feed_settings.sql` adds `feed_settings` (additive; nothing existing is changed).
- API: `PUT /api/platform/orgs/:id/feeds` (admin or owner) with `{feature, mode, intervalMinutes}`.
  killfeed/hitfeed: mode `immediate` or `grouped`, interval 1/5/10/15/30/60 min. online: refresh 1/2/5/10/15 min.
  `GET /api/platform/orgs/:id` now returns `feedSettings` (defaults filled in).
- Cron: grouped mode holds events back and posts ONE summary per interval (count, up to 25 lines, "most active" player).
  A failed Discord post is retried, never lost. The online list still edits ONE message, at most once per interval.
  Defaults are unchanged (immediate, online refresh 1 min), so existing behaviour is preserved.
- Portal (Discord feeds tab): per feed, channel, Enabled switch, mode and interval. Base pings: enable/disable and channel.
- NOT done yet: heatmap image posting for platform tenants (the V28 heatmap code still exists in netlify/functions/discord-report.mjs).

## Go-live on STAGING (do not touch production DNS)
1. `npm test` (all green).
2. `npx wrangler login`
3. `npx wrangler d1 migrations apply authenticz --remote --config cloudflare/wrangler.toml` (applies 0001-0005).
4. Secrets (paste values when prompted, never in files):
   DISCORD_CLIENT_ID, DISCORD_CLIENT_SECRET, DISCORD_BOT_TOKEN, DISCORD_PUBLIC_KEY, SESSION_SECRET,
   CREDENTIAL_KEY (32+ random characters; losing it makes stored Nitrado tokens unreadable),
   and for the original AuthenticZ server: NITRADO_TOKEN, SERVICE_ID, ADM_DIR, DISCORD_GUILD_ID, ADMIN_IDS, SITE_URL,
   DISCORD_WEBHOOK_* (as used by V28).
5. `npx wrangler deploy --config cloudflare/wrangler.toml`
6. Discord developer portal: redirect URI = your staging URL + the callback path used in `auth.js`;
   Interactions endpoint = staging `/api/discord`.
7. Open `/api/health` — expect `discordLogin`, `bot`, `credentialKey` all true.
8. Log in at `/platform`, create a workspace, paste Nitrado token + service ID, link your Discord server ID, pick channels, press "Send test".
9. Check the Discord feeds tab: switch killfeed to Grouped (5 min) and confirm one summary arrives.
10. Only after the checks in CLOUDFLARE-MIGRATION-STATUS.md pass and you approve: plan data import and DNS.

## Discord commands (V28 / AuthenticZ server, endpoint /api/discord)
New: `/usernamelink gamertag:<name>` (link in Discord, no website), `/usernameunlink`, `/traderprices [category] [search]`
(what players can BUY), `/tradesell [category] [search]` (what the trader PAYS players). Replies are private to the player.
Existing commands (`/balance /pay /top /take /give /bounty-*`) are unchanged; their "link on the website" hints now point to /usernamelink.
Price data lives in `netlify/lib/trader.mjs` (copied from `public/index.html`; update both when prices change).
Typed gamertags follow the website rules: max 3 per person, first come first served, a verified Xbox connection made at website login still wins.
**After deploying, re-register the commands** (Discord only learns new commands when the admin registration runs: `POST /api/admin/register`
while logged in as an admin) — new commands can take a minute to appear in Discord.
Not built yet: buying items from the trader inside Discord (needs an order/delivery flow like World Events).

## Faction private channels and base pings (V28 / AuthenticZ server)
- Creating a faction (Factions page, admin) now also creates a Discord ROLE and a PRIVATE CHANNEL (`#faction-<name>`) that only that role (and the bot) can see.
  Untick "Also create a private Discord channel and role" to skip it. Existing factions: press **Create Discord channel** on the faction card.
- Members get the role automatically when their gamertag is linked to a Discord account (the leader too). Not linked yet? They get it the moment they run `/usernamelink`
  (or log in to the website). Not in the Discord server yet? Retried on the next change. Unlinking or removing a member takes the role away.
- Maintenance without the website: `/faction-add faction gamertag`, `/faction-remove faction gamertag`, `/faction-members faction` (faction names autocomplete).
  Allowed for staff (ADMIN_IDS) and for the faction's leader (the Discord account linked to the leader's gamertag). The leader cannot be removed with a command.
- Base pings: leave "Where alerts go" on **the faction's private channel (automatic)** and alerts go to that channel and ping the faction role.
  You can still pick any other channel per base. Renaming a faction renames its role/channel; deleting it deletes both.
- Bot needs: Manage Roles, Manage Channels, View Channels, Send Messages, Embed Links (or Administrator). Worker secrets: DISCORD_BOT_TOKEN, DISCORD_GUILD_ID, DISCORD_CLIENT_ID.
  Optional: DISCORD_FACTION_CATEGORY_ID (a Discord category to keep all faction channels in).
- Re-run **Register Discord commands** after deploying (new /faction-* commands).
- Limits: Discord allows ~2 channel renames per 10 minutes; a very large member change in one go may be slow (Discord must answer within 3 s for slash commands).
- NOT built: the same faction features for customer workspaces on /platform (they have bases, but no factions yet).

## Public replies, world events in Discord, and the Tools page (v32)
- `/usernamelink`, `/usernameunlink`, `/balance`, `/pay`, `/top`, `/traderprices`, `/tradesell`, `/events`, `/buyevent` now answer IN THE CHANNEL for everyone to see.
  Mistakes and refusals (not linked, not enough money, staff-only) stay private to the person who ran the command. Faction commands stay private.
- World events in Discord: `/events` (price list), `/buyevent type tier|zombies+duration|duration` (pays from the wallet, one of each type per UK day per gamertag, same rules as the website).
  Staff: `/event-orders` (waiting orders) and `/event-status order status notes`. Rejected / Refunded / Failed refunds the wallet exactly once.
  Optional secret `DISCORD_EVENTS_CHANNEL_ID` = a staff channel where every new order and status change is announced.
  Prices are set by an admin on the website (Admin > World events). An event type with no price shows "not on sale yet".
  IMPORTANT: orders are NOT deployed to the game server automatically. Staff approve them and run the event by hand (Nitrado Xbox file writes were never verified).
- Website: More > Tools. JSON validator/formatter/minifier, XML validator/formatter, types.xml / events.xml checker, distance and radius calculator. Runs in the browser only.
- Register Discord commands again after deploying (new: /events /buyevent /event-orders /event-status).
