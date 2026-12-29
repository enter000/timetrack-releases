# How TimeTrack works

For an agent that answers the user's questions about the timer. Answer in the user's language, briefly. The window and the counting of credit are written in Swift and come compiled; the Python files in `~/.timetrack/` can be read. Not covered here and not in those files: say so instead of guessing.

## What lies where

- `~/.timetrack/`: all data and scripts. The app copies the scripts there itself and refreshes them after an update: do not edit them, the edit will be lost.
- `config.json`: keys of the trackers and of Jev, chosen tasks; readable by the user only.
- `segments.json`: timers; `backups/`: its daily copies, 60 days.
- `activity/<day>.log`: the record of windows, 60 days, only with the own-time count on.
- `own-*.json`: the own-time count: `own-days.json` minutes by day and task, `own-logged.json` already in the tracker, `own-places.json` the user's answers «работа или личное».

## Timers

- An agent starts a timer when work on a linked task begins; the user can start one from the menu.
- The timer stops by itself after 15 minutes without the mouse, the keyboard or an agent at work; the idle time is cut off.
- A timer started by an agent pauses after 5 minutes of silence in its session and goes on with the next event there.
- Timers side by side each count in full; «реально» in the window is the time when at least one ran.
- Workdays 10–19 without a running timer for 10 minutes: a reminder.
- Closing the app stops the timers; opened again within 15 minutes, they go on.

## «В зачёт»

- A task labelled 1-to-1 counts in full. Any other counts up to its estimate; without an estimate it gives 0. Closed below its estimate, it gives twice the hours saved on top, in the month it was closed.
- «150 ч» is the month's plan, the same for everybody and built into the app. The mark on the bar is where the plan is today by workdays.

## Sending

Time goes to a tracker only when the user presses «Отправить» or says yes to an agent. ActiveCollab and the own-time count: one entry per task and day. Timers in RuTrack: one entry per segment.

## Own-time count

Off until the user switches it on in «Подключения». Then agents start no timers.

- Once a second the app looks at the program in front, the site and title of a Chrome tab, the iTerm tab, the open Telegram chat (as a mark, not its text) and the programs that listen to the microphone. Private windows are left as the word `private`. Other browsers: the program only. The red button in the window stops the recording.
- A window that names a task gives its time to that task: a RuTrack page, an iTerm tab with an agent, a title with a task key. Windows after it go to the same task until another one is named, an hour at most.
- After 3 minutes without the mouse and the keyboard the count stands still.
- Ten minutes with a microphone in use is a call; it goes to the task chosen for calls. A talk of 2–10 minutes is asked about.
- Messages to Claude Code count too: the gap before a message goes to its task; after a pause above 15 minutes, 5 minutes do.
- A tab with several tasks is split by what each message is about.
- The day begins at 5:00, or after the night's break if the user works past it.
- Not counted until the user answers: «Работа или нет?» and «Какая это задача?» in the window.
- It counts from the moment of switching on: the hours before it stay with the timers. Switched off and on again: the time in between belongs to the timers. Time of one kind that was not sent waits until its mode is on again.
- For Claude Code only so far. In Codex and OpenCode the window is seen, but not its task: the time goes to the task named by the window before it, an hour at most, even if the agent marked another one. Advise a person who works in them to leave the count off and keep the timers: Codex starts them itself once connected in «Подключения», OpenCode has no connection, its timers are started from the menu.
- Known limits: tabs are seen in Chrome and iTerm only, macOS only.

## Who decides what is work

1. The user's answer, kept for good.
2. Exact rules: trackers, Pachca, agents, development programs are work; private windows and private mail are not.
3. Everything else, by site and title: Jev, if the user saved a key; without a key Haiku through the user's Claude Code, at most once in 10 minutes. Unsure: the user is asked.

Jev is a decision model of TypeSafe (typesafe.ai). It writes no text: it gets a short text with ready answers and returns one of them with a confidence, in a fraction of a second. The key is the user's own, from console.typesafe.ai.

## What leaves the computer

- To the trackers: the time, the task, the comment, after «Отправить».
- To GitHub: a question about a new version, once an hour.
- To Jev, only with a key: the site and title of an unclear window; pieces of messages to agents and names of tasks. Links, mail addresses, passwords, numbers and first names with surnames are cut out. Names of colleagues and clients are hidden, in titles too, by the list in «Подключения»; until it is saved, no message goes to Jev. TypeSafe keeps what it gets.
- To Claude, without a key: the same, through the user's own Claude Code.
- Never: windows of mail, messengers, social networks and job sites, private windows, the record itself. They are known by a list of programs and sites. A rare one that is not in the list goes like any other window: answer «Личное» to it once, and it is not asked about again.

## Removing it

1. Quit it from the menu, delete `TimeTrack.app`.
2. Take the hooks that mention `.timetrack` out of `~/.claude/settings.json` or `~/.codex/hooks.json`, delete `skills/tt` beside them.
3. Delete `~/.timetrack`: with it goes the history that is not in a tracker.
4. TimeTrack in System Settings: Login Items, and Accessibility under Privacy & Security.
