---
title: Inputrc support
---

# Inputrc support

Inputrc is a text editor for iPhone, worked by keys: whatever you type goes into the text, and the
commands are on Ctrl and Meta. It is an editor only: it does not compile, run or debug code.

## Contact

The easiest way is from Inputrc itself: tap **More** on the mode line, then **Help**, and at the end
tap **Get help or report a problem**. It opens an email to robertfb-apps@posteo.uk with a few
questions to answer, and Inputrc's version and the iOS version already filled in. Nothing from your
files is added, and you see the whole email before sending it.

If no email opens (for example, no mail account is set up on the iPhone), write from any email
service to **robertfb-apps@posteo.uk**; **Copy address** copies it. The address is the same for all
of the developer's apps, so please say the email is about Inputrc. It helps to include:

- the app's version and build, shown in Help under About Inputrc;
- your iPhone model and iOS version;
- which keyboard you use: the phone's, or a Bluetooth keyboard;
- what you did, what you expected, and what happened instead. A screenshot helps.

Please do not send text or files you would not want read. Replies come from the same address.

## Questions and answers

### What Inputrc is

**Does Inputrc run or compile code?** No. It edits and saves text and code, but does not run,
compile or check programs. Use it alongside the tools that do.

**How is it worked?** With keys. C-f means Ctrl and f together. M-f means Meta and f: on the phone,
tap Meta on the key row, then f; on a Bluetooth keyboard, hold Alt (Option on Apple's keyboards)
and press f; or press Esc and then f. C-x C-s means C-x, then C-s.

**Where is the list of keys?** In Inputrc: More on the mode line, then Help, or C-h C-h.

**Which languages does it know?** C, C++, Python, JavaScript, shell and CSS, chosen by the file's
name, with syntax colouring, indenting, comments and moving by function. Markdown files (.md) are
coloured too, and edited as plain text. Anything else is plain text. Files must be UTF-8 text.

**Can I make the text bigger?** Yes: C-x C-+ and C-x C-- change the size and C-x C-0 goes back, or
use More, Settings, Text size. It starts from the phone's own size (Larger Text).

**Can I use it on an iPad, or sideways?** Inputrc 1.0 is made for iPhone, held upright.

### Files

**How do I open or make a file?** Tap Files on the mode line, or C-x C-f. Open files stay open;
C-x b switches between them.

**Where are my files?** Wherever you put them. Inputrc's own folder is in the Files app under On My
iPhone, Inputrc. A file opened from elsewhere (iCloud Drive, another app's folder) stays where it
is and is saved back there.

**Do I need to save?** Changes are saved by themselves as you work, and when you leave Inputrc.
C-x C-s saves at once. C-x C-w writes the buffer to another file under a new name.
Changes go into the file without being asked for, so to keep the original, save a copy with C-x C-w
before you change anything.

**What is \*scratch\*?** Inputrc's own page for notes, always there. It is the file scratch.txt in
Inputrc's folder.

**Does Inputrc sync between devices?** Not by itself. A file kept in iCloud Drive is edited where it
is, and iCloud keeps it in step with your other devices.

**It says the file changed elsewhere and was read again.** Another app or device changed the file,
so Inputrc is showing the new version. Undo starts afresh from there. It is safest to edit a file
in one place at a time.

**How do I close a file?** C-x k closes its buffer. The file is never deleted.

**Can I copy and paste between Inputrc and other apps?** Yes. What you kill or copy in Inputrc goes
to the iPhone's clipboard, so you can paste it elsewhere. C-y brings in what you copied in another
app. The iPhone may ask whether to allow the paste; if you do not allow it, Inputrc says Paste not
allowed and pastes nothing.

### Keyboards

**Do I need a Bluetooth keyboard?** No. The phone's keyboard has Inputrc's row of keys above it,
with Ctrl, Meta, C-g, Tab, Esc and the arrows. The middle of the row changes to offer the keys that
can come next.

**Can I use a Bluetooth keyboard?** Yes, and it is the quickest way to work. Meta is Alt (Option on
Apple's keyboards). The iPhone can make Caps Lock a second Ctrl key, in the iPhone's Settings app:
General, Keyboard, Hardware Keyboard, Modifier Keys. Keyboards vary, and not every key on every
keyboard can be promised.

**My keyboard has no Esc key.** C-[ (Ctrl and the left square bracket) is Esc.

**Esc turns the screen blue.** The iPhone's Full Keyboard Access is on. Inputrc works best with it
off.

**How do I close Help or Settings?** Tap Done, or swipe down. On a Bluetooth keyboard, q, C-g or Esc
closes them too.

### The trial and the unlock

**How do they work?** Every feature works for 14 days from the moment you start the free trial.
After that you can still open, read, search and share your files; changing them needs the unlock,
bought once. There is no subscription, and nothing is charged when the trial ends. The price is the
one the App Store shows.

**It says Read only, or nothing I type appears.** The free trial has not been started, or it has
ended without the unlock. Tap More on the mode line, then Settings, to start the trial, unlock,
restore a purchase or redeem a code. %% at the left of the mode line also means the text cannot be
changed.

**I bought the unlock, but Inputrc does not show it.** In Inputrc's Settings, tap Restore Purchases,
signed in with the Apple Account that bought it.

**I have a new iPhone, or I reinstalled Inputrc.** In Inputrc's Settings, tap Restore Purchases. The
trial and the unlock belong to your Apple Account.

**How do I get a refund?** Refunds are handled by Apple, not by the developer:
<https://reportaproblem.apple.com/>.

## Privacy

Inputrc collects no data. See the [privacy policy](privacy).
