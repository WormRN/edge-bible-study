# Scripture audio timings

`bsb-hays/{BOOK}.json` — verse start times for the Berean Standard Bible as read by Barry Hays.
Shape: `{ "chapter": [[verse, startSeconds], …] }`. All 1,189 chapters, 31,086 verses.

**Recordings:** dedicated to the public domain; from https://openbible.com/audio/hays/. EDGE plays its own copy from
https://audio.formed.bible/bsb-hays/ (Cloudflare R2 bucket `edge-audio`). Not stored in this repository.

**Timings:** the `hays` set from the SDA Church App
(github.com/New-York-Chinese-Seventh-day-Adventist/sda-church-app, Apache License 2.0),
the folder format the Free Use Bible API (bible.helloao.org) imports.

**Changed for EDGE:**
- Reshaped so each time carries its verse number.
- Leviticus 19 had no times; they were set from the pauses in the recording.
- Lists of names and numbers had drifted by up to 16 seconds and were re-timed from the pauses in the
  recording: Ezra 2, Nehemiah 7, and single verses in Genesis 25, Numbers 2, Numbers 31, Joshua 21.

To add another recording, see `AUDIO` in `index.html`.
