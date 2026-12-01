# Rutgers Edge · Portal Live

A live transfer-portal board for Rutgers Football staff, the companion to Rutgers Edge v24.

- **Board:** https://rutgers-edge-portal-live.vercel.app
- **How it checks:** a GitHub Actions job runs `scripts/sweep.mjs` every 10 minutes. It reads the sources, removes duplicates, labels each move (entered, visiting, committed, withdrew, rumor), marks confidence (confirmed = 2+ outlets or the official list), saves `docs/data/events.json`, and sends phone alerts.
- **Phone alerts:** free ntfy topics, no account. Topics: `rutgers-edge-live-all`, `rutgers-edge-live-rutgers`, `rutgers-edge-live-pos-<qb|wr|...>`, `rutgers-edge-live-p-<player-name>`.
- **Sources:** Google News search, ESPN news, Perplexity Search and the official CollegeFootballData portal list (through the live Edge server, which holds the keys, so no keys live in this repo), Bluesky public search.

Every card is a lead to verify, not a fact. Seeing a name is not permission to contact a player.
