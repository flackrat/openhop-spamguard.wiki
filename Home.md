# openHop SpamGuard

SpamGuard stops MeshCore channel spam at your [openHop](https://docs.openhop.dev/) repeater. It runs inside openHop as a plugin, watches the channel messages your repeater hears and tells openHop not to pass spam on, while your regulars keep getting through. It judges spam behaviour, never people or opinions.

Start in **Monitor** mode for a day to see what it would stop, then switch to **Protect** when you're happy.

## Install it as an openHop plugin (recommended)

This works however openHop is installed: directly on a Pi, in Docker, on Unraid or as a Home Assistant add-on. It needs openHop 1.1.2 or later.

1. Download `openhop_spamguard-<version>-py3-none-any.whl` from the [latest release](https://github.com/flackrat/openhop-spamguard/releases/latest).
2. In openHop's dashboard go to **System > Plugins > Install wheel** and pick that file.
3. Create an API token (**System > API Tokens**). Back on the Plugins page press **Config** in SpamGuard's row, paste the token into `api_key` and press **Save**.
4. Press **Enable**, then open SpamGuard's own page at `http://<your-repeater>:8091/`.

Full guide, including what to do if openHop says its plugin manager is unavailable: [openhop-plugin.md](https://github.com/flackrat/openhop-spamguard/blob/main/docs/openhop-plugin.md).

**Already running SpamGuard the older way?** Update it, then press **Move to the plugin** on its Overview page. It installs the plugin, carries over your settings, blocks and known people, and switches the old copy off once the plugin has taken over. Only one SpamGuard can look after a repeater at a time, and each copy checks for another before changing anything.

## Other ways

**openHop older than 1.1.2:** update openHop if you can, or use the [older install](https://github.com/flackrat/openhop-spamguard/blob/main/docs/install-and-troubleshooting.md).

**A separate Docker container** next to openHop: [docker.md](https://github.com/flackrat/openhop-spamguard/blob/main/docs/docker.md).

## Updating

SpamGuard's page tells you when a new version is out. Press **Update** and it hands the new version to openHop, keeping everything it has learnt. What's new in each version is on the [Releases](https://github.com/flackrat/openhop-spamguard/releases) page.

## Help and feedback

If something isn't working, or SpamGuard stopped something it shouldn't have, please [open an issue](https://github.com/flackrat/openhop-spamguard/issues). The Health page on SpamGuard's own page is the best first place to look. If you share an evidence log, download it with **names scrambled**.

The [README](https://github.com/flackrat/openhop-spamguard#readme) is the main documentation; this wiki points you to the right place.
