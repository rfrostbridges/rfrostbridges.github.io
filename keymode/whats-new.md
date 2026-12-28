---
title: What's new in Keymode
---

<p><a href="/keymode/">Keymode</a> › What’s new</p>

<h1 id="whats-new-in-keymode" style="display: flex; align-items: center; gap: 12px"><img src="/keymode/icon.png" width="48" height="48" alt="" style="flex: none; border-radius: 11px"><span>What’s new in Keymode</span></h1>

## 1.0.3 (22 December 2026)

- `scratch.txt`, the file Keymode opens with, is now free for good. Type in it, use every command and
  save it, with no trial and no time limit. To edit your other files, start the free 14-day trial or
  unlock Keymode.
- The unlock now costs less. It is still a single purchase, with no subscription.
- `:tutor` opens a fresh copy of the starting text to practise in.
- Once the trial starts, its panel closes and you go straight back to your text.
- `v$` followed by `d`, `c`, `y` or `x` takes in the line break, as in Vim.
- Replacing across all your files now keeps to the files you can edit.
- About has a Thanks section and a link to rate Keymode. Keymode may also ask for a rating once you have
  saved files on three different days.

## 1.0.2 (13 December 2026)

- Keymode now opens on the editor, so you can look around before starting the free trial. Moving,
  searching and selecting work straight away, and the trial panel opens the first time you try to edit.
- The trial panel is shorter and simpler.
- While you type a `:` command or a `/` search, the text no longer shows a second cursor, just as in Vim.

## 1.0.1 (12 November 2026)

- Undo works as it does in Vim: one `u` undoes a whole command, or everything typed in one insert,
  including after `o`, `O` and `c`.
- Search and replace use Vim's own pattern syntax, so word boundaries, groups and alternatives work as
  Vim users expect. `:set pcre` switches to JavaScript patterns if you prefer them.
- New commands: `:t` and `:copy`, `:m` and `:move`.
- Fixed: `:j` with a range, indenting leaving empty lines empty, the ampersand in a replacement, and the
  whitespace pattern matching a line break.
- New in Settings: Advanced, with Vim's own settings as switches: ignore case, smartcase, scrolloff and
  cursor line. Each change is saved in `.keymoderc`, and you can still edit that file by hand.
- A long command or search wraps upwards, so you can see what you are typing, and the command-line key
  row has more symbols.
- Help has a Copy address button, for writing to support from any email service, and notes on closing
  panels by touch and on search patterns. Support is now at robertfb-apps@posteo.uk.

## 1.0.0 (9 November 2026)

The first release.

- A vim-style editor for iPhone: normal, insert and visual mode, counts, text objects, registers,
  macros, search and replace, and folding.
- Its own keyboard with Esc and Ctrl, and a key row that changes with the mode. In normal mode it
  starts with the digits for counts, and each swipe stops in the same place.
- Files edited where they live: Keymode's own folder, iCloud Drive, or other apps through the
  Files app. Nothing is copied, and unsaved changes are kept as drafts.
- Find and replace across all files, word completion, and a Markdown preview.
- Syntax colours for 28 languages, six colour themes, and six fonts.
- Works with Bluetooth keyboards and VoiceOver.
- A 14-day free trial, then a one-off unlock. No subscription, no adverts, and no data collected.
