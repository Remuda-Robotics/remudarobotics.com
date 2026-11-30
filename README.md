# remudarobotics.com

Marketing landing page for [Remuda](https://remudarobotics.com).

Static HTML and CSS. Archivo is self-hosted (Latin variable font, width and weight axes, [SIL Open Font License](fonts/OFL.txt)). The wordmark is ExtraBold at width 125%.

## Preview locally

From the repository root:

```sh
python3 -m http.server 8000
```

Open http://127.0.0.1:8000.

## Hosting

GitHub Pages, published from the `main` branch (repository root). There is no build step. The `CNAME` file sets the custom domain to `remudarobotics.com`.

Pages is not turned on yet. Enabling it is a repository setting (an admin on `Remuda-Robotics/remudarobotics.com` has to do this). Do this **before** changing DNS at GoDaddy, so the domain is already claimed by this repository.

1. Merge the landing page to `main`.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Set **Branch** to `main` and **Folder** to `/ (root)`, then save.
5. Under **Custom domain**, confirm `remudarobotics.com` (the `CNAME` file fills this in). If it is empty, enter `remudarobotics.com` and save.
6. Recommended: verify the domain so it cannot be claimed by another repository. In the Pages custom-domain settings, or under the organization **Verified & approved domains**, add `remudarobotics.com` and create the TXT record GitHub displays. Leave the existing Google site-verification TXT in place.
7. After DNS (below) has propagated, return to Pages and turn on **Enforce HTTPS**. The checkbox can take up to 24 hours to become available.

The site will also be reachable at `https://remuda-robotics.github.io/remudarobotics.com/` until the custom domain is active. After it is, `www.remudarobotics.com` redirects to `https://remudarobotics.com`.

## DNS at GoDaddy

Nameservers stay on GoDaddy (`ns67.domaincontrol.com`, `ns68.domaincontrol.com`). Do not change them.

Email is already on Google. Leave these records alone:

- `MX` `@` → `smtp.google.com` (priority 1)
- `TXT` `@` → the existing SPF record (`v=spf1 ...`)
- `TXT` `@` → the existing `google-site-verification=...` record

The apex currently points at GoDaddy parking (`A` records `15.197.148.33` and `3.33.130.190`). `www` is a `CNAME` to `remudarobotics.com`. If domain forwarding or website parking is enabled, turn that off first so GoDaddy does not recreate the parking `A` records.

In **DNS → DNS Records**, remove only those two parking `A` records and replace the `www` `CNAME`. Then add:

| Type | Name | Value | TTL |
| --- | --- | --- | --- |
| A | `@` | `185.199.108.153` | 600 |
| A | `@` | `185.199.109.153` | 600 |
| A | `@` | `185.199.110.153` | 600 |
| A | `@` | `185.199.111.153` | 600 |
| AAAA | `@` | `2606:50c0:8000::153` | 600 |
| AAAA | `@` | `2606:50c0:8001::153` | 600 |
| AAAA | `@` | `2606:50c0:8002::153` | 600 |
| AAAA | `@` | `2606:50c0:8003::153` | 600 |
| CNAME | `www` | `remuda-robotics.github.io` | 600 |

The `www` target is the organization host, with no repository path and no trailing slash. Do not point `www` at `remudarobotics.com`; GitHub Pages will not issue a certificate for that.

GoDaddy does not offer ALIAS/ANAME records on this domain, so the four `A` records (and the `AAAA` records, for IPv6) are the apex setup GitHub documents. Propagation can take up to 24 hours; these TTLs are 10 minutes once the old records expire.

Check from a terminal:

```sh
dig remudarobotics.com +short -t A
dig remudarobotics.com +short -t AAAA
dig www.remudarobotics.com +short
```

`www` should resolve as a `CNAME` to `remuda-robotics.github.io`.
