# cyberfugue.github.io

The website for cyberfugue's apps, served by GitHub Pages from `main`.

Each immersive edition has its own folder, holding the app's three pages for the App Store, and these are the only copies of them:

| Edition | Marketing URL | Support URL | Privacy Policy URL |
|---|---|---|---|
| Other Worlds (seven books in one app) | https://cyberfugue.github.io/other-worlds/ | …/other-worlds/support/ | …/other-worlds/privacy/ |
| Realms of Oz (the books of Oz in one app) | https://cyberfugue.github.io/worlds-of-oz/ | …/worlds-of-oz/support/ | …/worlds-of-oz/privacy/ |
| Aeonfall | https://cyberfugue.github.io/aeonfall/ | …/aeonfall/support/ | …/aeonfall/privacy/ |
| If I'm Gone | https://cyberfugue.github.io/if-im-gone/ | …/if-im-gone/support/ | …/if-im-gone/privacy/ |

Aeonfall II: The Unwound Hours has a map of the game at https://cyberfugue.github.io/aeonfall2/map/: every world and the road to it, and Valoria drawn from its own ground. It is generated in the game's repository (`node tools/gamemap.mjs` writes `HTML-guides/world-map.html`), and `aeonfall2/map/index.html` is a copy of that file. Copy it again after regenerating. Its marketing, support and privacy pages will go in `aeonfall2/` beside it.

The six books Other Worlds bundles no longer have editions of their own here; each one's help page lives under `other-worlds/support/<book>/`.

A new edition adds its folder here, with all three pages, before it goes to App Store review. The edition's own repository keeps no copy (its `CLAUDE.md` says so), and on its Vercel address, where the edition itself plays on the web, `/support/` and `/privacy/` redirect here.
