# LoRA Deck

A new **Lora** tab for Stable Diffusion WebUI: a fast LoRA browser for txt2img and img2img.

- Cards in three shapes, in any size
- Your LoRA folders as tabs
- One click adds a LoRA with its activation text, and asks when there are choices (outfits, poses...)
- Weights to change on the card
- Previews that show whole, and that you can move, zoom and rotate
- LoRAs suggested from the prompt
- Tools to edit cards, pick previews and read metadata

The old tab is still there: **⋯ > Classic Lora tab**.

## Install

1. In the WebUI, open **Extensions > Install from URL**.
2. Paste `https://github.com/ArcoFrio/sd-lora-deck` and press **Install**.
3. Go to **Extensions > Installed** and press **Apply and restart UI**.

To update: **Extensions > Installed > Check for updates**.

**Works with** Forge Neo (tested), and Forge and AUTOMATIC1111 1.10 (not tested yet: please open an issue if something is wrong). It needs
a browser from 2024 or newer.

## Use

| To | Do |
|---|---|
| Add a LoRA | Click its card. With choices, click one or press 1 to 9. 0 adds none of them |
| Change its weight | Hover over the card and use − / + (Shift for bigger steps), or the mouse wheel in **In the prompt** |
| Take it out | ✕ on the card |
| See details | ⓘ, or `i` on a focused card. ← / → go to the next card |
| Search | Press `/`. It searches names, folders, activation text, notes, trigger words and training tags |
| Change the card size | The slider, or Ctrl + mouse wheel |
| Open the menu | Right-click a card: copy, edit, favourite, Show in Explorer, Delete |

- **Folders**: the top row shows the folders in `models/Lora`. Deeper folders show below. **Loose files** are LoRAs without a folder.
- **Favourites** (★) and **Recent** (the last 40 added) filter the cards.
- **Delete** moves the LoRA and its own files to the Recycle Bin (`cache/deleted` on macOS and Linux). It asks first.
- Delete and Show in Explorer only work on the computer the WebUI runs on.
- Your choices are kept in the browser.

### Model labels

Each card shows the model it is made for (Illustrious, Pony, SDXL, Anima, Flux...). LoRA Deck reads it from the Civitai info, the card's
"sd version", the metadata or the weights, in that order.

On Forge Neo, the UI Preset opens the folder with its name. If there is no such folder, **Made for <preset>** shows only the LoRAs for
that preset, and the ones with an unknown model.

### Suggestions from the prompt

LoRAs whose name or trigger words are in the prompt show above the preview (💡). Click one to add it. Ctrl+click shows its details. ✕
hides it until the page reloads. Turn this off in **⋯**.

### Ensemble

With the Ensemble extension, each character has a **Character LoRA** row. It shows LoRAs from folders named `Characters`. Click one to fill in
the character's rows from its card. Your own tags stay. **All characters** shows every one, with a search.

## Previews

- **Edit preview**: drag to move, mouse wheel to zoom, Shift + mouse wheel to turn. The picture file isn't changed.
- **Picture**: pick a picture you made with this LoRA, upload one (a video or GIF works too), or take the one in the gallery.
- **Save preview** saves it as `<name>.preview.png` next to the LoRA. The old preview is kept in `cache/preview-backups`.
- **Animated previews** (in **⋯**): videos and GIFs play wherever a LoRA's picture shows. When Civitai shows a video first for a LoRA,
  LoRA Deck downloads it (about 1 MB) and keeps the still picture too. A preview you picked is never replaced.
- **Gens as previews** (in **⋯**): a LoRA without a preview shows the first picture made with it. Pictures are found in the WebUI's output
  folders.

## Edit card and Metadata

- **Edit card**: description, activation text, weight, model, negative text and notes. Click a training tag to add or remove it.
  **Random prompt** makes a prompt from the training tags.
- **Metadata**: base model, network, steps, images, tags and every other field in the file.

## Organize tags

Off by default. When it is on, a click puts each kind of tag on its own line:

| Line | Holds |
|---|---|
| 1 | LoRA tags (`<lora:...>`) |
| 2 | Trigger words, style, quality and rating (`sketch`, `masterpiece`) |
| 3 | People (`1girl`, `solo`, `2boys`) |
| 4 | Face, hair and headwear (`blue eyes`, `twintails`, `beret`) |
| 5 | Body (`wide hips`, `cleavage`, `tail`) |
| 6 | Outfit (`white shirt`, `pleated skirt`, `choker`) |
| 7 | Pose, action, objects and expression (`sitting`, `holding sword`, `smile`) |
| 8 | Background (`beach`, `cherry blossoms`) |
| 9 | Camera (`cowboy shot`, `from above`) |

- It knows Danbooru's and e621's tags. A new tag is placed by its last word.
- A LoRA's own trigger words on the first line of its card go to line 2.
- With [tagcomplete](https://github.com/DominikDoom/a1111-sd-webui-tagcomplete) installed, it finds trigger words better.
- No tag is added twice. Taking a LoRA out keeps the tags another LoRA still uses.

## Activation text format

In a card's activation text, `||` separates choices on one line. The other lines are always added:

```
alice,
1girl,
blue eyes, blonde hair, long hair,
alicedress, blue dress, white apron || aliceswim, striped swimsuit || alicepajamas, pink pajamas,
```

This card asks for one of three outfits. On a single line, tags before the first choice are always added:
`paper hat, red || blue || green` adds `paper hat` and one colour.

## Files

- `scripts/lora_deck.py`: the data the tab reads.
  - `/lora-deck/v1/list`: every LoRA with its card, Civitai info, training tags, folder and preview. Add `?refresh=1`
    to rescan first.
  - `/lora-deck/v1/item`: one LoRA, read again after its card is edited.
  - `/lora-deck/v1/thumb`: previews shrunk to WebP. They're kept in `cache/thumbs` and made again when missing. Videos and
    GIFs become animated WebP (the first 6 seconds).
  - `/lora-deck/v1/moving`: downloads the animated previews from Civitai.
  - `/lora-deck/v1/card`, `/framing`, `/preview`: read and save a card, how its preview sits, a new preview.
  - `/lora-deck/v1/gens`, `/gen-thumb`, `/firsts`: the pictures made with a LoRA, a smaller copy of one, and the first
    one for each LoRA without a preview.
  - `/lora-deck/v1/metadata`: its training metadata. `/lora-deck/v1/reveal`: Show in Explorer. `/lora-deck/v1/delete`:
    a LoRA and its own files to the Recycle Bin.
- `javascript/lora_deck.js`: the tab.
- `javascript/lora_deck_tags.js`: which line a booru tag belongs on, for Organize tags.
- `data/tagmap.json`: its table of known tags and learned last words, served at `/lora-deck/v1/tagmap`. Rebuild it
  from a newer taxonomy snapshot with `node tools/build_tagmap.js <tags.csv> --check` (`--check` measures it).
- `style.css`: its looks. The colours come from the WebUI's theme, so it follows light and dark mode.

It writes only a LoRA's card (`<name>.json`) and its preview, when you save in the details, and deletes a LoRA only
when you confirm it (to the Recycle Bin). The output folders are only read.

## Credits

Organize tags' table of known tags (`data/tagmap.json`) is derived from the
[Danbooru Tag Taxonomy](https://huggingface.co/datasets/Mexes/danbooru-tag-taxonomy) by Mexes, licensed
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Changes: its slots are mapped onto Organize tags' nine lines,
only the tags the rules can't place (or clearly misplace) are kept, and the last-word table is derived from it.

## License

MIT, see [LICENSE](LICENSE).
