# Growbit v0.3

A virtual pet that grows when you do. Your daily habits feed it, your quests level it up, and the stats you train decide what it evolves into.

## Put it on your Android phone

The app needs to be hosted on a web address before Chrome will install it. GitHub Pages is free and takes about ten minutes.

1. Make a free account at github.com and sign in.
2. Create a new public repository called `growbit`.
3. On the repository page, choose "uploading an existing file" and drag in everything from this folder: `index.html`, `firebase.js`, `manifest.webmanifest`, `sw.js`, `firestore.rules`, `README.md` and the `icons` folder. Commit the upload.
4. Go to Settings, then Pages. Under "Branch", pick `main` and `/ (root)`, then save.
5. After a minute or two your app is live at `https://YOUR-USERNAME.github.io/growbit/`.
6. Open that address in Chrome on your phone. Tap the three-dot menu and choose "Add to Home screen" (or "Install app").

It now opens full screen from your home screen and works offline.

## How the game works

Your pet hatches when you complete your first habit or quest. From there:

| Stage | How to get there |
|---|---|
| Baby (Blip) | Hatch the egg |
| In-Training (Tumble) | Reach level 3 |
| Rookie | Reach level 6. Your highest stat picks the form |
| Champion | Level 12 and at least 2 days old. More than 3 care mistakes during Rookie gives the Rogue form |
| Ultimate | Level 20 and at least 7 days old |

There are four stats, one for each task category. Body trains STR, Mind trains INT, Care trains SPR and Social trains CHA. Each path has its own Rookie, Champion, Rogue Champion and Ultimate, 18 forms in total.

Hunger drops every 3.5 hours while the pet is awake, and logging a meal fills two hearts. Joy drops every 4 hours. Water, walks, quests and the PLAY button bring it back up. The pet sleeps between bedtime and wake-up (10pm to 7am unless you change it), and nothing drops while it sleeps.

Care mistakes happen when the pet stays at zero hunger for an hour, or stays sick for six hours. Mess left on screen for two hours makes it sick. CLEAN and HEAL fix both.

Finish every habit in a day and you get a streak bonus the next morning.

Training gives up to five sessions a day of a timing game. It tops up a stat, but quests stay the main way to grow.

## Arena: tournaments and VS

Battles unlock once your pet reaches In-Training. Each turn you pick one move, and each move runs off one stat:

| Move | Stat | What it does |
|---|---|---|
| Strike | STR | A steady hit. CHA adds a little speed to it |
| Blast | INT | A big hit that costs 2 energy. You gain 1 energy per turn |
| Guard | SPR | Blocks most damage this turn and heals a bit |
| Trick | CHA | A chance to daze the foe so it loses its next turn |

Types have an edge over each other: STR beats CHA, CHA beats INT, INT beats SPR and SPR beats STR. A super effective hit does 25% more damage.

There are four tournaments: the Sprout, Rookie, Champion and Ultimate Cups. Each has three rounds against computer-controlled creatures, and the final is a boss. Entering costs one ticket and one hunger heart. You earn a ticket for every quest you finish, and two more for a full day of habits, so battling stays tied to getting things done. Winning gives XP, a stat point for the move you used most, a chance at an item, and a trophy plus a prize for winning the final.

Items go in your Bag. Snacks, toys and tonics look after your pet. Power Band, Brain Chip, Spirit Charm and Charm Bow each add 5 to a stat. XP Disks give 60 XP. Battle Potions heal 40% HP, one per battle.

VS mode works with fighter codes. Copy or share your code from the Arena, and your friend pastes it into "Add rival". They then fight a copy of your pet on their phone, with the computer playing your side. Beating a rival gives 25 XP once per rival each day. Send a fresh code after your pet levels up so friends fight the current version. For real-time battles, use Live battle instead.

## Online features (Firebase)

Version 0.3 adds live battles and cloud backup, both running on your Firebase project (growbit-6fb48).

One more step is needed in the Firebase console before they work. The database starts locked, so you have to publish the security rules:

1. In the left menu, open Databases & Storage, then Firestore Database.
2. Click the Rules tab.
3. Delete everything in the editor and paste in the whole contents of `firestore.rules` from this folder.
4. Click Publish.

The rules let anyone using the app create and join battle rooms. Only the two players in a room can change it, and a guest can only change their own seat and move. Backups can only be opened by someone who has the 24-character backup code, and nobody can browse a list of rooms or backups.

Live battles: one player taps "Create a room" in the Arena and shares the 5-character code. The other types it in and taps Join. Both pick a move each turn, and once both have chosen, the round plays out on both phones. The player who made the room acts as referee, so they should keep the app open until the battle ends. You get XP for your first 5 live battles each day: 30 for a win, 10 for a loss.

Cloud backup: go to Settings and tap "Turn on cloud backup". You will see a backup code. Save it somewhere safe. After that the app backs up on its own every few minutes while you use it. On a new phone, open the app, go to Settings, open "Restore a pet from a backup code" and enter the code.

If something online doesn't work, check these three things: the rules are published, Anonymous sign-in is turned on under Security, then Authentication, and your github.io address is listed under Authentication, then Settings, then Authorised domains.

## Things to know

Your save lives in the phone's browser storage. Turn on cloud backup, or use Settings then Export now and then, so you don't lose your pet.

Reminders work while the app is open or was used recently. Android pauses web apps in the background, so reminders that arrive at an exact time even when the app is closed need a small push server. That is planned for a later version.

All the pet sprites are original pixel art made for this app, so you are free to use and change them.
