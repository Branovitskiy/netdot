# Changelog

## 2026-12-11
- The icon tests the shield for real on every check instead of trusting the
  state file. A leak turns it red, is written to the journal and makes NetDot
  apply the rules again.
- A broken `config.env` no longer switches the shield off: the helper falls
  back to the last copy that loaded (helper version 6).
- Menu: three modes with a check mark instead of "Включить / Выключить
  интернет". Turning the shield off asks for confirmation.

## 2026-11-29
- Fixed a crash caused by overlapping checks; launchd restarts the app if it
  dies.
- The menu bar shows the icon only, no word next to it.

## 2026-11-27
- Journal `netdot.log`: one line per check, for finding out afterwards why the
  internet was gone.

## 2026-11-15
- Five icons, hover card with a legend, first public version.
