# remudarobotics.com

Marketing landing page for [Remuda](https://remudarobotics.com).

Static HTML and CSS, set in the Volume 01 visual identity.

- Headlines: Space Grotesk Bold
- Body: Inter Regular
- Labels: IBM Plex Mono Medium
- Wordmark: official outlined SVGs (Archivo Extra Bold at width 125%). The Archivo file remains in `fonts/` under the [SIL Open Font License](fonts/OFL.txt).

Space Grotesk, Inter, and IBM Plex Mono are self-hosted Latin subsets, also under the SIL Open Font License (`fonts/OFL-space-grotesk.txt`, `fonts/OFL-inter.txt`, `fonts/OFL-ibm-plex-mono.txt`).

Logo files in `brand/` are the official marks with the Figma export canvas removed, so they sit on White, Parchment, Ink, or Remuda Red.

## Preview locally

From the repository root:

```sh
python3 -m http.server 8000
```

Open http://127.0.0.1:8000.

## Hosting

Hosted on GitHub Pages from the `main` branch at the repository root. There is no build step. The `CNAME` file sets the custom domain to `remudarobotics.com`.
