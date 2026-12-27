# Teams FC

A web app that splits whoever showed up for a weekly football game into balanced teams,
and sends the teams to the WhatsApp group.

**Live app: https://teams-fc.netlify.app** (Hebrew, has a demo mode that needs no account)

![Three balanced teams after a draw, each laid out in its formation](docs/draw.png)

## What it does

- **Squad** — players with a 1–5 rating, positions, friendships and "prefers with / without".
- **Draw** — two or three balanced teams, each shown on a pitch in its formation.
- **Manual edits** — swap or move any player; the app shows what the change broke, with undo.
- **Share** — the teams as text or an image for WhatsApp. A list pasted back from the group
  is matched against the squad.
- **History** — saved rounds, results, attendance, and which pairs win together.
- **Rating correction** — a player who keeps winning or losing has their rating moved by 0.1.
- **Payments** — who paid for the week and who still owes.
- **Helpers** — the owner can invite someone by Gmail to run the evening.

It can be installed on a phone and syncs between devices.

## How the draw works

Splitting players into equal teams is a variant of the partition problem, so the app uses a
heuristic search instead of checking every split:

1. Build a starting split greedily, with some randomness.
2. Improve it by swapping pairs of players for as long as a swap helps (hill climbing).
3. Repeat from 60 starting points and keep every different result.
4. Out of the results that are about as good as the best one, pick the one that repeats the
   fewest pairs from recent weeks, so drawing again gives different teams.

Each split gets a score from these criteria:

| Criterion | What it measures |
| --- | --- |
| Rating | Gap between the teams' average ratings |
| Level spread | Whether strong and weak players are shared out between the teams |
| Positions | How many players can play in their own position in the team's formation |
| Friends | Friend pairs that were split up |
| Chemistry | Pairs that win together more than expected, shared out between the teams |
| Preferences | "Prefers with / without" requests that were not met |

Level spread and positions are always on. The user orders the other four, and each place in
the order weighs about six times the next one.

## Architecture

TypeScript · React 19 · Tailwind CSS 4 · Vite · Supabase · Netlify

- **No server of its own.** The app is static files that talk to Supabase directly. Access is
  enforced in the database with Postgres row-level security, so the public `anon` key gives
  no access without signing in.
- **Google sign-in only.** What a helper may change is checked by a database trigger, not only
  by the UI.
- **Sync.** Data loads on sign-in, saves shortly after each change, and updates live from other
  devices. A save is rejected if someone else saved first, so changes are not overwritten.

| Path | Role |
| --- | --- |
| `src/lib/balance.ts` | The draw |
| `src/lib/criteria.ts` | The criteria and their weights |
| `src/lib/formation.ts` | Formations and fitting players to positions |
| `src/lib/ratingDrift.ts` | Rating correction from results |
| `src/lib/pairs.ts` | Chemistry between pairs |
| `src/hooks/useSyncedStore.ts` | Cloud sync |
| `src/components/` | The screens |

## Running it locally

```bash
npm install
npm run dev
```

Opens on `http://localhost:5173`. Without Supabase keys the app keeps everything in the
browser, which is enough to try the draw.

<details>
<summary>Connecting a Supabase project (only needed for sync)</summary>

1. Create a project at [supabase.com](https://supabase.com).
2. In the SQL Editor run, in this order: `supabase-setup.sql`, `supabase-sharing.sql`,
   `supabase-google-only.sql`, `supabase-photos.sql`. `supabase-sharing-test.sql` checks the
   helper rules.
3. Enable the Google provider under Authentication → Sign In / Providers, with a Google Cloud
   OAuth client whose redirect URI is `https://<project>.supabase.co/auth/v1/callback`.
4. Copy `.env.example` to `.env.local` and fill in the project URL and anon key.
5. Add the site's address under Authentication → URL Configuration → Redirect URLs.

</details>

Pushing to `main` builds and deploys to Netlify.
