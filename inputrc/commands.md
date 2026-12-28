---
title: Inputrc commands
---

<p><a href="/inputrc/">Inputrc</a> › Commands</p>

<h1 id="inputrc-commands" style="display: flex; align-items: center; gap: 12px"><img src="/inputrc/icon.png" width="48" height="48" alt="" style="flex: none; border-radius: 11px"><span>Inputrc commands</span></h1>

The keys and commands in Inputrc 1.0.0, as its own Help lists them. For other questions, see the [Guide](guide).

## Start here

<p>Inputrc is a text editor worked by keys. Whatever you type goes into the text; the commands are on Ctrl and Meta. It edits and saves text and code; it does not run, compile or check programs.</p>

<p>How keys are written: C-f means Ctrl and f together. M-f means Meta and f: on a Bluetooth keyboard, hold Alt (Option on Apple's keyboards) and press f; on the phone, tap Meta on the key row, then f; or press Esc and then f. C-x C-s means C-x, then C-s. RET is Return, DEL is Backspace, SPC is the space bar and TAB is Tab.</p>

<table>
<tr><td><code>C-g</code></td><td>stop: a key half typed, a search, a question at the bottom, a long command</td></tr>
<tr><td><code>M-x</code></td><td>run a command by its name; TAB completes the name</td></tr>
<tr><td><code>ESC ESC ESC</code></td><td>get out of a question or a search, or turn the highlight off</td></tr>
<tr><td><code>C-h C-h</code></td><td>this Help (C-h ? too, or More on the mode line, then Help)</td></tr>
<tr><td><code>C-h k</code></td><td>then any key: what it does, with its rows of this Help on a card. A tap or the next key puts the card away; In Help opens Help there</td></tr>
<tr><td><code>C-h c</code></td><td>then any key: the name of the command it runs, at the bottom. C-u C-h c types that into the text</td></tr>
<tr><td>Done</td><td>closes Help or Settings, as a swipe down does; on a Bluetooth keyboard, q, Esc or C-g too</td></tr>
</table>

## The phone's keyboard and the key row

<p>Above the keyboard is Inputrc's row of keys: Ctrl and Meta at the left, C-g at the right. The middle changes with what you are doing, to offer the keys that can come next, each with a word under it. Slide the middle sideways when there are more than fit.</p>

<table>
<tr><td>Ctrl  Meta</td><td>tap once: for the next key only; tap twice: held until tapped again; both lit make C-M-</td></tr>
<tr><td>Ctrl, then x</td><td>C-x: Ctrl on the row, then a letter on the keyboard</td></tr>
<tr><td>Meta</td><td>while lit, the row offers the Meta keys whose characters are hard to reach on the phone: M-&lt;, M-&gt;, M-% and others</td></tr>
<tr><td>Tab  ← ↓ ↑ →  Esc</td><td>at rest; hold an arrow to repeat it</td></tr>
<tr><td>Keys</td><td>on the mode line: puts the phone's keyboard away, or brings it back. A swipe down over the text puts it away too, and a tap on the text brings it back</td></tr>
<tr><td>A tap on the text</td><td>moves point there. A highlight that is on stays on and stretches to the tap</td></tr>
</table>

## A Bluetooth keyboard

<p>The quickest way to work. Ctrl is Control, and Meta is Alt (Option on Apple's keyboards). The key row stays at the foot of the screen, to show what can come next. If Esc turns the screen blue, the iPhone's Full Keyboard Access is on; Inputrc works best with it off.</p>

<table>
<tr><td>Caps Lock</td><td>can be made a second Ctrl key, nearer the letters: in the iPhone's Settings app, General, Keyboard, Hardware Keyboard, Modifier Keys</td></tr>
<tr><td><code>ESC</code></td><td>then a key: the same as M- with that key</td></tr>
<tr><td><code>C-[</code></td><td>the same as Esc, for a keyboard without one</td></tr>
<tr><td><code>C-i</code></td><td>the same as TAB</td></tr>
<tr><td><code>C-m</code></td><td>the same as RET</td></tr>
<tr><td><code>PageDown</code></td><td>PageDown: forward a screen</td></tr>
<tr><td><code>PageUp</code></td><td>PageUp: back a screen</td></tr>
<tr><td><code>Home</code></td><td>Home: the start of the line</td></tr>
<tr><td><code>End</code></td><td>End: the end of the line</td></tr>
</table>

## Moving

<table>
<tr><td><code>C-f</code> <code>C-b</code></td><td>forward, back a character (→ ←)</td></tr>
<tr><td><code>C-n</code> <code>C-p</code></td><td>the next, the previous line (↓ ↑)</td></tr>
<tr><td><code>C-a</code> <code>C-e</code></td><td>the start, the end of the line</td></tr>
<tr><td><code>M-m</code></td><td>the first character on the line that is not a space</td></tr>
<tr><td><code>M-f</code> <code>M-b</code></td><td>forward to the end of a word, back to its start</td></tr>
<tr><td><code>M-e</code> <code>M-a</code></td><td>the end, the start of the sentence (one ends at . ? or ! followed by two spaces or the end of a line). In C, C++ and JavaScript, of the statement; in shell, of the command</td></tr>
<tr><td><code>M-&#125;</code> <code>M-&#123;</code></td><td>forward, back a paragraph</td></tr>
<tr><td><code>M-&lt;</code> <code>M-&gt;</code></td><td>the start, the end of the text; the mark is left where you were</td></tr>
<tr><td><code>M-g g</code></td><td>go to a line by its number; C-u M-g g, a line in the buffer you were in before</td></tr>
<tr><td><code>M-g c</code></td><td>go to a character by its position</td></tr>
<tr><td><code>M-g TAB</code></td><td>go to a column</td></tr>
</table>

## Scrolling

<p>With a number first (C-u 3 C-v), C-v and M-v scroll that many lines.</p>

<table>
<tr><td><code>C-v</code> <code>M-v</code></td><td>forward, back a screen; two lines of the last screen stay in view</td></tr>
<tr><td><code>C-l</code></td><td>point's line to the middle of the screen; again, to the top; again, to the bottom</td></tr>
<tr><td><code>M-r</code></td><td>point to the middle line of the screen; again, the top line; again, the bottom</td></tr>
</table>

## Searching

<p>Searching is often the quickest way to move: C-s, a few letters, and you are there. Any key that is not part of the search ends it, then does its own job from there. A search in small letters ignores case; one with a capital letter in it matches case exactly. A space matches any run of spaces and tabs.</p>

<table>
<tr><td><code>C-s</code> <code>C-r</code></td><td>search forward, back as you type; again, the next or previous match. At the last one, once more goes round from the other end</td></tr>
<tr><td><code>C-s C-s</code></td><td>search again for what you looked for last</td></tr>
<tr><td><code>C-M-s</code> <code>C-M-r</code></td><td>search forward, back for a regexp (see Regexps)</td></tr>
<tr><td><code>M-s w</code></td><td>search for words, whatever lies between them</td></tr>
<tr><td><code>M-s _</code></td><td>search for a name whole, such as total_count</td></tr>
<tr><td><code>M-s .</code></td><td>search for the name at point</td></tr>
<tr><td><code>M-s o</code></td><td>list the lines that match a regexp, numbered, in place of the text: n and p go to the next and previous line with a match (the text follows), RET or a tap goes to it, g lists again, q goes back. With a number first, that many lines around each; with C-u, just the matches</td></tr>
<tr><td><code>M-g n</code> <code>M-g p</code></td><td>after M-s o, from the text: the next, the previous match in its list, the list staying out of sight; C-u M-g n, the first again</td></tr>
<tr><td><code>DEL</code></td><td>while searching: take back the last step</td></tr>
<tr><td><code>C-w</code></td><td>while searching: add the next word after the match</td></tr>
<tr><td><code>C-y</code></td><td>while searching: add the newest kill</td></tr>
<tr><td><code>M-c</code></td><td>while searching: case on or off</td></tr>
<tr><td><code>M-r</code></td><td>while searching: a regexp, or the text as typed</td></tr>
<tr><td><code>M-e</code></td><td>while searching: edit what you are looking for</td></tr>
<tr><td><code>M-p</code> <code>M-n</code></td><td>while searching: an earlier, a later search</td></tr>
<tr><td><code>M-%</code></td><td>while searching: replace what you are looking for</td></tr>
<tr><td><code>RET</code></td><td>end the search where it is</td></tr>
<tr><td><code>C-g</code></td><td>while searching: go back to where the search began</td></tr>
<tr><td><code>C-x C-x</code></td><td>after a search: back to where it began (the mark is left there)</td></tr>
</table>

## Replacing

<p>From point to the end of the text, or within the region when it is lit. When what you look for is all small letters, case is ignored, and each replacement takes the case of what it replaces: foo to bar turns Foo into Bar and FOO into BAR.</p>

<table>
<tr><td><code>M-%</code></td><td>replace, asking at each match</td></tr>
<tr><td><code>C-M-%</code></td><td>replace a regexp (see Regexps), asking at each match</td></tr>
<tr><td>M-x replace-string</td><td>replace every match without asking</td></tr>
<tr><td>M-x replace-regexp</td><td>replace every match of a regexp without asking</td></tr>
<tr><td>y  SPC</td><td>the answers: replace this one and go on</td></tr>
<tr><td>n  DEL</td><td>leave this one and go on</td></tr>
<tr><td>!</td><td>replace this one and all the rest</td></tr>
<tr><td>.</td><td>replace this one and stop</td></tr>
<tr><td>,</td><td>replace this one and stay, to see the result</td></tr>
<tr><td>^</td><td>back to the match before</td></tr>
<tr><td>q  RET</td><td>stop</td></tr>
</table>

## Regexps

<p>C-M-s, C-M-r, M-s o, C-M-% and M-x replace-regexp read what you type as a regexp (a regular expression). ( ) | &#123; &#125; are ordinary characters; with a backslash, \( \) \| \&#123; \&#125; do the work. To look for a special character itself, put a backslash before it: \. \* \[ \^ \$ \\. Character categories (\c) are not available.</p>

<table>
<tr><td>.</td><td>any character but a line break</td></tr>
<tr><td>*  +  ?</td><td>what comes before: any number of times, once or more, at most once; *?  +?  ?? match as little as they can</td></tr>
<tr><td>\&#123;2\&#125;  \&#123;2,5\&#125;</td><td>what comes before: twice, two to five times</td></tr>
<tr><td>[abc]  [a-z]  [^abc]</td><td>one of these characters, one in a range, any character but these</td></tr>
<tr><td>[[:digit:]]</td><td>a class, inside brackets; also alpha, alnum, upper, lower, space, punct, blank and others</td></tr>
<tr><td>^  $</td><td>the start, the end of a line</td></tr>
<tr><td>\`  \'</td><td>the start, the end of the text</td></tr>
<tr><td>\( \)</td><td>a group: * and the rest apply to all of it, and \1 to \9 refer to it</td></tr>
<tr><td>\(?: \)</td><td>a group that \1 to \9 do not count</td></tr>
<tr><td>\|</td><td>or: foo\|bar finds either</td></tr>
<tr><td>\w  \W</td><td>a character of a word, any other character</td></tr>
<tr><td>\s-  \S-</td><td>a space, tab or line break; any other character</td></tr>
<tr><td>\&lt;  \&gt;  \b</td><td>the start, the end of a word; either</td></tr>
<tr><td>\_&lt;  \_&gt;</td><td>the start, the end of a name, such as total_count</td></tr>
<tr><td>\&amp;</td><td>in a replacement: the whole match</td></tr>
<tr><td>\1 to \9</td><td>in a regexp or a replacement: what group 1 to 9 matched</td></tr>
<tr><td>\#</td><td>in a replacement: how many have been replaced so far, from 0</td></tr>
</table>

## The mark and the region

<p>The region is the text between the mark and point (the cursor). Set the mark, move, and the region is lit; the commands that kill, copy, indent or change case then act on it.</p>

<table>
<tr><td><code>C-SPC</code></td><td>set the mark here; straight after, again: turn the highlight off and keep the mark</td></tr>
<tr><td><code>C-u C-SPC</code></td><td>back to the mark; again, to the mark before it</td></tr>
<tr><td><code>C-x C-x</code></td><td>swap point and the mark</td></tr>
<tr><td><code>C-x h</code></td><td>mark the whole text</td></tr>
<tr><td><code>M-@</code></td><td>mark to the end of the word; again, the next word too</td></tr>
<tr><td><code>M-h</code></td><td>mark the paragraph</td></tr>
<tr><td><code>C-M-SPC</code></td><td>mark the next bracketed group (see Code)</td></tr>
<tr><td><code>C-g</code></td><td>turn the highlight off</td></tr>
</table>

## Kill and yank

<p>Killing is cutting: what is killed goes on the kill ring, and yanking puts it back. Kills made one straight after another join up, so a run of C-k comes back with one C-y. The kill ring is shared by all the open files.</p>

<p>It is joined to the iPhone's clipboard: what you kill or copy here can be pasted in other apps, and C-y brings in what you copied in another app. The iPhone may ask first whether to allow the paste.</p>

<table>
<tr><td><code>C-k</code></td><td>kill to the end of the line; at its end, the line break</td></tr>
<tr><td><code>C-w</code></td><td>kill the region</td></tr>
<tr><td><code>M-w</code></td><td>copy the region to the kill ring, leaving the text</td></tr>
<tr><td><code>M-d</code> <code>M-DEL</code></td><td>kill a word forward, back</td></tr>
<tr><td><code>M-k</code> <code>C-x DEL</code></td><td>kill to the end of the sentence, back to its start</td></tr>
<tr><td><code>M-z</code></td><td>kill up to and including the next of a character you type</td></tr>
<tr><td><code>C-M-w</code></td><td>make the next kill join the one before</td></tr>
<tr><td><code>C-y</code></td><td>yank the newest kill</td></tr>
<tr><td><code>M-y</code></td><td>straight after C-y: the kill before it instead; again, the one before that</td></tr>
<tr><td><code>C-d</code> <code>DEL</code></td><td>delete a character forward, back (not kept)</td></tr>
<tr><td>Ctrl-Shift-DEL</td><td>on a Bluetooth keyboard: kill the whole line</td></tr>
</table>

## Changing text

<table>
<tr><td><code>RET</code></td><td>a new line, indented to suit</td></tr>
<tr><td><code>C-j</code></td><td>a new line with no indenting</td></tr>
<tr><td><code>C-o</code></td><td>a new line after point, staying where you are</td></tr>
<tr><td><code>C-M-o</code></td><td>split the line: the rest drops straight down</td></tr>
<tr><td><code>C-x C-o</code></td><td>on a blank line, delete the blank lines around it but one; on a line of text, the blank lines after it</td></tr>
<tr><td><code>M-^</code></td><td>join this line to the one before</td></tr>
<tr><td><code>M-\</code></td><td>delete the spaces and tabs around point</td></tr>
<tr><td><code>M-SPC</code></td><td>leave one space; again, none; again, as before</td></tr>
<tr><td><code>C-t</code> <code>M-t</code></td><td>swap two characters, two words</td></tr>
<tr><td><code>C-x C-t</code></td><td>swap this line with the one above</td></tr>
<tr><td><code>M-u</code> <code>M-l</code> <code>M-c</code></td><td>a word to capitals, to small letters, with a capital first</td></tr>
<tr><td><code>C-x C-u</code> <code>C-x C-l</code></td><td>the region to capitals, to small letters</td></tr>
<tr><td><code>M-q</code></td><td>fill the paragraph: wrap its lines again at the fill column (70), keeping a prefix such as &gt; or #</td></tr>
<tr><td><code>C-x f</code></td><td>set the fill column; C-u C-x f, point's column</td></tr>
<tr><td><code>C-x .</code></td><td>set the fill prefix: the line's text before point</td></tr>
<tr><td><code>M-/</code></td><td>finish the word from other words in the text, nearest first; again, the next one</td></tr>
<tr><td><code>C-q</code></td><td>type the next key as it is: C-q TAB puts in a tab</td></tr>
<tr><td><code>M-=</code></td><td>count the lines, words and characters in the region, or the whole text</td></tr>
<tr><td><code>C-x =</code></td><td>the character at point, and where point is</td></tr>
</table>

## Code

<p>Inputrc knows C, C++, Python, JavaScript, shell and CSS, chosen by the file's name (.c, .cpp, .py, .js, .sh, .css and so on); anything else is plain text. The language shows at the right of the mode line. In code, TAB indents the line as the language is usually laid out; in plain text, it lines up under the next word of the line above. A bracketed group is everything from an opening bracket to the one that closes it, or a word.</p>

<table>
<tr><td><code>TAB</code></td><td>indent the line; with the region lit, each line in it</td></tr>
<tr><td><code>C-M-\</code></td><td>indent the region</td></tr>
<tr><td><code>C-u TAB</code></td><td>indent the line, and move the rest of the group it starts by as much</td></tr>
<tr><td><code>C-M-q</code></td><td>indent the bracketed group after point</td></tr>
<tr><td><code>M-i</code></td><td>to the next tab stop</td></tr>
<tr><td><code>C-x TAB</code></td><td>move the region's lines sideways: then ← → a column at a time, Shift ← → a tab stop at a time</td></tr>
<tr><td><code>M-;</code></td><td>a comment at the end of the line, or go to the one there; with the region, comment or uncomment it</td></tr>
<tr><td><code>C-x C-;</code></td><td>comment or uncomment the line</td></tr>
<tr><td><code>M-j</code></td><td>a new line, carrying on the comment</td></tr>
<tr><td><code>C-x ;</code></td><td>set the column that comments at the end of a line start at</td></tr>
<tr><td><code>C-M-a</code> <code>C-M-e</code></td><td>back to the start of the function, on to its end; again, the one before, after. In plain text and CSS, a function is a block whose opening bracket is at the left edge</td></tr>
<tr><td><code>C-M-h</code></td><td>mark the function, with the comment above it; again, the next one too</td></tr>
<tr><td><code>C-M-l</code></td><td>bring the function, and the comment above it, into view</td></tr>
<tr><td><code>C-M-f</code> <code>C-M-b</code></td><td>forward, back over a bracketed group; in Python and shell, over a block too</td></tr>
<tr><td><code>C-M-u</code> <code>C-M-d</code></td><td>out of the brackets around point, into the next ones</td></tr>
<tr><td><code>C-M-n</code> <code>C-M-p</code></td><td>forward, back to the next group in brackets</td></tr>
<tr><td><code>C-M-k</code></td><td>kill the next bracketed group</td></tr>
<tr><td><code>C-M-t</code></td><td>swap two bracketed groups</td></tr>
<tr><td><code>M-(</code></td><td>put in ( ) and go between them</td></tr>
<tr><td><code>M-)</code></td><td>go past the next closing bracket</td></tr>
<tr><td>C-c &lt;  C-c &gt;</td><td>Python: move the line or region a level left, right</td></tr>
</table>

## Undo, and repeating

<p>An undo is itself a change: after any other key (C-g, for one), undoing again undoes the undos. With the region lit, undo goes back only through changes inside it.</p>

<p>A count before a command repeats it, or changes what it does. C-x z does the last command again, with the same count; after a question at the bottom line (M-g g, M-%), with the same answer, without asking.</p>

<table>
<tr><td><code>C-/</code> <code>C-x u</code></td><td>undo (C-_ too)</td></tr>
<tr><td><code>C-?</code></td><td>redo: undo the last undo</td></tr>
<tr><td><code>C-u</code></td><td>four times; C-u C-u, sixteen</td></tr>
<tr><td><code>C-u 5</code> <code>M-5</code></td><td>five times</td></tr>
<tr><td><code>M--</code></td><td>backwards: M-- M-d kills the word before point</td></tr>
<tr><td><code>C-x z</code></td><td>do the last command again; then z alone again. C-u 3 C-x z gives it a new count</td></tr>
</table>

## Keyboard macros

<p>A keyboard macro records the keys you type and plays them back, to make the same change in many places. The mode line shows Def while one is being recorded. A key that fails ends the recording there (the keys before it are kept); C-g gives the recording up. Played back, the macro stops at anything that fails, such as a search that finds nothing. C-x C-s works inside a macro; the keys that open the file list, Help or C-x C-w's question stop it. F3 and F4 are on a hardware keyboard's top row (with Fn on Apple's).</p>

<table>
<tr><td><code>C-x (</code> <code>F3</code></td><td>start recording</td></tr>
<tr><td><code>C-x )</code> <code>F4</code></td><td>stop recording</td></tr>
<tr><td><code>C-x e</code></td><td>play the macro back; then e alone again. F4 plays it too</td></tr>
<tr><td><code>C-u 5 C-x e</code></td><td>five times; C-u 0, until something fails (the end of the text, a search that finds nothing)</td></tr>
<tr><td><code>C-u C-x (</code></td><td>play it, then record more onto its end; C-u C-u C-x ( records more without playing</td></tr>
<tr><td><code>C-x q</code></td><td>in a macro: ask each time whether to go on; y goes on, n skips the rest of this time, RET stops</td></tr>
<tr><td><code>C-x C-k r</code></td><td>play the macro once on each line of the region</td></tr>
<tr><td><code>F3</code> <code>C-x C-k TAB</code></td><td>while recording: put in the counter (0 at first) and add 1</td></tr>
<tr><td><code>C-x C-k C-c</code></td><td>set the counter; C-x C-k C-a adds to it; C-x C-k C-f sets its form, such as %03d</td></tr>
<tr><td><code>C-x C-k C-p</code> <code>C-x C-k C-n</code></td><td>an earlier, a later macro (eight earlier ones are kept); C-p or C-n again goes on</td></tr>
<tr><td><code>C-x C-k C-k</code></td><td>play the macro; then C-k alone again</td></tr>
</table>

## Files and buffers

<p>Each open file has a buffer, which keeps its place, its mark and its undo. Changes are saved by themselves as you work, and when you leave Inputrc; C-x C-s saves at once. *scratch* is Inputrc's own page for notes, always there. Settings, At start, chooses what opens when Inputrc starts: the files open last time, or *scratch*.</p>

<table>
<tr><td><code>C-x C-f</code></td><td>the list of files (or Files, on the mode line), to open one or start a new one; open files stay open. Done comes back</td></tr>
<tr><td><code>C-x C-s</code></td><td>save now</td></tr>
<tr><td><code>C-x C-c</code></td><td>save every changed file; then swipe up from the bottom to close Inputrc, as with any app</td></tr>
<tr><td><code>C-x C-w</code></td><td>write the buffer to another file, under a new name, and carry on in that one</td></tr>
<tr><td><code>C-x i</code></td><td>insert another file's text at the cursor, chosen in the file panel; the mark goes after it, so C-x C-x goes to its end. UTF-8 files only</td></tr>
<tr><td><code>C-x b</code></td><td>switch to another buffer; RET alone goes back to the one before; TAB completes the name</td></tr>
<tr><td><code>C-x ←</code> <code>C-x →</code></td><td>back to the buffer shown before, and on back; forward again. C-x z, then z, goes on</td></tr>
<tr><td><code>C-x C-b</code></td><td>the buffer list: d marks a buffer to close, u unmarks, x closes the marked, RET switches to the buffer on the line, q goes back</td></tr>
<tr><td><code>C-x k</code></td><td>close a buffer; the file is never deleted</td></tr>
</table>

## The mode line and the bottom line

<p>The violet mode line shows ** when there are changes not yet saved, -- when there are none, and %% when the text cannot be changed (a list, or no trial or unlock); then the buffer's name, the line (L) and column (C), and the language. Below it, the bottom line shows messages and asks questions: a line number, a name, what to replace.</p>

<table>
<tr><td><code>RET</code></td><td>answer</td></tr>
<tr><td><code>C-g</code></td><td>give the question up</td></tr>
<tr><td><code>TAB</code></td><td>complete a name as far as the choices agree</td></tr>
<tr><td><code>M-p</code> <code>M-n</code></td><td>an earlier, a later answer</td></tr>
</table>

## Text size

<p>The text starts at the phone's own size (Larger Text, in the iPhone's Settings app) and can be made bigger or smaller, for every file at once; Inputrc keeps the size until it is changed again. After any of these keys, +, - and 0 alone go on changing it, until another key. Settings, Text size, does the same with buttons. The mode line and the bottom line follow the phone's size alone.</p>

<table>
<tr><td><code>C-x C-+</code></td><td>bigger (C-x C-= too)</td></tr>
<tr><td><code>C-x C--</code></td><td>smaller</td></tr>
<tr><td><code>C-x C-0</code></td><td>back to the phone's own size</td></tr>
</table>

## The trial and the unlock

<p>Every feature works for 14 days from the moment you start the free trial. After that you can still open, read, search and share your files; changing them needs the unlock, bought once. There is no subscription, and nothing is charged when the trial ends. %% on the mode line means the text cannot be changed.</p>

<p>Start the trial, unlock, restore a purchase or redeem a code in Settings (More, on the mode line). The trial and the unlock belong to your Apple Account, so Restore Purchases brings them to a new iPhone. Refunds are handled by Apple, at reportaproblem.apple.com.</p>

## Not in Inputrc

<p>Inputrc edits text only: it does not run, compile or check programs. It shows one buffer at a time, with no split windows. Registers, rectangles and narrowing are not there yet. A key that is not in Inputrc says so on the bottom line.</p>
