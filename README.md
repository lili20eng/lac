# LAC Radio Tracks

A community music library for the **Los Angeles Crimes** (LAC) in-game car radio.

Open the page, preview a track, tap **Copy Link**, and paste the link into the radio. Every link points straight at the audio file, with no redirects.

## How it works

- Tracks are plain audio files in the repo root, named `m01`, `m02`, `m03`, and so on.
- The page is a single static `index.html`. It probes the server for `m01`, `m02`, ... and builds the list on its own.
- Supported formats: `mp3`, `ogg`, `wav`.
- Scanning stops after 3 consecutive missing numbers, so do not leave gaps larger than 2 in the numbering.
- Hosted on GitHub Pages (`.nojekyll` is included).

## Listen / use

1. Open the site: https://lili20eng.github.io/lac/
2. Tap **Play** to preview a track.
3. Tap **Copy Link** and paste it into the LAC radio.

## Add your own track

Anyone can contribute by forking the repo.

1. **Fork** this repository.
2. Create a new branch in your fork, for example `add-m04`.
3. Add your audio file to the repo root using the next free number, for example `m04.mp3`.
4. Commit and push the branch.
5. Open a **Pull Request** from your branch to `main` of this repo.

Once merged, the track shows up on the site automatically. No code changes are needed.

### Rules

- Name files `mNN.<ext>` with the next unused number (`m04`, `m05`, ...). Two digits minimum.
- Use `mp3`, `ogg` or `wav`.
- Keep files reasonably small. GitHub rejects files over 100 MB, and smaller files load faster in the game.
- Only upload music you own or have permission to share. Royalty-free, Creative Commons and original tracks are welcome.
- One track per pull request is easiest to review.

## Host your own copy

1. Fork the repo.
2. Go to **Settings → Pages**.
3. Set the source to the `main` branch, root folder.
4. Replace or add your own `mNN` files.

Your site will be live at `https://<your-username>.github.io/<repo>/`.
