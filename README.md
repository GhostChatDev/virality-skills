# Virality skills

Agent skills for creating Roblox thumbnails and remixing game UI with [Intelfy](https://intelfy.co). They work
in Claude Code and in any agent that reads Agent Skills (a folder with a `SKILL.md`).

| skill | what it does |
|---|---|
| [`roblox-thumbnails`](skills/roblox-thumbnails/SKILL.md) | Makes thumbnails and icons for a Roblox game. It searches the thumbnails of the most-played games in the game's niche, sums up what they do differently from the less-played ones, asks how you want the images made (a Gemini API key with Nano Banana Pro is recommended), then writes the briefs, generates the images, rejects the bad ones and exports upload-ready files. |
| [`roblox-ui-packs`](skills/roblox-ui-packs/SKILL.md) | Finds editable Intelfy designs inspired by a game and remixes screens, controls and vector icons in Figma. [Browse the public catalog](https://intelfy.co/ui-packs/). |

## Install

**Claude Code**, as a plugin:

```
/plugin marketplace add Intelfy-Co/virality-skills
/plugin install virality-skills@virality-skills
```

Try `/virality-skills:roblox-thumbnails` or `/virality-skills:roblox-ui-packs`.
Plugins from other marketplaces don't update by themselves: run `/plugin marketplace update virality-skills` to get
new versions.

**Claude Code**, as a personal skill:

```bash
git clone https://github.com/Intelfy-Co/virality-skills.git
mkdir -p ~/.claude/skills
cp -R virality-skills/skills/roblox-thumbnails ~/.claude/skills/
cp -R virality-skills/skills/roblox-ui-packs ~/.claude/skills/
```

**Other agents:** copy the desired folder from `skills/` to wherever your agent loads skills from.

## Remix a game UI

Try asking “Make a shop in the style of Steal An Egg. Reuse the cart icon and change Shop to Store.”

For best results, [connect Figma](https://developers.figma.com/docs/figma-mcp-server/remote-server-installation/) so the agent can build editable layers and check the rendered screen. The skill asks before switching to a local draft if Figma editing is unavailable. You can still browse and download packs without connecting.

The artwork in these packs is our own, created by Intelfy and inspired by the games listed. These are independent designs. The games and their creators do not sponsor or endorse these packs.

[Browse the UI packs](https://intelfy.co/ui-packs/) or use the public [game index](https://intelfy.co/ui-packs/games.json). No account or key is required.
Run `python3 scripts/packs.py --list` from the skill directory to list available games.
For a downloaded pack, extract its ZIP into an empty folder and run only the second command with that folder.
Both scripts use Python 3.9 or later and the standard library.

```bash
cd skills/roblox-ui-packs
python3 scripts/packs.py "Steal An Egg" --pack gameplay-icons-buttons --out ./egg-hud
python3 scripts/remix.py ./egg-hud --part shop --text shop.label=Store --out ./store.js
```

The output is Figma Plugin API code. An agent with Figma editing access can run it to create a new frame.
Use `--part` to pick controls, `--text` to change labels and `--color` to swap a palette.
See the [skill guide](skills/roblox-ui-packs/SKILL.md) for selecting groups and swapping artwork.

## Thumbnail requirements

- Python 3.9 or later. The scripts use only the standard library.
- Pillow, optionally, for contact sheets and 1920x1080 exports: `python3 -m pip install pillow`.
- To generate images, a Google Gemini API key from [AI Studio](https://aistudio.google.com/apikey) (Google bills per
  image), or another image tool your agent can use. Set the key in your own shell with `export GEMINI_API_KEY=...`
  rather than pasting it into a chat. Without a key, the skill can still write the briefs for you to generate.

## The free thumbnail API

The thumbnail skill is built on a public, read-only API over a library of the icons and thumbnails of Roblox's top games. It
holds about 7,900 games and 40,000 images, and each game's players are read every week. There's no key and no
sign-in:

```bash
curl "https://intelfy.co/api/public/roblox/thumbnails?q=tycoon&limit=5"
```

It allows 30 requests a minute per address. See [API.md](API.md) for every option and field.

## How the thumbnail advice was made

[`what-works.md`](skills/roblox-thumbnails/reference/what-works.md) has the findings. They come from comparing the
thumbnails of the most-played Roblox games in each genre with the less-played games in the same genre: 7,882 games
and 15,673 images, December 2026. For example, 12.9% of bottom-quarter thumbnails write a genre word like TYCOON on
the image, against 2.0% of the top 10%.

## License

The code in this repository is MIT licensed. The thumbnails the API points to belong to the creators of those games. Use them to learn what works in a
genre, not as material for your own.
