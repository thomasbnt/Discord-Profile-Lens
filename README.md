# Discord Profile Lens

![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-F38020?logo=cloudflare&logoColor=white)
![Wrangler](https://img.shields.io/badge/Wrangler-v4-F38020?logo=cloudflare&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-static-E34F26?logo=html5&logoColor=white)
![Discord](https://img.shields.io/badge/Discord-preview-5865F2?logo=discord&logoColor=white)
![Local](https://img.shields.io/badge/data-100%25%20in%20browser-success)

Preview your Discord avatar, banner and server icon at every size. Runs fully in your browser.

> [!TIP]
> **Live:** [discordprofilelens.thomasbnt.dev](https://discordprofilelens.thomasbnt.dev/)

## Features

- **Avatar, banner and server icon**: choose or drop an image, see it where Discord shows it.
- **Four preview tabs**:
  - **Profile**: profile card, banner with the area hidden by the avatar, full profile.
  - **In the app**: bot messages, threads and notifications, direct messages and voice, simple messages with member list and user bar.
  - **Server**: icon states (rest, hover, selected, unread), server bar and channel list overview, icon sizes, bot authorization and invite mockups.
  - **Legibility**: legibility scale and circular crop of the source image.
- **File checks**: type, square ratio and resolution for the avatar. Size, resolution and 17:6 ratio for the banner.
- **Settings**: display name, username, server name, banner color, embed color, status, BOT tag, server icon shape (circle or rounded), zoom.
- **Themes**: Light, Dark, Black, Purple, Midnight, Plum. The default follows your system preference.
- **Languages**: English and French.
- **Private**: nothing is uploaded. Images stay in your browser. Only your settings are saved, in `localStorage`.

## Image requirements

| Image  | Format                      | Size                                                        |
| ------ | --------------------------- | ----------------------------------------------------------- |
| Avatar | Square 1:1, PNG, JPG or GIF | 128 x 128 minimum, 512 x 512 to stay sharp. Shown as a circle. |
| Banner | Ratio 17:6, PNG, JPG or GIF | 680 x 240 minimum, under 10 MB.                             |

Discord does not publish an official avatar size. The figures above come from Discord help pages and third-party guides. An animated GIF avatar or a banner needs Nitro.

> [!NOTE]
> Display sizes are CSS approximations, not a pixel-perfect copy of the Discord client. Check the result against your real client.

## Stack

- One static page: `public/index.html`. HTML, CSS and vanilla JavaScript, no framework, no build step.
- Cloudflare Workers serves it as static assets, with no Worker script (see `wrangler.jsonc`).
- `wrangler` v4 is the only dependency.

## Project structure

```text
.
├── public/
│   └── index.html     # the whole app
├── package.json       # dev and deploy scripts
└── wrangler.jsonc     # Cloudflare Workers config
```

## Local development

```bash
npm install
npm run dev
```

Wrangler serves `public/` locally.

## Deploy

```bash
npx wrangler login
npm run deploy
```

The Worker name comes from `name` in `wrangler.jsonc`. Changing it creates a new Worker with a new URL.
