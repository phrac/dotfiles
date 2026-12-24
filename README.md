# dotfiles

**Arch Linux · niri · Wayland · Nord**

A scrolling-tiling desktop built around [niri](https://github.com/YaLTeR/niri), with a two-bar
[Waybar](https://github.com/Alexays/Waybar) setup that doubles as a homelab dashboard, a
macOS-style notification center, and one consistent Nord look across everything.

![Desktop](screenshots/desktop.jpg)

<p align="center"><sub>One of three 27" 1440p monitors. Every bar, panel and menu shares the same palette, font and rounded-card style.</sub></p>

## In use

All three monitors on a normal day. Private content (chat messages, browser tabs, terminals and taskbar window titles) is blurred.

![Live, all three monitors](screenshots/live-triple.jpg)

| Left: chat | Centre: browser | Right: terminals |
|---|---|---|
| ![Left monitor](screenshots/live-left.jpg) | ![Centre monitor](screenshots/live-center.jpg) | ![Right monitor](screenshots/live-right.jpg) |

**Notification center over real work.** <kbd>Super</kbd>+<kbd>N</kbd> opens it on whichever monitor has focus.

![Notification center over live windows](screenshots/live-notification-center.jpg)

**Hover anything for details.** Here, GPU load, VRAM, temperatures, power, fan and clocks:

![GPU tooltip over live windows](screenshots/live-tooltip.jpg)

**Tooltips.** Calendar, GPU, memory and CPU temperature on the top row; Now Playing, volume, audio output and disk in the middle; the LLM server, agent, system health and pending updates at the bottom. The hostnames in the LLM and agent tooltips are blurred.

![Tooltip gallery](screenshots/tooltips.png)

---

## Highlights

- **niri**: scrollable tiling, named workspaces pinned per monitor, triple-monitor layout.
- **Top bar**: workspaces, window title, now playing with album art and a star rating you can change by scrolling, Tailscale exit-node toggle, notifications, network, CPU, RAM, CPU and GPU temperature, local weather and date/clock.
- **Bottom bar**: a homelab and system dashboard. It has a window taskbar (only the focused window shows its title, so the centre stays put), live LLM-server stats (tokens/s, queue, per-GPU load), agent and ComfyUI status, disks and NAS, audio output switching, screenshots, failed-unit health, pending updates, the tray and a power menu.
- **Notification center**: swaync restyled after macOS. It has cards with a hover-only close button, a Now Playing widget, a volume slider and quick-toggle tiles. It opens with <kbd>Super</kbd>+<kbd>N</kbd>.
- **Themed tooltips**: every tooltip is a small card with a title, aligned labels and click hints. For the script modules, one `jq` filter adds a bold title, dim labels and small hints.
- **Quick Look in Thunar**: select a file and press <kbd>Space</kbd> to preview it, like Finder on macOS. GNOME Sushi does the previewing (images, video, audio, PDFs, text and code), and niri floats the preview in front.
- **One theme everywhere**: Waybar, swaync, the wofi launcher and menus, kitty and Doom Emacs (doom-nord) all use Nord and JetBrains Mono Nerd Font.

## Gallery

| Notification center | Pop-up notifications |
|---|---|
| ![Notification center](screenshots/notification-panel.png) | ![Notifications](screenshots/notifications.png) |

| Launcher (wofi) | Power menu |
|---|---|
| ![Launcher](screenshots/launcher.png) | ![Power menu](screenshots/power-menu.png) |

**Top bar**

![Top bar, left](screenshots/top-bar-left.png)
![Top bar, right](screenshots/top-bar-right.png)

**Bottom bar**

![Bottom bar](screenshots/bottom-bar.png)

**All three monitors**

![Triple monitor](screenshots/triple-monitor.jpg)

**Notification center, full screen**

![Notification center full screen](screenshots/notification-center.jpg)

---

## What's inside

| Package | Path | What it is |
|---|---|---|
| `niri` | `~/.config/niri/config.kdl` | Compositor: outputs, named workspaces, keybinds, startup apps |
| `waybar` | `~/.config/waybar/` | Both bars (one process), stylesheet, status scripts |
| `swaync` | `~/.config/swaync/` | Notification daemon and macOS-style control panel |
| `wofi` | `~/.config/wofi/` | Launcher theme, shared with the bars' menus |
| `kitty` | `~/.config/kitty/` | Terminal |
| `thunar` | `~/.config/Thunar/` | File manager: Quick Look custom action, bound to <kbd>Space</kbd> |
| `bin` | `~/.local/bin/` | `quicklook`, the Sushi helper the Thunar action calls; the Plexamp helpers `plexvol` and `plexrate-set` |
| `plexamp` | `~/.local/share/applications/` | A Plexamp launcher with the Wayland fix |
| `zsh` | `~/.zshrc` | Shell (oh-my-zsh) |
| `emacs` | `~/.doom.d/` | Doom Emacs |

### Waybar scripts

All of them live in `waybar/.config/waybar/scripts/`. They print Waybar JSON, and their output goes through `tip.jq` to get the themed tooltips.

| Script | Shows |
|---|---|
| `tailscale-exit` | Exit-node status. Click toggles it (it remembers the last node), right-click picks a node |
| `weather` | Current conditions from a Wunderground **personal weather station**, plus today's and tomorrow's forecast high/low (cached hourly) |
| `gpu` | AMD GPU load, VRAM and junction temperature from sysfs. No ROCm tools needed |
| `llm` | A remote vLLM-compatible server (tokens/s, requests, KV cache) plus per-GPU stats from an amdgpu Prometheus exporter |
| `hermes` | Hermes agent gateway status |
| `comfy` | Local ComfyUI queue |
| `updates` | Pending pacman and AUR updates. Click runs `yay -Syu` |
| `sink` | Current audio output. Click switches to the next one and moves playing streams |
| `health` | Failed systemd units (system and user), uptime and load |
| `power` | wofi power menu |
| `nowplaying` | Plexamp now playing. The tooltip shows the track's star rating, with half stars |
| `plexrate` | Scroll on Now Playing to rate the track up or down half a star. Writes the rating to your Plex server |
| `plexamp-art` | Album art for the Now Playing module |
| `plextrack` | Finds the playing track's Plex ID and rating, which the Plexamp beta's MPRIS player leaves out. Asks the Plexamp players for their track key, checks the title on the Plex server, and caches the answer per track |
| `tip.jq` | Turns plain-text tooltips into Pango markup that matches the theme |

Scripts that run once per monitor (`llm`, `updates`) take turns with `flock` and share a short-lived result. That way three monitors don't triple the requests or trip over pacman's lock.

## Install

Everything is a [GNU stow](https://www.gnu.org/software/stow/) package:

```sh
git clone https://github.com/phrac/dotfiles ~/dotfiles
cd ~/dotfiles
stow niri waybar swaync wofi kitty thunar bin plexamp zsh
```

If a config file already exists, stow refuses to overwrite it. Move the file out of the way first, or run `stow --adopt` and then use `git diff` to review what it pulled in.

Dependencies (Arch):

```sh
sudo pacman -S niri waybar swaync wofi kitty swaybg swaylock swayidle \
  jq curl playerctl pacman-contrib wireplumber pipewire-pulse \
  ttf-jetbrains-mono-nerd thunar sushi btop
yay -S nordzy-icon-theme   # taskbar and launcher icons
```

Enable the notification daemon as a user service. niri starts Waybar itself.

```sh
systemctl --user enable --now swaync
```

### Make it yours

Personal hosts and IDs are replaced with placeholders. Set these before you use them:

| Where | Placeholder | Set it to |
|---|---|---|
| `scripts/weather`, `config.jsonc` | `YOUR_STATION_ID` | Your Wunderground PWS ID. Put your API key in `~/.config/waybar/wunderground.key` (gitignored) |
| `~/.config/waybar/plex.env` (gitignored) | `PLEX_URL`, `PLEX_TOKEN` | Your Plex server (`http://host:32400`) and token, for rating by scroll. To find the token in Plex Web, open any item, then ⋯ → Get Info → View XML and copy `X-Plex-Token` from the URL |
| `scripts/tailscale-exit` | `my-exit-node` | Your usual Tailscale exit node |
| `scripts/llm`, `config.jsonc` | `llm-host` | The machine running your LLM server |
| `scripts/hermes`, `config.jsonc` | `agent-host` | The machine running Hermes |
| `scripts/gpu` | `dev=/sys/devices/...` | Your GPU's PCI path (`readlink -f /sys/class/drm/card*/device`) |
| `config.jsonc` | `/mnt/nas` | Your NAS mount |
| `niri/config.kdl`, `swaync/config.json` | `DP-4`/`DP-5`/`DP-6`, `HDMI-A-2` | Your outputs (`niri msg outputs`). These are real names, not placeholders. Pop-ups are pinned to the right monitor |

If you don't run some of these services, drop the matching module from `config.jsonc`.

## Keybinds

| Keys | Action |
|---|---|
| <kbd>Super</kbd>+<kbd>Return</kbd> | Terminal (kitty) |
| <kbd>Super</kbd>+<kbd>Space</kbd> | Launcher (wofi) |
| <kbd>Super</kbd>+<kbd>N</kbd> | Notification center |
| <kbd>Super</kbd>+<kbd>B</kbd> | Show/hide both bars |
| <kbd>Super</kbd>+<kbd>O</kbd> | Overview |
| <kbd>Super</kbd>+<kbd>F</kbd> | Maximize column |
| <kbd>Super</kbd>+<kbd>Q</kbd> | Close window |
| <kbd>Super</kbd>+<kbd>Shift</kbd>+<kbd>/</kbd> | All keybinds |
| <kbd>Space</kbd> (in Thunar) | Quick Look the selected file |
| <kbd>Super</kbd>+<kbd>Alt</kbd>+<kbd>1</kbd>…<kbd>5</kbd> | Rate the playing Plexamp track 1–5 stars, on whatever device is playing it |
| Volume keys / mute | Desktop audio (`wpctl`, capped at 100%) |
| <kbd>Ctrl</kbd> + volume keys / mute | The volume of a Plexamp player elsewhere on the LAN when this desktop is acting as its remote (`plexvol`) |

## Notes

- **One Waybar process for both bars.** `config.jsonc` is an array holding the top and bottom bars. With two separate Waybar processes, a reload (`SIGUSR2`) aborts one of them in GLib's D-Bus code.
- **Some tooltips can't be styled.** Waybar shows the `cpu`, `memory`, `temperature`, `disk`, `wireplumber` and `wlr/taskbar` tooltips as plain text, so Pango markup there appears as raw `<span>` tags. Those modules use the same layout in plain text. Custom modules and `clock` render markup, which is why Now Playing is a script rather than the built-in `mpris` module, and the notification module must not set `"escape": true`, because `tip.jq` already escapes.
- **Plexamp as a remote.** When the desktop's Plexamp is idle and another Plexamp on the LAN is playing, `plexvol` finds it with Plex's GDM broadcast and sets its volume through that player's companion API on port 32500. Otherwise it falls back to `wpctl`. It is bound to <kbd>Ctrl</kbd> + the volume keys, so the plain keys always control desktop audio.
- **The Plexamp beta (4.50) publishes MPRIS as `plexamp`,** lowercase; 4.13 used `Plexamp`, and `playerctl -p` is case-sensitive. It shows a remote player's track too, but leaves out the track id and rating (hence `plextrack`) and doesn't advance the position while acting as a remote.
- **The Plexamp beta (WebKitGTK) shows a blank window** because the AppImage bundles an old `libwayland-client` that the system Mesa can't use (`Could not create default EGL display: EGL_BAD_PARAMETER`). The launcher in `plexamp/` preloads the system copy.
- **Thunar overwrites `accels.scm` on exit,** which replaces the stow symlink with a regular file. The Space binding survives, but later shortcut changes won't reach the repo until you copy the file back.
- **swaync replaces mako.** Only one notification daemon can own `org.freedesktop.Notifications`.
- Waybar runs each module once per monitor. Anything that keeps state (tokens/s deltas, `checkupdates`) needs the take-turns-and-share-the-result pattern described above.

---

<sub>Looking for the old OpenBSD / dwm / X11 configs? They were retired in October 2026 and live on in the git history (`git log --diff-filter=D --stat`).</sub>
