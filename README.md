# CachyOS Setup Notes

My personal, copy-pasteable notes for setting up CachyOS the way I like it.
This is a guide for future machines, not an installer: read a section, run the
commands, and adapt package names to the machine.

**Tested on:** CachyOS rolling + KDE Plasma. Hardware-specific sections (for
example ASUS) are marked and can be skipped on other machines.
Commands assume an Arch-based system (`pacman`, `paru`) and CachyOS package
names. On vanilla Arch, a few packages may live in the AUR instead.

## Placeholders

- `<YOUR-USERNAME>` — my login name (`id -un`)
- `<YOUR-UUID>` — UUID of the data partition (`lsblk -f`)

No real UUIDs, API keys, tokens, hostnames, or account details belong in this
repo. Keep anything machine-specific outside git.

## How to use

Work through the chapters in [`docs/`](docs/) in numerical order. Each file
is self-contained: a short intro saying what it does, then the commands. Skip
any section marked hardware-specific if it doesn't apply.

Reboot and log back in when done so mounts, zram, and environment changes
take effect.

## Ground rules

- **Back up system files before editing.** A quick `sudo cp -a file file.bak`
  has saved me more than once.
- **Never put secrets in this repo.** API keys, tokens, SSH keys, real UUIDs,
  and machine serial numbers stay out.
- **`paru` is never run with `sudo`.** Official packages use `sudo pacman`;
  AUR packages are built as my user.
- **Edit with `micro`.** If an old snippet says `nano`, `vim`, or `vi`, use
  `micro` instead.
- These are preferences, not universal best practices. If a future kernel or
  desktop changes behavior, verify the result instead of trusting the note.

## Sources

Parts of these notes are adapted from the CachyOS Wiki:

- [Automount with fstab — systemd mount files](https://wiki.cachyos.org/configuration/automount_with_fstab/#safer-and-beginner-friendly-method-mounting-drives-with-systemd-mount-files) — storage chapter.
- [Gaming — Increase maximum shader cache size](https://wiki.cachyos.org/configuration/gaming/#increase-maximum-shader-cache-size) — performance chapter.
- [General system tweaks — ADIOS I/O scheduler](https://wiki.cachyos.org/configuration/general_system_tweaks/#adios-io-scheduler) — performance chapter.
- [General system tweaks — Audio and software enhancements](https://wiki.cachyos.org/configuration/general_system_tweaks/#audio-and-software-enhancements) — packages and audio chapters.

At the time of writing (2026-11-23), the CachyOS Wiki pages and the
`CachyOS/wiki` repository show no explicit content license. These links are
attribution only; the original authors retain whatever rights they have in the
source material.

## License

MIT — see [LICENSE](LICENSE).

The MIT license covers my original writing only. Adapted sections listed under
Sources are not relicensed beyond what their original terms allow. Third-party
projects linked here (for example the EasyEffects presets) keep their own
licenses.
