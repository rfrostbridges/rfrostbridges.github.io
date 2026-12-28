---
title: Keymode commands
---

<p><a href="/keymode/">Keymode</a> › Commands</p>

<h1 id="keymode-commands" style="display: flex; align-items: center; gap: 12px"><img src="/keymode/icon.png" width="48" height="48" alt="" style="flex: none; border-radius: 11px"><span>Keymode commands</span></h1>

The commands in Keymode 1.0.3, as its own Help lists them. For other questions, see the [Guide](guide).

## Start here

<p>Normal mode, where Keymode opens, turns keys into commands. Insert mode types text. Visual mode selects. Esc always returns to normal mode. Put a number first to repeat: 3w moves three words, 2dd deletes two lines.</p>

<table>
<tr><td><code>Esc</code></td><td>back to normal mode; it also brings the key row back to its start</td></tr>
<tr><td><code>tap INSERT or VISUAL</code></td><td>the mode name at the bottom left leaves insert or visual mode, as Esc does</td></tr>
<tr><td><code>Ctrl-[</code></td><td>the same as Esc, for a keyboard with no Esc key</td></tr>
<tr><td><code>tap the file name</code></td><td>at the top: open or switch files</td></tr>
<tr><td><code>i</code> <code>a</code></td><td>insert before, after the cursor</td></tr>
<tr><td><code>I</code> <code>A</code></td><td>insert at the start, end of the line</td></tr>
<tr><td><code>o</code> <code>O</code></td><td>new line below, above</td></tr>
<tr><td><code>v</code> <code>V</code></td><td>select by character, by line</td></tr>
</table>

## Move

<table>
<tr><td><code>h j k l</code></td><td>left, down, up, right</td></tr>
<tr><td><code>w</code> <code>b</code> <code>e</code></td><td>next word, back a word, end of word</td></tr>
<tr><td><code>ge</code></td><td>end of the previous word</td></tr>
<tr><td><code>W</code></td><td>next word, counting punctuation as part of it</td></tr>
<tr><td><code>0</code> <code>^</code> <code>$</code></td><td>start of line, first letter, end of line</td></tr>
<tr><td><code>gg</code> <code>G</code></td><td>first line, last line</td></tr>
<tr><td><code>fx</code> <code>tx</code></td><td>to the next x on the line, or just before it</td></tr>
<tr><td><code>;</code></td><td>repeat the last f or t</td></tr>
<tr><td><code>%</code></td><td>matching bracket, or the partner of an HTML tag</td></tr>
<tr><td><code>&#123;</code> <code>&#125;</code></td><td>previous, next paragraph</td></tr>
<tr><td><code>H</code> <code>M</code> <code>L</code></td><td>top, middle, bottom of the screen</td></tr>
<tr><td><code>Ctrl-d</code> <code>Ctrl-u</code></td><td>half a page down, up</td></tr>
<tr><td><code>Ctrl-f</code> <code>Ctrl-b</code></td><td>a page down, up</td></tr>
<tr><td><code>zt</code> <code>zz</code> <code>zb</code></td><td>scroll so this line is at the top, middle, bottom</td></tr>
<tr><td><code>50G</code></td><td>go to line 50</td></tr>
<tr><td><code>*</code></td><td>next match of the word under the cursor</td></tr>
</table>

## Delete

<p>Deleted text is kept, so p pastes it back.</p>

<table>
<tr><td><code>x</code> <code>X</code></td><td>character under, before the cursor</td></tr>
<tr><td><code>dw</code> <code>d2w</code></td><td>a word, two words</td></tr>
<tr><td><code>dd</code> <code>2dd</code></td><td>a line, two lines</td></tr>
<tr><td><code>D</code> <code>d$</code></td><td>to the end of the line</td></tr>
<tr><td><code>d0</code></td><td>to the start of the line</td></tr>
<tr><td><code>dtx</code></td><td>up to the next x</td></tr>
</table>

## Change

<table>
<tr><td><code>cw</code></td><td>change a word</td></tr>
<tr><td><code>cc</code> <code>C</code></td><td>change the line, or the rest of it</td></tr>
<tr><td><code>s</code> <code>S</code></td><td>replace a character, a whole line</td></tr>
<tr><td><code>rx</code></td><td>replace one character with x</td></tr>
<tr><td><code>R</code></td><td>type over text until Esc</td></tr>
<tr><td><code>~</code></td><td>swap upper and lower case</td></tr>
<tr><td><code>gUiw</code> <code>guiw</code></td><td>upper case, lower case a word</td></tr>
<tr><td><code>J</code></td><td>join the next line onto this one</td></tr>
<tr><td><code>Ctrl-a</code> <code>Ctrl-x</code></td><td>add, subtract one from a number</td></tr>
<tr><td><code>&gt;&gt;</code></td><td>indent the line</td></tr>
</table>

## Copy and paste

<table>
<tr><td><code>yy</code> <code>yw</code></td><td>copy a line, a word</td></tr>
<tr><td><code>p</code> <code>P</code></td><td>paste after, before</td></tr>
<tr><td><code>xp</code></td><td>swap two characters</td></tr>
<tr><td><code>ddp</code></td><td>swap two lines</td></tr>
<tr><td><code>"ayy</code> <code>"ap</code></td><td>copy a line into register a, paste from it</td></tr>
<tr><td><code>"+y</code> <code>"+p</code></td><td>copy to, paste from the iPhone clipboard</td></tr>
<tr><td><code>Paste key</code></td><td>paste from the iPhone clipboard, in any mode</td></tr>
<tr><td><code>Ctrl-r then +</code></td><td>in insert mode: paste from the iPhone clipboard (Ctrl-r then " for the last yank)</td></tr>
</table>

## Undo and repeat

<table>
<tr><td><code>u</code></td><td>undo</td></tr>
<tr><td><code>Ctrl-r</code></td><td>redo</td></tr>
<tr><td><code>.</code></td><td>repeat the last change</td></tr>
<tr><td><code>qa ... q</code></td><td>record a macro into a, keys until the second q</td></tr>
<tr><td><code>@a</code></td><td>play it back</td></tr>
<tr><td><code>@:</code></td><td>repeat the last : command, for example a :s on the next line</td></tr>
<tr><td><code>@@</code></td><td>repeat the last @: or @a again</td></tr>
</table>

## Folding

<p>Folds follow the file itself: in code, a line folds the lines below it that are indented further; in Markdown, a heading folds its section. The hidden lines show as a tappable ellipsis. Folds cannot be made by hand (Vim's zf, zd and zE are not available). Folds are forgotten when another file is opened. Deleting or copying a folded line (dd, yy) affects that line only, not the hidden lines.</p>

<table>
<tr><td><code>zc</code></td><td>close the fold around the cursor</td></tr>
<tr><td><code>zo</code></td><td>open the fold on this line</td></tr>
<tr><td><code>za</code></td><td>open it if closed, close it if open</td></tr>
<tr><td><code>zM</code> <code>zR</code></td><td>close every fold, open every fold</td></tr>
</table>

## Start-up file

<p>A file called .keymoderc holds your own settings and key mappings, one command per line. Create it with :e .keymoderc. It is read when Keymode opens and each time the file is saved, or type :rc. Only :set, :syntax, map and unmap commands are allowed. A line that starts with a double quote is a comment. A mistake in one line never stops the others. Settings made here stay until changed, even if the line is removed later.</p>

<table>
<tr><td><code>set sw=2</code></td><td>a setting, as after the colon</td></tr>
<tr><td><code>nnoremap Q dd</code></td><td>a key in normal mode that does something else</td></tr>
<tr><td><code>inoremap jj &lt;Esc&gt;</code></td><td>the same for insert mode</td></tr>
<tr><td><code>:rc</code></td><td>read the file again now</td></tr>
<tr><td><code>:rcerrors</code></td><td>show the faults, one at a time, with the line</td></tr>
</table>

## Inside and around

<p>After d, c or y, i means inside and a means around.</p>

<table>
<tr><td><code>ciw</code> <code>diw</code></td><td>change, delete a word</td></tr>
<tr><td><code>daw</code></td><td>delete a word and a space</td></tr>
<tr><td><code>ci"</code> <code>di"</code> <code>da"</code></td><td>inside quotes, or with the quotes</td></tr>
<tr><td><code>ci(</code> <code>di(</code></td><td>inside round brackets</td></tr>
<tr><td><code>ci&#123;</code> <code>di[</code></td><td>inside braces, square brackets</td></tr>
<tr><td><code>dap</code> <code>dip</code></td><td>a paragraph</td></tr>
</table>

## Select

<p>Press v or V, move, then act on the selection.</p>

<table>
<tr><td><code>d</code> <code>y</code> <code>c</code></td><td>delete, copy, change the selection</td></tr>
<tr><td><code>p</code></td><td>paste over the selection</td></tr>
<tr><td><code>U</code></td><td>upper case the selection</td></tr>
<tr><td><code>Ctrl-v</code></td><td>select a block of columns (tap Ctrl, then v)</td></tr>
<tr><td><code>Ctrl-v ... I</code></td><td>type on every selected line, then Esc</td></tr>
</table>

## Files

<p>Files are ordinary files: Keymode's own folder is in the Files app under On My iPhone, Keymode, and a file opened from elsewhere in Files stays where it is. Tap the file name at the top for the list. Unsaved changes are kept as a draft, so closing Keymode loses nothing. In the list, a new file has a Discard button until it is first saved. To save, close, rename or delete files, tap Select beside them; Rename appears when one file is selected. Closing leaves a file saved; deleting removes it. A file from elsewhere in Files that is closed moves to Recent, where Forget takes it off the list and Clear list empties it; Keymode never deletes or renames those files.</p>

<table>
<tr><td><code>:w</code></td><td>save the file</td></tr>
<tr><td><code>scratch.txt</code></td><td>in the iPhone app: free for good, with every key and command, without the trial or the unlock. If it is deleted or renamed, :e scratch.txt starts a new one. Editing or saving any other file needs the trial or the unlock</td></tr>
<tr><td><code>:wa</code></td><td>save every file with unsaved changes</td></tr>
<tr><td><code>:grep word</code></td><td>find in all files (Find in files in the file list does the same, and can replace)</td></tr>
<tr><td><code>:copen</code> <code>:cnext</code> <code>:cprev</code></td><td>back to the search results, next result, previous result</td></tr>
<tr><td><code>:cclose</code></td><td>clear the search results (the Find screen has a Clear results button too)</td></tr>
<tr><td><code>:w!</code></td><td>save even if the file changed elsewhere</td></tr>
<tr><td><code>:e name</code></td><td>open a file, or start a new one with that name</td></tr>
<tr><td><code>:e!</code></td><td>throw away changes and reload the file</td></tr>
<tr><td><code>:w name</code></td><td>save a copy under another name</td></tr>
<tr><td><code>:saveas name</code></td><td>save under a new name and switch to it</td></tr>
<tr><td><code>:rename name</code></td><td>give the open file a new name</td></tr>
<tr><td><code>:enew</code></td><td>start an empty buffer with no name; :w name saves it</td></tr>
<tr><td><code>:browse</code></td><td>in the iPhone app: open a file from anywhere in Files, where it lives</td></tr>
<tr><td><code>:browse w</code></td><td>in the iPhone app: save as a new file in a place you choose in Files</td></tr>
<tr><td><code>:unlock</code></td><td>in the iPhone app: the free trial, the unlock, and restoring a purchase</td></tr>
<tr><td><code>:q</code> <code>:q!</code></td><td>go to the file list, or throw changes away first</td></tr>
<tr><td><code>Ctrl-6</code> <code>:b#</code></td><td>back to the file you were in before, and again to return (on Keymode's keyboard, Ctrl then 6 in the key row; Ctrl-^ in Vim)</td></tr>
<tr><td><code>:bn</code> <code>:bp</code></td><td>the next, previous open file, in the order they were opened</td></tr>
<tr><td><code>:b name</code></td><td>the open file whose name contains name, for example :b not for notes.md</td></tr>
<tr><td><code>:ls</code></td><td>the file list, as :files</td></tr>
<tr><td><code>:bd</code> <code>:bd!</code> <code>:close</code></td><td>close the file (it stays saved) and open the next open one</td></tr>
<tr><td><code>:bd name</code> <code>:bd one two</code></td><td>close the named open files instead; their unsaved changes stay as drafts</td></tr>
<tr><td><code>:%bd</code></td><td>close every open file</td></tr>
<tr><td><code>:about</code></td><td>version, credits and licences</td></tr>
<tr><td><code>:syntax on</code> <code>:syntax off</code></td><td>turn code colours on or off</td></tr>
<tr><td><code>:set ft=python</code></td><td>choose the language by hand (for example c, python, js, php, swift, asm, sql, mysql or html)</td></tr>
<tr><td><code>:wq</code> <code>ZZ</code></td><td>save, then go to the file list</td></tr>
<tr><td><code>:files</code></td><td>the file list</td></tr>
</table>

## Search and commands

<p>Esc cancels a / or : line. Messages appear in the status line; one that needs reading stays until the next key or a tap on the text.</p>

<table>
<tr><td><code>:messages</code></td><td>the recent messages again, newest last</td></tr>
<tr><td><code>/word</code></td><td>search forward, then press Return</td></tr>
<tr><td><code>n</code> <code>N</code></td><td>next, previous match</td></tr>
<tr><td><code>:w</code></td><td>save</td></tr>
<tr><td><code>:s/old/new/</code></td><td>replace on this line</td></tr>
<tr><td><code>:%s/old/new/g</code></td><td>replace everywhere</td></tr>
<tr><td><code>:%s/old/new/gc</code></td><td>replace, asking about each match: y yes, n no, a all, l this one and stop, q quit</td></tr>
<tr><td><code>:preview</code></td><td>show a Markdown file as a formatted page (the Preview key does the same)</td></tr>
<tr><td><code>:2d</code></td><td>delete line 2</td></tr>
<tr><td><code>:set nu</code></td><td>show line numbers (:set nonu hides them)</td></tr>
<tr><td><code>:set rnu</code></td><td>number lines by distance from the cursor</td></tr>
<tr><td><code>:set nowrap</code></td><td>let long lines run off to the right (:set wrap folds them again)</td></tr>
<tr><td><code>:set cc=80</code></td><td>draw a guide at column 80 (:set cc= removes it)</td></tr>
<tr><td><code>:settings</code></td><td>fonts, colours, text size and more</td></tr>
<tr><td><code>:help</code></td><td>this page</td></tr>
<tr><td><code>:tutor</code></td><td>a fresh copy of the starting text to practise in; typing in it is always free</td></tr>
<tr><td><code>ma</code> <code>'a</code></td><td>set a mark called a, jump back to its line</td></tr>
</table>

## Emacs to Vim

<p>Rough equivalents. In Emacs, kill is cut and yank is paste. In Vim, delete is cut and yank is copy.</p>

<table>
<tr><td><code>C-f</code> <code>C-b</code></td><td>l  h</td></tr>
<tr><td><code>C-n</code> <code>C-p</code></td><td>j  k</td></tr>
<tr><td><code>M-f</code> <code>M-b</code></td><td>w  b</td></tr>
<tr><td><code>C-a</code> <code>C-e</code></td><td>0  $</td></tr>
<tr><td><code>M-&lt;</code> <code>M-&gt;</code></td><td>gg  G</td></tr>
<tr><td><code>C-k</code></td><td>D</td></tr>
<tr><td><code>M-d</code></td><td>dw</td></tr>
<tr><td><code>C-d</code></td><td>x</td></tr>
<tr><td><code>C-y</code></td><td>p</td></tr>
<tr><td><code>C-/</code></td><td>u</td></tr>
<tr><td><code>C-s</code></td><td>/</td></tr>
<tr><td><code>C-x C-s</code></td><td>:w</td></tr>
<tr><td><code>C-g</code></td><td>Esc</td></tr>
<tr><td><code>C-SPC, M-w</code></td><td>v, then y</td></tr>
</table>

## This keyboard

<table>
<tr><td><code>Shift</code></td><td>tap for one capital, double-tap to lock</td></tr>
<tr><td><code>Ctrl</code></td><td>tap, then a letter: Ctrl then r is Ctrl-r. It is at the bottom left of the keyboard, beside 123, and in the key row in normal and visual mode</td></tr>
<tr><td><code>^P</code> <code>^N</code></td><td>in insert mode, finish a word from the file; press again for the next choice (the same as Ctrl-P and Ctrl-N)</td></tr>
<tr><td><code>1 to 0</code></td><td>in the key row in normal and visual mode, for counts: 3 then j goes down three lines, 1 0 j ten; 0 on its own goes to the start of the line</td></tr>
<tr><td><code>Swiping the key row</code></td><td>in normal and visual mode each swipe moves on one group and stops with its last key where 0 was: 0, then v, then $, then Paste (in visual mode 0, $, Paste)</td></tr>
<tr><td><code>Backspace, arrows</code></td><td>hold to repeat; the arrows are in the key row in insert mode (h j k l move in normal mode)</td></tr>
<tr><td><code>iPhone keyboard</code></td><td>chosen in Settings, Keyboard: the iPhone's own keyboard instead of Keymode's. It has no Esc or Ctrl key, though some keyboards from the App Store do, and the iPhone may show it as well as Keymode's</td></tr>
<tr><td><code>Bluetooth keyboard</code></td><td>works with either Keyboard setting and is best with Keymode keyboard: put Keymode's keyboard away with its hide key and type; a tap on the text brings it back. Bluetooth keyboards vary, and Keymode cannot promise that every key on every keyboard will work</td></tr>
<tr><td><code>Closing panels</code></td><td>Help, Settings, Files and the other panels put Keymode's keyboard away. On the iPhone alone, close one by touch: its Close button, or in Files the file's name at the top, or a tap on a file. The keys that close a panel (Esc, and others) work only on a Bluetooth keyboard</td></tr>
<tr><td><code>No Esc key</code></td><td>Ctrl-[ does the same as Esc, or tap the mode name (INSERT or VISUAL) at the bottom left</td></tr>
<tr><td><code>Keyboard button</code></td><td>at the right of the key row: puts the keyboard away; the keyboard button in the status line brings it back</td></tr>
<tr><td><code>Settings</code></td><td>font, size, colours, line numbers, and which keyboard to use</td></tr>
</table>

## Settings in more detail

<p>Each setting in Settings can be changed there; the :set and :syntax commands here do the same in normal mode, and can also go in .keymoderc.</p>

<table>
<tr><td><code>On opening</code></td><td>Last file reopens where you left off; Empty page starts with a blank, nameless page, which :w name saves, and Ctrl-6 goes back to the last file</td></tr>
<tr><td><code>:set number</code> <code>:set relativenumber</code> <code>:set nonu</code></td><td>line numbers, relative line numbers, none</td></tr>
<tr><td><code>:set wrap</code> <code>:set nowrap</code></td><td>Long lines: Wrap folds a long line onto the next rows of the screen; Scroll keeps it on one row and lets the page slide sideways</td></tr>
<tr><td><code>:set cc=80</code> <code>:set cc=72,80</code> <code>:set cc=</code></td><td>Guide column: a faint stripe at any column, at two, or none; it helps keep lines to a chosen length</td></tr>
<tr><td><code>Syntax colours</code></td><td>by the file name: C and C++, Python, JavaScript, TypeScript, JSON, PHP, Swift, Rust, Go, Java, C#, Kotlin, Ruby, Lua, Assembly, Shell script, MySQL, SQL, HTML, CSS, XML, Markdown, YAML, TOML, INI and properties, Makefile, Dockerfile and Diff and patch</td></tr>
<tr><td><code>:set ft=python</code> <code>:syntax off</code></td><td>choose the language by hand; turn the colours off</td></tr>
<tr><td><code>:set sw=2</code></td><td>Indentation: the width of a Tab, and of &gt;&gt; and &lt;&lt;</td></tr>
<tr><td><code>:set et</code> <code>:set noet</code></td><td>Indent with spaces, or with tabs; makefiles need real tabs</td></tr>
<tr><td><code>:advanced</code></td><td>Settings, Advanced: Vim's own settings as switches (ignore case, cursor line, scroll offset and more). Each change is written to .keymoderc, which holds your settings and mappings</td></tr>
<tr><td><code>:set ic</code> <code>:set scs</code></td><td>Searches ignore case; with smartcase on as well, a search that has a capital letter matches case. Both are off at first, as in Vim. \c and \C in a pattern decide for that search</td></tr>
<tr><td><code>:set pcre</code> <code>:set nopcre</code></td><td>Patterns in / and :s use Vim's own syntax (\&lt; \&gt; \( \) \| \+ \&#123;2&#125;), as in Vim. :set pcre switches to JavaScript's syntax, where ( ) | + &#123; &#125; need no backslash; :set nopcre goes back</td></tr>
<tr><td><code>:set so=5</code></td><td>Scrolloff: keep 5 lines in view above and below the cursor when it moves</td></tr>
<tr><td><code>:set cul</code></td><td>Cursorline: shade the line the cursor is on</td></tr>
<tr><td><code>:set autopair</code> <code>:set noautopair</code></td><td>Auto-close, in code files only: typing ( [ &#123; or a quote adds the closing one, and Backspace removes both</td></tr>
<tr><td><code>:set clipcopy</code> <code>:set noclipcopy</code></td><td>Copy to iPhone clipboard: y and yy also copy to the iPhone clipboard, for pasting into other apps. p still pastes from Keymode; "+p pastes from the iPhone clipboard</td></tr>
<tr><td><code>Key taps</code></td><td>in the iPhone app: a light tap under your finger for each key, like the iPhone keyboard's own Keyboard Feedback. Keymode cannot read that setting, so it has its own</td></tr>
</table>
