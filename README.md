# PS4 14.05 Host

A lightweight GitHub Pages landing page for a base PS4 browser. It checks the browser user-agent where available and links to maintained community 14.05 exploit hosts.

## Important compatibility note

The page is a launcher/guide, not a locally vendored exploit implementation. The current public 14.05 chain and its GoldHEN payload are maintained upstream. The referenced multi-firmware host documents GoldHEN v2.4b19.3 for 14.05. See the upstream repositories before use:

- https://github.com/mansoor0x/exlpo
- https://github.com/zecoxao/exlpo
- https://github.com/X-F1REBALL-X/ps4-jb

Do not assume that a GoldHEN release listing firmware through 11.00 applies to 14.05. Use the exact 14.05-specific host/payload pairing documented upstream. The exploit is new and may be unstable.

## Deploy

The workflow in `.github/workflows/deploy.yml` deploys on every push to `main`. In the repository, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**.

The workflow substitutes the current short commit hash and UTC build time into `cache.manifest`. AppCache is obsolete in modern browsers; this manifest is included only for legacy PS4 WebKit compatibility and may be ignored depending on the browser build. GitHub Pages cannot act as a raw TCP BinLoader server. GoldHEN itself provides BinLoader/FTP services once loaded.

## GoldHEN binary

This repository does not include `goldhen.bin`. If you choose to maintain a fully self-hosted copy, use only the firmware-specific binary from a trusted upstream release and place it at the exact path expected by that host (commonly the host's documented payload directory). Do not rename or substitute a generic GoldHEN binary without checking its firmware compatibility.

## License

The landing page and workflow in this repository are provided as-is. The upstream exploit hosts and payloads retain their own licenses and notices.
