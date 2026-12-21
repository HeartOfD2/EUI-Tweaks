# Changelog

## 0.4.5 (2026-12-21)

- Item count: whether the count sits in the top right corner or on its own line now depends only on the tooltip's own
  lines, so the same item always shows it in the same place.
- Zone text: switching it off gives EllesmereUI's "Display Sub Zone" back even when a profile's minimap settings were
  missing at the time of an earlier switch-off.

## 0.4.4 (2026-12-21)

- Tested with EllesmereUI 10.2.3.
- Fixed: with EllesmereUI 10 the icon search bar covered part of Quickdraw's own icon picker; it now shows only for the macro page.
- ColorRewrite looks only through the EllesmereUI settings that hold colors, so EllesmereUI 10's chat history no longer turns up in the hit list.

## 0.4.3 (2026-12-01)

- Fixed: the icon search works again with EllesmereUI 9.9, which replaced the macro page's own icon picker with one shared picker. The search bar shows only for the macro page; other pages that use the picker (bag categories) keep EllesmereUI's own grid.
- Fixed: ColorRewrite with "Active profile" no longer touches every profile when the active one can't be determined.
- Fixed: the sub zone box follows EllesmereUI when it rebuilds its minimap zone text.
- Fixed: copy chat timestamps stay with their lines after the tweak was off for a while.
- Fixed: the item count moves to a line at the bottom when it does not fit next to a long item name.
- Fixed: the icon category filter tries loading its data again if that was refused in combat.

## 0.4.2 (2026-11-19)

- Fixed: EUI Tweaks no longer makes the EllesmereUI "Unit Frames" entry unclickable. The TOC listed EllesmereUI Options as an optional dependency, which loaded that load-on-demand addon at startup, too early for EllesmereUI to register the Unit Frames page.

## 0.4.1 (2026-11-14)

- Fixed: ColorRewrite "Replace and reload" and "Undo" now ask for the reload first, as WoW Forever requires.
- Fixed: the camera zoom keys follow changes in the key bindings at once, without a reload.
- Fixed: the ColorRewrite hit list no longer creates new frames on every rebuild.
- Internal: all EllesmereUI access is kept in one adapter file.

## 0.4.0 (2026-11-10)

- New: language choice (Tweaks+ > General): Automatic, English or Deutsch, applied after /reload. Spell, item and zone names stay in the game's language.
- Hide chat: with EllesmereUI Chat the chat, its tab strip and panels now vanish at once. The new option "Fade" (off by default) brings back EllesmereUI's own one-second fade.
- Fixed: the zone text and hide chat settings follow EllesmereUI profile switches (the sub zone setting is kept per profile, a chat override no longer stays behind in the old profile or after a crash).
- Fixed: fast zoom on a keyboard key zoomed twice per press.
- Fixed: the icon search found spells with IDs above 40000 only by icon name; names are now indexed up to ID 1,600,000 without stalling the game.
- Fixed: the copy chat window could be changed with Backspace, Delete, cut and paste.

## 0.3.0 (2026-11-06)

- Tweaks > Item count: stackable items show in the top right corner of the tooltip how many of them this character
  has, all stacks added up, with the split between bags and bank once the bank holds some. A format field sets the
  text around the number: `[{count}]` shows `[20]`, `{count} pcs` shows `20 pcs`. Off by default.

## 0.2.0 (2026-11-05)

- **The icon search matches this game again.** Its icon data had been built from a Retail client: it offered about 2,500 icons World of Warcraft: Forever does not have (empty tiles in the filter) and was missing the ones Forever brought. It is now built from the Forever client, 30,550 icons.
- Tweaks > Window reset: a key binding (game key bindings > AddOns > EUI Tweaks) resets the window under the
  mouse to its default position and zoom, like "Reset Specific Window" of EllesmereUI's Shifter. Asks first by
  default; "Reset without asking" reloads at once.

## 0.1.0

- First version.
- Options in the EllesmereUI panel, section "Tweaks+" (Tweaks, Extensions, ColorRewrite).
- Tweaks: fast camera zoom, hide chat (button in the EllesmereUI accent or a picked color), a better copy-chat window
  behind EllesmereUI's Copy Chat button (search, timestamps, channel colors, font size; all text selected on opening).
- Tweaks > Zone text: the sub zone in a second box at the EllesmereUI minimap zone text, with position and X/Y offset.
- Extensions: search and category filter for EllesmereUI's macro "Choose Icon" window (icon data loads on demand).
- ColorRewrite: find one color everywhere in the EllesmereUI settings and replace it, with undo.
