# GlazeWM configuration

My [GlazeWM](https://github.com/glzr-io/glazewm) setup, a tiling window manager for Windows. It starts [Zebar](https://github.com/glzr-io/zebar) as the status bar and uses nine workspaces.

## Keys

| Keys | Action |
|---|---|
| `Alt+H/J/K/L` or arrows | Move focus |
| `Alt+Shift+H/J/K/L` or arrows | Move the window |
| `Alt+U` / `P` | Narrower / wider |
| `Alt+O` / `I` | Taller / shorter |
| `Alt+R` | Resize mode (`Esc` or `Enter` to leave) |
| `Alt+1` to `Alt+9` | Go to a workspace |
| `Alt+S` / `A` / `D` | Next / previous / most recent workspace |
| `Alt+V` | Switch tiling direction |
| `Alt+Shift+Space` | Float the window, centred |
| `Alt+F` / `M` | Fullscreen / minimise |
| `Alt+Enter` | Open WezTerm |
| `Alt+Shift+Q` | Close the window |
| `Alt+Shift+R` | Reload the config |
| `Alt+Shift+P` | Pause all shortcuts |

## Install

```powershell
git clone https://github.com/Ka1Thakkar/glazewm-config.git
Copy-Item glazewm-config\config.yaml $HOME\.glzr\glazewm\config.yaml
```

This replaces your current config, so back it up first. `Alt+Enter` points to WezTerm on my `D:` drive; change that path in `config.yaml` to match yours. Restart GlazeWM or press `Alt+Shift+R` to apply it.
