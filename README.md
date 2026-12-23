# My Root record

A home-screen app for logging your own Root games: where you finished, your faction (and Vagabond character), the map, the card deck (Standard, Exiles and Partisans, or Squires and Disciples), the landmarks and hirelings in the game, and your score. Nothing about the other players is recorded.

It shows your wins, win rate, average finish, average score, your last 10 finishes (oldest to latest, with the latest ringed) and your streak. In Stats, each row gives the games played and average finish, with the win rate and wins on the right; rows from fewer than 3 games are faded, since a win rate from one or two games says little. A faction's page shows its maps, decks and game size once you've played it 5 times, and Stats shows maps, card decks, landmarks and hirelings once the year has 5 games (game size only when you've played with different numbers of players). Links at the top of Stats jump to each section, and Games groups your games by month. Tap a game in any list to see when it was played and its landmarks and hirelings, with **Edit game** there. In the Games list the badge gives your place and the number of players (or that you won); dominance and coalition wins are named, and points wins, the usual kind, aren't. Average score and average finish are plain averages of the scores and places you log. Stats breaks your results down by faction, Vagabond character, map, deck, landmark, hireling and player count, with the factions you haven't won with or played yet, a month-by-month chart and your records, including near misses (games you didn't win on 27 points or more). At a glance names a best faction and map only once you've won with them; until then it shows the one you've played most.

- **Setting up a game:** advanced setup can take a couple of days in an async game. Log it with **The game** set to **Setting up**: save the players, map, card deck, landmarks and hirelings, and leave your faction for later. It waits at the top of Home with how many days setup has taken (in gold) and **Pick faction**; picking one moves it to Playing (from today), with everything you saved.
- **Games in progress:** for games that run over a few days, log a game when it starts with **The game** set to **Playing**, or pick the faction for one you set up. It sits at the top of Home with the day it's on, its map and deck; with more than 4 going, Home shows the 3 that have been going longest and a link to the rest. Games lists them all under **In progress**, with the players, landmarks and hirelings, and a faction's page shows its own. If you run several at once, give each a name in **Notes** ("Discord 2", say): it shows as the game's name on Home. When it ends, tap **Add result**: the start date is kept and the finish date is today. Games being set up or played are left out of your stats until they have a result.
- **Faction pages:** tap a faction on Stats (or a faction tile on Home) for how you do with it: win rate, average finish and score, your form with it, where you finish, how you win, and its maps, decks, player counts, records and latest games.
- **Year recap:** once a year has 3 or more games, **Your year so far** on Home (or the recap button on Stats) opens a few swipeable cards about it: games and wins, results against the year before, your go-to and best factions, wins, factions tried, maps, highlights and a month-by-month chart. When two factions or maps are level, it says so. Through January, Home offers last year's recap. Swipe, tap the sides, or use the arrows.
- **Score over time:** on Stats and each faction page, a chart of your scores game by game (gold dots for wins), with a line for the average of your last 10 games so it follows your form. Tap a dot, or use the arrow keys, to see that game.
- **Quicker logging:** **Log game** opens at the stage you last used for a new game (Setting up, Playing or Finished). After saving, **Undo** takes a new game away again or puts a changed one back.
- **Goals:** on Home, **Set your goals** for the year: wins, games played, factions played, factions won with, Vagabond characters won with, maps won on, and a winning streak. Pick the ones you want and a number for each. Progress shows on Home, with whether wins and games played are on track for the year (tap a faction, character or map goal to see which are still to go), saving a game that reaches one says so, and the year recap has a goals card. Tap **Edit** to change them; untick them all to clear them. In December, Home offers next year's goals instead, so they're ready for 1 January. Goals are kept on the phone with your games but aren't in the CSV backup, so set them again on a new phone.
- **Landmarks and hirelings:** in the logging form these are folded under **Landmarks and hirelings** (its line shows what's picked); tap it to open. Tick the landmarks on the map (the Tower, Ferry, Black Market, Lost City, Legendary Forge and Elder Treetop) and the three hirelings, by the side that was in play: each card has its promoted side on the left and its demoted side on the right, like Forest Patrol or Feline Physicians. How many can be promoted follows the player count, as in the rules: 3 with 2 players, 2 with 3, 1 with 4, and none with 5 or more; the rest are demoted. Your own faction's hireling can't be picked, since it can't be in your game. Once a side has as many as the game allows, the rest of that side folds away; tap yours to change it. Stats gives each hireling card one row, with how often it was promoted and demoted, and shows the 6 you've had most often with **Show all** for the rest. Landmarks and hirelings first show how often each came up; win rates follow once you've logged 20 games for landmarks and 40 for hirelings, since a win rate from a handful of games says little.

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
- **Moving to a new phone:** save a backup on the old one, then use **Import CSV** on the new one (it's on the Stats tab, even before you've logged anything).

## Bring in games from the Claude version

If you logged games in the My Root record page in Claude, open it there, go to **Stats > Backup > Download CSV**, then use **Import CSV** here. Games you already have are skipped, so importing the same file twice doesn't double up.

The CSV has these columns: Date, Place, Players, Win type, Faction, Vagabond, Map, Deck, Score, Notes, Landmarks, Hirelings, Started, Status, ID. ID is each game's own ID: importing a backup skips only games that are already here, so look-alike games (same day, faction and map) all come back. A file without IDs is matched on every detail against the games already here. Date is the day a game finished, the day it started for one still in progress (Status "In progress", with no place), or the day setup began for one being set up (Status "Setting up", where Faction can be blank). Landmarks and Hirelings are lists split by semicolons, and a hireling can be named by either side of its card. Backups from the earlier version, without the last four columns, still import.

You can also write your own in a spreadsheet: Date (like 2027-01-05), Place and Faction are needed, and Players defaults to 4.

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

If you tap outside the logging form after entering something, it asks before throwing it away; **Cancel** closes it straight away.
