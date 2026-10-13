# openHop SpamGuard

SpamGuard stops MeshCore channel spam at your [openHop](https://docs.openhop.dev/) repeater. It watches the channel messages your repeater hears and tells openHop not to pass spam on, while your regulars keep getting through. It judges spam behaviour, never people or opinions.

Start in **Monitor** mode for a day to see what it would stop, then switch to **Protect** when you're happy.

## Which install is for me?

**openHop installed directly on a Pi or Linux machine** (the usual openHop install): follow the [Install section of the README](https://github.com/flackrat/openhop-spamguard#install). The step by step guide with troubleshooting is in [docs/install-and-troubleshooting.md](https://github.com/flackrat/openhop-spamguard/blob/main/docs/install-and-troubleshooting.md).

**openHop running in Docker or as an Unraid app:** run SpamGuard as a container next to it. Copy [docker-compose.example.yml](https://github.com/flackrat/openhop-spamguard/blob/main/docker-compose.example.yml), paste in your openHop API token, and run `docker compose up -d`. The full guide is in [docs/docker.md](https://github.com/flackrat/openhop-spamguard/blob/main/docs/docker.md). Images are published for 64-bit and 32-bit Pi and for PCs as `ghcr.io/flackrat/openhop-spamguard`.

**New to openHop?** See [docs/openhop-fresh-install.md](https://github.com/flackrat/openhop-spamguard/blob/main/docs/openhop-fresh-install.md).

Either way you need an openHop API token: openHop dashboard > System > Configuration > Access > API Tokens.

## Updating

SpamGuard's page tells you when a new version is out. On a normal install press **Update** on that page. In Docker, run `docker compose pull && docker compose up -d` in the folder with your compose file. What's new in each version is on the [Releases](https://github.com/flackrat/openhop-spamguard/releases) page.

## Help and feedback

If something isn't working, or SpamGuard stopped something it shouldn't have, please [open an issue](https://github.com/flackrat/openhop-spamguard/issues). The Health page on SpamGuard's own web page is the best first place to look, and if you share an evidence log, download it with **names scrambled**.

The README is the main documentation; this wiki just points you to the right place.
