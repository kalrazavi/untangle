# Untangle

**Fixes the typos. Keeps your voice.**

A Mac menu bar proofreader that corrects what you typed without rewriting how you sound. English, German, or both in the same sentence.

<p>
  <img src="preview/card_smart.png" width="300" alt="The Untangle settings card">
  <img src="preview/panel_dark.png" width="480" alt="Review mode: each suggested change underlined">
</p>

## Why I built it

I type fast and messy, in English and German, often inside one sentence. Every writing tool I tried fixed more than I asked for. Gmail's polish and Grammarly corrected the typos, then carried on and rewrote me: casual turned formal, direct turned padded. I was sending messages that no longer sounded like me.

I did not want an editor. I wanted a proofreader that knows exactly where its job ends.

## Teach it

When a result is not quite right, correct it by hand, then right-click the squiggle (or press and hold it) and choose **Teach**. Untangle compares its own result with your corrected version and keeps every difference as a lesson, with a few words around it. The lessons are sent along with each later request, so the same mistake is not made twice, and the typos behind them go into your word list with extra weight. Lessons live in `~/Library/Application Support/Untangle/lessons.json`.

## It learns your typos

Every time Untangle fixes a word that is not a real word in English or German (`teh`, `woring`, `shicken`), it notes what you meant. That personal word list is sent along as hints with the next request, so the proofreader recognises your usual slips straight away, and typos seen at least twice are also fixed offline, without the AI.

- The list is a plain file on your Mac: `~/Library/Application Support/Untangle/learned.json`. Read it, edit it or delete it.
- Your own names and words go in `~/Library/Application Support/Untangle/names.txt`, one per line, and are never "corrected".
- Real words used wrongly (`their` / `there`) are never learned, because they depend on the sentence.
- A click always gets an answer: a small note says "Fixed 3 things", "Nothing to fix" or "Still working". A diary of what happened (never the text itself) is in `~/Library/Logs/Untangle.log`.

## What it does

- A small squiggle button sits just above the top-right corner of whatever text box you are typing in, outside the box, so it never covers your words (in a tall box such as an e-mail body it sits inside the bottom-right corner). One click and the text is corrected in place, in about a second per sentence. If it is in the way, drag it somewhere else; it stays there until you leave that box, and next time it is back in its usual spot.
- No copying, no pasting, no second window. Or select text anywhere and press **Shift + Command + U**, or use right-click > Services > Untangle.
- Optional review mode shows every change underlined. Click one to accept it or keep your original.
- Settings live in a small card under the menu bar icon. **Show in menu bar** is a tick box on that card: switch it off and the icon goes away at once, no restart. Untangle keeps working in the background, and the card then opens whenever you open Untangle from Applications or Spotlight. Right-click the squiggle > Settings… opens it either way.

## What makes it different

- **A rulebook of things it must never do.** Change the tone. Swap in a "better" word. Add a greeting. Remove slang, swearing, emoji or abbreviations. Make it more formal, or more casual. If a sentence is already correct, it comes back character for character.
- **Mixed languages count as deliberate.** If you write German and English in one sentence, each word is fixed in the language you meant it in. Nothing is translated.
- **It keeps your style.** All lowercase stays lowercase. "lol" stays "lol".
- **It fails safe.** If the AI cannot be reached, Untangle changes nothing and says so, rather than guess.

## How it works

1. **Find the text.** macOS Accessibility locates the text box in focus, in any app. Password fields are never read.
2. **Proofread.** In Smart mode the text goes to Claude (Anthropic's small, fast Haiku model) together with the proofread-only rulebook.
3. **Compare.** The app works out word by word what changed, so it can show you each change.
4. **Paste back.** The corrected text replaces the original.

There are two modes:

| Mode | What it fixes | Needs |
| --- | --- | --- |
| **Basic** | Spelling only, with the Mac's own spell checker. Works offline. | Nothing |
| **Smart** | Spelling, grammar, punctuation and tangled sentences. | Your own Anthropic API key |

Your API key is stored in the Mac's Keychain, never in a file. In Smart mode the text you untangle is sent to Anthropic's API and nowhere else.

The rulebook can be tuned without rebuilding the app: put your own version in `~/Library/Application Support/Untangle/prompt.txt`.

## Build it

Needs macOS 13 or later and the Xcode command line tools (no Xcode project).

```bash
./build.sh
```

This compiles `src/main.swift`, builds `Untangle.app` and installs it in `/Applications`. The squiggle button needs the Accessibility permission (System Settings > Privacy & Security > Accessibility); macOS asks again after each rebuild. Select-then-shortcut works without it.

To check the diff logic and Basic mode:

```bash
./build/Untangle --selftest
```

## How it was made

I am not a programmer. I decided what the app should do, wrote the rules it has to follow, and tested it in my real conversations until it stopped changing my tone. An AI coding assistant (Claude Code) wrote the Swift.

## Changelog
Every version of Untangle and every bug I found and had fixed. Nothing here worked perfectly out of the box: I used each build on my own messages, found what was wrong, worked out what it should do instead, and had it fixed. Each fix lists what I noticed, why it happened, and what changed.

Dates are when the change went live. Commit IDs link each entry to the code.

---

### v1.10 · 12 Dec 2026 · The button sits above the box
`8147483`

#### Changed
- **The squiggle button no longer sits on my text.**
  Noticed: in a small message box the button appeared right where I was typing, so I could not see what I was writing. Dragging it away (v1.9) helped, but I had to do it again in every box.
  Cause: its default spot was inside the text box, at the right end, which is exactly where a line of text runs to.
  Change: in small boxes (chat fields, search bars, short forms) the button now floats above the top-right corner, outside the box, with a clear gap. If the box is at the very top of the screen it goes below instead. Tall boxes such as an e-mail body keep the old spot inside the bottom-right corner, because above them there is usually a toolbar. Dragging still works, and the menu item is now "Put the button back in its usual spot".
- **The distance can be adjusted without a new build.**
  `defaults write local.untangle buttonGap 40` sets how far above the box it floats (24 by default), `buttonShift` moves it sideways.

### v1.9 · 28 Nov 2026 · A button I can move
`bb10fa6`

#### Added
- **The squiggle button can be dragged out of the way.**
  Noticed: in a small text box the button sat on top of what I was writing.
  Change: it still appears in its usual corner, but I can now drag it anywhere on the screen. It stays there while I keep typing in that box. When I leave the box it is back in its corner the next time, and the right-click menu has "Put the button back in its corner". A normal click still untangles; a drag never triggers a fix by accident.

### v1.8 · 26 Nov 2026 · "id" and "ill"
`c9157e5`

#### Fixed
- **"id say" and "ill call you" sometimes stayed lowercase.**
  Noticed: after v1.7, "I'd" and "I'll" typed without the apostrophe were only capitalised some of the time.
  Cause: these two were left to the model alone, because "id" and "ill" are also real words, and the model is not consistent.
  Fix: the app now decides them itself from the words around them. "id say 20 min" becomes "I'd say 20 min" and "ill call you tomorrow" becomes "I'll call you tomorrow", while "the id on my badge", "im ill today" and "the ill guy" stay as they are.

### v1.7 · 26 Nov 2026 · Capital "I", and emails about proofreading
`54678c2`

#### Fixed
- **An email came back untouched although it was full of typos.**
  Noticed: I wrote a fast email in Gmail, clicked the squiggle three times, and nothing visible changed.
  Cause: the email itself talked about proofreading ("take it and fix it, without changing the meaning of my words"). The model took that as a reason to hold back and returned the whole text as typed. Each paragraph on its own was corrected fine.
  Fix: the instructions now say that a message about typos or fixing text is still only a message to proofread, and that a text full of garbled words always comes back changed.
- **"proof read" stayed as two words.** Words typed as two are now joined.

#### Added
- **The pronoun "I" is always a capital.** Also in my all-lowercase chat style: "i think im late, ive got a call" becomes "I think I'm late, I've got a call". It reads the context, so "option i", "i.e.", the German "im", "the id on my badge" and "the ill guy" stay as they are. The model does not follow this every time, so the app also checks the answer itself and capitalises any clear case that slipped through.

### v1.6 · 25 Nov 2026 · Show in menu bar, on or off
`0873f1e`

#### Added
- **"Show in menu bar" tick box.** I wanted the menu bar to stay tidy, so the icon can now be switched off; Untangle then opens from Applications. It is on by default and takes effect at once, without a restart. With the icon off, the settings card opens as a small window whenever I open Untangle again from Applications or Spotlight, and a line on the card says how to get back to it. The squiggle's right-click menu also has "Settings…" now, which opens the card either way. Starting at login stays silent in both cases.

### v1.5 · 25 Nov 2026 · No more password prompts at start-up
`8a62f9d`

#### Fixed
- **Untangle asked for my Mac password twice on the first use after every restart.**
  Noticed: two Keychain prompts every time, even right after a rebuild without restarting.
  Cause: the Keychain entry holding my Claude key trusted only the very first build that saved it. Every later build counted as a stranger, which gets two prompts (one for the entry, one for its "partition" list), and "Allow" is forgotten when the app quits.
  Fix: each build now keeps its own copy of the key. A new build asks once, saves its own copy, and is silent from then on. Two parts of the app reading the key at the same moment can no longer cause two prompts. Builds are also signed with my own local certificate, so the Accessibility switch survives rebuilds.

### v1.4 · 22 Nov 2026 · Teach, and back to the cheaper model
`5fdd4e7`

#### Added
- **Teach.** After I correct Untangle's result by hand, I right-click or hold the squiggle and pick "Teach". Untangle compares its own result with my version and keeps each difference as a lesson that is sent with later requests. The typed and wanted words get extra weight in my personal word list.
- **Safety net.** Known typos (seen twice or taught) are also applied to the model's answer, so a slip by the model does not undo something it already learned.

#### Fixed
- **The better model was too expensive.** Sonnet (v1.3) fixed more, but cost about 20 times as much per message. Switched back to Claude Haiku and made up the quality gap with the stronger instructions, Teach and the safety net.

### v1.3 · 22 Nov 2026 · Decoding badly garbled words
`a81e6bc`, `424a565`

#### Fixed
- **Results were "super off" on my fast typing.**
  Noticed: heavily garbled words were left standing in my WhatsApp messages.
  Cause: the log showed the round trip worked; the model itself left words like "supe nhaeette" uncorrected.
  Fix: stronger instructions: decode garbled, split and fused words, always write German umlauts for ae/oe/ue, keep my all-lowercase style fully (no added capitals or commas), never expand abbreviations. Model switched to Claude Sonnet for this round.
- **My own names got "corrected".** A personal names list is now never touched.
- **Pasting back could land in the wrong place** when the text was grabbed with select-all. Paste now selects all again first.
- **Real words were being learned as typos.** A typo is only learned when the correction is a real word.

### v1.2 · 22 Nov 2026 · "When I click the button nothing happens"
`ad5c814`

#### Fixed
- **Clicking the Untangle button seemed to do nothing.**
  Cause: the app gave no sign of what it was doing, so "nothing to fix", "still working" and a real failure all looked the same. In Chrome it could not see the text box at all.
  Fix: every click now answers with a small note ("Fixed 3 things", "Nothing to fix", "Still working…"). A diary log records each step (never the text itself) so silent cases can be traced. Chrome and other Chrome-based browsers are asked to expose their text boxes, and the request is retried instead of tried once.

#### Added
- **It learns my recurring typos.** One-word typos that are not real English or German words are saved with what I meant, sent to the model as hints and applied offline once seen twice. Real words like their/there are never learned.

### v1.1 · 22 Nov 2026 · Ownership
`82235ae`, `a7ccd82`

- Ownership notice added to the code and shown at the bottom of the panel.

### v1.0 · 22 Nov 2026 · First release
`74d7e23`

This first public version already carried a round of fixes from testing it during the day:

- **Untangle was missing from the right-click Services menu**, although macOS had it registered.
  Cause: a service without a required context is switched off by default.
  Fix: added the missing setting. Confirmed: Untangle then showed under Services.
- **The Accessibility prompt kept asking.**
  Cause: the switch in System Settings belonged to an older build, so macOS ignored it, and turning it off and on did not refresh it.
  Fix: the main way in (select text, then Shift+Command+U or right-click > Services) needs no permission at all. For the floating button, the app shows its own "one step left" window with a button that clears the stale entry, registers the current copy and opens Settings, so only one switch is needed.
- **"Right-click > Services" was too many steps.** Added a button that sits inside the end of whichever text box I am typing in: click it and the text is fixed.
- **It stopped correcting after a rebuild.** Cause: the rebuild dropped the Accessibility permission. The app now restarts itself once the permission is given again.
- **Hard dictionary corrections broke my mixed German and English.** With a key present, Untangle never falls back to the plain dictionary; the AI judges, and mixing languages in one sentence is treated as deliberate. If the AI fails, nothing is changed and it says so.
- **The plain menu looked basic.** Replaced with a dark panel with mode, fix counter and settings.
