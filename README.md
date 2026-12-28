# PS4 14.05 Host

A lightweight GitHub Pages landing page for a base PS4 browser. It detects a PlayStation browser user-agent where possible and links to official GoldHEN documentation.

## Critical GoldHEN compatibility status

The official [GoldHEN/GoldHEN repository](https://github.com/GoldHEN/GoldHEN) currently lists supported firmware as 5.05, 6.71/6.72, 9.00, 9.60, 10.00/10.01, 10.50, 10.70/10.71, and 11.00 in its latest published release notes (v2.4b18). **Firmware 14.05 is not listed as supported by that official release.**

A WebKit or kernel exploit for firmware 14.05 does not automatically make GoldHEN compatible. This repository therefore does not bundle or load a GoldHEN binary for 14.05, and does not link to an unverified payload as if it were officially supported. Only add a payload when the GoldHEN maintainers or a verifiable firmware-specific release explicitly documents 14.05 compatibility.

Official references:
- [GoldHEN source repository and README](https://github.com/GoldHEN/GoldHEN)
- [GoldHEN official releases](https://github.com/GoldHEN/GoldHEN/releases)
- [GoldHEN feature list and BinLoader warning](https://github.com/GoldHEN/GoldHEN/blob/master/README.md)

GoldHEN's documented features include FTP on port 2121 and BinLoader on port 9090 after a compatible GoldHEN payload is running. Its maintainers explicitly warn that BinLoader is experimental and that untrusted payloads can crash or harm the console.

## Deploy

The workflow in `.github/workflows/deploy.yml` deploys on every push to `main`. In the repository, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**.

The workflow substitutes the current short commit hash and UTC build time into `cache.manifest`. AppCache is obsolete in modern browsers; this manifest is retained only as a legacy compatibility experiment and may be ignored by the PS4 browser version. GitHub Pages cannot act as a raw TCP BinLoader server.

## Payload policy

No `goldhen.bin` is included. Do not rename or substitute a binary compiled for a different firmware. If a future official release explicitly supports 14.05, follow that release's own host and payload placement instructions exactly.

## License

The landing page and workflow in this repository are provided as-is. GoldHEN and other upstream projects retain their own licenses and notices.
