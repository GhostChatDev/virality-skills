# Theory: virality-skills

This repo holds two agent skills for Roblox developers: one makes thumbnails and icons from evidence about top games, and the other turns ready-made game UI packs into editable Figma layers. It describes version 0.8.0, commit `7726734` ("Check for optional updates on first use of either public Roblox skill", 13 December 2026).

## The core idea

The repo splits creative work between judgement and mechanics. A `SKILL.md` file tells the agent what to look at, what to decide and when to stop and ask. Small Python scripts do what an agent does unreliably: searching, ranking, downloading, checksums, retries and layout edits.

"Virality" here is not a score. No code predicts whether an image will succeed. The method is contrast: put the most-played games in a niche beside the least-played ones, count what differs, and use those counts to write briefs.

## How it works

**Thumbnails** (`skills/roblox-thumbnails`)

1. The agent learns the game and collects 3 to 6 clean in-game captures.
2. `find_references.py` calls Intelfy's free API, which needs no key. `gather` runs each `--q` or `--genre` search, keeps one image per game and sorts by `peakPlayers`, then visits. `--bottom N` repeats the searches in ascending order; it is off by default.
3. `save` downloads the images and builds contact sheets, meaning labelled grids. The agent counts differences between them.
4. The user chooses Gemini, another image tool, or briefs only. The agent then writes 6 to 10 thumbnail briefs, one idea each.
5. `generate_images.py` reads `briefs.json`. `prompt_for` joins the game description, fixed style rules, a no-text rule and one idea per image. `call` handles the request, and `sheet.export` crops and resizes to 1920x1080 or 512x512. The crop needs Pillow.
6. The agent rejects bad images, rewrites the brief and reruns with `--only`.

**UI packs** (`skills/roblox-ui-packs`)

A pack is a ZIP with `pack.json`, `layout.json` (a tree of nodes), `tokens.json` (colours and type), SVG art and, in live downloads, `preview.png`. Steps 1 to 4 were run offline from the bundled snapshot; step 5 was only read:

1. `games.py` ranks games for a request such as "equipment shop", takes three, and writes `games.json` plus a numbered sheet.
2. `icons.py --pick` shows that game's Simple and Refined icon sets and writes `choices.json`.
3. `packs.py --choices ... --pick` verifies and extracts the chosen pack.
4. `remix.py` edits the tree in memory (`compile_pack`) and emits JavaScript: the pack data followed by `render.js`.
5. An agent runs that script in Figma, where `draw` creates native text, frames and vectors.

## What to learn from it

**Contrast sampling.** Looking only at winners tells you what is common, not what is different. The `--bottom` option supplies the comparison group. The study in `reference/what-works.md` applies this within each genre. For example, 12.9% of bottom-quarter thumbnails write a genre word such as TYCOON on the image, against 2.0% of the top 10%.

**General evidence as defaults.** `SKILL.md` says to follow the niche where it disagrees with the general findings.

**Rules in code, ideas in data.** Each brief carries one idea, while shared constraints live in one place:

```python
if brief.get("rules", True):
    text += ICON_RULES if icon else THUMB_RULES
if not brief.get("text", False):
    text += NO_TEXT
return text + brief["prompt"].strip()
```

This is from `prompt_for`. `--dry-run` prints full prompts before anyone pays for an image.

**Bind the user's choice to a hash.** "Number 2" only means something in the gallery the user saw. `choices.json` stores the game ID, slug, version and SHA-256, and `packs.py` refuses a mismatch:

```python
if choice and (len(options) != 1 or options[0]["sha256"] != choice["sha256"]):
    raise ValueError("Selected pack changed or is unavailable. Show fresh previews before choosing again.")
```

Choices from `icons.py` always point at the installed snapshot, so for them this catches a changed install, not a change on the live site.

**Data-only packages.** `unpack` in `packs.py` checks size, hash, schema, identity and an exact list of allowed file names. The pack never supplies code, since the only renderer is the local `render.js`.

**A real offline path.** `run_cli` catches `NetworkUnavailable` and reruns the same command with `bundled=True`. Rate limits, denials and server errors count too. A 404 on a game's index still means "no such pack". `tools/bundle_ui.py` builds the snapshot.

**Compile to editable output.** `remix.py` changes labels, art and the positions of selected parts by stable node key. Colours change by token or hex value across the whole selection. `render.js` shrinks edited text that exceeds its original width, turns repeated art into components, and removes the new frame if drawing fails. For scripts of 49,000 characters or more, `compact_script` replaces repeated fragments with private-use characters to stay within a 50,000-character limit.

**Privacy by fixed vocabulary.** In the UI skill, `search_context` in `styles.py` reduces the request to a known screen type and an offset, never the user's words. The thumbnail skill has no such filter: each `--q` goes to the API as typed.

**Updates that never block or self-install.** `check_update.py` compares the local `VERSION` with GitHub using a 3-second timeout. Any failure returns `unavailable`, and `SKILL.md` requires the user's approval before updating.

## Traps and limits

- The findings are correlations from one day of player data, and every game studied was already a top game.
- `peakPlayers` is read weekly at one hour. `API.md` warns that games with mostly Asian players read low; use visits there.
- The top and bottom sheets are not checked against each other. In a niche with fewer games than `--top` plus `--bottom`, some games can appear in both, which weakens the contrast.
- `gather` ranks raw player counts across merged searches. A large genre can crowd out a small one (inference).
- `download` skips any file that already exists, and names contain only rank and game. Reusing a folder for icons after thumbnails can keep old images, so use a new `--out`.
- The model fallback moves down the `MODELS` list with only a printed notice, and the rest of the run stays on the new model.
- No script checks image quality. The agent does it from written instructions.
- `remix.py` accepts `--icons-from` only for the same game as the layout. Layouts still too large after compaction must be split with `--part`, unless `--local` skips the limit.
- The thumbnails belong to their creators, and the skill forbids passing them to the image model.

## How to use it in your own work

- **Store art for any game:** build top and bottom sheets for your niche on Steam or mobile, count differences, then write one-idea briefs. You need your own data source; this API covers only Roblox.
- **Video thumbnails and hooks:** compare strong and weak videos within one channel or topic, so audience size does not explain the result. Then test the variants.
- **AI agents:** copy the pattern of numbered visual choices, a saved choice file, a hash check and an explicit wait for the user.
- **UI generators:** keep the layout as keyed data and write one small renderer per target.

Choose this approach when you have comparable examples with a visible outcome. Avoid it when you need a prediction or have very few examples.

## Where to start reading

1. `skills/roblox-thumbnails/SKILL.md`: the full method, including its stopping points.
2. `skills/roblox-thumbnails/reference/what-works.md`: the evidence and its stated limits.
3. `skills/roblox-thumbnails/scripts/find_references.py`: contrast sampling in `gather`.
4. `skills/roblox-thumbnails/scripts/generate_images.py`: prompt assembly, retries and model fallback.
5. `skills/roblox-ui-packs/SKILL.md`: a workflow around human choices.
6. `skills/roblox-ui-packs/scripts/packs.py`: verification and offline fallback.
7. `remix.py` and `render.js` in the same folder: keyed edits, compilation and drawing.
8. `tests/test_ui_bundle.py`: network failures and changed choices.
