<p align="center">
  <img src="docs/images/banner.svg" alt="AdamPartsFinder" width="900"/>
</p>

<h1 align="center">AdamPartsFinder</h1>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/GeiserX/AdamPartsFinder" alt="License"></a>
</p>

---

Proof of concept of a price comparison web app for parts from several suppliers. Written in R/Shiny, runs with Docker Compose.

## Features

- Search up to three part numbers at once with a minimum quantity; for each, it shows the cheapest supplier offer with enough stock.
- Upload a CSV per supplier (A, B, C); it is saved under `data/` inside the container and reloaded on restart (`docker compose down` discards it).
- Uploads up to 200 MB.
- Browse the loaded supplier tables in the UI.
- Sample supplier CSVs ship in `data/`.

## Quick start

You need Docker. Clone the repo, then build and start the app:

```bash
docker compose up -d --build
```

Open http://localhost (the compose maps port 80 to the app's 3838). The Docker Hub image `acsdesk/adampartsfinder` has no versioned tag, so the compose file builds from the repo.

## Useful tools & discounts

If you want to run AdamPartsFinder on a server of your own, this pairs well with it:

- **[Hostinger VPS](https://www.hostinger.com/vps-hosting?REFERRALCODE=ZETQINFOOMAB)** — a VPS to run the app with Docker Compose (the app has no login, so keep it behind a VPN or a firewall and never open its port to the internet); **up to 20% off** your first 12+ month plan (code `ZETQINFOOMAB`).
- **[CashPilot](https://github.com/GeiserX/CashPilot)** — another project by the same author: a self-hosted dashboard that puts idle homelab hardware to work.
- More tools and discounts across GeiserX projects: **[geiserx.github.io/referrals](https://geiserx.github.io/referrals/)**.

<sub>Some links above may be affiliate links — if you use them, the author may earn a small commission at no extra cost to you, which helps keep this project maintained. Direct support: [GitHub Sponsors](https://github.com/sponsors/geiserx) · [Buy Me a Coffee](https://www.buymeacoffee.com/geiser).</sub>

## License

[GPL-3.0-or-later](LICENSE)
