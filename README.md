# PlayInChess Fair Play: Online Chess Anti-Cheat, Public Tribunal and Moderation

**[PlayInChess](https://playinchess.com) is an online chess platform for live games, chess variants and puzzles — free or for real stakes. This is how it keeps every game fair: what the server checks, what gets recorded, how cheating is detected, and how the public Tribunal, appeals and moderation work.**

Some games on PlayInChess are played for real stakes. Online, one player with an engine can take money from everyone else, so fair play is part of the product's design. This repository explains that design in plain language, using the same rules and wording players see on the site.

> The live, authoritative version is at **[playinchess.com/fair-play](https://playinchess.com/fair-play)**. If this page and the site ever disagree, the site wins.

### Watch: how PlayInChess works

[![How PlayInChess Works: Fair Play, Anti-Cheat & Payments (video)](https://img.youtube.com/vi/pwswQLXS2a8/maxresdefault.jpg)](https://www.youtube.com/watch?v=pwswQLXS2a8 "How PlayInChess Works: Fair Play, Anti-Cheat & Payments")

*Video: [How PlayInChess Works: Fair Play, Anti-Cheat & Payments](https://www.youtube.com/watch?v=pwswQLXS2a8) on YouTube.*

![The fair-play page on playinchess.com](images/fair-play-page.png)

---

## Contents

1. [Principles](#principles)
2. [Prevention: what the server does on every move](#prevention-what-the-server-does-on-every-move)
3. [Recorded games](#recorded-games)
4. [Paid puzzles: what is collected, and only with consent](#paid-puzzles-what-is-collected-and-only-with-consent)
5. [Detection](#detection)
6. [Money: holds, refused payouts and refunds](#money-holds-refused-payouts-and-refunds)
7. [Reporting a player](#reporting-a-player)
8. [The Tribunal: public, community-run review](#the-tribunal-public-community-run-review)
9. [Appeals](#appeals)
10. [Reputation, sanctions and account locks](#reputation-sanctions-and-account-locks)
11. [Moderation and the audit trail](#moderation-and-the-audit-trail)
12. [What we deliberately do not publish](#what-we-deliberately-do-not-publish)

---

## Principles

- **The server is the referee.** Moves, legality and time are decided on our servers, never in your browser.
- **No one is banned by an algorithm.** Automatic checks can open a case, but only a panel of people, or staff in the cases listed below, can apply a penalty.
- **Due process in public.** Serious penalties need 4 of 5 votes from a randomly drawn panel of player-moderators. Every verdict is published with each reviewer's vote and written reasoning.
- **Collect as little as possible.** Free and rated play needs no telemetry and no consent. Extra signals are collected only in paid puzzle modes, only with explicit consent, and only as counts, never content.
- **Victims are made whole.** When a panel confirms engine assistance in a staked chess game, the player who lost gets the stake back, the fee taken on it, and the rating points the game cost them.

---

## Prevention: what the server does on every move

![What the server does, every puzzle session](images/server-checks.png)

**Every puzzle session:**

- *"Every move is validated on our servers. Your browser proposes a move; the server decides whether it counts — and an illegal one is rejected outright, not scored as a miss."*
- *"The solution never reaches your browser — there is nothing on your device to read it out of."*
- *"Time is kept on the server clock, from the moment a puzzle is served. Whatever your browser reports about elapsed time is logged, never scored."*
- A player can have only one live paid session at a time, and the rate of move submissions is limited.

![The fair-play banner on the puzzles page](images/puzzle-fairplay-banner.png)

**Every chess game:**

- Moves are checked for legality by the server, and the clock runs on the server.
- Stakes are held in escrow until the game ends.
- The server keeps a record of every move and connection. If you file a dispute, that record is what gets checked.

**Free and rated play:** *"No telemetry and no consent needed. Moves are checked on our server, solutions never leave it and time is kept by our clock."*

---

## Recorded games

Whoever creates a game chooses its fair-play level:

![The fair-play choice when creating a game](images/recording-choice.png)

- **No recording.** The game is protected by the server-side checks above. If there is a dispute, it can't be checked against video.
- **Recorded.** Both players share their camera, microphone and screen for the whole game. On devices that can't share a screen, only the camera and microphone are shared. The screen share must cover the entire screen, not one tab or window.

A player who joins a recorded game is told so before they accept. If a required source stays off for more than a short countdown, that player forfeits. If both recordings drop, the round is voided.

> **Status:** recorded games are being switched on now. The choice is already in the game creation panel; storage of the recordings is being enabled. The rules below are the policy recordings are kept under from day one.

**Who will be able to watch a recording, and for how long:**

- Recordings are kept for **30 days** after the game. They are kept longer only while a Tribunal case about that game is open or can still be appealed.
- A recording is opened **only if the game is reported**. The only people who can open it are the reviewers assigned to an open case about that game, and staff. Being a moderator is not enough. Once the case is resolved, its panel loses access too.
- Recordings are stored privately and served only through short-lived signed links.
- Players choose whether spectators can see their stream. If they turn it off, only the opponent sees them.

<img src="images/create-game-panel.png" alt="Create-a-game panel with the fair-play choice" width="380">

---

## Paid puzzles: what is collected, and only with consent

![Paid modes: what we collect, and how it is used](images/paid-telemetry.png)

Before your first paid puzzle session (a duel, race, tournament or rush), you agree that each move also reports what happened while that position was on the board:

- **Focus and tab changes:** how often the window or tab lost focus or was hidden, and for how long.
- **Pointer activity on the board:** how many presses and movements there were, whether a mouse hovered over the board, and whether the move was dragged or tapped.
- **Automation flags:** whether the browser reports being driven by a script, and which platform you play on.
- **Solve times**, compared with your rating and with the difficulty of each puzzle.
- **Nothing else.** No keystrokes and nothing about any other app. Only the counts above, and only in paid modes.

**How it is used:** *"A single glance away means nothing — people look away to think. A pattern repeated before strong moves is a reason for a person to look."* A person reviews any flagged session. A confirmed case goes to the Tribunal, where the player can appeal.

**What is kept:** the counts are stored with the puzzle attempt they came from. They are used only for fair-play review and Tribunal cases. They are never shown to other players, never sold and never used for advertising.

**Your choice:** you can withdraw consent at any time in *Settings → Privacy*. Paid modes then close for you, and everything else stays open. You are asked for consent again whenever what we check changes.

---

## Detection

Detection produces **leads for a person**, never automatic penalties. These are the categories of signals:

| Area | What is looked at | Who decides |
|---|---|---|
| **Staked chess games** | After the game, each move is compared with an engine's, each move time with a human's, and the play with the player's own history. Position difficulty and context are taken into account. | Automatic analysis can open a case; the Tribunal decides |
| **Paid puzzles** | The consented signals listed above, tied to the move they came before | Automatic flag, human review |
| **Collusion** | Resigning or agreeing a draw from a winning position, and win-trading between pairs of accounts | Automatic finding; only staff can turn it into a case, because the evidence includes account links that a player panel must not see |
| **Multiple accounts** | Accounts linked through shared wallet addresses and shared sign-in network or browser data. Weak signals are used only to back up stronger ones. | Automatic linking, human decision |
| **Player reports** | The game and the reporter's account of what happened | The Tribunal |

---

## Money: holds, refused payouts and refunds

**Paid puzzles.** At settlement your stake comes back straight away. Winnings above the stake wait for the fair-play review:

> *"Small payouts with a clean reading are credited within minutes; larger or flagged ones wait until a person has checked them. If cheating is confirmed, the payout is refused and a Tribunal case is opened, which can be appealed."*

The result card says where a payout stands: *Under fair-play review*, *Credited once the fair-play review is done*, or *Payout refused after fair-play review*. In the last case it links to the Tribunal case.

**Withdrawals.** Some withdrawals wait for a person before they go out. This happens while an engine-assistance case about the account is open, while a collusion finding names the account or an account linked to it, or when the account's reputation band calls for it. The site's own words: *"It is a standard step, not a judgement on you or your play."* Nothing is confiscated by an automatic check.

**Refunds to the victim.** When a panel confirms engine assistance in a staked chess game:

> *"the player who lost it gets the stake back — plus the fee taken on it — and the rating points that game cost are credited back. It is paid on the verdict, not on the flag, and it does not depend on the offender still having the money."*

If the verdict is later overturned on appeal, the platform repays the accused from its own funds, and the opponent keeps their refund.

---

## Reporting a player

- **From a profile:** *Report {player}*. You choose the game the report is about and say what happened. You can only report someone you have played.
- **From a chat message:** *Report* under the message, with an optional reason.
- **From a game:** *File a dispute*, and the server's record of the game is checked.

The report carries the game, the round that was in play, and your description of what happened (up to 500 characters). It opens a Tribunal case. Each accused player has at most one open case.

---

## The Tribunal: public, community-run review

![The Tribunal: how community moderation works, open cases, the public verdict archive, and how to become a moderator](images/tribunal.png)

The Tribunal is where cases are decided. Anyone can read it, including the verdict archive.

**How a case runs:**

1. **A case opens** from an automatic check or a player report, with the evidence attached. *The accused is anonymised until the verdict.*
2. **Five random reviewers vote blind.** Five qualified player-moderators are drawn at random. Each votes on their own and must write down why, and no one sees another vote until all five are in.
3. **A public verdict.** *"4 of 5 votes decide. If the panel splits or runs out of time, the accusation does not stand."* Afterwards the panel's names, votes and reasoning are published in the archive for anyone to check.

**Panel integrity:**

- Reviewers are drawn at random, so nobody can pick their cases.
- A reviewer who played the accused in the last 90 days is excluded automatically. A reviewer can also step aside for a conflict of interest.
- Voting against the final verdict lowers a reviewer's accuracy, and accuracy is public.
- Only the assigned panel, and only while the case is open, sees the detector's working.

**Who can be a moderator:** a player with a long record of rated games and a high reputation, an account at least six months old, and a passed calibration test on past cases. They also post a $20 good-faith bond, returned when they retire with accuracy of at least 70%. Moderators whose vote matches the verdict share the fine on a confirmed case.

**Case types:** abusive chat, deliberately losing rated games, trading wins with another account, playing on more than one account, and computer help in rated games.

![Due process for staked chess games](images/due-process.png)

---

## Appeals

- **One appeal per case**, filed within a fixed window after the verdict, from the appeal screen.
- You write a statement and can attach evidence: images, a PDF, or plain text such as a PGN. *"Only you and the staff reviewing your case can open them."*
- **Five new reviewers**, none of them from the original panel, re-review the case with your statement. **4 of 5 votes are needed to overturn**, and the panel has **72 hours**.
- Losing an appeal adds no further penalty. If the appeal wins, the lock is lifted at once, reputation is restored, and the public record is marked *Overturned on appeal*.

---

## Reputation, sanctions and account locks

**Reputation** is *"a public trust score from 0 to 100. It starts at 80, rises with clean play and falls when a violation is confirmed — minor ones automatically, serious ones only after a public Tribunal review."* The bands are Excellent, Good, Warning, Restricted and Suspended. It is a trust score, not a fair-play verdict: what the fair-play checks find is never shown there.

**Sanctions depend on the confirmed case type:**

| Case | Sanction |
|---|---|
| Abusive chat | Chat mute (7 days) |
| Playing on more than one account | Temporary lock (30 days) |
| Computer help in rated games | Permanent lock, lifted only by a successful appeal |
| Other types | Reputation only |

**Two kinds of lock:**

- **Freeze** (a review, not a ban): you can't play, deposit, stake or enter tournaments. Your wallet history stays readable, and *you can withdraw what's left whenever you like*.
- **Ban** (fraud): wallet history and withdrawals are closed. A ban is set only by an explicit staff decision.

A locked player can always file or follow an appeal.

---

## Moderation and the audit trail

- **Staff tools** cover role management (granting and revoking moderator and admin, with a list of recent changes), the review of collusion findings and linked accounts, the queue of paid-puzzle payouts awaiting review, and manual locks.
- **Everything leaves a trail:**
  - the public verdict archive;
  - each player's reputation history, with each change marked as automatic, by the Tribunal or by the system;
  - lifted locks, which are kept as history;
  - payout decisions, recorded with the staff member who made them;
  - the history of role changes.
- Tribunal records stay public after an account is closed, because the rules require an audit trail.

---

## What we deliberately do not publish

Exact detection thresholds, signal weights, hold levels, review cadence and how account links are scored stay private. In the words of the code that enforces them: *publishing thresholds and rates would tell a cheater exactly what to stay under.* The numbers that are part of the public rules (panel size, votes needed, the 72-hour appeal panel, 30-day recording retention, the reputation scale) are published above.

---

## Links

- Video, how PlayInChess works: **https://www.youtube.com/watch?v=pwswQLXS2a8**
- Fair play, live: **https://playinchess.com/fair-play**
- Play: **https://playinchess.com**
- Puzzles: **https://playinchess.com/puzzles**
- Terms of service: **https://playinchess.com/terms**

Questions or a case you want us to look at: use *Support* on the site.

---

<sub>This repository is documentation only; it contains no source code of the platform. Text and images © PlayInChess, published under [CC BY 4.0](LICENSE).</sub>
