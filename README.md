# Road Atlas landing page

A single static page (`index.html`) with its images and videos under `assets/`. It runs on GitHub Pages with no build step.

## Publish on GitHub Pages

1. Create a public repository named `roadatlas-site` under your GitHub account.
2. Upload everything in this folder to the repository root, including the hidden `.nojekyll` file.
3. In the repository, open Settings, then Pages. Under "Build and deployment", set Source to "Deploy from a branch", Branch to `main` and folder to `/ (root)`, then save.
4. The site appears at `https://siddharthabora.github.io/roadatlas-site/` within a few minutes.

If you use a different repository name, change the two `og:` URLs near the top of `index.html` so link previews show the right image.

## Connect the contact form (Formspree)

1. In Formspree, create a new form (for example "Road Atlas enquiries") with the inbox that should receive requests.
2. Copy its form ID, the part after `/f/` in the endpoint.
3. In `index.html`, replace `REPLACE_WITH_FORM_ID` with that ID. It appears once, in the form's `action`.
4. Send a test request from the live site and confirm it in Formspree.

Until the ID is set, the form says "This form is not connected yet" and points people to Akash's email. Each request carries a `cta` field showing which button brought the person to the form (`header`, `hero` or `direct`).

## Assets

- `assets/video/road-atlas-walkthrough.mp4`: the 1:55 walkthrough with voice-over and subtitles, road footage blurred.
- `assets/img/`: logos, favicon, social card, team photos, the hero frame and vibration inset, portal screenshots, the patch 0211 evidence images, the two example patches, the priority screen and the architecture and user-flow diagrams.

The page loads the Overpass typeface from Google Fonts and falls back to Arial if that is blocked.
