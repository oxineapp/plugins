# oxine plugins

A community gallery of plugins for [Oxine](https://github.com/oxineapp/oxine).

A plugin is a folder with a `manifest.json` and an executable `run` script (any
language with a shebang). Oxine pipes the declared input to `run` on stdin and
acts on its stdout.

## install one

Copy a plugin folder into Oxine's plugins directory, then it shows up in the
Plugins tab:

```
cp -R yarno "$HOME/Library/Application Support/Oxine/Plugins/"
```

(Or open that folder from the Plugins tab and drop it in.)

## manifest

| key | meaning |
|---|---|
| `name` | display name |
| `icon` | SF Symbol name |
| `color` | accent hex |
| `description` | one line shown in the tile |
| `input` | `none` / `clipboard` / `selection` / `argument` |
| `output` | `copy` / `replace` / `show` / `note` |
| `permissions` | advisory list, e.g. `["network"]` |
| `mode` | `instant` / `argument` |

## plugins

- **yarno** — create a fresh yarno meeting room and copy the link.
- **portty** — show what apps are running on what port, with Kill and Force Quit buttons.
