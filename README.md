# Wallsend Maryland Tigers: Player's Player 2027

A mobile-first web app for weekly Player's Player voting across every Tigers team.
Hosted free on GitHub Pages, with votes stored in Firebase Firestore.

The 2026 app and its data are kept untouched at **/2026/**.

## What's new for 2027

* **Secret votes, revealed only in the CSV.** Each vote is sealed (encrypted) on the phone with the club's export key. Coaches and the app only ever see totals and who has voted. Who voted for who appears in one place: the admin's "Download all votes" CSV, unlocked with the export password.
* **Voting on your own phone.** Parents save the link to their home screen. After a vote, players see any rounds they still owe, then tap Done. Players who are up to date are greyed out.
* **Bigger, friendlier screens.** Big name tiles with coloured initials, a sticky vote button, confirm sheets, confetti and a progress bar.
* **Catch-up voting.** Players tap their name and see every open round they still need to vote for. Coaches can leave rounds open so anyone who missed a week can catch up.
* **QR code and share link** per team, straight from the coach page.
* **Results unlock when voting closes**, with round winner, ties handled, a season leaderboard and round wins.
* **Bulk add players** by pasting a list, any time in the season.
* **Opposition and dates** on each round.
* **CSV downloads** (all votes, and season totals per round) instead of clipboard copying.
* **Admin PIN is no longer in the code.** It is stored hashed, set on first use.

## Pages

| Page | Who | What they can do |
| --- | --- | --- |
| Vote | Players | Pick team (or scan the QR), tap own name, pick one teammate, lock it in |
| Coach | Coach (team + PIN) | Open and close voting, see who has voted, results and leaderboard, manage players and rounds, share link and QR |
| Admin | Club admin (PIN) | Everything a coach can do for every team, create and delete teams, reset coach PINs, clear votes, activity log, CSV exports, change PIN and export password |

## First time setup

1. Open the site and go to **Admin**.
2. Choose an **admin PIN** (4 to 8 digits) and an **export password** (8+ characters). Store the export password safely: without it the who-voted-for-who CSV cannot be unlocked. Vote totals still work.
3. Add each team with a coach PIN. Players can be added now or later.
4. Each round, the coach opens voting, players vote, the coach closes voting and announces the winner.

## Firestore rules

2027 data lives in new collections prefixed `pp2027_`. If your Firestore rules only allow the 2026 collections, add the rules in `firestore.rules`.

## Try it without touching real data

Add `?demo` to the address (for example `.../?demo`). Everything is saved on that device only, and the admin Teams tab offers a sample team.

## Data model

* `pp2027_teams/{teamId}`: name, coach name, coach PIN, players, rounds (status upcoming, open or closed)
* `pp2027_tallies/{teamId__roundId}`: vote counts per player and which players have voted
* `pp2027_ballots/{teamId__roundId__voterId}`: one per voter per round, the pick is encrypted
* `pp2027_config/main`: hashed admin PIN, public key and password-protected private key
* `pp2027_activity`: activity log (never includes who was picked)

## Honest security note

This is built for junior sport, with no logins. PINs keep honest people on the right page, but the database is open to anyone who goes looking with developer tools. The one strong protection is the sealed votes: who voted for who cannot be read without the export password.
