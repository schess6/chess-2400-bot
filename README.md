# Chess 2400 bot

The bot page for the Chess 2400 Mac app. The app checks `feed/manifest.json` every night at 2 AM and, when the build number goes up, downloads the files listed there and checks each one's SHA-256 before using it.

- `feed/index.html`: the page (board, bot, scoresheet), with fonts bundled so it works offline.
- `feed/fonts/`: the page's fonts.
- `feed/manifest.json`: build number, label, and a SHA-256 for every file.
