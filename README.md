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

## Support this project

**Disclosure.** The links in the list below are affiliate links: if you sign up through them, the maintainer earns a commission at no extra cost to you.

- [Hostinger VPS](https://www.hostinger.com/vps-hosting?REFERRALCODE=ZETQINFOOMAB): 20% off your first plan with code `ZETQINFOOMAB`, for a VPS to run the app with Docker Compose.
- [Railway](https://railway.com?referralCode=QfZlHJ): $20 of starter credit when you move to a paid plan, to run the app with no server to look after.

See every offer and more ways to support GeiserX at [geiserx.github.io/referrals](https://geiserx.github.io/referrals/).

[CashPilot](https://github.com/GeiserX/CashPilot) is a self-hosted dashboard that runs passive-income apps on hardware you already have. What it earns depends on your country, ISP and hardware. Its sign-up links are referral links that also support these projects.

A star on GitHub helps other people find the project. You can also back the work on [GitHub Sponsors](https://github.com/sponsors/geiserx), [Patreon](https://www.patreon.com/geiser) or [Buy Me a Coffee](https://www.buymeacoffee.com/geiser).

## License

[GPL-3.0-or-later](LICENSE)
