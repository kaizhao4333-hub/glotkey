# Glotkey

> **A typing trainer for seven languages that you type on a plain keyboard, with no input method.** Chinese is typed as pinyin, Japanese as romaji and Korean as romanized Hangul, with the original script shown above every word. Everything runs in your browser: no sign-up, no server, and your stats never leave your device.

**🌐 [English](./README.md) · [中文](./README.zh-CN.md)**

[![Live](https://img.shields.io/badge/www-glotkey.com-0d7a64)](https://glotkey.com)
[![Languages](https://img.shields.io/badge/languages-7-1335b8)](#languages)
[![No build step](https://img.shields.io/badge/build-none-555)](#run-it-locally)
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

<img width="1000" alt="Glotkey typing screen" src="docs/screenshot.png" />

## Why Glotkey?

Most typing sites are English-first, and practising Chinese, Japanese or Korean usually means fighting an input method. Glotkey skips the input method: you type the romanization directly, and the characters you are learning sit right above the letters. That turns typing practice into vocabulary practice for language learners, while staying a clean, fast typing test for everyone else.

## Features

### Typing
- **Seven practice languages:** English, 中文 (pinyin), 日本語 (romaji), 한국어 (Revised Romanization), Français, Español, Deutsch.
- **No input method needed:** CJK languages are typed in romanization, with the original script shown above every word.
- **Three modes:**
  - **Time:** 15, 30, 60, 90 or 120 seconds.
  - **Words:** 10, 25, 50 or 100 words.
  - **Quote:** proverbs and classic lines, with pinyin or romaji readings for the CJK languages.
- **Ignore accents:** on by default for French, Spanish and German, so `e` counts for `é`, `n` for `ñ`, and `ß` is spelled `ss`. Turn it off to practise the real letters.
- **Results page:** speed (WPM), accuracy, raw speed, consistency, and a per-second chart with error markers. For CJK it also shows your speed in the original script (characters per minute).

### Simulated input method (optional)
A second input mode, **Input → Simulated IME**, sits alongside the default direct mode. You still type on an ordinary English keyboard with no system input method turned on. Glotkey simulates the real keyboard or IME of the language inside the page, so practice feels like typing that language for real. The text you type toward is the original script, and accents must be exact.

- **日本語: modelled on the Windows Japanese IME (MS-IME).** Choose how you type under **Japanese keys**:
  - **Romaji** (default): romaji becomes kana as you type. It handles `kk` → `っk`, `nn` / `n'` → `ん`, `kya`-style combinations, `-` → `ー`, and `,` `.` → `、` `。`. Shift+letter stays a capital, as in MS-IME.
  - **Kana (JIS):** each key types the kana printed on a JIS keyboard (`q` → た, `w` → て, `a` → ち …). The two keys right of `P` are ゛ and ゜ (か + ゛ → が), and Shift gives small kana (`3` → ぁ, `z` → っ, `7` → ゃ). On US keyboards, which have no ¥ or ろ key, `` ` `` types ー and `` Shift+` `` types ろ.
  - **Inline composition:** text appears at the cursor with a dotted underline. `←` `→` `Home` `End` `Delete` edit inside the unconfirmed kana.
  - **Clause (文節) conversion:** type a whole phrase, then press `Space`. The first `Space` converts in place, and a second `Space` opens the candidate window (with a page counter). `1`–`9` pick a candidate for the current clause, `←` `→` move between clauses, `Shift+←` `→` resize the current clause, and `Enter` commits everything. Typing on also confirms. `Esc` / `Backspace` go back to kana.
  - **Predictions:** after two kana, likely words appear under the text. `Tab` / `↓` select one and `Enter` commits it.
  - **F6–F10:** hiragana, katakana, half-width katakana, full-width letters and half-width letters.
  - Candidates come from the word list, every sentence chunk, and common homophones (天気 / 転機, 朝 / 麻 …).
- **한국어: Dubeolsik (두벌식) keyboard.**
  - Each key is a jamo (`q` → ㅂ, `w` → ㅈ …), and `Shift` gives the double consonants (ㅃ ㅉ ㄸ ㄲ ㅆ) and ㅒ ㅖ.
  - Syllables assemble as you type, including compound vowels and finals. A final consonant moves to the next syllable when a vowel follows (닭 + ㅏ → 달가).
  - `Backspace` removes one jamo at a time.
- **Français / Español / Deutsch: US-International dead keys.**
  - Press `'` `` ` `` `^` `"` `~` and then a letter: `' e` → é, `` ` a`` → à, `^ o` → ô, `" u` → ü, `~ n` → ñ, `' c` → ç.
  - For the mark itself, including the apostrophe in *l'oiseau*, press the dead key and then `Space`.
  - `AltGr` (`Ctrl+Alt` on Windows, `Option` on Mac) + `s` / `/` / `1` gives ß / ¿ / ¡.
  - "Ignore accents" is off in this mode.
- **English and 中文** have no simulated IME. The option is greyed out with an explanation, and those languages keep direct input.
- **Scoring** counts the target characters you commit. Speed is shown as WPM (committed characters ÷ 5 per minute), with characters per minute in the original script for Japanese and Korean. Picking a wrong candidate counts as an error.
- **Separate stats:** IME results are recorded separately (personal bests, history and missed characters). The stats dashboard has a **Direct / Simulated IME** switch.
- The candidate list and unconfirmed text are styled with the theme's own colors, so they match every preset and custom theme.
- **Availability:** this mode is in the international build (`site/`) only for now.

### Your stats, per language
- **Local dashboard:** every finished test is saved in your browser. Filter by language or view everything together.
- **What it shows:**
  - Best speed, last-10 average, average accuracy, total time and characters typed.
  - A speed trend over the last 50 tests, with a 5-test moving average.
  - Practice minutes for each of the last 30 days.
  - Your most-missed characters, counted per language.
  - A side-by-side table of all languages, and your recent tests.
- **Copy all data** as JSON, or clear it with one confirmed click.

### Look and feel
- **Six style presets:** Minimal (follows your light or dark system theme), Gallery, Obsidian, Aurora, Dawn and Celadon.
- **Customizer:**
  - Colors, font (7 families), text size, alignment, visible lines, caret shape, caret smoothing and background effects.
  - Share your theme with a short `TG1.` code that friends paste in to import.
- **Standard / Zen switch:** Zen hides everything except the text, the counter and the language row.
- **Interface in seven languages:** it follows your browser language and can be switched any time.
- **Key sounds:** each preset has its own sound, and they are off by default.

## Languages

| Practice language | You type | Shown above the word |
|---|---|---|
| English | the text itself | — |
| 中文 Chinese | toneless pinyin (`ü` → `v`) | 汉字 |
| 日本語 Japanese | romaji (`kyou`, `ー` → `-`) | 漢字・かな |
| 한국어 Korean | Revised Romanization | 한글 |
| Français | the text (accents optional) | — |
| Español | the text (accents optional) | — |
| Deutsch | the text (umlauts optional, `ß` → `ss`) | — |

In **Simulated IME** mode:

| Practice language | Simulated input | You produce | Shown above the word |
|---|---|---|---|
| 日本語 Japanese | MS-IME style IME, romaji or JIS kana keys | 漢字・かな (convert and confirm) | reading in kana |
| 한국어 Korean | Dubeolsik keyboard | 한글 | — |
| Français / Español / Deutsch | US-International dead keys | the text with exact accents | — |
| English / 中文 | not available (direct input) | — | — |

## Keyboard shortcuts

| Key | Action |
|---|---|
| `Tab` | New text |
| `Shift+Tab` | New text in the Japanese simulated IME, where `Tab` belongs to the IME (predictions and candidates). It only starts a new text while nothing is being composed. |
| `Esc` | Retry the same text, or close the stats and customizer panels |

## Run it locally

There is nothing to install and no build step. The whole app is one HTML file.

```bash
git clone https://github.com/kaizhao4333-hub/glotkey.git
cd glotkey
npx serve site
```

Or just open `site/index.html` in your browser.

## Project structure

```
site/            International build: one self-contained index.html (fonts load from Google Fonts)
site-cn/         Mainland-China build: same page, with all fonts bundled locally in site-cn/fonts/
docs/            README assets
netlify.toml     Tells Netlify to publish the site/ folder
```

## Deploying

- **Netlify:** connect this repository. No build command is needed; `netlify.toml` already publishes `site/`.
- **GitHub Pages / any static host:** upload the contents of `site/` (or `site-cn/`).
- **Mainland China:** use `site-cn/`. It makes no requests to Google, so fonts load reliably. Hosting on a mainland server (for example Alibaba Cloud OSS) requires an ICP filing.

## Privacy

Glotkey has no accounts, no analytics and no backend. Settings, best scores and the stats dashboard are stored in your browser's `localStorage`. Clearing site data or switching devices starts you fresh. The simulated input method only converts the keys you press in the practice box on this page. It does not record or send them anywhere.

## License

[MIT](LICENSE)
