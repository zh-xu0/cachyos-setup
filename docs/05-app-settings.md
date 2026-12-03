# 05 — App settings

Small per-app tweaks that do not deserve their own chapter. Mostly GUI
toggles, one line each, no commands.

Format for adding an app: one `##` heading, then one bullet per setting.

## Firefox

`about:config` → search each key → set:

```
widget.gtk.global-menu.enabled          true
widget.gtk.global-menu.wayland.enabled  true
```

Global menu in the KDE Plasma panel; both keys are needed on Wayland.

## Dolphin

- **Settings → Configure Dolphin… → View → Remember display style for each
  folder** (checked)

Each folder keeps its own view mode instead of one global layout.


## Theming

Repositories for the Catppuccin theme. Use Catppuccin Macchiato (Pink) if possible

### Firefox: https://github.com/catppuccin/firefox

### Konsole: https://github.com/catppuccin/konsole

Download this file: https://github.com/catppuccin/konsole/blob/main/themes/catppuccin-macchiato.colorscheme
1. Copy the flavor of your choice from [`themes/`](./themes/) to your user konsole directory (usually `~/.local/share/konsole/`).
2. Reload Konsole.
3. Navigate to **Settings** > **Manage Profiles**, then click **New**.
4. Check **Default Profile**.
5. Open the **Appearence** tab and select your flavor.
6. Click **Apply**, then **OK**.

Background color transparency: 10% 

### KDE: https://github.com/catppuccin/kde

1. `git clone --depth=1 https://github.com/catppuccin/kde catppuccin-kde && cd catppuccin-kde`
2. Run the install script using `./install.sh` and follow the instructions.

## Arch-Update

```bash
systemctl --user edit --full arch-update.timer
```
and paste

```
[Unit]
Description=Run arch-update auto check

[Timer]
OnCalendar=Tue,Thu,Sat *-*-* 18:00:00
Persistent=true

[Install]
WantedBy=timers.targe
```

This sets the Arch-update timer to rigger at 18:00 on every Saturday and Wednesday

## Claude Code

Installed from the repos (`claude-code`, see packages). Needs `uv` for
`uvx`-based MCP servers and `github-cli` for the GitHub token.

```bash
sudo pacman -S claude-code uv github-cli
claude          # first run: log in with the Claude account
```

### Settings

`~/.claude/settings.json` (user-wide):

```json
{
  "model": "opus",
  "theme": "dark-ansi",
  "attribution": {
    "commit": "",
    "pr": "",
    "sessionUrl": false
  }
}
```

- `attribution` empty → no "Co-Authored-By: Claude" lines in commits/PRs.
- Personal instructions for every project go in `~/.claude/CLAUDE.md`.

### MCP servers

Added with `--scope user` so they work in every project. Stored in
`~/.claude.json`. Check with `claude mcp list` or `/mcp` inside a session.

**MarkItDown** — converts PDFs, Office files, HTML etc. to Markdown:

```bash
claude mcp add --scope user markitdown -- uvx markitdown-mcp
```

**GitHub** — GitHub's remote MCP server (issues, PRs, code search):

```bash
gh auth login     # once, if not logged in yet
claude mcp add --scope user --transport http github \
  https://api.githubcopilot.com/mcp \
  -H "Authorization: Bearer $(gh auth token)"
```

- `$(gh auth token)` pastes the gh login token into the header. Instead
  you can use a fine-grained Personal Access Token from
  **GitHub → Settings → Developer settings**.
- The token is saved in plain text in `~/.claude.json`: never commit or
  share that file.
- Token expired or revoked → `claude mcp remove --scope user github`, then
  run the add command again.
