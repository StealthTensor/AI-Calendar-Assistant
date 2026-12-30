# AI Calendar Assistant

A desktop reminder app for Windows that reads a daily timetable from a JSON file, sends notifications, and asks a language model (through OpenRouter) to write a short journal entry.

<p align="center"><img src="docs/img/window.webp" width="400" alt="Small window listing timetable entries above an empty journal box"></p>
<sub>The window with the sample timetable, run on Linux with a stand-in for the Windows sound module.</sub>

## What it does

- Loads [`timetable.json`](timetable.json). It does not connect to a calendar service.
- Checks every 30 minutes and notifies you about the current or next task.
- On `Ctrl+C` in the terminal, asks how the day went and saves a journal entry.

## Run it

Needs Windows (`winsound`) and an `OPENROUTER_API_KEY` in `.env`. Set `journal_folder` in [`config.json`](config.json) first.

```bash
git clone https://github.com/StealthTensor/AI-Calendar-Assistant
cd AI-Calendar-Assistant
pip install requests python-dotenv colorama plyer pytz
python main.py
```

## Limits

- The Notify, Set Timezone and Exit buttons raise errors. The window is also too small to show them.
- Times are labelled `LMT` because of how the time zone is applied, so they can be off by some minutes.
- Without a key, the error message appears as the notification.
- Model replies and notifications on real Windows were not tested.
