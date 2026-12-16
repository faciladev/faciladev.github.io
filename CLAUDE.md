# fasilhailu-site

Fasil Hailu's personal site at **fasilhailu.com**. Since 2026-12-16 the home
page is about the person, with two doors: consulting and Day Three. The
consulting page, Salesforce data and integration for business and nonprofit
teams, lives at **fasilhailu.com/consulting/** and doubles as a
service-match quiz: visitors answer a few questions, get the service that
fits, and can book a call with the result attached.

## Deploying

GitHub Pages from `faciladev/faciladev.github.io`, with the custom domain in
`CNAME` (don't remove it). **A push to `main` deploys to production.** Ask
before each push; one yes covers one push. DNS is on Cloudflare.

## What's here

- `index.html`: the home page (`docs/home-mockup.html` is its mockup). Who I
  am, a consulting card (→ /consulting/) and a Day Three card
  (→ getdaythree.com, in Day Three's own colours, light and dark). Old links
  to `/#quiz` are sent on to `/consulting/#quiz`.
- `consulting/index.html`: the consulting page and the quiz, moved
  unchanged from the root except for absolute asset paths, its canonical
  URL, and the logo linking home. Inline CSS and JS, light and dark mode,
  navy-and-blue palette. The landing view and the quiz are two views of one
  page, and Start switches between them. No build step and no framework.
- `profile-web.jpg` is the photo the page uses; `profile.jpg` is the
  full-size original.
- `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`.
- Logo sources live outside the repo in `../fasilhailu-brand/` (not a git
  repo); `old-green/` there is the previous palette.

## Services the page uses

- **Calendly**: booking. `BOOKING_URL` in `index.html`; the quiz result is
  prefilled into the event's first booking question (`a1`). If the Calendly
  event's questions change, check that mapping.
- **GoatCounter**: cookieless visit counts, plus events for quiz steps, the
  result shown and which contact button was used.
- **Google Fonts**: IBM Plex Sans and IBM Plex Sans Condensed.

The home page counts page views only. The FAQ answer "What happens to my
details?" (consulting page) describes this tracking. Keep
it accurate when tracking changes: answers stay in the browser, there is no
form, and no cookies are set.

## Rules

- Open local HTML with `google-chrome file://…`, never `xdg-open` (on this
  machine it opens Slack).
- Show a mockup before a visual redesign.
