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
