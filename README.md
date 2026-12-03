# Dotfiles

My personal Linux desktop configuration — a [niri](https://github.com/YaLTeR/niri) Wayland setup with DankMaterialShell, Neovim, Fish, and a wallpaper collection.

## Contents

| Path | Description |
| --- | --- |
| [`dms/`](dms) | DankMaterialShell settings, plugins, monitors and custom CSS |
| [`niri/`](niri) | Niri compositor config, split into focused KDL files |
| [`nvim/`](nvim) | Neovim config (lazy.nvim, LSP, custom theme) |
| [`fish/`](fish) | Fish shell configuration, completions and conf.d |
| [`Wallpapers/`](Wallpapers) | Static and live wallpaper collection |

> These configs normally live under `~/.config/<name>` — copy or symlink each folder there.

---

## DMS — DankMaterialShell

Quickshell-based desktop shell with dynamic (matugen) theming, used alongside niri.

- [`settings.json`](dms/settings.json) — theme, widgets, bar and behaviour
- [`monitors.json`](dms/monitors.json) — per-monitor setup
- [`plugin_settings.json`](dms/plugin_settings.json) — plugins (launcher, dashboard, battery alerts, …)
- [`zen.css`](dms/zen.css) — custom styles

## Niri

Scrollable-tiling Wayland compositor. Main config plus a `dms/` drop-in split for shell integration:

- [`config.kdl`](niri/config.kdl) — compositor, input, layout, animations
- [`dms/binds.kdl`](niri/dms/binds.kdl), [`dms/input.kdl`](niri/dms/input.kdl), [`dms/layout.kdl`](niri/dms/layout.kdl) — keybinds, input, layout
- [`dms/outputs.kdl`](niri/dms/outputs.kdl), [`dms/windowrules.kdl`](niri/dms/windowrules.kdl), [`dms/colors.kdl`](niri/dms/colors.kdl) — displays, rules, colors
- [`dms/alttab.kdl`](niri/dms/alttab.kdl), [`dms/cursor.kdl`](niri/dms/cursor.kdl), [`dms/wpblur.kdl`](niri/dms/wpblur.kdl) — alt-tab, cursor, wallpaper blur

## Neovim

Lazy-loaded Neovim config with leader mapped to <kbd>Space</kbd>.

- [`init.lua`](nvim/init.lua) — entry point
- [`lua/core/`](nvim/lua/core) — options, keymaps, runtime fixes, dashboard
- [`lua/plugins/`](nvim/lua/plugins) — plugin specs (LSP, Telescope, Treesitter, Oil, Git, …)
- [`colors/black-red.lua`](nvim/colors/black-red.lua), [`lua/current-theme.lua`](nvim/lua/current-theme.lua) — custom theme
- [`lazy-lock.json`](nvim/lazy-lock.json) — pinned plugin versions

## Fish

- [`config.fish`](fish/config.fish) — organised environment, interactive, navigation, git and alias sections
- [`completions/`](fish/completions) — custom completions
- [`conf.d/`](fish/conf.d) — theme, keybindings and rustup startup files

---

## Wallpapers

A collection of static and live wallpapers. Click a preview or name to open the full file.

### Live Wallpapers (17)

<table>
  <tr>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/live/crimson-eclipse-knight-guts.mp4"><img src="Wallpapers/previews/live/crimson-eclipse-knight-guts.jpg" width="100%" alt="Crimson Eclipse Knight Guts"></a><br>
      <a href="Wallpapers/live/crimson-eclipse-knight-guts.mp4">Crimson Eclipse Knight Guts</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/live/dreamy-anime-style-cottage-live-wallpaper.mp4"><img src="Wallpapers/previews/live/dreamy-anime-style-cottage-live-wallpaper.jpg" width="100%" alt="Dreamy Anime Style Cottage"></a><br>
      <a href="Wallpapers/live/dreamy-anime-style-cottage-live-wallpaper.mp4">Dreamy Anime Style Cottage</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/live/evening-window-view-live-wallpaper.mp4"><img src="Wallpapers/previews/live/evening-window-view-live-wallpaper.jpg" width="100%" alt="Evening Window View"></a><br>
      <a href="Wallpapers/live/evening-window-view-live-wallpaper.mp4">Evening Window View</a>
    </td>
  </tr>
  <tr>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/live/ferrari-f1-live-wallpaper.mp4"><img src="Wallpapers/previews/live/ferrari-f1-live-wallpaper.jpg" width="100%" alt="Ferrari F1"></a><br>
      <a href="Wallpapers/live/ferrari-f1-live-wallpaper.mp4">Ferrari F1</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/live/gears-of-war-red-skull-emblem-live-wallpaper.mp4"><img src="Wallpapers/previews/live/gears-of-war-red-skull-emblem-live-wallpaper.jpg" width="100%" alt="Gears of War Red Skull Emblem"></a><br>
      <a href="Wallpapers/live/gears-of-war-red-skull-emblem-live-wallpaper.mp4">Gears of War Red Skull Emblem</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/live/girl-behind-curtains.mp4"><img src="Wallpapers/previews/live/girl-behind-curtains.jpg" width="100%" alt="Girl behind Curtains"></a><br>
      <a href="Wallpapers/live/girl-behind-curtains.mp4">Girl behind Curtains</a>
    </td>
  </tr>
  <tr>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/live/gojo-drinking-monster-jjk-live-wallpaper.mp4"><img src="Wallpapers/previews/live/gojo-drinking-monster-jjk-live-wallpaper.jpg" width="100%" alt="Gojo Drinking Monster JJK"></a><br>
      <a href="Wallpapers/live/gojo-drinking-monster-jjk-live-wallpaper.mp4">Gojo Drinking Monster JJK</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/live/hatsune-miku.mp4"><img src="Wallpapers/previews/live/hatsune-miku.jpg" width="100%" alt="Hatsune Miku"></a><br>
      <a href="Wallpapers/live/hatsune-miku.mp4">Hatsune Miku</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/live/knight-resting-in-flower-field-live-wallpaper.mp4"><img src="Wallpapers/previews/live/knight-resting-in-flower-field-live-wallpaper.jpg" width="100%" alt="Knight Resting in Flower Field"></a><br>
      <a href="Wallpapers/live/knight-resting-in-flower-field-live-wallpaper.mp4">Knight Resting in Flower Field</a>
    </td>
  </tr>
  <tr>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/live/minecraft-aurora-night-cabin-live-wallpaper.mp4"><img src="Wallpapers/previews/live/minecraft-aurora-night-cabin-live-wallpaper.jpg" width="100%" alt="Minecraft Aurora Night Cabin"></a><br>
      <a href="Wallpapers/live/minecraft-aurora-night-cabin-live-wallpaper.mp4">Minecraft Aurora Night Cabin</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/live/minecraft-overgrown-cabin.mp4"><img src="Wallpapers/previews/live/minecraft-overgrown-cabin.jpg" width="100%" alt="Minecraft Overgrown Cabin"></a><br>
      <a href="Wallpapers/live/minecraft-overgrown-cabin.mp4">Minecraft Overgrown Cabin</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/live/minecraft-sunset.mp4"><img src="Wallpapers/previews/live/minecraft-sunset.jpg" width="100%" alt="Minecraft Sunset"></a><br>
      <a href="Wallpapers/live/minecraft-sunset.mp4">Minecraft Sunset</a>
    </td>
  </tr>
  <tr>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/live/mob100.mp4"><img src="Wallpapers/previews/live/mob100.jpg" width="100%" alt="Mob100"></a><br>
      <a href="Wallpapers/live/mob100.mp4">Mob100</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/live/mystic-woodland-lights-live-wallpaper.mp4"><img src="Wallpapers/previews/live/mystic-woodland-lights-live-wallpaper.jpg" width="100%" alt="Mystic Woodland Lights"></a><br>
      <a href="Wallpapers/live/mystic-woodland-lights-live-wallpaper.mp4">Mystic Woodland Lights</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/live/supercar-under-sakura-blossoms-live-wallpaper.mp4"><img src="Wallpapers/previews/live/supercar-under-sakura-blossoms-live-wallpaper.jpg" width="100%" alt="Supercar under Sakura Blossoms"></a><br>
      <a href="Wallpapers/live/supercar-under-sakura-blossoms-live-wallpaper.mp4">Supercar under Sakura Blossoms</a>
    </td>
  </tr>
  <tr>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/live/tanjiro-kamado-crimson-moon-live-wallpaper.mp4"><img src="Wallpapers/previews/live/tanjiro-kamado-crimson-moon-live-wallpaper.jpg" width="100%" alt="Tanjiro Kamado Crimson Moon"></a><br>
      <a href="Wallpapers/live/tanjiro-kamado-crimson-moon-live-wallpaper.mp4">Tanjiro Kamado Crimson Moon</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/live/toyota-supra-mk4-neon-rain-live-wallpaper.mp4"><img src="Wallpapers/previews/live/toyota-supra-mk4-neon-rain-live-wallpaper.jpg" width="100%" alt="Toyota Supra MK4 Neon Rain"></a><br>
      <a href="Wallpapers/live/toyota-supra-mk4-neon-rain-live-wallpaper.mp4">Toyota Supra MK4 Neon Rain</a>
    </td>
    <td width="33%"></td>
  </tr>
</table>

### Static Wallpapers (59)

<table>
  <tr>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/pxfuel.jpg"><img src="Wallpapers/previews/pxfuel.jpg" width="100%" alt="Pxfuel"></a><br>
      <a href="Wallpapers/pxfuel.jpg">Pxfuel</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/Snow.jpg"><img src="Wallpapers/previews/Snow.jpg" width="100%" alt="Snow"></a><br>
      <a href="Wallpapers/Snow.jpg">Snow</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-0jqm7y_2560x1600.png"><img src="Wallpapers/previews/wallhaven-0jqm7y_2560x1600.jpg" width="100%" alt="Wallhaven 0jqm7y (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-0jqm7y_2560x1600.png">Wallhaven 0jqm7y (2560×1600)</a>
    </td>
  </tr>
  <tr>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-13m9z9_2560x1600.png"><img src="Wallpapers/previews/wallhaven-13m9z9_2560x1600.jpg" width="100%" alt="Wallhaven 13m9z9 (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-13m9z9_2560x1600.png">Wallhaven 13m9z9 (2560×1600)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-28el1y_2560x1600.png"><img src="Wallpapers/previews/wallhaven-28el1y_2560x1600.jpg" width="100%" alt="Wallhaven 28el1y (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-28el1y_2560x1600.png">Wallhaven 28el1y (2560×1600)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-28kdom.png"><img src="Wallpapers/previews/wallhaven-28kdom.jpg" width="100%" alt="Wallhaven 28kdom"></a><br>
      <a href="Wallpapers/wallhaven-28kdom.png">Wallhaven 28kdom</a>
    </td>
  </tr>
  <tr>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-2egzxg_2560x1600.png"><img src="Wallpapers/previews/wallhaven-2egzxg_2560x1600.jpg" width="100%" alt="Wallhaven 2egzxg (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-2egzxg_2560x1600.png">Wallhaven 2egzxg (2560×1600)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-2yzjvg_2560x1600.png"><img src="Wallpapers/previews/wallhaven-2yzjvg_2560x1600.jpg" width="100%" alt="Wallhaven 2yzjvg (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-2yzjvg_2560x1600.png">Wallhaven 2yzjvg (2560×1600)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-5weke7_2560x1600.png"><img src="Wallpapers/previews/wallhaven-5weke7_2560x1600.jpg" width="100%" alt="Wallhaven 5weke7 (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-5weke7_2560x1600.png">Wallhaven 5weke7 (2560×1600)</a>
    </td>
  </tr>
  <tr>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-6dlpr7_2560x1600.png"><img src="Wallpapers/previews/wallhaven-6dlpr7_2560x1600.jpg" width="100%" alt="Wallhaven 6dlpr7 (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-6dlpr7_2560x1600.png">Wallhaven 6dlpr7 (2560×1600)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-6dz386_2560x1600.png"><img src="Wallpapers/previews/wallhaven-6dz386_2560x1600.jpg" width="100%" alt="Wallhaven 6dz386 (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-6dz386_2560x1600.png">Wallhaven 6dz386 (2560×1600)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-6krgdw_2560x1600.png"><img src="Wallpapers/previews/wallhaven-6krgdw_2560x1600.jpg" width="100%" alt="Wallhaven 6krgdw (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-6krgdw_2560x1600.png">Wallhaven 6krgdw (2560×1600)</a>
    </td>
  </tr>
  <tr>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-6oj73l_2560x1600.png"><img src="Wallpapers/previews/wallhaven-6oj73l_2560x1600.jpg" width="100%" alt="Wallhaven 6oj73l (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-6oj73l_2560x1600.png">Wallhaven 6oj73l (2560×1600)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-72e2qy_2560x1600.png"><img src="Wallpapers/previews/wallhaven-72e2qy_2560x1600.jpg" width="100%" alt="Wallhaven 72e2qy (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-72e2qy_2560x1600.png">Wallhaven 72e2qy (2560×1600)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-73rzx3_2560x1600.png"><img src="Wallpapers/previews/wallhaven-73rzx3_2560x1600.jpg" width="100%" alt="Wallhaven 73rzx3 (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-73rzx3_2560x1600.png">Wallhaven 73rzx3 (2560×1600)</a>
    </td>
  </tr>
  <tr>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-7pr99e_2560x1600.png"><img src="Wallpapers/previews/wallhaven-7pr99e_2560x1600.jpg" width="100%" alt="Wallhaven 7pr99e (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-7pr99e_2560x1600.png">Wallhaven 7pr99e (2560×1600)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-831z11_2560x1600.png"><img src="Wallpapers/previews/wallhaven-831z11_2560x1600.jpg" width="100%" alt="Wallhaven 831z11 (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-831z11_2560x1600.png">Wallhaven 831z11 (2560×1600)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-83jlx2_2560x1600.png"><img src="Wallpapers/previews/wallhaven-83jlx2_2560x1600.jpg" width="100%" alt="Wallhaven 83jlx2 (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-83jlx2_2560x1600.png">Wallhaven 83jlx2 (2560×1600)</a>
    </td>
  </tr>
  <tr>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-9oxjvd_2560x1600.png"><img src="Wallpapers/previews/wallhaven-9oxjvd_2560x1600.jpg" width="100%" alt="Wallhaven 9oxjvd (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-9oxjvd_2560x1600.png">Wallhaven 9oxjvd (2560×1600)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-d6k51m_2560x1600.png"><img src="Wallpapers/previews/wallhaven-d6k51m_2560x1600.jpg" width="100%" alt="Wallhaven d6k51m (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-d6k51m_2560x1600.png">Wallhaven d6k51m (2560×1600)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-d6x77m_2560x1600.png"><img src="Wallpapers/previews/wallhaven-d6x77m_2560x1600.jpg" width="100%" alt="Wallhaven d6x77m (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-d6x77m_2560x1600.png">Wallhaven d6x77m (2560×1600)</a>
    </td>
  </tr>
  <tr>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-exyw3o_2560x1600.png"><img src="Wallpapers/previews/wallhaven-exyw3o_2560x1600.jpg" width="100%" alt="Wallhaven exyw3o (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-exyw3o_2560x1600.png">Wallhaven exyw3o (2560×1600)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-eyg16l_2560x1600.png"><img src="Wallpapers/previews/wallhaven-eyg16l_2560x1600.jpg" width="100%" alt="Wallhaven eyg16l (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-eyg16l_2560x1600.png">Wallhaven eyg16l (2560×1600)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-g7leed_2560x1600.png"><img src="Wallpapers/previews/wallhaven-g7leed_2560x1600.jpg" width="100%" alt="Wallhaven g7leed (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-g7leed_2560x1600.png">Wallhaven g7leed (2560×1600)</a>
    </td>
  </tr>
  <tr>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-gp35zl_2560x1600.png"><img src="Wallpapers/previews/wallhaven-gp35zl_2560x1600.jpg" width="100%" alt="Wallhaven gp35zl (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-gp35zl_2560x1600.png">Wallhaven gp35zl (2560×1600)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-gpedg3_2560x1600.png"><img src="Wallpapers/previews/wallhaven-gpedg3_2560x1600.jpg" width="100%" alt="Wallhaven gpedg3 (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-gpedg3_2560x1600.png">Wallhaven gpedg3 (2560×1600)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-j3krk5_2560x1600.png"><img src="Wallpapers/previews/wallhaven-j3krk5_2560x1600.jpg" width="100%" alt="Wallhaven j3krk5 (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-j3krk5_2560x1600.png">Wallhaven j3krk5 (2560×1600)</a>
    </td>
  </tr>
  <tr>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-j5v28q_2560x1600.png"><img src="Wallpapers/previews/wallhaven-j5v28q_2560x1600.jpg" width="100%" alt="Wallhaven j5v28q (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-j5v28q_2560x1600.png">Wallhaven j5v28q (2560×1600)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-j5zjoq_2560x1600.png"><img src="Wallpapers/previews/wallhaven-j5zjoq_2560x1600.jpg" width="100%" alt="Wallhaven j5zjoq (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-j5zjoq_2560x1600.png">Wallhaven j5zjoq (2560×1600)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-jexkxm_2560x1440.png"><img src="Wallpapers/previews/wallhaven-jexkxm_2560x1440.jpg" width="100%" alt="Wallhaven jexkxm (2560×1440)"></a><br>
      <a href="Wallpapers/wallhaven-jexkxm_2560x1440.png">Wallhaven jexkxm (2560×1440)</a>
    </td>
  </tr>
  <tr>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-jexxry_2560x1440.png"><img src="Wallpapers/previews/wallhaven-jexxry_2560x1440.jpg" width="100%" alt="Wallhaven jexxry (2560×1440)"></a><br>
      <a href="Wallpapers/wallhaven-jexxry_2560x1440.png">Wallhaven jexxry (2560×1440)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-kx3r7m_2560x1600.png"><img src="Wallpapers/previews/wallhaven-kx3r7m_2560x1600.jpg" width="100%" alt="Wallhaven kx3r7m (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-kx3r7m_2560x1600.png">Wallhaven kx3r7m (2560×1600)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-kxxmd7_2560x1600.png"><img src="Wallpapers/previews/wallhaven-kxxmd7_2560x1600.jpg" width="100%" alt="Wallhaven kxxmd7 (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-kxxmd7_2560x1600.png">Wallhaven kxxmd7 (2560×1600)</a>
    </td>
  </tr>
  <tr>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-l3pjlq_2560x1600.png"><img src="Wallpapers/previews/wallhaven-l3pjlq_2560x1600.jpg" width="100%" alt="Wallhaven l3pjlq (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-l3pjlq_2560x1600.png">Wallhaven l3pjlq (2560×1600)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-lyq5or_2560x1600.png"><img src="Wallpapers/previews/wallhaven-lyq5or_2560x1600.jpg" width="100%" alt="Wallhaven lyq5or (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-lyq5or_2560x1600.png">Wallhaven lyq5or (2560×1600)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-m9wol9_2560x1600.png"><img src="Wallpapers/previews/wallhaven-m9wol9_2560x1600.jpg" width="100%" alt="Wallhaven m9wol9 (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-m9wol9_2560x1600.png">Wallhaven m9wol9 (2560×1600)</a>
    </td>
  </tr>
  <tr>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-nz8p8v_2560x1600.png"><img src="Wallpapers/previews/wallhaven-nz8p8v_2560x1600.jpg" width="100%" alt="Wallhaven nz8p8v (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-nz8p8v_2560x1600.png">Wallhaven nz8p8v (2560×1600)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-o5r51p_2560x1600.png"><img src="Wallpapers/previews/wallhaven-o5r51p_2560x1600.jpg" width="100%" alt="Wallhaven o5r51p (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-o5r51p_2560x1600.png">Wallhaven o5r51p (2560×1600)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-q22g6r_2560x1600.png"><img src="Wallpapers/previews/wallhaven-q22g6r_2560x1600.jpg" width="100%" alt="Wallhaven q22g6r (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-q22g6r_2560x1600.png">Wallhaven q22g6r (2560×1600)</a>
    </td>
  </tr>
  <tr>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-q22v3r_2560x1600.png"><img src="Wallpapers/previews/wallhaven-q22v3r_2560x1600.jpg" width="100%" alt="Wallhaven q22v3r (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-q22v3r_2560x1600.png">Wallhaven q22v3r (2560×1600)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-r25mm7_2560x1600.png"><img src="Wallpapers/previews/wallhaven-r25mm7_2560x1600.jpg" width="100%" alt="Wallhaven r25mm7 (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-r25mm7_2560x1600.png">Wallhaven r25mm7 (2560×1600)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-v93dk3_2560x1600.png"><img src="Wallpapers/previews/wallhaven-v93dk3_2560x1600.jpg" width="100%" alt="Wallhaven v93dk3 (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-v93dk3_2560x1600.png">Wallhaven v93dk3 (2560×1600)</a>
    </td>
  </tr>
  <tr>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-vgjd88_2560x1600.png"><img src="Wallpapers/previews/wallhaven-vgjd88_2560x1600.jpg" width="100%" alt="Wallhaven vgjd88 (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-vgjd88_2560x1600.png">Wallhaven vgjd88 (2560×1600)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-vgo3e8_2560x1600.png"><img src="Wallpapers/previews/wallhaven-vgo3e8_2560x1600.jpg" width="100%" alt="Wallhaven vgo3e8 (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-vgo3e8_2560x1600.png">Wallhaven vgo3e8 (2560×1600)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-vgxz1m_2560x1600.png"><img src="Wallpapers/previews/wallhaven-vgxz1m_2560x1600.jpg" width="100%" alt="Wallhaven vgxz1m (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-vgxz1m_2560x1600.png">Wallhaven vgxz1m (2560×1600)</a>
    </td>
  </tr>
  <tr>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-vpqzy8_3840x2160.png"><img src="Wallpapers/previews/wallhaven-vpqzy8_3840x2160.jpg" width="100%" alt="Wallhaven vpqzy8 (3840×2160)"></a><br>
      <a href="Wallpapers/wallhaven-vpqzy8_3840x2160.png">Wallhaven vpqzy8 (3840×2160)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-w815gx_2560x1600.png"><img src="Wallpapers/previews/wallhaven-w815gx_2560x1600.jpg" width="100%" alt="Wallhaven w815gx (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-w815gx_2560x1600.png">Wallhaven w815gx (2560×1600)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-weyjpp_2560x1600.png"><img src="Wallpapers/previews/wallhaven-weyjpp_2560x1600.jpg" width="100%" alt="Wallhaven weyjpp (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-weyjpp_2560x1600.png">Wallhaven weyjpp (2560×1600)</a>
    </td>
  </tr>
  <tr>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-wy6vqx_3840x2160.png"><img src="Wallpapers/previews/wallhaven-wy6vqx_3840x2160.jpg" width="100%" alt="Wallhaven wy6vqx (3840×2160)"></a><br>
      <a href="Wallpapers/wallhaven-wy6vqx_3840x2160.png">Wallhaven wy6vqx (3840×2160)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-x6yrez_3840x2160.png"><img src="Wallpapers/previews/wallhaven-x6yrez_3840x2160.jpg" width="100%" alt="Wallhaven x6yrez (3840×2160)"></a><br>
      <a href="Wallpapers/wallhaven-x6yrez_3840x2160.png">Wallhaven x6yrez (3840×2160)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-x8gkpo_2560x1600.png"><img src="Wallpapers/previews/wallhaven-x8gkpo_2560x1600.jpg" width="100%" alt="Wallhaven x8gkpo (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-x8gkpo_2560x1600.png">Wallhaven x8gkpo (2560×1600)</a>
    </td>
  </tr>
  <tr>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-xl8o7v_2560x1600.png"><img src="Wallpapers/previews/wallhaven-xl8o7v_2560x1600.jpg" width="100%" alt="Wallhaven xl8o7v (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-xl8o7v_2560x1600.png">Wallhaven xl8o7v (2560×1600)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-y8l1k7_2560x1600.png"><img src="Wallpapers/previews/wallhaven-y8l1k7_2560x1600.jpg" width="100%" alt="Wallhaven y8l1k7 (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-y8l1k7_2560x1600.png">Wallhaven y8l1k7 (2560×1600)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-yjr3lk_2560x1440.png"><img src="Wallpapers/previews/wallhaven-yjr3lk_2560x1440.jpg" width="100%" alt="Wallhaven yjr3lk (2560×1440)"></a><br>
      <a href="Wallpapers/wallhaven-yjr3lk_2560x1440.png">Wallhaven yjr3lk (2560×1440)</a>
    </td>
  </tr>
  <tr>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-yqjkyx_2560x1600.png"><img src="Wallpapers/previews/wallhaven-yqjkyx_2560x1600.jpg" width="100%" alt="Wallhaven yqjkyx (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-yqjkyx_2560x1600.png">Wallhaven yqjkyx (2560×1600)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-yx2lyg_2560x1600.png"><img src="Wallpapers/previews/wallhaven-yx2lyg_2560x1600.jpg" width="100%" alt="Wallhaven yx2lyg (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-yx2lyg_2560x1600.png">Wallhaven yx2lyg (2560×1600)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-yxqzy7_2560x1600.png"><img src="Wallpapers/previews/wallhaven-yxqzy7_2560x1600.jpg" width="100%" alt="Wallhaven yxqzy7 (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-yxqzy7_2560x1600.png">Wallhaven yxqzy7 (2560×1600)</a>
    </td>
  </tr>
  <tr>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-zm6g9v_2560x1600.png"><img src="Wallpapers/previews/wallhaven-zm6g9v_2560x1600.jpg" width="100%" alt="Wallhaven zm6g9v (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-zm6g9v_2560x1600.png">Wallhaven zm6g9v (2560×1600)</a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="Wallpapers/wallhaven-zm8zxo_2560x1600.png"><img src="Wallpapers/previews/wallhaven-zm8zxo_2560x1600.jpg" width="100%" alt="Wallhaven zm8zxo (2560×1600)"></a><br>
      <a href="Wallpapers/wallhaven-zm8zxo_2560x1600.png">Wallhaven zm8zxo (2560×1600)</a>
    </td>
    <td width="33%"></td>
  </tr>
</table>
