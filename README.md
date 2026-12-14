# Spelling Practice, Grades 4–5

A spelling bee practice app for the PSIA Grades 4–5 2026–2027 word list. It reads each word aloud, your child types it, and it scores each 20-word test. No account or sign-up needed.

Live site: https://worksheet-forge.github.io/Spelling45/
Setup help for families: https://worksheet-forge.github.io/Spelling45/help.html

## How it works

- Each test is 20 random words from the 800-word list. Words don't repeat until all 800 have come up.
- Tap the honeycomb button to hear the word again, or use **Say it slowly**, **Use in a sentence** and **Definition** for help.
- The score page shows every word, what was typed and the correct spelling. **Redo the missed words** retests just the misses.
- Answers aren't case-sensitive, and either spelling counts for words with two accepted spellings (like "canister, cannister"). Multi-word entries like "Nobel Prize" need every word, and hyphenated ones like "hand-me-down" need their hyphens.
- Works on iPad, iPhone, Android and computers. It can be added to the Home Screen and saved for offline use from Settings.
- Nothing is collected. Scores and progress stay in each device's browser.

## What's in this folder

- `index.html` is the app.
- `help.html` is the setup page for families.
- `audio/` holds the recorded clips (words, slow versions, sentences, definitions, letters and score messages), made with Kokoro text-to-speech. If a clip is missing, the app uses the device's built-in voice for it.
- `sw.js`, `manifest.webmanifest` and the icons let it work offline and install to the Home Screen.

The `audio` folder name must stay lowercase. GitHub Pages treats `Audio` and `audio` as different folders.

This app shares the `worksheet-forge.github.io` address with the Grades 2–3 app at `/spelling/` and the Grades 6–8 app at `/spelling68/`, but keeps its own progress, saved audio and Home Screen icon, so a family can install all three without them mixing.
