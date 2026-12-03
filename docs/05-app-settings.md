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

## GitHub CLI and SSH

### gh login

```bash
gh auth login
```

Answer the prompts:

1. **Where do you use GitHub?** → `GitHub.com`
2. **Preferred protocol for Git operations?** → `SSH`
3. **Upload your SSH public key?** → pick the key from the SSH step below
   (or `Skip` and add it later with `gh ssh-key add`)
4. **How would you like to authenticate?** → `Login with a web browser`,
   copy the one-time code, paste it in the browser.

Check with `gh auth status`.

### SSH key

Do this before `gh auth login` so the key can be uploaded in step 3.

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"   # Enter = default path
gh ssh-key add ~/.ssh/id_ed25519.pub --title "CachyOS"
ssh -T git@github.com                               # type "yes" the first time
```

- `ssh-keygen` makes the key pair: `~/.ssh/id_ed25519` (private, never
  share) and `~/.ssh/id_ed25519.pub` (public, goes to GitHub).
- A passphrase is optional; with one, git asks for it on every push.
- Without gh: copy the output of `cat ~/.ssh/id_ed25519.pub` into
  **GitHub → Settings → SSH and GPG keys → New SSH key**.
- Success message: `Hi <username>! You've successfully authenticated…`

Clone with SSH URLs (`git@github.com:USER/REPO.git`). Switch an existing
HTTPS clone:

```bash
git remote set-url origin git@github.com:USER/REPO.git
```

Git identity for commits (once):

```bash
git config --global user.name  "Your Name"
git config --global user.email "your_email@example.com"
```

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
