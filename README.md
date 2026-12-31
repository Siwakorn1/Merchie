# Merchie

**ร้านดูดี ลูกค้าไว้ใจ**

Merchie gives Thai online shops a daily health score and helps them fix legal, platform and reputation problems before the shop gets suspended. It is a prototype built for the Chula LegalTech Year 8 competition.

<img src="docs/brand/merchie-reference.jpg" alt="Merchie, a soft blue cloud mascot" width="200">

Sellers on Shopee, Lazada, TikTok Shop and Instagram often work alone, and few have time to watch every platform or keep up with the law. A risky product claim, a late shipment or a badly worded reply can cost them their shop.

## Features

- **Shop Health:** a score out of 100, split into legal, platform, reputation and business (25 points each). It comes with alerts and a Legal Checklist.
- **Fix-it:** a list of what to fix. It suggests safer listing text and customer replies, and cites the law or platform policy behind each one. It also has tools for checking ad copy, live selling, tax and crisis response.
- **Shield:** an Evidence Vault that records the shop's history, plus draft appeal and complaint documents for when something goes wrong.

The interface is in Thai and English, with light and dark modes.

## What is real and what is simulated

The interface, scoring and file exports work. Everything that would need an outside service is simulated:

- **Shop data** is static mock JSON in `mock/`, shaped like Shopee Open Platform responses.
- **AI output** is pre-written or rule-based. No AI model is called.
- **Platform connections, LINE messages and payments** are mock screens.
- **State** is held in memory, so reloading the page resets most of the demo. There is no backend, database or login.

The plan for real data and AI is in the [technical overview](docs/technical-overview.md). It uses official platform APIs with the seller's permission, never scraping.

## Run it locally

You need Node.js 20.9 or later.

```bash
git clone https://github.com/Siwakorn1/Merchie.git
cd Merchie
npm install
npm run dev
```

Open <http://localhost:3000>. No environment variables are needed. On a wide screen the app appears inside a phone frame.

To try it on a phone on the same Wi-Fi, run the command below and open `http://<your-computer's-IP>:3000`:

```bash
npm run dev -- -H 0.0.0.0
```

| Command | What it does |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm start` | Serve the production build |
| `npm run lint` | Run ESLint |

If a style change doesn't show up, restart the development server.

## Try the demo

The demo follows a skin cream shop on Shopee that starts with a score of 59.

1. On Home, tap the score to see where the points were lost.
2. Open the listing that claims to whiten skin in 7 days and treat melasma. Fix it with the suggested wording, and the score rises to 69.
3. Reply to the customer who had an allergic reaction. The app removes risky sentences from the draft reply, and the score rises to 76.
4. Open the demo controls at the top right of Home and simulate a suspension. Then go to Shield to prepare the appeal.

Some steps need a paid plan. Choose one when the app asks; the trial starts at once and nothing is charged.

Add `?demo=0` to the URL to hide the demo controls.

## Project structure

```
app/(app)/     Pages: Home, Alerts, Fix-it, Shield, Shop
app/dev/       Internal preview pages
components/    UI, grouped by feature
lib/           Score model, plans, legal citations, translations, demo state
lib/content/   Issues, fixes, tools and document text
mock/          Mock shop and platform data
docs/          Product brief, technical overview, progress
```

Built with Next.js (App Router), React, TypeScript, Tailwind CSS, Vaul and Motion.

## Contributing

Read [CLAUDE.md](CLAUDE.md) first. It holds the design, copy and legal-output rules. The ones that come up most:

- Write every UI string in both Thai and English, using `t("ไทย", "English")` from `useLang()`.
- Cite a law or platform policy for every legal flag or suggestion.
- Take colors from the tokens in `app/globals.css`.
- Read plan names, prices and limits from `lib/plans.ts`.

More documentation:

- [Product brief](docs/merchie-brief.md) (Thai): the problem, target users and business model
- [Technical overview](docs/technical-overview.md): architecture, platform APIs and AI plan
- [Progress](docs/progress.md): what is built and what is still open

## Legal note

Merchie helps shops prepare documents. It is not a law firm, and its output is not legal advice. Some citations in `lib/legal/citations.ts` are marked `review: true` and still need checking by a lawyer or accountant.

Product photos are from Pexels; see the [photo credits](public/products/CREDITS.md). Platform names and logos belong to their owners.
