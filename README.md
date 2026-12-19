# rex-password

Type passwords from the [`rexpass`](https://github.com/md2perpe/rexpass) command-line vault into [Rex](https://www.superlogical.com/rex) panes, from the command palette.

## Install

1. Install the `rexpass` command (Python 3.11+, version 0.1.0 or newer) and create a vault:
   ```bash
   pipx install git+https://github.com/md2perpe/rexpass.git
   rexpass init
   ```
2. Install the plugin by cloning it where Rex plugins live:
   ```bash
   git clone https://github.com/md2perpe/rex-password ~/.config/rex/plugins/rex-password
   ```
3. Load it in `~/.config/rex/init.lua`, then run `rex config check && rex config reload`:
   ```lua
   require("plugins.rex-password")
   ```

The plugin binds no keys. Every action is in the command palette; to bind keys yourself:

```lua
rex.bind("cmd+shift+p", "rexpass_type")
rex.bind("cmd+shift+l", "rexpass_login")
```

## Actions

| Action | What it does |
| --- | --- |
| `rexpass_type` | Pick an entry, type its password into the current pane. |
| `rexpass_type_enter` | Same, then press Enter. |
| `rexpass_login` | Pick an entry, type username, then password. |
| `rexpass_unlock` | Open a pane that asks for the master password (or the GPG passphrase, depending on the backend). |
| `rexpass_add` | Ask for a name and username, then generate or type a password and save the entry. |
| `rexpass_lock` | Lock the vault and say so in the palette. |

If the vault is locked, the pickers show an "unlock" row first.

## Options

All options are optional; `require("plugins.rex-password")` alone works.

```lua
require("plugins.rex-password").setup{
  bin         = "/Users/me/.local/bin/rexpass",       -- default: found automatically (see below)
  creator     = "com.superlogical.terminal",          -- default; block creator that receives the typing
  flavor      = "com.superlogical.terminal.shell",    -- default; block flavor of the unlock/add pane
  methods     = { "write", "input" },                 -- default; typing methods, tried in this order
  split       = { direction = "vertical", side = "after", ratio = 0.75 },  -- default; where the pane opens
  min_version = "0.1.0",                              -- default; refuse an older `rexpass`
}
```

The `REXPASS_BIN` environment variable sets `bin` too.

## What it runs and reads

- It runs only the `rexpass` command, with `rex.exec`, and a pane that runs `rexpass unlock`/`rexpass add`.
  It checks `rexpass --version` once per session.
- To find `rexpass` it looks for the file in `~/.local/bin`, `~/bin`, `/opt/homebrew/bin` and `/usr/local/bin`.
  If it is not there it runs your login shell once (`$SHELL -lic 'command -v rexpass'`). Set `bin` to skip this.
- The picker only sees entry names, usernames and URLs. When you choose an entry, the password is fetched from
  the unlock agent and typed into the pane with `rex.block.call`. So the password does pass through Lua, but it
  is never logged, shown, or kept after the call.
- It reads no files besides checking that `rexpass` exists in the folders above.

The vault, the encryption and the backends (`file`, `pass`, macOS keychain) are all in
[`rexpass`](https://github.com/md2perpe/rexpass).

## Tests

```bash
pip install lupa git+https://github.com/md2perpe/rexpass.git
python -m unittest discover tests
```

The tests run `init.lua` in Lua 5.1 against a mock of the documented Rex API and the real `rexpass` command.

## License

[MIT](LICENSE)
