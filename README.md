# IELTS Listening Dictation

A word-dictation practice app for IELTS Listening, built on the Wang Lu IELTS listening corpus (vocabulary from Cambridge IELTS past papers).

**Use it online** → [agnesv1.github.io/wanglu-dictation-app](https://agnesv1.github.io/wanglu-dictation-app/)

> Forked from [PipiTang233/wanglu-dictation-app](https://github.com/PipiTang233/wanglu-dictation-app) (upstream: [zyxlele/wanglu-dictation](https://github.com/zyxlele/wanglu-dictation)), with built-in audio, shuffled tests, and cross-device sync added. Vocabulary data is copyright of its original authors (Wang Lu / the publisher). For personal, non-commercial study only.

![Home](screenshot.png)
![Dictation](screenshot-dict.png)

---

## Features

- 📚 **33 sections, 5,873 words** (Chapters 3, 4, 5 and 11 of the corpus; the 916-word 11.4 is split into two ~40-minute halves); word meanings are in Chinese
- 🔄 **Rounds**: one round = every section dictated once. The round bar at the top shows words and sections done, time to go, average, the speeds you used, and a note; filter the home page and mistake list by round
- 🏷️ **Mistake tags** (one per word): ❓ Unknown / ✏️ Spell / 👂 Voice / 🔚 Form — tag right after **Check** with keys 1–4, then filter and practise by tag
- 🔁 **Today's review**: spaced repetition for your mistakes, up to 200 a day — by default it starts once you've finished a round
- 🔁 **Repeated mistakes**: the Mistakes tab has a **Repeats** page — every word you've got wrong at least twice, with everything you wrote and how often (*calender ×2*). *Same spelling twice* shows the wrong spellings that have stuck; practise them in one tap
- 🔍 **Mistake patterns**: the Mistakes tab has a **Patterns** page that sorts every mistake you've ever typed (old ones too) into types — double letters, vowels, swapped letters, plural -s, endings, hyphens, misheard words, blanks — plus the letters you mix up most; practise each type in one tap
- 🎯 **Drills — spelling traps**: every word in the corpus sorted into 14 spelling traps (double letters, silent letters, ph/gh/ch, -ance/-ence, -able/-ible, -sion/-ssion, -ary/-ery/-ory, -or/-ar, -ous, ie/ei, hidden vowels, -ful/-ly, tricky plurals, hyphens) with the tricky letters marked; each shows how you're doing, and **Drill 20** picks the words you missed first. **Patterns** links straight to the matching trap
- 👂 **Drills — sound traps**: sounds that are easy to miss in fast speech, especially for Chinese speakers — weak little words in phrases (*of*, *and*, *to*, *the*, *a*), a final **-s**, a final **-ed**, **th**, and one-syllable words — with the part to listen for marked
- 🏷️ **Drills — by tag**: a different drill for each mistake tag — ❓ learn the word first, then write it; ✏️ write it with the Chinese meaning shown, and the misses come back until all are right; 👂 hear it and pick what you heard from four sound-alikes (your own past answers among them), then write; 🔚 hear it and pick the exact form (ending, -s, -ed, hyphen, space), then write
- 🔥 **Drills — high-frequency words**: words ranked by how many corpus entries contain them (*course* is in 32), Top 50 / 100 / 200 / 500, with your record for each word and the phrases it appears in; filter to the ones you missed or haven't done and practise them
- 📝 **Notes**: a Markdown notebook for your own rules ("-ance/-ence: check the root word"), synced across devices; **+ Note** on any pattern adds it there, and you can download it as a .md file
- 🇺🇸 **American spelling**: answers are shown in US spelling (center, color, labor…); British spelling you type is still marked correct, with the US form shown next to it — IELTS accepts both
- 📱 **Phone & offline**: add it to your home screen and it works without signal (subway); syncs when you're back online
- 🔊 **Built-in audio**: click the speaker on any row, press **Tab** or **F2** (**Shift+Tab** for slower), or turn on Auto
- ✍️ **Fluent dictation**: all words listed at once — type and press Enter to move on, **↑** to go back a word, **Ctrl/⌘+Enter** to check (see [Keyboard shortcuts](#keyboard-shortcuts))
- ⌨️ **Phone + keyboard**: works with a Bluetooth keyboard and earphones (the shortcuts need no F-keys), and with the phone's own keyboard — a slim bar sits right above it with ▲ ▼ 🔊 🐢 and Check
- 💾 **Saved progress**: leave a chapter half-way (Back, switch tab, close the page) and your answers are kept — open the chapter and click **Resume**. Saved progress syncs, so you can start at the office and finish at home
- ⏱️ **Time estimates**: each chapter shows roughly how long it takes, and the dictation bar shows the time left — based on your own pace once you've done a few chapters
- 🎲 **Shuffled test**: dictate a chapter in random order so you can't rely on memorised order
- 📈 **History**: date and accuracy of every attempt, with a trend chart
- 🔍 **Attempt details**: review mistakes and all answers of any past attempt
- 📒 **Mistake list**: every missed word, grouped by chapter, with one-click practice
- ☁️ **Cross-device sync** (optional): sync to a secret Gist on your own GitHub account

---

## Audio

- **Single word**: click 🔊 on a row, or press **Tab** (or **F2**) on the current row; **Shift+Tab** plays it slower (0.7× your speed)
- **Play all**: plays from the first unanswered word with a set gap, like the book's audio
- **Auto**: plays each word when the cursor reaches its blank
- **Settings (⚙)**: speed, repeats per word (1–3), gap (1–3 s), and voice — *Synthesized* (browser English voice, falling back to online audio) or *Dictionary* (real recordings for single words; phrases use the synthesized voice)

### Keyboard shortcuts

On the dictation screen (also listed under ⚙ Settings):

| Key | What it does |
|---|---|
| **Enter** / **↓** | Next word |
| **Shift+Enter** / **↑** | Previous word |
| **Tab** / **F2** | Play the current word again |
| **Shift+Tab** / **Shift+F2** | Play it slower |
| **Ctrl+Enter** (**⌘+Enter** on Mac / iPad) | Check; press again to Finish |
| **Esc** | Stop the audio |
| After Check: **1**–**4** | Tag the mistake (❓ ✏️ 👂 🔚) |
| After Check: **↓** / **Enter** / **Space**, **↑** / **Shift+Enter** | Next / previous mistake |

None of them need F-keys, so they work on a Bluetooth keyboard with an iPhone, iPad or Android phone.

While the dictation screen is open, the app keeps the audio output awake with an inaudible signal (−80 dB). This stops Bluetooth headphones and power-saving sound cards from swallowing the first syllable of each word.

---

## Rounds, tags and review

**Rounds.** Everything you dictate counts toward the current (latest) round. Click **+ Round N** in the round bar when you want to start the next pass; earlier rounds stay as they are. Each round has a speed — Round 1 at 1×, then each new round suggests 0.2× faster (1.2×, 1.4×, 1.6×) — and chapter dictations use it automatically; change it with the **Speed** menu in the round bar. Each dictation records the speed, repeats and gap you actually used. Pick a round in the bar (or **All**) to filter the home page and the mistake list.

**Tags.** One reason per word:

| Key | Tag | When to use it |
|---|---|---|
| 4 | 🔚 Form | Understood it completely — only the form is off (ending, plural, tense, hyphen or space) |
| 2 | ✏️ Spell | Understood it (you'd get a multiple-choice question right), but spelled it wrong |
| 3 | 👂 Voice | You know the word and can spell it, but didn't recognise it by ear |
| 1 | ❓ Unknown | Didn't catch it, and couldn't spell it anyway |
| Space | other (no tag) | |

Each tag has its own drill in **Drills → By tag**.

Click **Check** and the cursor jumps to the first mistake. Press a number to tag it (another number replaces it, the same number clears it), **Space** to leave it untagged and move on, **Enter** for the next mistake. You can also tag on the results page (select a row, keys 1–4) or in the mistake list.

**Mistake list.** Sections start collapsed — click one to open it. `missed 7×` is how many times you've missed that word in total (all dictations and reviews). Filter by status (Learning / Mastered / All) and tag ("Other" = no tag), then click **Practice these**.

**Today's review.** By default a round is for getting through everything first: mistakes wait until you've finished that round (all 33 sections) or started the next one, then they open for review. Choose **the next day** on the review page to review right away instead. Once open, every missed word goes through this schedule:

| Event | Next review |
|---|---|
| Missed (in any dictation, or in review) | next day |
| 1st correct review | 2 days later |
| 2nd correct in a row | 4 days later |
| 3rd correct in a row | **mastered** — leaves this round's mistake list |

- Only your first answer of the day counts; **Retry misses now** lets you practise again without changing the schedule
- Blank answers in review are skipped and stay due
- Up to 200 reviews a day, most overdue first
- A mastered word that you miss again in a later dictation comes back into review

---

## Phone and offline

Open the app on your phone and add it to the home screen:

- **iPhone (Safari)**: Share → **Add to Home Screen**
- **Android (Chrome)**: ⋮ menu → **Add to Home screen** / **Install app**

It then opens like an app and works with no signal: dictation, checking, tags, review and saved progress all run on the phone. Changes upload by themselves the next time you're online.

- Use the **Synthesized** voice offline (Settings ⚙). *Dictionary* audio needs the internet. On Android, make sure the English voice is downloaded (Settings → Text-to-speech) so it doesn't need a connection.
- On iPhone the home-screen app has its own storage, separate from Safari: open **Sync / Data** in it once and paste your sync link (the whole link works) to connect.
- The first time, open the app once while online so it can save itself for offline use.
- **Typing with the phone's keyboard**: when the on-screen keyboard is up, the bottom buttons give way to a slim bar right above the keyboard — **▲ / ▼** previous / next word (next / previous mistake after Check), **🔊** replay, **🐢** replay slower, where you are (*#12 · 11/100*), **Check** (then **Finish →**) and ⌨ to hide the keyboard. Tapping these, or a row's 🔊 or a tag, keeps the keyboard open.
- **Bluetooth keyboard and earphones**: all [keyboard shortcuts](#keyboard-shortcuts) work — Tab to replay, ↑ to go back. The bottom buttons are bigger on phones; *Insert gap / Shift up / Undo align* are under **⋯**.

## Cross-device sync

1. Open the app and click **Sync / Data** in the top bar
2. Follow the link to create a GitHub token (only the `gist` scope is needed; choose *No expiration*), then copy the `ghp_…` token
3. Paste it and click **Turn on sync**
4. Click **Copy sync link** and email it to yourself. Open that link once on each of your other devices and they connect automatically. After that, bookmark the plain app address.

How it works:

- Uploads 2 minutes after your last change (so a whole practice session is a few uploads, not dozens) and when you leave the page; pulls when you open the app or come back after 5+ minutes; or tap **Sync now** any time
- If GitHub rate-limits the account, sync pauses until the time GitHub gives (shown on the badge and in **Sync / Data**) and then resumes by itself — your practice stays saved on the device meanwhile. The Sync panel shows how many GitHub requests this device made in the last hour
- Merging: history is a union by timestamp; mistake counts are tracked per device and summed, so practising offline on several devices never loses or double-counts anything
- The token is stored only in each device's browser. The cloud file is `wanglu-dictation-sync.json` in a secret Gist — view or delete it at gist.github.com
- The sync link contains your token after `#sync=` (that part is never sent to any server). Keep it private. If it leaks, delete the token on GitHub and make a new one.
- On a shared computer, click **Disconnect this device** when you're done

No GitHub? Use **Export backup** on one device and paste it into **Import** on another — records are merged, and importing twice won't double-count.

---

## Running it yourself

It's a single static file: download `index.html` and open it in a browser, or host it with GitHub Pages:

1. Repository → **Settings** → **Pages**
2. Source: **Deploy from a branch**, branch **main**, folder **/ (root)**, **Save**
3. After 1–2 minutes it's live at `https://<username>.github.io/<repo>/`

Recommended browsers: Chrome / Edge / Safari.

---

## Changelog

### v1.21
- **Keyboard shortcuts** for the dictation screen, made for a Bluetooth keyboard (no F-keys needed): **↑** / **Shift+Enter** back to the previous word, **↓** next word, **Tab** replay, **Shift+Tab** replay slower, **Ctrl/⌘+Enter** Check and then Finish, **Esc** stop the audio. After Check, ↑ / ↓ jump between mistakes. Going back puts the cursor at the end of the word. The list is also under ⚙ Settings
- **Phone keyboard bar**: when the phone's own keyboard is open, the bottom buttons are replaced by a slim bar right above it — ▲ ▼ 🔊 🐢, where you are, Check / Finish, hide keyboard. Tapping it (or a row's 🔊, or a tag button) doesn't close the keyboard. Enter on the last word no longer closes the keyboard either. The bottom tab bar also hides while you type on other pages
- **Phone bottom bar**: tips limited to two lines, *Insert gap / Shift up / Undo align* moved under **⋯**, bigger Check and Finish side by side
- Clicking a tag button while typing keeps the cursor in the row, so 1–4 and Enter keep working
- Fix: the 1.6× speed button was cut off in ⚙ Settings

### v1.20
- **11.4 split in two**: 11.4-1 and 11.4-2, 458 words each — about 40 minutes, the length of the IELTS listening test, instead of 80+ minutes in one go. Your old 11.4 record, mistakes and saved progress move to the right half automatically (also when they arrive from sync or a backup). A round is now 33 sections
- **Drills → Sounds**: new sound traps — *Small words in phrases* (of / and / to / the / a), *Final -s / -es*, *Final -ed*, *th* — plus *Short words*, moved here from the spelling traps. **Patterns** now offers a 👂 Sound drill next to the 🎯 Spelling drill where it fits (missing / extra word → small words, plural -s → final -s, endings → -ed, misheard words → th and short words)
- **Drills → By tag**: one drill per tag — ❓ Unknown: learn 10 (word with tricky letters marked, phonetics, meaning, *Play all*), then write them; ✏️ Spell: write with the Chinese meaning shown, misses repeat until all right; 👂 Voice: *Which did you hear?* — four sound-alikes, including what you wrote before, with 🔊 on both words when you pick wrong, then write them; 🔚 Form: *Pick the exact form* — choices differ only in endings, -s, -ed, hyphens and spaces, then write them. Keys: 1–4 to pick, Space to replay, Enter for next
- **Mistakes → Repeats**: words you've got wrong at least twice, with every wrong spelling and its count; filters for *Same spelling twice*, *Still wrong last time* and *Right last time*; **Practice these**
- Tag descriptions now say exactly when to use each: 🔚 understood it, only the form is off · ✏️ understood it, spelled it wrong · 👂 know it and can spell it, didn't recognise it by ear · ❓ didn't catch it and couldn't spell it
- Fix: *fibre / fiber*, *meagre / meager*, *sombre / somber*, *calibre / caliber* now count as the same spelling

### v1.19
- Drills — two new traps: **-ous / -ious / -eous** (enormous, cautious, courageous) and **Short words (one syllable)** (fair, steel, toads — the vowel and last sound decide it)
- **Hidden vowels** now also finds weak /ə/ from each word's phonetics, not only a fixed list: about 1,600 corpus entries instead of ~280
- **High-frequency**: your record for a word now counts the phrases it's in (getting *compulsory course* right counts for *course*; in a wrong phrase, each word is checked on its own)
- Mistake practice and Today's review now record right answers too, so a word you've since got right no longer stays "wrong last time" in Drills and isn't picked first again
- Patterns: misheard words link to the short-words trap; ending mistakes include -ous

### v1.18
- Fix: mistake counts ("missed N×") could be multiplied when a backup was imported on a synced device, or a browser with existing data got a new device ID. Each device now keeps its own count and uploads that, instead of working it out from the total
- One-time repair: counts more than double the real number of misses (from dictation history and practice/review records) are set back to the real number; the repaired counts are written to the cloud and every device takes them on its next sync
- Fix: the same dictation saved twice (same chapter, same answers, within 6 hours, e.g. finished again on a second device that still had it open) now shows once in history

### v1.17
- New **Drills** tab
  - **Spelling traps**: the whole corpus grouped into 13 common spelling traps, tricky letters marked, tap a word to hear it; your accuracy per trap, *Weakest first* sorting, and drills of 20 (missed words first), only the ones wrong last time, or all
  - **High-frequency**: words ranked by how often they appear across the corpus, Top 50–500, with ✓/✗ record per word, the phrases they appear in, and practice for the filtered list or a random 20
- Drill results are saved and synced; mistakes go into the mistake list (under their chapter) and Patterns
- Patterns: **🎯 Drill this trap** button on each mistake type
- Fix: "los" for *loss* is now explained as double letters, not a missing plural -s

### v1.16
- After **Check**, each wrong answer shows the correct spelling with the part that didn't match highlighted, plus a short English note: "Double cc", "Vowel: a, not e", "Letter order: ei, not ie", "Plural: add -s", "Ending: add -ed", "Missing word: center", "Needs a hyphen", "\"carrot\" is a different word — listen again"…
- The answer column is wider and wraps; on the phone the answer and note sit on their own line under your input
- The results page shows the same highlight and note for every mistake
- **Check** and **Finish** save your progress and upload it right away (instead of waiting 2 minutes) — at most one upload every 15 seconds

### v1.15
- Mistakes tab now has three pages: **Words** (the list), **Patterns** and **Notes**
- Patterns: works out what kind of mistake each one was by comparing what you typed with the answer — uses your whole history, so earlier dictations count too; follows the round filter; "Practice N words" for each type; letters you mix up most (e.g. `a → e`); your own tag counts; most-missed words
- Mistakes in mistake practice and review are now kept too, so they show up in Patterns
- Notes: Markdown with preview (headings, lists, to-dos, bold, code), autosave, sync, **+ Note** from Patterns, download as .md; if two devices edit the notes offline, the one that loses can restore its version (both are kept)

### v1.14
- Answers are shown in full after **Check** (long phrases wrap instead of being cut off with "…")
- All answers shown in American spelling (community center, labor cost, color blind, analyze data…); the word list itself is unchanged so saved mistakes and history keep working
- Marking accepts British or American spelling for every word (e.g. centre/center, -ise/-ize, travelled/traveled); a correct British answer shows a small "US: …" hint
- Entries with two spellings (archaeologist=archeologist) or an abbreviation (RA(research assistant)) accept either form

### v1.13
- Phone feels like an app: tab bar at the bottom with icons, fixed frame (only the content scrolls — no more bouncing or jumping top bar), fits around the notch and home indicator
- No accidental zoom: pinch / double-tap zoom off, all inputs 16px so iPhone doesn't zoom in when you tap them; the frame resizes with the keyboard
- Chapters shown as a grouped list; section titles in plain sentence case; tap feedback on buttons; sync problems show as a dot on the Sync tab

### v1.12
- Phone layout: one chapter per row, compact round bar, full-width buttons, wider answer boxes, bigger tag buttons, smaller stat boxes
- Calmer sync: uploads 2 minutes after the last change (was 15 s), at most once a minute when leaving the page, pulls on return only after 5+ minutes

### v1.11
- Review timing: mistakes wait until the round is finished (or the next round starts) by default; "the next day" option keeps the old behaviour
- Speeds 0.75× / 1× / 1.2× / 1.4× / 1.6×; each round has a planned speed (R1 1×, then +0.2× per round) used for chapter dictations
- Installable on phones and works offline (home-screen app, offline cache); phone layout tweaks
- The sync box accepts a whole sync link, not just the token

### v1.10
- Save and resume a chapter dictation (normal or shuffled); saved progress syncs between devices; **Start over** discards it
- Round bar shows words done (e.g. 1,234 / 5,873) and the estimated time to finish the round
- Time estimate for every chapter and "time left" while dictating, from your own pace (active time is now recorded with each dictation)

### v1.9
- Tags are single-choice with emoji: ❓ Unknown · ✏️ Spell · 👂 Voice · 🔚 Form (older multi-tags keep the first one)
- Fixed the top bar jumping on every sync (the sync badge now has a fixed width)
- Tags sit on the same line as the word (check view, results, mistake list); on phones they wrap below
- Sync: uploads wait 15 s after the last change instead of 2 s; on a GitHub rate limit, sync pauses until GitHub's reset time and resumes automatically instead of retrying; request count shown in the Sync panel; no more empty per-device counters in the cloud file

### v1.8
- Tag mistakes during **Check** with keys 1–4, Space = other, Enter = next mistake; "Other" tag removed
- Mistake list sections collapsed by default; count shown as "missed N×"
- Much faster: Check on a large mistake list went from ~5 s to ~0.2 s; mistake list renders only opened sections

### v1.7
- Rounds with a round bar (progress, average, speeds used, note) and round filter
- Mistake tags (multi-select), tag and status filters in the mistake list
- Today's review: spaced repetition (1 → 2 → 4 days, 3 correct in a row = mastered), 200 per day
- Each dictation now records round, speed, repeats and gap; history table shows round and speed
- A word is counted at most once per dictation (checking twice no longer double-counts)
- Rounds, tags and review progress are included in sync and backups

### v1.6
- English interface; the app is now `index.html` (the old Chinese file name redirects, keeping sync links working)
- Sync link: open it once on a new device to connect automatically

### v1.5
- Cross-device sync via a secret GitHub Gist; export / import backup
- Fixed the import page (missing `doImport` / `clearAllData`)
- Fixed the first syllable being cut off: the audio output is kept awake while dictating, and there's a short gap after cancelling speech before speaking again

### v1.4
- Normalise special entries (brackets, `=`, commas, `sb.` / `sth.`) before speaking; removed 4 leftover test entries (5,877 → 5,873 words)

### v1.3
- Results view: toggle between mistakes only and all answers

### v1.2
- Shuffled test, marked in history

### v1.1
- Built-in audio module: play, play all, auto, settings, voice test
