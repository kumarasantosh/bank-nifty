# Bank Nifty dashboard

One screen for the Bank Nifty index: live prices for its banks, how much each one weighs, and how option vega moves through the day.

## How it works

- `src/lib/greeks.ts` computes delta, gamma, theta and vega with Black-Scholes. The normal distribution uses the Abramowitz and Stegun approximation, so there is no maths dependency.
- `src/lib/nseVega.ts` reads the NSE option chain, sums call and put vega, and labels the trend from bullish to bearish. It captures only on weekdays and inside market hours, in Indian time.
- `src/app/api/cron/nse-vega` stores a snapshot on a schedule, protected by a secret.
- Notes posted by an admin are kept in Supabase.

## Run it

```bash
npm install
cp .env.local.example .env.local   # then fill in the values
npm run dev
```

Create the tables with `supabase-schema.sql`. Broker prices also need your own Firstock credentials; none are included here.

Stack: Next.js, TypeScript, Supabase, React Query, Recharts, Tailwind CSS. This is a study project, not investment advice.
