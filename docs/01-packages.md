# 01 — Packages and apps

The commands below use CachyOS package names. `--needed` makes re-running them
safe: packages that are already installed are skipped.

## First, update

```bash
sudo pacman -Syu
```

## Official repository packages

Apps I install on every machine. Everything here is in the official CachyOS
repositories, so it is one command:

```bash
sudo pacman -S --needed \
  micro \
  chromium \
  discord \
  localsend \
  etcher-bin \
  prismlauncher \
  jdk8-openjdk \
  jdk17-openjdk \
  jdk21-openjdk \
  jdk25-openjdk \
  appmenu-gtk-module \
  libdbusmenu-glib \
  easyeffects \
  lsp-plugins-lv2 \
  zam-plugins \
  calf \
  mda.lv2 \
  obs-studio-browser \
  claude-code \
  claude-desktop
```

| Package | Category | What it's for |
| --- | --- | --- |
| `micro` | Editor | Terminal text editor, used for every config edit in these notes |
| `chromium` | Browser | Chromium web browser |
| `discord` | Chat | Discord desktop client |
| `localsend` | Sharing | AirDrop-style file sharing to phones and other PCs on the LAN |
| `etcher-bin` | Utility | balenaEtcher, for flashing ISOs to USB drives |
| `prismlauncher` | Games | Minecraft launcher with multiple instances and mod support |
| `jdk8-openjdk` | Java | Java 8, for old Minecraft versions and legacy apps |
| `jdk17-openjdk` | Java | Java 17 (LTS), for Minecraft 1.17–1.20.4 |
| `jdk21-openjdk` | Java | Java 21 (LTS), for Minecraft 1.20.5+ |
| `jdk25-openjdk` | Java | Java 25 (LTS), newest JDK and my default |
| `appmenu-gtk-module` | KDE integration | Puts GTK apps' menus in the KDE global menu |
| `libdbusmenu-glib` | KDE integration | D-Bus menu library the global menu needs |
| `easyeffects` | Audio | System-wide audio effects for PipeWire (setup in [04-audio.md](04-audio.md)) |
| `lsp-plugins-lv2` | Audio | LSP plugins (EQ, compressor, limiter) for EasyEffects |
| `zam-plugins` | Audio | ZAM plugins for EasyEffects |
| `calf` | Audio | Calf plugins for EasyEffects |
| `mda.lv2` | Audio | MDA plugins for EasyEffects |
| `obs-studio-browser` | Recording | OBS Studio, CachyOS build with the browser source |
| `claude-desktop`                     | AI          | Claude desktop app                                                  |
| `claude-code`                                                       | AI            | Claude code for CLI or VS Code connection                                                                            |

**Adding an app:** add one line to the command (`  <package> \`, keep the
trailing `\` on every line except the last), then copy any table row, paste
it in the same position, and change the three cells. Each row needs exactly
four `|`. Columns don't need to line up.

> **Source:** The audio and OBS package recommendations come from the CachyOS
> Wiki, [General system tweaks — Audio and software enhancements](https://wiki.cachyos.org/configuration/general_system_tweaks/#audio-and-software-enhancements).

Package name gotchas:

- `mda.lv2` has a dot, not a dash.
- `etcher-bin` and `appmenu-gtk-module` are in the CachyOS repositories. On
  vanilla Arch they may be AUR packages.
- `obs-studio-browser` is CachyOS-only. On vanilla Arch use `obs-studio`.
- If `jdk25-openjdk` is not available on an older snapshot, drop it or use the
  newest JDK the repositories offer.

### Pick the default Java

```bash
# See what is installed and which one is the default
archlinux-java status

# Optional: pick a default
sudo archlinux-java set java-25-openjdk
```

## LaTeX (TeX Live + TeXstudio)

What I need LaTeX for is the Mahidol University thesis template
(`mahidol_thesis.cls`), compiled with **XeLaTeX** and **BibTeX** (`natbib`,
`abbrvnat`). These TeX Live groups are enough for it (about 570 MB, not the
3 GB of the full `texlive-meta`):

```bash
sudo pacman -S --needed \
  texlive-basic \
  texlive-latex \
  texlive-latexrecommended \
  texlive-latexextra \
  texlive-xetex \
  texlive-fontsrecommended \
  texlive-pictures \
  texlive-plaingeneric \
  texlive-binextra \
  texstudio \
  hunspell-en_us \
  poppler
```

| Package | What it's for |
| --- | --- |
| `texlive-basic` | TeX Live core and BibTeX |
| `texlive-latex` | LaTeX base classes (`book`) and `abbrvnat.bst` |
| `texlive-latexrecommended` | `fontspec`, `caption`, `xcolor`, `hyperref`, `polyglossia`, and other standard packages |
| `texlive-latexextra` | Template packages: `tocloft`, `titlesec`, `sectsty`, `fancyhdr`, `lastpage`, `pbox`, `lipsum`, and more |
| `texlive-xetex` | The `xelatex` engine and `ucharclasses` (automatic Thai/Latin font switching) |
| `texlive-fontsrecommended` | Latin Modern and other standard TeX fonts (math and `\texttt`) |
| `texlive-pictures` | TikZ/PGF, used for diagrams |
| `texlive-plaingeneric` | Generic helper macros other packages load |
| `texlive-binextra` | `latexmk` |
| `texstudio` | LaTeX editor with PDF preview |
| `hunspell-en_us` | US English dictionary for TeXstudio's spell checker |
| `poppler` | `pdftocairo`, used by the template's `table_exports/build.sh` to make SVG/PNG tables |

The template also needs **Times New Roman**, which comes from `ttf-ms-fonts`
in the [AUR packages](#aur-packages) below. The Thai font (TH Sarabun) ships
with the template in its `Font/` folder, so nothing to install for Thai.

Notes:

- Want everything instead? `sudo pacman -S --needed texlive-meta` installs
  all of TeX Live (about 3 GB). Language packs (`texlive-lang*`) are never
  included and aren't needed for the template.
- Don't use `tlmgr` to install packages: TeX Live is managed by pacman here.
  If a `.sty` is missing, find its group with `pacman -F <file>.sty` (run
  `sudo pacman -Fy` once first).

### TeXstudio settings

In **Options → Configure TeXstudio**:

- **Build → Default Compiler:** XeLaTeX. (The template's
  `%!TEX TS-program = xelatex` line also tells TeXstudio this.)
- **Build → Default Bibliography Tool:** BibTeX (the template uses `natbib`,
  not `biblatex`).
- **Language Checking → Default Language:** `en_US` (needs `hunspell-en_us`).

### Quick test

From the template folder, a full build (XeLaTeX + BibTeX + reruns):

```bash
latexmk -xelatex main.tex
```

## ASUS ROG / TUF tools (ASUS-only)

```bash
sudo pacman -S --needed asusctl rog-control-center
```

Useful commands:

```bash
sudo systemctl disable --now power-profiles-daemon.service
sudo systemctl mask power-profiles-daemon.service
```

`asusd` is D-Bus activated; it starts on demand when `asusctl` or
`rog-control-center` needs it. Check it with `systemctl status asusd`.
Fan curves, keyboard RGB, battery charge limit, and other ASUS features are in
`rog-control-center`.

## Third-party repositories

### ArtCraft (`artcraft-launcher`, `pdfcraft`)

ArtCraft has its own signed pacman repository (x86_64 and aarch64). The
commands add its signing key, add its repository config, and install the apps.

> **Source:** The install commands come from ArtCraft's
> [Linux install page](https://getartcraft.com/linux).

```bash
# Import the ArtCraft signing key and trust it locally
# (fingerprint 2B76741B414AAD6CD33E631213A005C0B9D7C3ED)
sudo pacman-key --init
curl -fsSL https://getartcraft.com/keys/artcraft.asc -o /tmp/artcraft.asc
sudo pacman-key --add /tmp/artcraft.asc
sudo pacman-key --lsign-key 2B76741B414AAD6CD33E631213A005C0B9D7C3ED

# Download the repository configuration
sudo curl -fsSL https://getartcraft.com/arch/artcraft.conf -o /etc/pacman.d/artcraft.conf

# Enable it in pacman.conf (safe to run more than once)
if ! grep -Fxq 'Include = /etc/pacman.d/artcraft.conf' /etc/pacman.conf; then
  echo 'Include = /etc/pacman.d/artcraft.conf' | sudo tee -a /etc/pacman.conf
fi

# Sync repositories and install; pacman now verifies the signed database
sudo pacman -Syu --needed artcraft-launcher pdfcraft
```

> Before running `--lsign-key`, check that the fingerprint shown by
> `pacman-key --add` matches the one above. Trusting a key lets that repository
> ship any package to this machine.

## AUR packages

Run these as my normal user — never with `sudo`.

```bash
paru -S --needed polychromatic ttf-ms-fonts ttf-wps-fonts visual-studio-code-bin
```

| Package | Why |
| --- | --- |
| `polychromatic` | Razer mouse/keyboard configuration GUI |
| `ttf-ms-fonts` | Microsoft core fonts (Times New Roman, Arial, …); **required** by the LaTeX thesis template |
| `ttf-wps-fonts` | Font set used by WPS/OnlyOffice documents |
| `visual-studio-code-bin` | Microsoft build of VS Code |

## tldr

```bash
tldr --update
```

```bash
pacman -Ss <package>
paru -Ss <package>
```
