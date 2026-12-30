<div align="center">

<a href="https://icarus-uma.com/"><img src="icarus.png" alt="Icarus" width="120" /></a>

# Icarus

### The original headless API bot for Umamusume.

#### Every scenario. Every account. Start to bank, hands-free.

**Icarus plays Umamusume: Pretty Derby for you, through the game's own protocol, not your screen.**
It signs in, trains every turn, races your schedule, answers every event, buys the right skills, banks the parent, runs your dailies, looks after your club and starts the next career. Then it does it again. And again.

[![Website](https://img.shields.io/badge/Website-icarus--uma.com-FF8A3D?style=for-the-badge)](https://icarus-uma.com/)
&nbsp;
[![Download](https://img.shields.io/badge/Download-Icarus_5.9-D4A017?style=for-the-badge)](https://github.com/Remezzo/Umamusume-Icarus/releases/latest)
&nbsp;
[![Discord](https://img.shields.io/badge/Discord-Join_the_Icarus_hub-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/wpbd3hTBDc)

![Platform](https://img.shields.io/badge/platform-Windows-0078D6)
![Version](https://img.shields.io/badge/release-5.9.0-D4A017)
![Signed updates](https://img.shields.io/badge/updates-Ed25519_signed-1f7a4d)
![Scenarios](https://img.shields.io/badge/scenarios-URA_%C2%B7_Unity_Cup_%C2%B7_MANT_%C2%B7_Grand_Live_%C2%B7_Grand_Masters-2b2b2b)
![Accounts](https://img.shields.io/badge/accounts-up_to_12-2b2b2b)
![License](https://img.shields.io/badge/license-Proprietary-c02626)

<sub>Windows · Steam · Global client · part of the Icarus Suite</sub>

**[Website](https://icarus-uma.com/)** · **[Setup guide](https://icarus-uma.com/setup/)** · **[What's new](https://icarus-uma.com/changelog/)** · **[FAQ](https://icarus-uma.com/faq/)**

<a href="https://icarus-uma.com/"><img src="images/training.webp" alt="An account's Training tab in Icarus 5.9" width="860" /></a>

<sub>An account's Training tab in Icarus 5.9. <a href="https://icarus-uma.com/#try">Click through the real interface on the website.</a></sub>

</div>

> [!TIP]
> <a href="https://umas.gg/"><img src="images/suite/umas.png" alt="umas.gg" width="92" height="92" align="left" hspace="14" /></a>
>
> **Meet [umas.gg](https://umas.gg/), our community site for Global players.**<br />
> See how your club ranks, look up trainer profiles, follow Team Trials, find your next parents and plan with the calculators. It has its own page inside Icarus too.
>
> [![Visit umas.gg](https://img.shields.io/badge/Visit-umas.gg-B884E0?style=for-the-badge)](https://umas.gg/)

---

## At a glance

| | |
|---|---|
| **Scenarios** | URA Finale · Unity Cup · Make a New Track (Trackblazer) · Grand Live · Grand Masters, each with its own strategy |
| **Learned engines** | In Grand Live and Grand Masters a machine-learned engine plays every turn. Nothing to tune |
| **Two ways to train** | Icarus plays every turn itself, **or** keeps the game's own Independent Training running back to back |
| **Speed** | A URA, Unity Cup or Grand Live career in about **17 minutes** at the shipped human-like pace, or set your own pace in **Speed** |
| **Accounts** | Up to **12** game accounts behind one Steam sign-in, each with its own setup and history |
| **Beyond careers** | Dailies, Team Trials, Champions Meeting, event rewards, clubs, friends, inventory, support cards |
| **How it plays** | The game's own API. **No OCR. No screenshots. No clicks. No game window.** |
| **Hands-off** | Weekly schedule, trainee looping, dailies between careers, box-full cleanup, self-healing sessions |
| **Trust** | Pacing calibrated from 58 real careers · signed updates · local-only dashboard · credentials encrypted by Windows |
| **Quality** | Thousands of automated checks on every release, and a verifier that boots the real executable before anything ships |

---

> [!IMPORTANT]
> ### Quick start: unzip, then double-click `Icarus.exe`
>
> Everything Icarus needs is inside that one file. There is nothing else to install.
>
> 1. **[Download `Icarus.zip`](https://github.com/Remezzo/Umamusume-Icarus/releases/latest)** here or from **[icarus-uma.com](https://icarus-uma.com/download/)**. It is the same file in both places.
> 2. Unzip it and keep the `Icarus` folder somewhere of its own (not Downloads). Your settings, sign-in and history live beside `Icarus.exe`.
> 3. Double-click `Icarus.exe`. Windows may show *Windows protected your PC*, because Icarus is signed with its own certificate. Choose **More info**, then **Run anyway**. The dashboard opens at <http://127.0.0.1:1717>.
> 4. **Sign in to Steam once** with the account that owns Umamusume. Every later sign-in is unattended.
> 5. Open your account, pick the deck, friend card, trainee and parents, and press **Start**.
>
> With pictures and more detail: **[the setup guide](https://icarus-uma.com/setup/)**.

---

## New in 5.9

- **Factor Research.** See the prize box, the Research Gauge and your reports on the Events tab. Icarus can boost careers for the gauge, collect the prizes and upgrade a spark.
- **Sparks, your way.** Choose whether stars count, ask for a minimum number of sparks, and re-roll at the end of every career if you want to.
- **Looping for Independent Training.** Icarus picks the uma, her deck, preset and parents for each session.
- **Parent affinity.** See it on every parent card, and sort by it.
- **Finer skill buying.** Pick the first turn to buy on, save SP for pink skills, or put your own list first at the career end.
- **Trackblazer rival races** and **Champions Meeting Finals** that start by themselves.

Everything in this version and the ones before it: **[What's new](https://icarus-uma.com/changelog/)**.

---

## Why the game's own API changes everything

Most automation for this game watches the screen: screenshots, template matching, simulated taps. It breaks on a resolution change, a UI patch or a window that lost focus, and it can only ever *guess* what the game is showing.

Icarus has **no OCR, no image recognition and no synthetic input anywhere in it.** It talks to the game servers the way the game client does, and reads cards, skills, races and events from your own installed game data.

| | Screen automation | Icarus |
|---|---|---|
| Resolution, DPI, language | Must match its templates | Irrelevant |
| Game window | Must stay open and in front | Not needed. The game doesn't even have to be running |
| Your PC while it runs | Taken over | Free to use |
| Career speed | Bound to animations and cutscenes | The pace you choose |
| Reading a stat | "Probably 1,240 Speed" | Exactly 1,240 |
| A new card, skill or race | Broken until someone re-templates it | Read from the game's own data |
| A game update | Often a week of fixes | Icarus picks up the new version itself |

---

## Everything it does

### Two ways to train

- **Icarus plays.** Training, rest, recreation, infirmary, races, events, items and skills, turn after turn.
- **The game plays.** Independent Training, kept running back to back. Icarus starts a session, the game's server plays it, and Icarus banks it and starts the next, with your race schedule and skill lists applied.
- **When to stop.** After a number of careers, at a fan total, when a rule you set is met, or never.
- **Restore TP** with bottles, free carats or both. Only Toughness 30 bottles are used, never event keepsakes, and paid carats are never spent.

### The engines

- **Learned engine (Grand Live and Grand Masters).** A machine-learned model plays every turn: trainings, rest, outings, songs and lessons, knowledge fragments and Wisdom. Grand Masters is played by the built-in **GM-24**, which also works toward the trainee's pink skills. Booked races and career goals always come first.
- **Logic Based (every other scenario).** It ranks the five facilities by what each one adds to the career's final rank. Press **Generate** for the trainee you picked, or set the limits yourself.
- **Watch it think.** The live **Training evaluation** shows what was picked each turn, and why.

### Racing that protects the career

- **Your schedule is in charge.** Nothing ever skips a race you booked. Icarus warns you about a risky plan, it never overrides it.
- **Objectives.** It enters the right race for every career goal.
- **Fan farming**, **every suited G1**, or a schedule built by hand, filtered by surface, distance and running style.
- **Clocks.** Retry a lost race with an Alarm Clock on the races you mark.

### Skills it buys like an expert would

- **Your list first**, then the scenario's own skills, then what suits your trainee, most rating per point first.
- **Mid-career it buys useful skills only. At the career end it spends everything**, or waits and lets you pick the last ones yourself.
- **23 skill groups** to buy or ban in one click: golds, greens, debuffs, recovery, acceleration, a distance, a style and more.
- **Pink skills.** Icarus evolves up to two when their conditions are met.
- **Clear logs.** Every purchase with its reason, its price and the SP left.

### Decks, friends, parents and sparks

- **Recommend a deck** from the cards' own effects, or from the careers your cards actually produced.
- **Friend cards.** Pick one and Icarus refreshes the list until it turns up.
- **Parents.** Owned or borrowed, with affinity, an inheritance preview and a search over every spark the game can roll.
- **Spark re-roll.** List the sparks you want, and Icarus uses the game's re-roll and keeps the better set.

### Looping and veterans

- **Looping.** A pool of umas, each with her own deck, preset and running style, farmed for the sparks you want. It only ever uses your own parents.
- **Every veteran scored 0 to 100 as a parent.** With auto-delete on, a full box clears itself.
- **Always protected:** favourites, locked umas, Team Trials members and parents in use.

### Up to 12 accounts, one dashboard

- **Sign in to Steam once.** Every other account is reached with its own Data Link password. Add them one at a time or paste a list.
- **Every account keeps its own setup**: preset, deck, trainee, parents and looping.
- **Claim on all** visits every account and collects everything.

### Dailies and events

- **Reward collection**, **Team Trials**, **Daily Races**, **Legend Races** and the **Daily Shop**, on their own or between careers.
- **Champions Meeting.** The day's entries with your team or Icarus's best three, and every result with its opponents.
- **Transfer event** and **Factor Research**, both off until you switch them on.
- **Gacha tab.** Banners, rate-up cards and exchange points. Every pull asks you to confirm its exact cost.

### Clubs, friends and inventory

- **Clubs.** Invite trainers, promote, demote and remove members, see fans this month, and donate to requests by hand or automatically.
- **Friends.** Follow by Trainer ID and clean up inactive follows. Mutuals are protected.
- **Inventory and support cards.** Sell, redeem, limit break and level up, each showing its cost first.

### A dashboard built for watching it work

- **Dashboard, Statistics and Logs.** The live career, every finished one, leaderboards, a Hall of Fame, and logs that explain themselves in plain words.
- **A weekly schedule** with time windows per day, dailies and breaks built in.
- **Discord notifications** when a career finishes or something needs you.
- **umas.gg built in**, for finding parents and support cards and planning your carats.
- **Help, built in**, with an error-code lookup that filters as you type.

### It heals itself

- **Expired sessions** are renewed and the career carries on.
- **Maintenance and busy servers** are waited out, never hammered.
- **Game updates** are picked up on their own.

---

## Built to be trusted

- **Human-like pacing, calibrated from 58 real careers.** **Speed** lets you choose a turn delay or a target career time instead. The faster you go, the less human it looks, and the risk is yours.
- **Your credentials stay on your PC**, encrypted with Windows' own protection. They only ever go to the game's and Steam's own servers to sign you in.
- **Local by default.** The dashboard answers only your own PC.
- **Signed updates.** The updater installs only a release whose signature verifies.
- **Scrubbed logs.** Exports leave out tokens, passwords and personal paths.

---

## Requirements

- **Windows 10 or 11**, 64-bit
- A Steam account that owns Umamusume: Pretty Derby (**Global**)
- The Trainer ID and Data Link password of each account you want to run

**Linux:** there is no Linux version, but Icarus can run under [Wine](https://www.winehq.org/) or Proton. Put `Icarus.exe` in a folder of its own and run `wine Icarus.exe` from there. If it gives you trouble, ask on the [Discord](https://discord.gg/wpbd3hTBDc).

## Updating

Icarus tells you when a new version is out. **Settings → Updates → Check for updates → Download & install**, then restart. Your accounts, presets and history are kept, and **Roll back** returns to the version you had before.

It works the same whether you downloaded Icarus here or from the website. If Icarus can't start at all, `Update Icarus.bat` beside it does the same job.

---

## FAQ

**Does the game have to be open?**
No. Icarus talks to the servers directly.

**Can I play on the account while Icarus is running it?**
Press Stop first. The game and Icarus share one sign-in, so playing while it runs signs one of them out.

**How many accounts can it run?**
Up to 12 saved accounts, one playing at a time.

**What happens after a game update?**
Open the game once so it downloads the new data. Icarus picks up the new version itself.

**Where's my data?**
In the folder beside `Icarus.exe`. Back up that folder and you have backed up everything.

**Does it work with the Japanese game?**
No. This Icarus is for the Global version on Steam.

**Something went wrong. How do I get help?**
**Logs → Export log** gives you a file with personal details masked. Post it on the [Icarus Discord](https://discord.gg/wpbd3hTBDc).

More answers: **[icarus-uma.com/faq](https://icarus-uma.com/faq/)**.

---

## Honest notes

- **Automating the game is against Cygames' Terms of Service and carries real account risk.** Nothing makes automation undetectable, and nobody should tell you otherwise. Use it in moderation, at your own risk.
- **Keep the dashboard to yourself.** If you turn on Remote access, anyone who can reach that address controls Icarus.
- **The game has no undo.** Club actions, sales, deletions and pulls are real. Icarus shows the cost first, but once they run, they're done.
- **Get Icarus only from [icarus-uma.com](https://icarus-uma.com/), this page or the Icarus Discord.** A copy from anywhere else may not be the real one.

---

## Screenshots

<div align="center">

| Dashboard | Accounts |
|:---:|:---:|
| ![Dashboard](images/screenshots/dashboard.webp) | ![Accounts](images/screenshots/accounts.webp) |
| **Decks** | **Skills to buy** |
| ![Decks](images/screenshots/deck.webp) | ![Skills to buy](images/screenshots/skills.webp) |
| **Veterans** | **Dailies** |
| ![Veterans](images/screenshots/veterans.webp) | ![Dailies](images/screenshots/dailies.webp) |
| **Events** | **Statistics** |
| ![Events](images/screenshots/events.webp) | ![Statistics](images/screenshots/statistics.webp) |
| **Race schedule** | **Gacha** |
| ![Race schedule](images/screenshots/races.webp) | ![Gacha](images/screenshots/gacha.webp) |
| **Support cards** | **Trainees** |
| ![Support cards](images/screenshots/cards.webp) | ![Trainees](images/screenshots/trainees.webp) |

</div>

*Taken from Icarus 5.9 on a real account. Other players' names and all IDs are changed. [Click through the real interface on the website.](https://icarus-uma.com/#try)*

---

## The Icarus Suite

Six tools for Umamusume: Pretty Derby, made to go together. Pick the ones you need.

<table>
<tr>
<td width="33%" align="center" valign="top">
<a href="https://umas.gg/"><img src="images/suite/umas.png" alt="umas.gg" width="96" height="96" /></a>
<h3>umas.gg</h3>
<b>The community site</b><br /><br />
Global's club rankings, trainer profiles, Team Trials, parent search and calculators, on the web.<br /><br />
<a href="https://umas.gg/">Website</a>
</td>
<td width="33%" align="center" valign="top">
<a href="https://icarus-uma.com/"><img src="icarus.png" alt="Icarus" width="96" height="96" /></a>
<h3>Icarus</h3>
<b>The headless career bot</b><br /><br />
Plays the game for you through its own protocol, with the game off. Training, dailies and your whole account, automated.<br /><br />
<a href="https://icarus-uma.com/">Website</a> · <a href="https://github.com/Remezzo/Umamusume-Icarus">GitHub</a> (you are here)
</td>
<td width="33%" align="center" valign="top">
<a href="https://sundial.moe/"><img src="images/suite/sundial.png" alt="Sundial" width="96" height="96" /></a>
<h3>Sundial</h3>
<b>The Independent Training loop</b><br /><br />
Runs the game's own Independent Training on a loop, career after career, on up to 30 Global accounts, and does your dailies too.<br /><br />
<a href="https://sundial.moe/">Website</a> · <a href="https://github.com/Remezzo/Umamusume-Sundial">GitHub</a>
</td>
</tr>
<tr>
<td width="33%" align="center" valign="top">
<a href="https://uma-x.net/"><img src="images/suite/umamusumex.png" alt="UmamusumeX" width="96" height="96" /></a>
<h3>UmamusumeX</h3>
<b>The private server</b><br /><br />
Your own private server for Global and Japan, both in English. Every scenario, any banner, every rule yours to change.<br /><br />
<a href="https://uma-x.net/">Website</a> · <a href="https://github.com/Remezzo/UmamusumeX">GitHub</a>
</td>
<td width="33%" align="center" valign="top">
<a href="https://fortunareroller.com/"><img src="images/suite/fortuna.png" alt="Fortuna" width="96" height="96" /></a>
<h3>Fortuna</h3>
<b>The account reroller</b><br /><br />
A fully headless account reroller for Global. Mints accounts and spends every carat on your banner, with the game closed.<br /><br />
<a href="https://fortunareroller.com/">Website</a> · <a href="https://github.com/Remezzo/Umamusume-Fortuna">GitHub</a>
</td>
<td width="33%" align="center" valign="top">
<a href="https://overseer.moe/"><img src="images/suite/overseer.png" alt="Overseer" width="96" height="96" /></a>
<h3>Overseer</h3>
<b>The in-game companion</b><br /><br />
Skip what you've seen, play in your language, and weigh every turn with a live advisor. Global and JP.<br /><br />
<a href="https://overseer.moe/">Website</a> · <a href="https://github.com/Remezzo/Umamusume-Overseer">GitHub</a>
</td>
</tr>
</table>

<sub>Also on GitHub: <a href="https://github.com/Remezzo/Umamusume-Un-Follower">Un-Follower</a> cleans up your follow list, and <a href="https://github.com/Remezzo/Umamusume-Fan-Tracker">Club Manager</a> posts club leaderboards to Discord.</sub>

## License

Icarus is proprietary, closed-source software. You may download and run the official release for your own personal use. You may not modify it, redistribute it, reverse engineer it or use any part of it in your own projects. The full terms are in [LICENSE](LICENSE), the same as [on the website](https://icarus-uma.com/license.txt).

---

<div align="center">

**[Website](https://icarus-uma.com/)** · **[Download Icarus](https://github.com/Remezzo/Umamusume-Icarus/releases/latest)** · **[Join the Discord](https://discord.gg/wpbd3hTBDc)**

<sub>Icarus is an unofficial, independent tool. It is not affiliated with, endorsed by or connected to Cygames, Inc.</sub>

</div>
