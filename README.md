# Solarized Osaka Dark — Omarchy Theme

A dark [Omarchy](https://omarchy.org) theme tuned for modern Omarchy semantic theming (`colors.toml`), faithfully based on [craftzdog/solarized-osaka.nvim](https://github.com/craftzdog/solarized-osaka.nvim).

![Desktop Preview](preview.png)

## Install

```bash
omarchy theme install https://github.com/setiapam/omarchy-solarized-osaka-dark-theme
```

Omarchy strips `omarchy-` and `-theme` from the repository name, so it installs cleanly as **Solarized Osaka Dark** (`solarized-osaka-dark`).

## Unlock Screen (Plymouth & SDDM)

This repository includes `unlock.png` and `preview-unlock.png` styled with the Solarized Osaka Dark palette (`#001419` background, `#9eabac` foreground, `#29a298` cyan wordmark).

![Unlock Screen Preview](preview-unlock.png)

To apply it as your boot and login unlock screen (requires `sudo` and rebuilds initramfs):

```bash
omarchy plymouth set by theme solarized-osaka-dark
```

Or select it via the Omarchy menu under **Style > Unlock Screen**.

## Included Wallpapers

- `backgrounds/1-teal-dusk.jpg` — Stylized dark-teal & warm-dusk illustration
- `backgrounds/2-osaka-rain.jpg` — Rainy Japanese night street with warm lantern glow
- `backgrounds/3-dark-nature.jpg` — Misty dark-teal pine forest
- `backgrounds/4-balloon.jpg` — Retro teal-sky & warm-cloud illustration

Cycle wallpapers anytime with `omarchy theme bg next` or the Omarchy background picker.

## Optional: Native Neovim & VS Code Themes

Omarchy automatically generates Neovim and VS Code themes from `colors.toml` on install. This repository intentionally omits `neovim.lua` and `vscode.json` because `omarchy theme install` strips executable/plugin-loading overrides from git-cloned themes.

If you also want to use the upstream plugins directly on your machine, you can place either file in `~/.config/omarchy/themes/solarized-osaka-dark/` locally:

**`neovim.lua`**
```lua
return {
	{
		"craftzdog/solarized-osaka.nvim",
		priority = 1000,
	},
	{
		"LazyVim/LazyVim",
		opts = {
			colorscheme = "solarized-osaka",
		},
	},
}
```

**`vscode.json`**
```json
{
  "name": "Solarized Osaka",
  "extension": "sherloach.solarized-osaka"
}
```

## Credits

- Palette inspired by [craftzdog/solarized-osaka.nvim](https://github.com/craftzdog/solarized-osaka.nvim)
- Built for [Omarchy](https://omarchy.org)
