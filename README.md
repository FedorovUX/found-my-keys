# 🔑 found-my-keys

A tiny, funny, multilingual landing page for the QR code on your keychain.

Someone finds your keys → scans the QR → lands here → gets a panicked-but-charming plea to message you back, plus a coffee bribe. One tap opens Messenger. That's the whole job.

> No keys = no home = very sad me 🙏

## What it does

A single HTML file. No build step, no framework, no dependencies to install. Drop it on any static host and point a QR code at the URL.

- **4 languages** — Vietnamese, English, Russian, French — with a flag switcher (🇻🇳 🇬🇧 🇷🇺 🇫🇷) that's impossible to miss
- **Auto-detects** the finder's phone language on load, with manual override always available
- **Animated swinging key** that mirrors the physical keychain
- **Coffee reward voucher** — the bribe, built into the design instead of just stated
- **One big Messenger CTA** with bouncing arrows and a pulsing glow pointing right at it
- **Mobile-first** (whoever scans a QR is on a phone) and respects `prefers-reduced-motion`

## Use it

1. Open `found-my-keys.html`.
2. Replace the Messenger link in the CTA with yours:
   ```html
   <a class="cta" id="t-cta" href="https://m.me/YOUR_LINK_HERE" ...>
   ```
   Grab your link from Messenger → your profile → share/QR (the `m.me/...` URL).
3. Deploy and generate a QR pointing at the live URL.

### Deploy (free options)

- **Cloudflare Pages** — drag the file in, or connect this repo. Done.
- **Netlify Drop** — drag `found-my-keys.html` onto [app.netlify.com/drop](https://app.netlify.com/drop).
- **GitHub Pages** — Settings → Pages → deploy from branch.

### Generate the QR

Any QR generator works once you have the live URL. Point it at the page, print it, stick it on the keychain. Test it by scanning before you laminate anything.

## Customize

**The copy** lives in the `T` object near the bottom of the file — one block per language:

```js
const T = {
  vi: { eyebrow: "...", h1: "...", lede: "...", cta: "...", footer: "..." },
  en: { ... },
  ru: { ... },
  fr: { ... }
};
```

Edit the strings to change the tone, the bribe, or your level of desperation. `<em>`, `<b>` and `<span>` tags inside the strings control the highlights.

**Add a language:** add a new block to `T`, add a `<button data-lang="xx">` to the `.lang` nav, and include the code in the auto-detect whitelist at the bottom.

**Colors** are CSS variables in `:root` — the palette is pulled from a purple acrylic keychain, so swap `--violet` / `--coffee` to retheme.

## Tech

Plain HTML + CSS + vanilla JS in one file. Google Fonts (Fraunces, DM Sans, Caveat) loaded from CDN. No tracking, no analytics, no backend.

## License

MIT — do whatever you want with it. Lose your keys responsibly.
