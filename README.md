# Glotkey

> **Practise seven languages on one keyboard.** Type pinyin beneath Chinese words or turn on the built-in input method to choose and commit Chinese characters. No account required. Your practice history stays in your browser.

**🌐 [English](./README.md) · [中文](./README.zh-CN.md)**

[![Live](https://img.shields.io/badge/www-glotkey.com-0d7a64)](https://glotkey.com)
[![Languages](https://img.shields.io/badge/languages-7-1335b8)](#languages)
[![No build step](https://img.shields.io/badge/build-none-555)](#run-it-locally)
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

![Chinese practice showing 键盘 as the first candidate for jianpan](docs/pinyin.png)

## Try your first round

Choose Chinese and Time. Keep your system keyboard in English. With the IME off, type `jianpan` for 键盘 and press Space between words. With the IME on, type the same letters and press Space to confirm the highlighted candidate. Press `Shift+Tab` for a fresh set.

## Features

### Typing
- **Seven practice languages:** English, 中文 (pinyin), 日本語 (romaji), 한국어 (Revised Romanization), Français, Español, Deutsch.
- **Direct input** centres Chinese, Japanese and Korean words above their romanized readings.
- **Five modes:**
  - **Time:** 15, 30, 60, 90 or 120 seconds.
  - **Words:** 10, 25, 50 or 100 words.
  - **Quote:** proverbs and classic lines, with pinyin or romaji readings for the CJK languages.
  - **Endless:** no limit; words keep coming and the clock counts up. Press `Ctrl+Enter` or click **Finish** to see your result.
  - **Import:** practise on your own text (see below).
- **Two difficulties:** *Normal* draws from a larger list of everyday words. *Hard* switches to four-character idioms (成语) for Chinese, 四字熟語 and literary words for Japanese, 사자성어 and literary words for Korean, and literary or rarely used words for English, French, Spanish and German. Hard results are recorded separately. It applies to the Time, Words and Endless modes.
- **Normal Chinese** mixes everyday vocabulary, internet slang, loanwords and names. A shuffled set of 50 contains 15 single characters, 19 two-character words, 15 three-character words and one four-character word.
- **Ignore accents:** on by default for French, Spanish and German, so `e` counts for `é`, `n` for `ñ`, and `ß` is spelled `ss`. Turn it off to practise the real letters.
- **Results page:** speed (WPM), accuracy, raw speed, consistency, and a per-second chart with error markers. For CJK it also shows your speed in the original script (characters per minute).

### Import a text
Pick **Mode → Import**, paste an article (up to 5,000 characters) and press **Use this text**. Each practice language keeps its own text, saved only in your browser. Use **Edit text** to change it later. Words are split on spaces, and any word can carry its reading as `word|reading`, the same format the built-in sentences use.

| Language and input | What you can paste |
|---|---|
| English, Français, Español, Deutsch | Any text. "Ignore accents" applies as usual in direct input. |
| 한국어, direct input | Any Hangul. It is romanized automatically (Revised Romanization with liaison, nasalization, ㄹㄹ and aspiration). Write `한글\|roman` to override. |
| 한국어, simulated IME | Any Hangul. |
| 中文, direct input | Each word as `汉字\|pinyin`, e.g. `你好\|nihao 世界\|shijie`. |
| 中文, simulated IME | Paste Chinese directly. Separate and annotate special readings, e.g. `重庆\|chongqing`. |
| 日本語, direct input | Words with kanji as `漢字\|romaji`. Kana-only words are romanized automatically. |
| 日本語, simulated IME | Words with kanji as `漢字\|romaji` so they can be converted. Kana-only words need nothing, and spaces are separators only. |

Words that still need a reading are listed when you press **Use this text**.

**Let your own AI add the readings.** For Japanese, and for Chinese in direct input, the import panel has a section called **Add readings with your own AI**. It holds a ready-made prompt in your interface language. Copy it, add your article at the end, send it to the model you use (Claude, ChatGPT …), and paste the answer back. The prompt spells out exactly the format Glotkey reads: bunsetsu or words split by spaces, `original|reading`, Hepburn romaji or toneless pinyin, and punctuation kept at the end of a chunk. Glotkey itself never calls an AI.

### Simulated input method (optional)
In Standard, turn on the IME switch in the toolbar. In Zen, open the sliders icon at the top right to find the same switch. Blue means on. Keep your system keyboard in English. Scoring uses the characters you commit.

- **Chinese Pinyin** accepts full syllables without tones. Use `v` for `ü`. Move with `↑` / `↓`, confirm with Space or Enter, select directly with `1–5`, and page with `-` / `=`. Use the left and right arrows to edit pinyin or Esc to cancel composition.

<img width="1000" alt="Japanese simulated IME: the candidate window is open on きもち, offering 気持ち, きもち and キモチ" src="docs/screenshot-ime.png" />

- **日本語: modelled on the Windows Japanese IME (MS-IME).** Choose how you type under **Japanese keys**:
  - **Romaji** (default): romaji becomes kana as you type. It handles `kk` → `っk`, `nn` / `n'` → `ん`, `kya`-style combinations, `-` → `ー`, and `,` `.` → `、` `。`. Shift+letter stays a capital, as in MS-IME.
  - **Kana (JIS):** each key types the kana printed on a JIS keyboard (`q` → た, `w` → て, `a` → ち …). The two keys right of `P` are ゛ and ゜ (か + ゛ → が), and Shift gives small kana (`3` → ぁ, `z` → っ, `7` → ゃ). On US keyboards, which have no ¥ or ろ key, `` ` `` types ー and `` Shift+` `` types ろ.
  - **Inline composition:** text appears at the cursor with a dotted underline. `←` `→` `Home` `End` `Delete` edit inside the unconfirmed kana.
  - **Clause (文節) conversion:** type a whole phrase, then press `Space`. The first `Space` converts in place, and a second `Space` opens the candidate window (with a page counter). `1`–`9` pick a candidate for the current clause, `←` `→` move between clauses, `Shift+←` `→` resize the current clause, and `Enter` commits everything. Typing on also confirms. `Esc` / `Backspace` go back to kana.
  - **Predictions:** after two kana, likely words appear under the text. `Tab` / `↓` select one and `Enter` commits it.
  - **F6–F10:** hiragana, katakana, half-width katakana, full-width letters and half-width letters.
  - Candidates come from the word list, every sentence chunk, and common homophones (天気 / 転機, 朝 / 麻 …).
- **한국어: Dubeolsik (두벌식) keyboard, shown the way the Windows Korean IME shows it.**
  - The syllable being composed appears inline at the caret, highlighted and underlined.
  - **Right Alt is the 한/영 key:** it switches between Hangul and English letters. The badge at the top right of the text shows 가 or A, and you can also click it.
  - Each key is a jamo (`q` → ㅂ, `w` → ㅈ …), and `Shift` gives the double consonants (ㅃ ㅉ ㄸ ㄲ ㅆ) and ㅒ ㅖ.
  - Syllables assemble as you type, including compound vowels and finals. A final consonant moves to the next syllable when a vowel follows (닭 + ㅏ → 달가).
  - `Backspace` removes one jamo at a time.
- **Français / Español / Deutsch: the keyboard Windows ships for each language** (default), chosen under **Keyboard**:
  - **Français: AZERTY.** `A`↔`Q`, `Z`↔`W`, `M` sits right of `L`. `é è ç à` are on `2 7 9 0`, digits need `Shift`, `^` and `¨` are dead keys right of `P`, and `AltGr` gives `@ # { [ | \ ] } €`.
  - **Español: Spanish layout.** `ñ` is right of `L`, `´` and `¨` are dead keys next to it, `` ` `` and `^` are dead keys right of `P`, `ç` has its own key, and `¡ ¿` are on the key left of Backspace.
  - **Deutsch: QWERTZ.** `Z`↔`Y`, `ü ö ä` are right of `P` and `L`, `ß` is right of `0`, and `´` `` ` `` `^` are dead keys.
  - Keys are matched by position, so this works on any physical keyboard. Dead keys behave as on Windows: the mark first, then the letter; `Space` gives the mark itself.
  - **Key map:** an on-screen keyboard shows the layout and lights up the key you press. Turn it off with the **Key map** button. It is also available for Korean and for Japanese kana input.
  - A badge at the top right of the text shows the active layout (FRA / ESP / DEU), like the language indicator on the Windows taskbar.
- **Français / Español / Deutsch: US-International dead keys** (switch **Keyboard** to *US-Intl*).
  - Press `'` `` ` `` `^` `"` `~` and then a letter: `' e` → é, `` ` a`` → à, `^ o` → ô, `" u` → ü, `~ n` → ñ, `' c` → ç.
  - For the mark itself, including the apostrophe in *l'oiseau*, press the dead key and then `Space`.
  - `AltGr` (`Ctrl+Alt` on Windows, `Option` on Mac) + `s` / `/` / `1` gives ß / ¿ / ¡.
  - "Ignore accents" is off in this mode.
- **English** uses direct input only. The IME switch is disabled.
- **Scoring** counts committed characters. Five correct characters per minute equal 1 WPM. Incorrect candidate selections count as errors.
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
- **Practice toolbar** lets you choose language, mode and length. The IME and Hard switches turn blue when enabled.
- **Top right** opens Stats via the chart icon and Settings via the gear. In the white Minimal preset, hide the progress bar below WPM without shifting the text.
- **Typing animations** include automatic, fade, rise, scale and off. Smooth caret motion has its own switch.
- **Six presets** include Minimal, Gallery, Obsidian, Aurora, Dawn and Celadon. Minimal uses soft grey highlights on white to show typing progress.
- **Customizer:**
  - Adjust colours, font, size, alignment, line count, caret shape and background effects.
  - Share your theme with a short `TG1.` code that friends paste in to import.
- **Buttons stay put:** every preset uses the same font, size and spacing for its controls, so switching styles never moves a button. Presets still bring their own text, number and heading fonts.
- **Fits any screen:**
  - Phones (setting rows scroll sideways instead of stacking).
  - Landscape phones and short windows (two text lines, and the text scrolls into view when you start typing).
  - Tablets.
  - Large and ultrawide monitors (everything scales up and stays centred).
- **Standard and Zen layouts** keep the text in place during transitions. Zen tucks the toolbar into the sliders menu at the top right.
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
| Français / Español / Deutsch | Windows AZERTY / Spanish / QWERTZ layout, or US-International dead keys | the text with exact accents | — |
| 中文 | Full pinyin with candidates | Chinese characters | Pinyin |
| English | Direct input only | — | — |

## Keyboard shortcuts

| Key | Action |
|---|---|
| `Shift+Tab` | New text, in every language and input mode. (Plain `Tab` belongs to the Japanese IME for predictions and candidates. While Japanese text is being composed, `Shift+Tab` steps back through candidates instead.) |
| `Ctrl+Enter` | Finish an Endless session |
| `Esc` | Cancel composition, close a panel or retry the current set. |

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
site-cn/         Mainland-China build: all fonts bundled locally in site-cn/fonts/ (an earlier version, without the simulated IME, Endless and Import modes yet)
docs/            README assets
netlify.toml     Tells Netlify to publish the site/ folder
```

## Deploying

- **Netlify:** connect this repository. No build command is needed; `netlify.toml` already publishes `site/`.
- **GitHub Pages / any static host:** upload the contents of `site/` (or `site-cn/`).
- **Mainland China:** use `site-cn/`. It makes no requests to Google, so fonts load reliably. Hosting on a mainland server (for example Alibaba Cloud OSS) requires an ICP filing.

## Privacy

Glotkey has no accounts, no analytics and no backend. Settings, best scores, the stats dashboard and imported texts are stored in your browser's `localStorage`. Clearing site data or switching devices starts you fresh. The simulated input method only converts the keys you press in the practice box on this page. It does not record or send them anywhere.

## License

[MIT](LICENSE)
