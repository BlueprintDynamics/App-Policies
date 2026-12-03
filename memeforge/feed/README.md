# MemeForge trending formats feed

The MemeForge app reads `templates.json` from this folder, which is served at
`https://blueprintdynamics.github.io/App-Policies/memeforge/feed/templates.json`.
Edit the file and push to `main`. Apps pick up the change the next time they open the Templates tab after a restart. If the feed can't be reached, they use the last copy they downloaded.

Each entry has these fields:

| Field | Required | Meaning |
|---|---|---|
| `id` | yes | Unique short name, e.g. `monday-loading` |
| `title` | yes | Shown under the card |
| `subtitle`, `tag` | no | Extra labels |
| `asset` | one of | An image bundled in the app, e.g. `assets/templates/cyber_cat.jpg` |
| `imageUrl` | one of | An `https://` image link, e.g. a file in this folder (`https://blueprintdynamics.github.io/App-Policies/memeforge/feed/img/x.jpg`) |
| `top`, `bottom` | no | Starter caption text |
| `layout` | no | `impact` (top/bottom meme text), `caption` (caption bar above the picture) or `subtitle` (dark pill at the bottom) |
| `aspect` | no | `square`, `portrait`, `story`, `landscape` or `classic` |

Only use images you own or have the rights to share. The app shows up to 40 entries.
