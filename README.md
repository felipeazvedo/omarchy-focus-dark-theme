# Focus Dark

![Focus Dark on Omarchy](preview.png)

An [Omarchy](https://omarchy.org/) theme based on the palette of **Dark Modern**, the default dark theme of Visual Studio Code. Its light companion is [Focus Light](https://github.com/felipeazvedo/omarchy-focus-light-theme).

> This is an unofficial community theme. It is not affiliated with, sponsored by, or endorsed by Microsoft. Visual Studio Code and VS Code are trademarks of Microsoft Corporation.

## Installation

```bash
omarchy theme install https://github.com/felipeazvedo/omarchy-focus-dark-theme
```

Or from the desktop: open the Omarchy menu (`Super + Space`) → **Install** → **Style** → **Theme**, and paste the URL above.

Omarchy installs the theme as `focus-dark` and applies it right away. To switch back to it later, pick **Focus Dark** in the theme picker (`Super + Ctrl + T`) or run:

```bash
omarchy theme set focus-dark
```

Update it with `omarchy theme update`, and remove it with `omarchy theme remove focus-dark`.

## Palette

The colors are those of VS Code's Dark Modern theme and integrated terminal, as set in [`colors.toml`](colors.toml).

| Key | Color |
|---|---|
| `background` | `#1f1f1f` |
| `dark_background` | `#181818` |
| `darker_background` | `#141414` |
| `lighter_background` | `#2b2b2b` |
| `selection` | `#264f78` |
| `foreground` | `#cccccc` |
| `dark_foreground` | `#9d9d9d` |
| `light_foreground` | `#d4d4d4` |
| `bright_foreground` | `#e5e5e5` |
| `muted` | `#6e7681` |
| `accent` | `#0078d4` |

| Color | Normal | Bright |
|---|---|---|
| red | `#cd3131` | `#f14c4c` |
| orange | `#ce9178` | — |
| yellow | `#e5e510` | `#f5f543` |
| green | `#0dbc79` | `#23d18b` |
| cyan | `#11a8cd` | `#29b8db` |
| blue | `#2472c8` | `#3b8eea` |
| magenta | `#bc3fbc` | `#d670d6` |
| brown | `#74513a` | — |

## What's included

| File | Purpose |
|---|---|
| `colors.toml` | The palette. Omarchy generates the colors for the terminal, Hyprland, the bar, btop and other apps from it. The ANSI colors are those of the VS Code integrated terminal. |
| `vscode-theme.json` | The complete Dark Modern theme (UI and syntax colors), with its Dark+ inheritance resolved into a single file. |
| `vscode.json` | Points VS Code to the built-in `Default Dark Modern` theme, with no extension to install. |
| `neovim.lua` | Sets LazyVim up with [`Mofiqul/vscode.nvim`](https://github.com/Mofiqul/vscode.nvim). |
| `icons.theme` | `Yaru-blue-dark` icons. |
| `backgrounds/` | Two 4K (3840×2160) wallpapers: faceted geometry and wave ribbons. Cycle them with `omarchy theme bg next`. |
| `backgrounds/intros/` | A short intro for each wallpaper, a sweep of light that ends on the still, played when you log in and when you switch to the theme. Turn intros off or on with `omarchy theme bg intro toggle`. |

## Installing from the repository: Neovim and VS Code

For security, Omarchy ignores `neovim.lua` and `vscode.json` in themes installed from a git repository, because those files run code or install extensions. In practice:

- **VS Code** gets the theme generated from this repo's `vscode-theme.json` (listed as "Omarchy" in the theme picker), which has the same colors as Dark Modern. Nothing to do.
- **Neovim** gets a generic theme generated from `colors.toml`. For the VS Code look, add the plugin yourself in `~/.config/nvim/lua/plugins/vscode.lua` with the contents of this repo's [`neovim.lua`](neovim.lua).

### Using the theme from a local clone

If you keep the theme in your own clone, don't clone it inside `~/.config/omarchy/themes/`: the `.git` folder makes Omarchy treat it as a third-party theme and ignore the files above. Clone it elsewhere and create a symbolic link. Through the link, Omarchy treats the theme as your own and uses every file:

```bash
git clone https://github.com/felipeazvedo/omarchy-focus-dark-theme ~/src/omarchy-focus-dark-theme
ln -s ~/src/omarchy-focus-dark-theme ~/.config/omarchy/themes/focus-dark
omarchy theme set focus-dark
```

## License

MIT, see [`LICENSE`](LICENSE). `vscode-theme.json` and the colors in `colors.toml` are derived from the `theme-defaults` extension of [Visual Studio Code](https://github.com/microsoft/vscode), © Microsoft Corporation, MIT License; the full notice is in `LICENSE`.
