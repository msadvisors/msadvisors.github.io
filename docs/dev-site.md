# A staging site for msadvisors.in

## The constraint

`msadvisors.in` is served by GitHub Pages from `main` in this repository, with
the apex domain set by `CNAME`. GitHub Pages publishes **one site per
repository, from one source**. So a second, private-ish site cannot come from
another branch of this repo — it needs either another repository or another
host.

Whatever we choose has to meet three conditions:

1. Nothing merges to `main` until it is approved — review happens on a real URL.
2. The staging site is never indexed by search engines; duplicate content on a
   second domain costs the live site ranking.
3. Approval stays a one-step action: merge the branch, and the live site
   updates as it does today.

## Recommended — Cloudflare Pages alongside GitHub Pages

Cloudflare Pages builds this repository on every push and gives every branch
and pull request its own URL, while GitHub Pages keeps serving the live site
from `main`. Nothing about the current deployment changes.

Setup, once:

1. Cloudflare Pages → **Create project** → connect this GitHub repository.
2. Build settings: **no framework, no build command**, output directory `/`.
   The site is static HTML, so the build is a copy.
3. Set the project's **production branch to `dev`**, not `main`. This matters:
   it keeps Cloudflare from ever claiming the apex domain, and leaves GitHub
   Pages unambiguously in charge of the live site.
4. Custom domain: add `dev.msadvisors.in` to the Pages project, and add the
   `CNAME` record Cloudflare shows you at the DNS provider for
   `msadvisors.in`.

What you get:

- `dev.msadvisors.in` — always the tip of the `dev` branch.
- A unique preview URL for every other branch and every pull request, posted
  as a comment on the PR.
- Rollback to any earlier deployment from the dashboard.

Cost: free at this volume.

### Keeping staging out of search results

Cloudflare already sends `X-Robots-Tag: noindex` on `*.pages.dev` preview
URLs, but **not** on a custom domain, so `dev.msadvisors.in` needs this file at
the repository root:

```
# _headers
https://dev.msadvisors.in/*
  X-Robots-Tag: noindex, nofollow
```

GitHub Pages ignores `_headers` entirely, so the file is inert on the live
site and safe to keep in `main`.

Add HTTP Basic auth via Cloudflare Access (free tier) if staging should not be
publicly readable at all.

### The flow

```
feature branch ─ PR ─→ preview URL ─ approved ─→ merge to dev  → dev.msadvisors.in
                                               └→ merge to main → msadvisors.in
```

## Alternative — a second GitHub repository

If adding another vendor is unwelcome: create `msadvisors/msadvisors-dev`,
enable Pages on it, and point `dev.msadvisors.in` at it with its own `CNAME`.

Everything stays inside GitHub, but there are no automatic per-PR previews,
and the two repositories have to be kept in step — either by pushing the same
branch to both remotes, or with a small GitHub Action that mirrors `dev`.

Netlify is equivalent to the Cloudflare option in shape, setup and cost;
choose on preference.

## Not recommended — a /preview/ folder on the live site

Putting a staging copy in a subfolder of `main` means every draft is published
to the live domain the moment it is committed, is crawlable unless robots.txt
is kept perfectly in step, and makes "do not change the live site" impossible
to guarantee. It is the cheapest option and the one most likely to leak an
unapproved draft.
