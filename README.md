# concierge

Your Claude Code accounts and their limits in a row at the top of tmux. A click moves every open session to another
account, conversations included.

```
── work  5h 27% ↻ 1h 31m · week 10% ↻ 4d 22h   home  5h 0% · week 2% ↻ 1d 0h ──────────
```

- **Limits at a glance**: the 5-hour and the weekly window of each account, with the time left until they start again. The
  percentages go from green to red little by little: the first step is at 50%, full red at 85%. Where the row
  doesn't fit, only the percentages stay.
- **One click to switch.** The open sessions follow in about 30 seconds, all together.
- **Long sessions first.** After a switch the next message re-reads the whole chat, on the limits of the new account. When
  a session is over 150,000 tokens, the click opens a menu: save the long sessions and then switch, or switch now.
- **Themes** for the row and its menus, the same as intercom's and lobby's.
- **A reminder at 85%**, while there is still quota to save them.
- One Python file, standard library only, and a tmux config.
- **On its own or together** with [intercom and lobby](#with-intercom-and-lobby).

[claude-swap](https://github.com/realiti4/claude-swap) holds the logins and does the switch: concierge reads its list and
runs it, and never sees a login.

Needs tmux 3.7 or later (the first with buttons in the pane border), Python 3.9 or later and claude-swap. Built and used on macOS; Linux should work but is untested.

## Install

```sh
brew install subfighter3/tap/concierge
uv tool install claude-swap
```

then add to `~/.tmux.conf` the `source-file` line brew prints. Without Homebrew, clone this repository and add

```tmux
source-file ~/src/concierge/tmux.conf
```

with the real path of the clone. Then `tmux source-file ~/.tmux.conf`.

The accounts go in claude-swap: `cswap add` saves the one you are signed in to, `cswap login` adds another.
A click on the active account gives them short names for the row.

Claude Code asks what to do when an open session finds another account. To let the sessions follow by themselves:
`cswap config set claude.disableAccountDialog true`.

## Settings

Click the active account to rename the accounts and choose the theme: the row and the menu wear each theme as you move over
it, and Esc puts yours back. The names are claude-swap's aliases, so they work in
`cswap` too: letters, digits, `.`, `-` and `_`; an empty name goes back to the email's.

The rest is in `~/.config/concierge/config.ini`:

```ini
[concierge]
# auto (intercom's colours, or lobby's, otherwise dusk), dusk, claude, ember, ocean, forest, violet, mono
theme = auto
# what "save, then switch" types in a long session
save = /compact
```

The save command is typed only in sessions that are waiting for you with nothing at the prompt. Those in the background are
opened in a hidden window for that time. The account changes when they have finished, or not at all if one is still working
after 15 minutes. If a session is saved but still long, concierge tells you: go on in a new chat there.

With a save command of your own the menu has one more entry, which types `/compact` in the sessions still long after it. The
chat goes on from a summary, so Claude can lose details.

The row is tmux's pane border, so concierge sets `pane-border-status`, `pane-border-format` and the colours of the borders.

## With intercom and lobby

Three tools for tmux and Claude Code, made to work on their own or together:

- [lobby](https://github.com/stosumarte/lobby) is the room every new tab opens in: a launcher for your shell, Claude and
  your projects;
- [intercom](https://github.com/stosumarte/intercom) is the tab bar and the window menu, for the mouse, the keyboard and
  the fingers;
- concierge is the row with the Claude accounts and their limits.

None of them needs the others, and each has its own config file. Together they share the look: with `theme = auto` concierge
takes intercom's colours and follows them live, or lobby's if you use only that.

## Good to know

- Without the mouse: `concierge switch 2`.
- At 100% a session can't save itself: start a new one after the switch.
- It works on the login in `~/.claude`. Sessions started with another `CLAUDE_CONFIG_DIR` keep their own.
- `concierge --check` runs the self-checks and prints what it sees, without changing anything.

## License

GPL-3.0
