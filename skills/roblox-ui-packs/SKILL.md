---
name: roblox-ui-packs
description: Find a named Roblox game's private Intelfy UI asset packs and remix their editable components, artwork and styling into new game interfaces or Figma designs. Use for requests such as a shop in the style of a specific game, or to fetch reusable UI assets.
---

# Roblox UI packs

Run the two Python 3.9+ scripts relative to this skill. The private dashboard API uses the local agent credential in `~/.roblox-dev/game_dashboard_agent_token` or `AGENT_TOKEN`. Keep it out of chats, command arguments, design files and packs. No VPS login is needed.

If a trusted pack folder is already available, open its `pack.json` and skip network lookup. Do not request or print credentials in chat. If dashboard access is missing, explain that an authorized token or downloaded pack is needed.

## Match the source

1. Run `python3 scripts/packs.py "Steal with Spider Arms"` using the requested game name. It searches Intelfy's UI library and resolves the Roblox **universe ID**. A numeric argument goes directly to that game's pack index. Use a confirmed ID if a name has multiple matches. Never substitute a different game's pack because its title looks similar.
2. Choose a slug by screen and parts. Download into a fresh work directory with `python3 scripts/packs.py 10776408857 --pack daily-rewards --out ./source-pack`. Pin `--version 1` for a repeatable build. The default is the latest version of the selected slug. The helper checks size, checksum, schema and identity.
3. Exit 3 with `no_pack` means the game has no published packs. Say so and offer to build the needed components from that game's capture. A capture by itself is not a pack. For an authorized new pack, use the authenticated `GET /api/roblox-ui-library/search?q=...` on intelfy.co, filter by universe ID, and use the chosen screen's image only as a visual reference. A failed login or network error is different from an absent pack.

## Gameplay controls and icons

For a HUD, toolbar, currency readout or action button, look for the `gameplay-icons-buttons` pack in the selected game. Check its available parts. Select `icons` for the standalone artwork, `buttons` for assembled controls, or the exact key for a single piece. Other screens can supply more pieces from the same game.

For example, to adapt the Shop button from Steal An Egg, use a fresh output directory and run the following commands.

```sh
python3 scripts/packs.py "Steal an egg" --pack gameplay-icons-buttons --version 1 --out ./egg-hud
python3 scripts/remix.py ./egg-hud --part shop --text 'shop.label=Store' --out ./store.js
```

## Remix the design

For a request like “a shop in the style of Steal An Egg”, resolve the game first. Prefer a shop screen for the layout and the gameplay sheet for the cart, counters and buttons. Use each pack’s own part names. Keep the other packs for that same universe available when a user wants to add more controls.

Inspect `preview.png` for style, `pack.json` for parts and editable label keys, `tokens.json` for colors and type, and `layout.json` for individual node keys and geometry. Standalone vectors are in `art/`. Match the requested destination and adapt its information hierarchy, vocabulary, rewards and affordances. Reuse the specific pieces that fit. Keep source data pristine and edit a working copy for structural changes.

For Figma, compile editable Plugin API code. Here's a new blue equipment button from the reward panel.

```sh
python3 scripts/remix.py ./source-pack --part claim --name Equip \
  --text 'claim.label1=EQUIP!' --color 'button=#70ecff,#44afff,#307dff' --out ./equip.js
```

- Omit `--part` for the full layout. Repeat it for separate parts or choose a named group. Parts retain their relative positions. To reposition a selected part use `--place claim=40,180`. Use a node key from the layout for an individual nested item.
- Repeat `--text key=value` and `--color token=value` as needed. Supply one hex value per gradient stop. Hex substitutions apply across the selection. For an icon swap use `--art today.cash-bundle=secret-egg`. For other changes edit layout fields on the working copy and compile again.
- Inspect the target file and use the Figma tools and applicable Figma skills. Pass `--page PAGE_ID` to select the destination explicitly. Run the generated file contents as the code for `use_figma` on the destination, once. It creates a new frame next to existing work. Check for an existing result before retrying. Inspect the returned labels, screenshot and frame bounds, then refine as needed. Keep the source frame intact.
- For other destinations use the same vector assets, type, colors, dimensions and effects in the target UI system. Keep text and controls editable. The preview is for inspection only.
- Record the source game, universe ID, pack slug and version with the result so it can be reproduced. Publishing requires separate operator access.
