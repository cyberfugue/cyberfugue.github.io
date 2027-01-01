# cyberfugue.github.io

The website for cyberfugue's apps, served by GitHub Pages from `main`.

The front page, `index.html`, links to every app and game. When one is added, released or changes price, update its tile there and its line in the footer. `img/` holds only the front page's share image; the other pictures come from each app's folder.

Each immersive edition has its own folder, holding the app's three pages for the App Store, and these are the only copies of them:

| Edition | Marketing URL | Support URL | Privacy Policy URL |
|---|---|---|---|
| Other Worlds (eight books in one app) | https://cyberfugue.github.io/other-worlds/ | …/other-worlds/support/ | …/other-worlds/privacy/ |
| Realms of Oz (the books of Oz in one app) | https://cyberfugue.github.io/worlds-of-oz/ | …/worlds-of-oz/support/ | …/worlds-of-oz/privacy/ |
| Aeonfall | https://cyberfugue.github.io/aeonfall/ | …/aeonfall/support/ | …/aeonfall/privacy/ |
| Other Worlds of Horror (not in the App Store yet) | https://cyberfugue.github.io/other-worlds-of-horror/ | …/other-worlds-of-horror/support/ | …/other-worlds-of-horror/privacy/ |
| If I'm Gone | https://cyberfugue.github.io/if-im-gone/ | …/if-im-gone/support/ | …/if-im-gone/privacy/ |
| Aeonfall II: The Unwound Hours | https://cyberfugue.github.io/aeonfall2/ | …/aeonfall2/support/ | …/aeonfall2/privacy/ |
| The Borkins Games (web games at borkins.vercel.app) | https://cyberfugue.github.io/borkins/ | …/borkins/support/ | …/borkins/privacy/ |
| Lanternfield (web, at lanternfield-stacks.vercel.app) | https://cyberfugue.github.io/lanternfield/ | …/lanternfield/support/ | …/lanternfield/privacy/ |
| Ring World (web, at ring-world.vercel.app) | https://cyberfugue.github.io/ring-world/ | …/ring-world/support/ | …/ring-world/privacy/ |
| Pace | https://cyberfugue.github.io/pace-marketing.html | …/pace-support.html | …/pace-privacy.html |

Ring World's pictures are views from the game itself. Its privacy page says the game stores one save in the browser and contacts only Vercel and Google Fonts; update it if that changes.

Pace's App Store listing names those three addresses, so its pages stay at the root; `pace/` holds their pictures.

Aeonfall II's marketing page links its map of the game, at https://cyberfugue.github.io/aeonfall2/map/: every world and the road to it, and Valoria drawn from its own ground. The map is generated in the game's repository (`node tools/gamemap.mjs` writes `HTML-guides/world-map.html`), and `aeonfall2/map/index.html` is a copy of that file. Copy it again after regenerating. The page's pictures are the game's own: the hero is its emblem over Thornby at dusk, and the phones are its App Store screenshots. Its support and privacy pages are the ones its App Store listing names.

Lanternfield's pictures are screenshots of the world itself. Its pages leave the far places out on purpose, because finding them is the point. Its privacy page describes how visitors' browsers connect to each other (`net.js` in its repository); update it if that changes.

The Oz Books became Realms of Oz, so `oz/` forwards to `worlds-of-oz/`. Its support and privacy pages stay up.

The six books Other Worlds bundles no longer have editions of their own here; each one's help page lives under `other-worlds/support/<book>/`. The First Men in the Moon and Twenty Thousand Leagues under the Sea were made for Other Worlds, and their help is on `other-worlds/support/` itself.

A new edition adds its folder here, with all three pages, and its tile on the front page, before it goes to App Store review. The edition's own repository keeps no copy (its `CLAUDE.md` says so), and on its Vercel address, where the edition itself plays on the web, `/support/` and `/privacy/` redirect here.
