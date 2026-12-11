# Virality skills

Agent skills for making games people click on, built on [Intelfy](https://intelfy.co)'s free game data API. They work
in Claude Code and in any agent that reads Agent Skills (a folder with a `SKILL.md`).

| skill | what it does |
|---|---|
| [`roblox-thumbnails`](skills/roblox-thumbnails/SKILL.md) | Makes thumbnails and icons for a Roblox game. It searches the thumbnails of the most-played games in the game's niche, sums up what they do differently from the less-played ones, asks how you want the images made (a Gemini API key with Nano Banana Pro is recommended), then writes the briefs, generates the images, rejects the bad ones and exports upload-ready files. |

## Install

**Claude Code**, as a plugin:

```
/plugin marketplace add Intelfy-Co/virality-skills
/plugin install virality-skills@virality-skills
```

Then ask for thumbnails ("make new thumbnails for my Roblox game"), or run `/virality-skills:roblox-thumbnails`.
Plugins from other marketplaces don't update by themselves: run `/plugin marketplace update virality-skills` to get
new versions.

**Claude Code**, as a personal skill:

```bash
git clone https://github.com/Intelfy-Co/virality-skills.git
cp -R virality-skills/skills/roblox-thumbnails ~/.claude/skills/
```

**Other agents:** copy `skills/roblox-thumbnails` to wherever your agent loads skills from.

### What it needs

- Python 3.9 or later. The scripts use only the standard library.
- Pillow, optionally, for contact sheets and 1920x1080 exports: `python3 -m pip install pillow`.
- To generate images, a Google Gemini API key from [AI Studio](https://aistudio.google.com/apikey) (Google bills per
  image), or another image tool your agent can use. Set the key in your own shell with `export GEMINI_API_KEY=...`
  rather than pasting it into a chat. Without a key, the skill can still write the briefs for you to generate.

## The free API

The skill is built on a public, read-only API over a library of the icons and thumbnails of Roblox's top games. It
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

MIT. The thumbnails the API points to belong to the creators of those games. Use them to learn what works in a
genre, not as material for your own.
