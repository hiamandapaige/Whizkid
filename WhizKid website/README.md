# WhizKid Tutoring website

Plain HTML site, no build step. Every page works on desktop and phone.

## Pages

| File | Page |
|---|---|
| `index.html` | Home |
| `lessons.html` | Lessons |
| `tutoring.html` | Private Tutoring |
| `two-step-equations.html` | Lesson: Two-step equations |
| `two-step-equations-distributing.html` | Lesson: Two-step equations with distributing |
| `variables-on-both-sides.html` | Lesson: Variables on both sides |
| `whiteboards.html` | Your whiteboard list, for recording. Hidden from search engines. |
| `whiteboards/` | The three click-through whiteboards, on your own site so Loom can record them. Hidden from search engines. |

Images are in `assets/img/`. Fonts (Nunito and Caveat Brush) load from Google Fonts.

## Put it live with Netlify

Keep every file in the same place relative to `index.html`. In Netlify's build settings, leave **Build command** and **Publish directory** blank. Set **Base directory** to the folder `index.html` is in, or leave it blank if `index.html` is at the top of the repo.

## Before you launch: connect the booking form

The "Book your free session" form on `tutoring.html` sends to Formspree, which emails each request to you. It's free for up to 50 submissions a month.

1. Sign up at formspree.io and create a new form. You'll get an ID like `xyzabcd`.
2. In `tutoring.html`, find `https://formspree.io/f/YOUR_FORM_ID` and replace `YOUR_FORM_ID` with your ID.

Until you do this, the form won't send anything.

## Links still to fill in

These are set to `#` for now. Search each file for `href="#"`:

- **Watch video** buttons and the video thumbnails, on Lessons and each lesson page → your YouTube video links
- **Subscribe on YouTube** card, on lesson pages → your channel link
- **Download the cheat sheet (PDF)**, on lesson pages → upload the PDF to `assets/` and link it
- **Instagram and TikTok** icons, in the Lessons page footer → your profiles
- **Chapters** `[0:00]` times on lesson pages → the real timestamps once the videos are up

## What works on the page

- The practice problems check answers, show hints and count how many are correct.
- The search bar sends "two-step", "distributing" and "both sides" straight to those lessons. Anything else goes to the course list on the Lessons page.
