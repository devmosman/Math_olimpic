# Olympiad Practice Sprint

A timed 25-minute maths practice session for Grades 5-6, installable as a PWA.

- **16 minutes:** eight questions, answers hidden, "Mark and move on" after two minutes stuck.
- **9 minutes:** review two questions and sort each mistake into wording, setup, calculation or time.
- **Bonus:** one extra question with no hints, then a summary you can copy.

It also has the **full paper**: all 30 questions at your own pace, with the answer and an easy method for each one in English and Arabic. Full-paper progress is saved on the device.

Every solution also has a **step player** (Back / Play / Next): a drawing that builds up one step at a time, with a caption in English and Arabic.

## Use it

Live site: https://devmosman.github.io/Math_olimpic/

Open the link on a phone and choose **Add to Home Screen** to install it. It works offline after the first visit.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app: questions, timers, review and summary |
| `manifest.webmanifest` | App name, colours and icons for installing |
| `sw.js` | Service worker for offline use |
| `icons/` | App icons |

To add or change questions, edit the `ALL` list near the bottom of `index.html`, then raise the `CACHE` name in `sw.js`.

Sprint results are not stored; copy the summary before closing.
