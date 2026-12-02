# Web Pioneers

What happens between typing an address and reading a page, told through the three layers that make it possible and the people and company behind them: Vint Cerf and Bob Kahn's TCP/IP, Tim Berners-Lee's World Wide Web, and Google's search. Every date on the site has a numbered footnote to a source, and the audit behind those footnotes is in the repository.

Live in Swedish at [abdimannor.github.io/web-pioneers](https://abdimannor.github.io/web-pioneers/) and in English at [/en/](https://abdimannor.github.io/web-pioneers/en/).

## Why these three

The site's headline is "Tre steg mot den webben vi använder varje dag": three steps toward the web we use every day. Each subject stands for one layer, and each layer needs the one before it. TCP/IP let separate networks exchange data without being built alike or run from one place. The web gave documents addresses and links through HTML, HTTP and URLs. Search made a fast-growing web usable by treating links as signals of relevance. The overview adds a fourth layer that runs through all three: open standards, which let many actors build further without asking the same owner for permission.

It is three profiles, not a history of the internet. Many people who shaped these layers appear briefly or not at all.

## The pages

| Page | What it covers |
|---|---|
| `index.html` | A timeline from 1974 to 1998, one card per profile, the four layers, a seven-step walk through opening a web page, and a suggested reading order |
| `vint.html` | Vint Cerf: the problem of connecting unlike networks, the move to TCP/IP, and packet switching shown live |
| `tim.html` | Tim Berners-Lee: from his birth in 1955 to W3C in 1994, HTML, HTTP, URLs and open standards, and a hypertext demo |
| `google.html` | Google: PageRank, crawling, indexing and ranking, and the question of who gets to be visible when search becomes infrastructure |

Every page ends with a glossary of the terms it uses and a numbered source list. `en/` has the same four pages in English.

## Things to try

Each of these is added by a script on top of content that is already in the HTML. Without JavaScript the sections are either hidden or shown as plain text, and nothing is lost.

- Send a message across a network (`vint.html`, `packets.js`). Type up to 24 characters and the message is cut into numbered four-character packets that leave a sender, cross five routers on six different routes and reach a receiver. Each link has its own delay, as if the queues differed, so packets overtake each other and arrive out of order. The page announces each arrival and the arrival order, then sorts the packets by number the way TCP does. "Stega i egen takt" (step at your own pace) replaces the animation with steps.
- Follow links between documents (`tim.html`, `hypertext.js`). Seven documents (the WWW proposal, hypertext, Enquire, HTML, HTTP, URL and open standards) form a small linked graph. Each document's text is read from the page itself, so the demo cannot drift from the content around it.
- Open a web page one step at a time (`index.html`, `walk.js`). The list of seven steps, from parsing the URL through DNS, TCP and TLS, the HTTP request and response and HTML parsing to following a link, becomes a row of stations with previous and next buttons and arrow keys. The colour of each step shows which layer it belongs to, and every step cites an RFC, W3C or MDN.
- Filter the timeline (`index.html`, `script.js`) by layer and person. The buttons report their state with `aria-pressed`, and a status message says how many entries are shown.
- Look up a term where it stands. Dotted terms such as TCP/IP, HTTP, URL, packet switching and PageRank open a short definition with the Popover API. In browsers without it they stay links into the glossary. The glossary itself gets a search field.

## Sources and the citation audit

In November 2026 every factual claim on the four Swedish pages and their English twins was checked against a primary or authoritative source: the RFCs, CERN, W3C, NCSA, the Internet Society, the Computer History Museum, the original papers and Google's own history page. Each source was fetched, and the wording that supports the claim is quoted in [`docs/citations.md`](docs/citations.md).

Of 34 claims, 29 were confirmed and none needed correcting. Five are interpretations with no single source. They stay on the pages without a footnote and are listed as unverified in the audit. Four of them are on the Google page, among them the argument that when search becomes infrastructure, ranking affects which pages, voices and organisations are seen.

The Wikipedia links on the profiles stay as an easy first step, but nothing is sourced to them. Most web sources also link to an existing Wayback Machine snapshot, and the two papers are cited by DOI. If you find an error, open an issue with the source that corrects it.

## Motion and accessibility

Motion is on by default, including when the operating system asks for reduced motion; this is deliberate, and the tests check it. A pause button in the header turns it off, and the choice is remembered. `motion.js` sets `<html data-motion>` and sends a `motionchange` event, which the packet demo listens for: with motion off it switches to step mode, until you change the setting there yourself.

What moves: timeline entries rise in when a filter shows them, packets travel the network, the hypertext graph's edges and nodes change as you follow links, and the walk's progress bar slides and the current station pulses.

The header has two 34 px controls, a language link and the pause button, both named in the page's language. Footnote markers have labels such as "Källa 6", and every source entry links back to each place it is cited.

## How it is built

Plain HTML, one stylesheet (`main.css`) and five small scripts without dependencies: `script.js`, `walk.js`, `packets.js`, `hypertext.js` and `motion.js`. The packet network and the hypertext graph are SVG built by script. The images are local JPEGs. Each script carries Swedish strings as defaults, and the English pages override them through `en/i18n.js`. There is no build step.

## Running and testing

```sh
python3 -m http.server 8000
# open http://localhost:8000/
```

```sh
npm ci
npx playwright install chromium firefox webkit
npm run validate   # html-validate on every page
npm test           # Playwright in Chromium, Firefox and WebKit
```

`npm test` serves the site itself on `127.0.0.1:8742`. The suite checks every page for console errors, failed requests and axe-core violations. For each of the eight pages it checks that every footnote reaches its source and every source links back, that ids are unique, and that the Swedish and English versions cite the same sources the same number of times. It also tests the pause button and the header controls.

GitHub Actions runs validation and the tests on pushes to `master` and on pull requests, and deploys to GitHub Pages on every push to `master`.

MIT License, see [LICENSE](LICENSE).
