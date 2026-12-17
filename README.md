# Cody Lamson

Static files for [codylamson.com](https://codylamson.com/). There is no build step.
Only the contents of `public/` are served. Keep the CV at `/cody_lamson_cv.pdf`
so existing links keep working.

## Preview

Run `python3 -m http.server 8080 --bind 127.0.0.1 --directory public` from the
repository root and open <http://127.0.0.1:8080/>. Check the email and PDF links.

## Cloudflare

With Wrangler 4 on the path, run `wrangler dev --local` for a Workers preview
and `wrangler deploy --dry-run` to validate the configuration. After review,
`wrangler deploy` publishes the site. Manage custom hostnames separately in
Cloudflare. Keep credentials outside this repository.
