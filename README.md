# ps4_h — PS4 14.05 host

GitHub Pages deployment for a base PS4 on firmware 14.05. The actual exploit host, firmware-specific JavaScript, worker, font asset, and GoldHEN payload are fetched from the upstream host project during the Pages build. They are not recreated or modified here.

## 14.05 backend

Upstream: [X-F1REBALL-X/ps4-jb](https://github.com/X-F1REBALL-X/ps4-jb)  
Pinned upstream commit: `052dbfe4337890767dda57854c380eb701e07940`  
Firmware host directory: `host/1405/`  
Published path: `/1405/`

The upstream README identifies the 14.05 payload as **GoldHEN v2.4b19.3** and credits Mansoor (mansoor0x) for the 14.05 exploit, THE GAMING MASTER (gm13j) for host files, and SiSTR0 / GoldHEN team for GoldHEN.

The build copies the upstream 14.05 directory unchanged and validates:
- `index.html` exists.
- `rpc_worker.js` exists.
- `goldhen.bin` exists and is exactly 326,808 bytes.
- The GoldHEN file's Git blob SHA-1 matches the pinned upstream tree entry (`d8eb2335d60cdf3aabfad89c27c0ce0a207daef2`).

The build also preserves the upstream AGPL-3.0 license and README in `THIRD_PARTY_NOTICES/`. The upstream project and contributors retain ownership and notices for their code and payload.

## Important compatibility and stability notes

- This host is specifically intended for **base PS4 firmware 14.05**. The root page redirects a detected 14.05 PS4 browser to `/1405/`; other browsers and firmware versions are not auto-launched.
- The 14.05 exploit is an early community release. It is tethered and must be run again after a full reboot. Exploit attempts may fail or crash/restart the console.
- Do not run the 14.05 chain on another firmware. Confirm firmware under **Settings → System → System Information**.
- The upstream project's README documents separate PS4 Pro limitations for 14.04; this repository's target is the base PS4, not PS4 Pro.
- GoldHEN exposes FTP on port 2121 and BinLoader on port 9090 after successful loading. Upstream GoldHEN warns that BinLoader is experimental.
- Use only on a console you own or are authorized to modify. Avoid using a jailbroken console with PSN; account/console bans are possible.

## Deployment

The workflow in `.github/workflows/deploy.yml` runs on every push to `main` and via manual dispatch. It checks out this repo and the pinned upstream host, assembles the static site, injects the current commit/time into both cache manifests, verifies the binary, and deploys with GitHub Pages.

In repository settings, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**.

Expected site URL: https://plutana-eng-hash.github.io/ps4_h/

The PS4 browser's AppCache is legacy technology. The upstream host supplies its own firmware-specific `cache.appcache`; browser behavior can vary by system software.

## Sources

- [Upstream 14.05 host and payload](https://github.com/X-F1REBALL-X/ps4-jb)
- [Official GoldHEN project](https://github.com/GoldHEN/GoldHEN)
- [GoldHEN v2.4b19.2 release notes](https://ko-fi.com/s/547f448f40) — initial 14.05 support announcement; this host's later upstream payload is identified as v2.4b19.3.
