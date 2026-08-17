# ramanghorpade0.github.io

The user site for this GitHub account. It exists for **one load-bearing reason**:
to serve [`app-ads.txt`](app-ads.txt) at the root of the domain.

## Why a separate repository was needed

AdMob verifies app ownership by taking the **developer website** from the Google
Play listing, reducing it to its host, and crawling `<host>/app-ads.txt`. It only
ever looks at the root — never at a subfolder.

That rules out project pages. `ramanghorpade0.github.io/jyotish-privacy-policy/`
can hold a privacy policy, but a file placed in that repository is served at
`…/jyotish-privacy-policy/app-ads.txt`, which is not where the crawler looks.
Only a repository named exactly `<username>.github.io` serves files at `/`.

It also rules out the previous developer website,
`sites.google.com/view/jyotish-ai-astrologer-privacy/home` — the crawler would
have to read `sites.google.com/app-ads.txt`, which belongs to Google. AdMob
reported this as *"hosted on a domain that's not supported by the app-ads.txt
initiative"*, and every app was capped at **Limited ad serving** as a result.

`github.io` is on the [Public Suffix List](https://publicsuffix.org/), which is
what makes `ramanghorpade0.github.io` count as a registrable domain in its own
right rather than a subdomain of somebody else's site. That is why this works and
Google Sites did not.

## Do not

- **Delete or rename this repository.** `app-ads.txt` goes offline, the next
  AdMob crawl fails, and every app drops back to limited ad serving.
- **Move `app-ads.txt` into a folder.** Root or nowhere.
- **Add a `.nojekyll`-style build step that rewrites `.txt`.** GitHub Pages
  already serves `.txt` as `text/plain`, which is what the crawler requires.

## Contents

| File | Purpose |
|---|---|
| `app-ads.txt` | The AdMob authorised-seller record. One line, publisher ID `pub-6306418132473570`. |
| `index.html` | A landing page so `/` isn't a 404, linking to each app's privacy policy. |

## Verifying

```bash
curl -s -o /dev/null -w '%{http_code} %{content_type}\n' https://ramanghorpade0.github.io/app-ads.txt
```

Expect `200 text/plain`. After changing the developer website in Play Console,
allow up to 24 hours before AdMob re-crawls; the status shows under
**AdMob → Apps → app-ads.txt**.
