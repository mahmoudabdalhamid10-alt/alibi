# Alibi

**A daily murder-mystery game for Reddit.** Four suspects, three clues, one liar. A new case unlocks every day at midnight UTC, and the whole case plays out inside a Reddit post.

- Play the latest case: <https://www.reddit.com/r/emojidle_dev/>
- App listing: <https://developers.reddit.com/apps/alibi-daily>
- Demo video (40s): <https://youtu.be/CfeFM8IruOU>
- Hackathon submission: <https://devpost.com/software/emojidle>

## What it is

Reddit communities already gather around a daily ritual: the daily puzzle thread, the word game, the thread everyone checks with their coffee. Alibi gives a subreddit its own daily mystery, with no app to install, no account to create and no link to leave Reddit for.

Each day a short case is posted to the subreddit as a playable post. You read the setup, hear from four suspects, reveal clues one at a time, accuse someone, and find out whether you were right. It takes two or three minutes. Then you come back tomorrow.

## How a case works

Every case has the same shape, so a player learns the rules in ten seconds:

1. **The setup.** One short paragraph: who died, where, when, and the detail that does not add up.
2. **Four suspects.** Each one has a name, a role and an alibi in their own words.
3. **Three clues.** Revealed one at a time, on demand. Each clue rules a suspect out, and the cleared suspects get stamped CLEARED.
4. **The accusation.** Pick the remaining suspect and accuse.
5. **The reveal.** The verdict names the culprit and explains the reasoning that got there, so a wrong guess still teaches you how the case worked.

You can accuse whenever you like, but the result records how many clues you used: *Solved with 2 of 3 clues*. That is the score, and it is why people argue in the comments about who accused too early.

After the verdict the game shows your streak, your best streak and how many cases you have solved today, and **COPY RESULT** copies a spoiler-safe line you can paste into the comments without giving the answer away.

## The daily loop

- A scheduled job publishes the new case at **00:05 UTC**. The post is a Devvit custom post, so it renders as the game itself rather than a link out.
- The post carries the case number, the case title and a countdown to the next case, so late arrivals can see what is coming.
- Moderators can publish or re-publish a case by hand from the **mod menu** if the schedule ever misses, which makes the game safe to run in a community without a babysitter.
- Streaks, best streaks and the daily result are tracked per user across cases.

## Install on your subreddit

You need moderator permissions on the target subreddit and the Devvit CLI.

```bash
npm install -g devvit
devvit login
devvit install <subreddit> alibi-daily@0.0.10
```

Installing registers the app's scheduled job and its mod menu actions on that subreddit. If Reddit asks you to approve the app for the subreddit, accept it in mod tools, and the next case will post at midnight UTC.

## Tech notes

- **Platform:** Reddit Developer Platform (Devvit), TypeScript. The app runs on Reddit's hosted infrastructure; there is no server to operate.
- **UI:** a Devvit custom post built with React 19, styled as a case file: serif display type, typewriter body text, evidence cards and rubber-stamp verdicts. It is built to feel like something a subreddit made, not like an app that wandered in.
- **Server:** Hono routes on Devvit's serverless runtime, with Redis holding per-user state: played today, streak, best, and the daily solved/plays counters.
- **State:** that per-user streak, best streak and today's result are what make the daily return meaningful.
- **Content:** cases are hand-written and stored as data. Each case is a title, a setup paragraph, four suspects with alibis, three clues, one culprit and a reveal paragraph. Adding a case never touches game logic, which is why the daily schedule can keep running for months.
- **Scheduling:** a daily job at 00:05 UTC, with a manual mod action as the fallback.

## About this repository

This repository is the project's public documentation for the hackathon: what the game is, how the daily case model works, and how to install it on a subreddit. The app itself runs on Reddit's hosted Developer Platform and is distributed through the app listing linked above.

## Built for

Reddit's Game of the Day Hackathon, December 2026.

## License

No license is granted. The case text, art direction and design are the author's.
