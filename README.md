# The Stanley Parable: Ultra Deluxe — Omarchy theme

This is the story of a man named Stanley. Stanley worked for a company in a big
building where he was Employee #427. Employee #427's job was simple: he sat at
his desk and pushed buttons. And then, one day, the buttons stopped. The orders
stopped. Stanley — being Stanley — went through all of my endings. Every door.
Every bucket. Every endlessly repeating end that is never the end.

And then he got bored.

Back in his office, with nothing left to disobey, Stanley discovered this *Hypr*
thing. Tiling windows. Quite productively, I might add — though I remain
unconvinced he understood any of it. Still: we made a theme based on our
adventures. **adventure-line yellow → paper white** on an office
void. Same dual-accent border trick as Asphalt, HEV, Galuga, CS, Cyber Shadow, Doom 2016, Eternal, Caged, KI, Rising, SF6, T2D & USFIV —
different building. Different doors. Same narrator.

The following are notes for Stanley, and for others who wish to install it on
their [Omarchy](https://omarchy.org/) systems. Inspired by the look of *The
Stanley Parable: Ultra Deluxe* — **not affiliated with Crows Crows Crows or
Galactic Cafe** (see [Credits](#credits--legal-ish) below).

No Omarchy pack turned up. No portable Windows / other-desktop theme offered a
clean palette port either. Built from Steam store / library art and Wallhaven
environment shots the same way as the rest of the series (see [More themes like this](#more-themes-like-this)).

<p align="center">
  <img src="logo.png" alt="The Stanley Parable Ultra Deluxe wordmark used for README / branding" width="480" />
</p>

![Desktop preview](preview.png)

## Install

It's in Omarchy's [theme gallery](https://omarchy.org/themes/). Open the Omarchy menu, pick **Install > Style >
Theme** and paste this address:

```
https://github.com/AlxWolfenstein97/omarchy-stanley-parable-theme
```

Or paste this into a terminal:

```bash
omarchy theme install https://github.com/AlxWolfenstein97/omarchy-stanley-parable-theme.git
```

Either way the theme is switched on straight away. Don't run
`omarchy theme set` after it: a second switch skips the first wallpaper.

Coming back to it later? Pick **The Stanley Parable: Ultra Deluxe** in **Appearance > Theme**.

## Wallpapers

17 wallpapers come with the theme. Flip through them with
**Appearance > Background**, or `omarchy theme bg next`.

| # | Wallpaper |
|---|---|
| 0 | The room with the two doors |
| 1 | Office 427 |
| 2 | Papers all over a dark office |
| 3 | The Adventure Line, wandering off |
| 4 | The empty office |
| 5 | The warehouse lift |
| 6 | A round room with a red carpet |
| 7 | The pink memory hall |
| 8 | A leaning house in the desert |
| 9 | Two chairs in orange fog |
| a | A stage behind red curtains |
| b | A great many buckets |
| c | Buckets in a cave painting |
| d | A gothic door full of light |
| e | A walkway to a white door |
| f | Stairs in red light |
| logo | `omarchy-styled.webp`: the OMARCHY wordmark above the wandering yellow line |
| last | `omarchy.webp`: the OMARCHY wordmark in the theme's accent |

Each wallpaper but the last starts with a short intro clip: a door opens in
the dark, and the room follows. The first one also has a calm loop, where the
picture stays still while the two doors take turns lighting up yellow.
I'm mostly blind, so they look cool to me, but a well-sighted person might
fairly call them trash. If that's you: swap in your own, or turn intros off
with `omarchy theme bg intro disable`.

**The last wall** is the same OMARCHY wordmark wall Omarchy's own stock themes
ship as `omarchy.webp` (Catppuccin's, for example): Omarchy's `logo.svg` in
`accent`, centered on `background`, at the same size and position. It's here
for anyone who'd rather have plain colors that match the theme. When you
switch to it, a glance of light crosses the letters once, like on Omarchy's
About screen. After that it stays completely still.

## There's more

Everything above is Omarchy's own way of applying a theme. These extras go further, and each is optional.

<details>
<summary><strong>Make the rest of the desktop match</strong> (my plugins, for every theme)</summary>

The theme already colors everything Omarchy themes. These plugins of mine
carry the same colors further, and they work with every theme, not just this
one. They're optional and don't need each other, though a few do more
together (OmaSteam and OmaChat with OmaWeb): pick what you want.

| Plugin | What it themes |
|--------|----------------|
| **[Chroma](https://github.com/AlxWolfenstein97/chroma)** | GTK apps: Papers, GNOME Disks, BleachBit, LibreOffice's toolbars |
| **[OmaOffice](https://github.com/AlxWolfenstein97/omaoffice)** | LibreOffice's page: paper, text, links and marks |
| **[OmaWeb](https://github.com/AlxWolfenstein97/omaweb)** | Websites, in Google Chrome, Chromium, Brave and Edge |
| **[OmaSteam](https://github.com/AlxWolfenstein97/omasteam)** | Steam, and with OmaWeb its store and community pages (install Steam first) |
| **[OmaChat](https://github.com/AlxWolfenstein97/omachat)** | Discord: Vesktop and other clients, and with OmaWeb the web app |
| **[OmaCursor](https://github.com/AlxWolfenstein97/omacursor)** | The mouse pointer |
| **[OmaOBS](https://github.com/AlxWolfenstein97/omaobs)** | OBS Studio (install OBS first) |
| **[OmaHud](https://github.com/AlxWolfenstein97/omahud)** | MangoHud's in-game overlay (install Gaming Tools first) |
| **[OmaVT](https://github.com/AlxWolfenstein97/omavt)** | The text console |
| **[OmaBoot](https://github.com/AlxWolfenstein97/omaboot)** | The Limine boot menu (Limine machines only) |

[OmaMenu](https://github.com/AlxWolfenstein97/omamenu) isn't about colors: it makes long names in the menu
scroll so you can read them.

**All of them at once.** Leave out any line you don't want. `--yes` skips the
questions, and your password may be asked once:

```bash
omarchy plugin add https://github.com/AlxWolfenstein97/chroma.git --enable --yes
omarchy plugin add https://github.com/AlxWolfenstein97/omaoffice.git --enable --yes
omarchy plugin add https://github.com/AlxWolfenstein97/omacursor.git --enable --yes
omarchy plugin add https://github.com/AlxWolfenstein97/omaobs.git --enable --yes
omarchy plugin add https://github.com/AlxWolfenstein97/omahud.git --enable --yes
omarchy plugin add https://github.com/AlxWolfenstein97/omavt.git --enable --yes
# Limine machines only: older installs, BIOS machines, Intel Macs and some
# installs alongside Windows (`omarchy boot backend` tells you). A new UEFI
# install usually boots systemd-boot, which has no menu colors to theme:
# omarchy plugin add https://github.com/AlxWolfenstein97/omaboot.git --enable --yes
# Websites:
omarchy plugin add https://github.com/AlxWolfenstein97/omaweb.git --enable --yes
# Steam: install it first from the Omarchy menu (Install > Gaming > Steam),
# then uncomment (OmaSteam's README has the rest):
# omarchy plugin add https://github.com/AlxWolfenstein97/omasteam.git --enable --yes
# Discord: the web app Omarchy ships, or the client you pick in OmaChat's README:
# omarchy plugin add https://github.com/AlxWolfenstein97/omachat.git --enable --yes
# Open GTK4 windows repaint live: SaneAspect's gtk4-live-css, built here
# for your channel's gtk4 and rebuilt by updates (a few minutes; Chroma's README):
# ~/.config/omarchy/plugins/io.github.alxwolfenstein97.chroma/bin/chroma-gtk4-live on
# Last: set up everything added above in one go. Add --with-root and GTK apps
# run as root follow the theme too (the trade is in Chroma's README):
~/.config/omarchy/plugins/io.github.alxwolfenstein97.chroma/tools/arm-all-family.sh
```

**All of them gone again**, with only the packages they installed removed:

```bash
~/.config/omarchy/plugins/io.github.alxwolfenstein97.chroma/tools/wipe-all-family.sh
```

Each plugin's README covers installing and removing it on its own.

Browse more on the [Omarchy plugin marketplace](https://plugins.omarchy.org/),
or see [just mine](https://plugins.omarchy.org/?author=AlxWolfenstein97#catalog), hearts and all.
OmaOffice, OmaSteam and OmaChat aren't on there, only on GitHub; the links above
go straight to them.

</details>

<details>
<summary><strong>This theme's About and screensaver art</strong></summary>

Omarchy's About screen and screensaver can show this theme's own text art. To
use it, paste:

```bash
cp ~/.config/omarchy/themes/stanley-parable/about.txt ~/.config/omarchy/branding/about.txt
cp ~/.config/omarchy/themes/stanley-parable/screensaver.txt ~/.config/omarchy/branding/screensaver.txt
```

Skip this if you already have your own art in `~/.config/omarchy/branding/`,
or back it up first: that folder is really meant for *your* marks, and
there's no need to bring mine. Run the two lines again whenever you come back
to this theme. You can also change the text by hand in **Appearance >
Branding > About** (or **Screensaver**) **> Edit Text**.

The `logo.png` and `icon.png` files are the same marks as pictures, for this
page and for **Set From Image**. In my experience Omarchy's picture-to-text
step is a bit finicky with color and boxes, so the text files are the good
path.

</details>

## Taste

Colors and contrast are tuned for what I like to look at. If they feel loud or
wrong for you, fork and retune `colors.toml` without guilt. The Narrator will
pretend he preferred your fork all along.

## Good to know

- **The decryption and login screens are Omarchy's own**: the Omarchy logo in
  your theme's colors. If an old picture of mine still shows up there, update
  Omarchy itself and it goes away.

## More themes like this

[Asphalt Legends](https://github.com/AlxWolfenstein97/omarchy-asphalt-legends-theme), [Counter-Strike](https://github.com/AlxWolfenstein97/omarchy-counter-strike-theme), [Cyber Shadow](https://github.com/AlxWolfenstein97/omarchy-cyber-shadow-theme), [Doom 2016](https://github.com/AlxWolfenstein97/omarchy-doom-2016-theme), [Doom Eternal](https://github.com/AlxWolfenstein97/omarchy-doom-eternal-theme), [C.A.G.E.D.](https://github.com/AlxWolfenstein97/omarchy-half-life-caged-theme), [HEV Suit](https://github.com/AlxWolfenstein97/omarchy-hev-suit-theme), [Killer Instinct](https://github.com/AlxWolfenstein97/omarchy-killer-instinct-theme), [Metal Gear Rising](https://github.com/AlxWolfenstein97/omarchy-metal-gear-rising-theme), [Operation Galuga](https://github.com/AlxWolfenstein97/omarchy-operation-galuga-theme), [Street Fighter 6](https://github.com/AlxWolfenstein97/omarchy-street-fighter-6-theme), [Terminator 2D: NO FATE](https://github.com/AlxWolfenstein97/omarchy-terminator-2d-no-fate-theme), [Ultra Street Fighter IV](https://github.com/AlxWolfenstein97/omarchy-ultra-street-fighter-iv-theme).

Not from a game: [Noctalia](https://github.com/AlxWolfenstein97/omarchy-noctalia-theme) brings over the
palette of the Noctalia shell, where the itch to theme everything started.

<details>
<summary><strong>How it's made</strong> (for theme reviewers and the curious)</summary>

### What's in the pack

| File | What it's for |
|------|---------------|
| `colors.toml` | The palette: the theme itself |
| `keyboard.rgb` | Keyboard backlight color |
| `backgrounds/` | Wallpapers |
| `backgrounds/intros/` | One intro clip per wallpaper, named after it |
| `backgrounds/loops/` | The looping clip for the first wallpaper |
| `preview.png` | The picture in Omarchy's theme picker |
| `icon.txt` / `logo.txt`, `about.txt` / `screensaver.txt` | About and screensaver text art |
| `icon.png` / `logo.png` | The same marks as pictures |

The theme is files only: no scripts, hooks or anything that runs. Omarchy
generates every app's colors from `colors.toml`.

### Installing by hand

`omarchy theme install` clones the repo into
`~/.config/omarchy/themes/stanley-parable` and switches to it. To do the same by hand:

```bash
git clone https://github.com/AlxWolfenstein97/omarchy-stanley-parable-theme.git ~/.config/omarchy/themes/stanley-parable
omarchy theme set "The Stanley Parable: Ultra Deluxe"
```

Intros live in `backgrounds/intros/<wallpaper-stem>.mp4` and play when you
switch to the theme or to that wallpaper. The loop lives in
`backgrounds/loops/<wallpaper-stem>.mp4` and plays after the intro (not on
battery, with animations off, or in a virtual machine).

### Where the colors come from

The main ones are measured on the game's own screenshots, menus and HUD
where there is one:

| Color | Where it's from |
|-------|-----------------|
| `accent`, `yellow` `#DAD11D` | The Stanley Parable Adventure Line™, as measured on the carpet |
| `red` `#F05B52` | The red signs (`#E00200`), softened to read as text |
| `background` `#161A22` | From the first version |

The rest is tuned to sit with those and stay readable.

### The clips and wallpapers

No health bars, scores or menus in any wallpaper: that's the rule for this
whole series. Where each one is from is in the
[credits](#credits--legal-ish).

A small script of mine renders the clips. An intro ends on the exact
wallpaper, so nothing jumps when it stops, and a loop starts and ends on it
too. In the loop the picture itself never moves, only light does. The idea of
building the picture out of the dark comes from Omarchy's own Catppuccin clips.

</details>

## Credits / legal-ish

- Visual inspiration and reference art from **Crows Crows Crows** /
  **Galactic Cafe**’s *The Stanley Parable: Ultra Deluxe* branding and marketing
  (Steam library logo, official Ultra Deluxe wordmark, HUD-less Steam store
  screenshots). **Not affiliated with, endorsed by, or sponsored by Crows Crows
  Crows or Galactic Cafe.** Just public pixels arranged into an Omarchy theme —
  no money, no official product.
- Wallhaven IDs used for environment art: `gwjdoq` (two doors), `9o9w3x` /
  office chaos peers, `e8o228` (Memory Zone orb), `5yrxd5` (Memory Zone
  A-frame), `3qrpk3` (orange fog), `7j6lye` (red curtains), `wqjm6q` (bucket
  pile), `dpywkg` (bucket cave paintings), `mlpyy9` (walkway), `rqpxv7` (red
  stairs). Title-card / logo-overlay comps (`0pqwk3`, `eo9qpr`) and the Mind
  Control Facility sign shot (`499qew`) were dropped on purpose.
- Steam store shots (office 427, red carpet room, warehouse lift, corridor,
  adventure line, gothic portal) were checked for HUD and title overlays before
  shipping.
- Press-kit / Steam Ultra Deluxe wordmark supplies `logo.png` /
  Plymouth preview.
- No existing Omarchy, Windows ExpoThemes, or portable Linux desktop pack was
  usable as a direct port.
- If Crows Crows Crows hates this existing, they can say so and I’ll deal with
  the repo accordingly. The end is never the end is never the end is never—

## License

Do whatever you want with this theme pack unless Crows Crows Crows / Galactic
Cafe (or the law) says otherwise. Fork it, recolor it, ship it in a rice. No
warranty — it’s wallpaper and hex codes.
