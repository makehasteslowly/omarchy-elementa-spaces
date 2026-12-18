# Elementa Spaces

**Your workspaces as the five elements, for the Omarchy bar.**

*Elementa*, Latin for "the elements". Each workspace on your bar becomes an element (fire, water, earth, air, aether, or their counterparts in three other traditions), drawn in its own color. Hover one to see its windows live; when an app on another workspace wants your attention, its element breathes until you look.

![Hover a workspace to see its windows live; when a window gets a message, its element breathes on the bar and its card flashes in the preview](docs/demo.gif)

```bash
omarchy plugin add https://github.com/makehasteslowly/omarchy-elementa-spaces.git --enable
```

---

## Four traditions, each in a Light and a Bold

Right-click any element on the bar and pick a tradition, then **Soft** (Light), **Bold** or **Theme**. The choice changes more than the symbols: the preview card, the menu, the type and the motion follow it.

![The preview card in each tradition: Light above, Bold below](preview.png)

| | Symbols | Light (Soft) | Bold |
|---|---|---|---|
| **Elemental** · Art Deco esoterica | 󰈸 󰖌 󰌪 󰖝 󰫢 Fire, Water, Earth, Air, Aether | *Folio*: an aged page from Manly P. Hall's *The Secret Teachings of All Ages* (1928), gold leaf, muted jewel colors, a faint gold sunburst | *Lapis*: midnight lapis lazuli with gold leaf and vivid jewel colors |
| **Alchemical** | 🜂 🜄 🜃 🜁 ✧ Fire, Water, Earth, Air, Aether | *Parchment*: sepia vellum, iron-gall ink, faded marginalia colors | *Luminescence*: void black, the five colors as light |
| **Japanese Godai** 五大 | 地 水 火 風 空 Earth, Water, Fire, Wind, Void | *Ink wash*: rice paper, faded watercolor, soft grays | *Yakisugi* (焼杉): charred cedar with a silver grain, ash-white type, one vermilion accent |
| **Chinese Wu Xing** 五行 | 木 火 土 金 水 Wood, Fire, Earth, Metal, Water | *Xuan paper*: the scholar's rice paper, ink-black type, sober ink colors, a red seal | *Black lacquer*: ash-ivory type on black lacquer, the same red seal |

Every card is framed the same quiet way: a hairline edge on continuous corners, the curve easing out of the straight edge as on Apple's devices. Each tradition's character comes from its ground, palette, type and corner size.

Each tradition also has its own type and motion: Elemental a modern sans with a little bounce, Alchemical serif type and strictly linear motion, Godai Mincho brush-stroke kanji and no transitions at all (color appears only where something is active), Wu Xing a scholar's discipline: Song-style serif kanji, nearly square corners and calm, deliberate motion. **Theme** keeps a tradition's shapes and takes the colors from your Omarchy theme. Colors are checked against your bar and darkened or lightened when they would not stand out.

![The menu in each tradition, Light and Bold](docs/menus.png)

---

## On the bar

| Mark | Meaning |
|---|---|
| A short bar under the element | The workspace you are on |
| A dot | A workspace with windows |
| Nothing | An empty workspace |

When you switch, the dot grows into the bar, in the tradition's own motion.

![The bar in each tradition, Light and Bold](docs/bar.png)

- **Click** an element to go to that workspace. Click the one you are on to change its layout (tiled, scrolling, floating).
- **Scroll** over the elements to step through your workspaces.
- **Right-click** for the menu: tradition, colors, preview size and alert blink.
- **Hover** for the preview.

## The preview

Hover an element and a card opens with live thumbnails of that workspace's windows and their titles. A short line on the card's top edge points to the element it belongs to. Each window shows its app's icon and title. Click a window to go straight to it, middle-click it to close it (politely, like Super+W), or hover a window card and click any element in the top pill to send it to that workspace (silently, so you can sort several windows in a row; **Shift+click** to follow it there). Click an empty workspace's card to go there. Choose **S**, **M**, **L** or **XL** (a share of your screen's width: 17, 22, 28 or 34%, so they suit any resolution), or turn the preview **Off** (the element then shows a plain tooltip). **Windows** sets how many it shows: **Auto** fits as many as your screen allows at that size (up to 9: smaller previews show more windows), or pick 2, 4, 6 or 9; the rest are counted as "+N more".

## Alert blink

When an app on another workspace asks for attention, that workspace's element breathes on the bar until you visit it, and in the preview the windows that asked move to the front and pulse in the element's color, all in the same rhythm. Pick **Slow**, **Steady** or **Fast**, or **Off**.

![Two windows on one workspace want attention: both cards pulse together, in time with the element on the bar](docs/alerts.gif)

It notices:

- desktop notifications (matched to the app's window),
- windows that mark themselves urgent,
- browser tabs and web apps whose title shows unread messages, such as `(3) Messenger` or "… messaged you", including tabs in the background.

When several windows could have sent a notification (terminals, for instance, share one process), Elementa does not guess: a window whose title matches the notification wins; otherwise, if one of them is on the workspace you are on, it assumes the notification came from there and blinks nothing elsewhere.

---

## Settings

Everything is in the right-click menu. The same keys can be set from a terminal:

| Key | Values | Default |
|---|---|---|
| `style` | `elements` · `alchemy` · `godai` · `wuxing` | `elements` |
| `colorMode` | `elemental` (Soft) · `bold` · `theme` | `elemental` |
| `previewSize` | `off` · `small` · `medium` · `large` · `xlarge` | `medium` |
| `previewCount` | `auto` (as many as fit, up to 9) · `2` · `4` · `6` · `9` | `auto` |
| `notificationSpeed` | `off` · `slow` · `medium` (Steady) · `fast` | `fast` |

```bash
omarchy bar set makehasteslowly.elementa style godai
omarchy bar move makehasteslowly.elementa --section left   # next to the launcher
```

On first use, with no tradition chosen yet, the menu opens once so you can pick one. Nothing is saved until you choose.

---

## Element maps

Workspaces 6–10 repeat the same five elements.

**Elemental**

| Workspace | Element | Symbol | Codepoint | Color |
|:---:|---|:---:|:---:|---|
| 1 | Fire | 󰈸 | `U+F0238` | `#FF6B35` |
| 2 | Water | 󰖌 | `U+F058C` | `#38BDF8` |
| 3 | Earth | 󰌪 | `U+F032A` | `#4ADE80` |
| 4 | Air | 󰖝 | `U+F059D` | `#67E8F9` |
| 5 | Aether | 󰫢 | `U+F0AE2` | `#C084FC` |

**Alchemical**: drawn, not taken from a font, so all five share one exact size.

| Workspace | Element | Symbol | Geometry |
|:---:|---|:---:|---|
| 1 | Fire | 🜂 | Triangle pointing up |
| 2 | Water | 🜄 | Triangle pointing down |
| 3 | Earth | 🜃 | Downward triangle, crossed |
| 4 | Air | 🜁 | Upward triangle, crossed |
| 5 | Aether | ✧ | Four-point star |

**Japanese Godai** 五大

| Workspace | Element | Kanji | Reading |
|:---:|---|:---:|---|
| 1 | Earth | 地 | *Chi* |
| 2 | Water | 水 | *Sui* |
| 3 | Fire | 火 | *Ka* |
| 4 | Wind | 風 | *Fū* |
| 5 | Void | 空 | *Kū* |

**Chinese Wu Xing** 五行

| Workspace | Element | Hanzi | Pinyin |
|:---:|---|:---:|---|
| 1 | Wood | 木 | *Mù* |
| 2 | Fire | 火 | *Huǒ* |
| 3 | Earth | 土 | *Tǔ* |
| 4 | Metal | 金 | *Jīn* |
| 5 | Water | 水 | *Shuǐ* |

---

## Works alongside Omarchy

Elementa Spaces uses its own plugin ID and its own shell command name (`makehasteslowly.elementa`), so it never collides with Omarchy's built-in workspaces widget, even if both are on a bar. It follows Omarchy's per-monitor workspace blocks and the workspace layout that Omarchy's layout toggle sets.

```bash
omarchy-shell makehasteslowly.elementa refresh   # re-read layouts and workspace blocks
```

## Privacy

Everything happens on your machine. Elementa Spaces makes no network requests. To know which workspace to blink, it reads window titles from Hyprland and the app names in Omarchy's local notification list (`~/.local/state/omarchy/notifications/live.json`); neither leaves your computer or is written anywhere.

## Dependencies

Omarchy (its shell and Hyprland), a Nerd Font and Noto Sans / Noto Serif with their CJK variants, all included with Omarchy. Nothing else to install.

## Moving from Elemental Workspace Indicator

Before version 2.0 this plugin was called **Elemental Workspace Indicator** (ID `elemental-workspace-indicator`). If you installed that, replace it once:

```bash
omarchy plugin remove elemental-workspace-indicator
omarchy plugin add https://github.com/makehasteslowly/omarchy-elementa-spaces.git --enable
```

## Tests

`node tests/elementa.mjs` runs the widget's own functions, lifted from `Workspaces.qml`: which window a notification blinks, unread-badge titles, the order of each tradition's elements, 3:1 contrast for every skin color on light, dark and mid-gray bars, every setting's options, and the translations.

## Uninstall

```bash
omarchy plugin remove makehasteslowly.elementa
```

## License

[MIT](LICENSE)
