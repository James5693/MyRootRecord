# My Root record

A home-screen app for logging your own Root games: where you finished, your faction (and Vagabond character), the map, the card deck and your score. Nothing about the other players is recorded.

It shows your wins, win rate, average finish, points a game (40 for 1st down to 10 for last, as in Crown of the Woods), your last 10 finishes and your streak. Stats breaks your results down by faction, Vagabond character, map, deck and player count, with the factions you haven't won with or played yet, a month-by-month chart and your records.

## Set it up on GitHub Pages

1. On GitHub, create a new repository, for example `my-root-record`. It can be public or private (private Pages needs a paid plan).
2. Choose **Add file > Upload files** and drag in everything from this folder: `index.html`, `sw.js`, `manifest.webmanifest`, `README.md`, and the `icons` and `fonts` folders. Commit.
3. Go to **Settings > Pages**. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.
4. After a minute or two the page shows the address, like `https://your-name.github.io/my-root-record/`.

## Put it on your home screen

- **iPhone or iPad**: open the address in Safari, tap **Share**, then **Add to Home Screen**.
- **Android**: open it in Chrome, tap the menu, then **Add to Home screen** or **Install app**.

Open it from the home screen from then on. It works offline once it has been opened online.

## Where your games are kept

Your games are saved on the phone, in the app's own storage. They aren't sent anywhere, and no one else can see them, even though the app's address is public.

That also means:

- **Back up now and then.** On the Stats tab, **Save a backup** makes a CSV file. On a phone it opens the share sheet, so choose **Save to Files** (or iCloud Drive, or Google Drive). The app reminds you on Home after 10 games with no backup, or a month after the last one.
- **Deleting the app from your home screen deletes its games.** On iPhone, the home-screen app also keeps its games separately from Safari, so log games in the one you use.
- **Moving to a new phone:** save a backup on the old one, then use **Import CSV** on the new one.

## Bring in games from the Claude version

If you logged games in the My Root record page in Claude, open it there, go to **Stats > Backup > Download CSV**, then use **Import CSV** here. Games you already have are skipped, so importing the same file twice doesn't double up.

The CSV has these columns: Date, Place, Players, Win type, Faction, Vagabond, Map, Deck, Score, Notes. You can also write your own in a spreadsheet: Date (like 2027-01-05), Place and Faction are needed, and Players defaults to 4.

## Updating the app

Upload the new files over the old ones in the repository. The app checks for a new version each time it opens, and reloads itself once when one arrives. Your games aren't touched.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app |
| `sw.js` | Keeps the app working offline |
| `manifest.webmanifest` | Its name and icon for the home screen |
| `icons/` | App icons |
| `fonts/` | The Alegreya heading font, saved with the app so it works offline (open licence in `OFL.txt`) |
