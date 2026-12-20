# Level Up Alarm

A browser-based daily planner that turns scheduled tasks into quests. Break a task into subtasks, run a focus session and earn XP when you finish. Progress is stored in your browser.

## Run locally

You need Git, Python 3 and a modern browser. The app uses static HTML, CSS and JavaScript modules. Python serves the files without a build step.

**Use a dedicated browser origin.** The current service worker can delete other caches on the same origin during activation. **Reset All** clears all local storage on that origin. Choose an unused port or a separate browser profile to protect other apps. Different paths on the same host and port share storage.

```sh
git clone https://github.com/radiating-pumpkin0Zed/levelup-alarm.git
cd levelup-alarm
python3 -m http.server 8765 --bind 127.0.0.1
```

Open [the local planner](http://127.0.0.1:8765/). If you changed the port, use that port in the address. Press **Ctrl+C** in the terminal to stop the server.

## Try one quest

1. Open a task from the preset schedule. Add a note or break the work into subtasks.
2. Choose a difficulty and start a focus session. The timer alternates between 25 minutes of work and a 5-minute break.
3. Mark the task complete and check the XP total. Difficulty affects the reward.
4. Reload the same address in the same browser profile to check that progress persists. Use undo to reverse a completion.

## Customize the schedule

Edit `SCHED` in [js/data.js](js/data.js). Follow the structure of an existing entry and keep task IDs unique. Saved progress uses those IDs, so reusing an ID for a different task can associate it with old progress.

## Implementation notes

- [Task logic](js/app.js) manages focus sessions, completion, XP and undo.
- [Storage](js/storage.js) loads and saves daily records locally. Clearing site data removes saved progress.
- [Notifications](js/notifications.js) depend on browser permissions and background behavior. Check reminders on your device before relying on them.
- [The service worker](sw.js) manages cached assets. Offline availability depends on successful caching.
