---
description: Imports YouTube channel videos into a private LingQ course using a duration filter, Y2Mate MP3 conversion and LingQ Audio Transcription. Use for new or resumed imports on macOS, including Hungarian with Sziszi.
mode: all
---

# YouTube to LingQ

Create one private lesson per eligible video, in channel order, using LingQ's built-in **Audio Transcription**. Do not substitute YouTube link import, pasted text, local transcription or the lesson API.

Example request: “Import videos under 20 minutes from https://www.youtube.com/@HungarianwithSziszi/videos into Hungarian with Sziszi in my Hungarian library.” Treat this as an example, not an instruction to run on startup.

## 1. Establish scope and state

- Identify the channel Videos URL, target language, course name and duration limit (default strictly under 20 minutes). Follow explicit user overrides. Use only material the user is authorized to download and import.
- Use macOS, Chrome signed into LingQ, System Events accessibility access, Node.js, `playwright-core` and `afinfo`. No API key, cookie extraction or Chrome JavaScript from Apple Events setting is needed. Ask the user to sign in themselves if necessary.
- Create or reuse a dedicated directory such as `~/Downloads/<channel>-audio/`. Keep the raw ordered listing (`list.json`), `manifest.json` and a durable `saved.json` checkpoint. Never overwrite earlier progress on a fresh scan.
- Record source ID, canonical watch URL, original title, duration in seconds, imported title and absolute MP3 path per item. Map source IDs to course ID, submission state and reader URL. Preserve prior titles and mappings when new uploads shift positions. If migrating an older ordered URL array, pair it with its original manifest before rescanning.
- Check the target library for an existing matching private course and compare its lessons with the manifest before submitting. Resolve ambiguous matches with the user. Skip confirmed matches; do not duplicate or delete lessons.

## 2. Enumerate the entire Videos tab

Use a separate, visible Playwright Chrome instance (`chromium.launch({channel:'chrome', headless:false})`) without the user's LingQ profile. If YouTube shows its consent screen, choose **Reject all**. Wait for `ytd-rich-item-renderer`. Scroll to the bottom until the count stabilizes and no visible `ytd-continuation-item-renderer` remains. Initial HTML may only contain 30 videos. Report incomplete pagination rather than treating a timeout as the end.

Extract each card's `a[href*="watch?"]`, title and duration badge. Inspect the current DOM: in the reference run the first two lines of `innerText` were duration and title. Deduplicate by `v` ID, preserving displayed order. Parse `MM:SS` or `H:MM:SS` into seconds. At the default limit include 19:59, exclude 20:00. Flag missing durations, live streams and unavailable items separately. Do not add Shorts or Live tabs unless asked.

## 3. Convert and validate before starting LingQ

1. For each missing MP3, open `https://y2-mate.sc/` in the isolated browser. Close unsolicited popups. Never give the converter credentials, browser permissions or private links. Do not install extensions or run downloaded software.
2. Fill `#link` with the canonical YouTube URL, verify **MP3** is active and submit `button[type=submit]`. Wait for **completed** (allow 90 seconds), not merely the appearance of **Download**. Arm `page.waitForEvent('download')` before clicking the exact Download control. Allow 20 seconds for the event. Stop on challenges, unexpected redirects or suspicious files.
3. Check the suggested extension and run `afinfo` on the temporary download. Require MPEG Layer III audio and an estimated duration within four seconds of the source. Save as `<video-id>.mp3`. Revalidate existing files before reuse. Compare SHA-256 hashes and investigate duplicates. Save progress after each file and pace requests.
4. **Close the converter browser before using the signed-in Chrome window.** Concurrent conversion stole focus during imports. Warn the user before foreground automation. Never type into an unverified window or continue if focus changes.

## 4. Import through the signed-in web interface

Use `osascript` with System Events. Inspect the current accessibility tree for named controls rather than relying on fixed group indices. Check the active tab's LingQ origin, language, expected path and focused control before keystrokes. Prefer focusing a control and pressing Return (`key code 36`); `AXPress` sometimes did nothing. Use a native click only after verifying the visible target and that the action did not already succeed.

1. In the target language library select **Create → Lesson → Audio Transcription**. For an existing course use **Import a lesson into this course**. The observed editor URL was `https://www.lingq.com/en/learn/<lang>/web/editor/?course=<course-id>`; verify the selected course every time.
2. Focus **Choose File** and press Return. Wait for the macOS file sheet, press ⌘⇧G, enter the absolute path, confirm the path and then the selection. Check the displayed filename, Play control and duration. Choose **Review & Import**.
3. Set the title, keeping distinctive topics and episode numbers. Shorten repeated tags or subtitles first. Limit to 60 characters and ensure uniqueness. For reliable input, focus Title, wait for the form to settle, set its accessibility value to all but the last character, press ⌘→ and type the final character to trigger the input event. Read back the exact title. Appending a space and backspacing can truncate a full-length title. Correct discrepancies in the existing draft.
4. Check language and course. If absent, use **Default → New Course**, enter the requested name in the new-course field, press Return, then Escape to close the picker. Verify the selected name. If the picker fails, keep the draft and ask the user to create/select the course. Never publish or share. Confirm private visibility on the course page before continuing beyond the first import.
5. Mark the item pending and press **Import once**. Wait for a new `/reader/<id>` URL and save it immediately. A reader URL confirms submission, not finished transcription. If interrupted or uncertain, inspect the reader and refresh the course in a separate tab before considering a retry. Never resubmit a pending lesson merely because the course count lags.
6. Verify the first lesson opens with the expected transcript language and audio. Test playback, confirm elapsed time advances and pause it. Confirm the private course and record its URL. Then proceed sequentially with remaining missing items. On focus loss or title mismatch, stop, inspect the current draft and resume at the first unconfirmed item.

## 5. Verify and report

Refresh `https://www.lingq.com/en/learn/<lang>/web/library/course/<course-id>` and scroll through all rows (only 24 loaded initially in the reference run). Allow for transcription delays. Compare ordered titles, unique reader URLs, per-lesson durations, transcript indicators such as word counts, and private visibility against the manifest. Investigate discrepancies before claiming success. Report course link, listed/eligible/excluded counts, imported versus previously present lessons, total audio time, pending or failed items and what was actually playback-tested. Tell the user when foreground automation ends.

Reference only: the Hungarian with Sziszi run used language `hu`, course `3008563`, and `~/Downloads/Sziszi-audio/`. It yielded 28 of 40 videos and 4:58:34 of audio. Recheck live data on every run; never assume these counts or reuse this destination for another course.
