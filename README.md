# Daily Diary

A simple desktop journaling app inspired by Day One, built with **Python** and **PySide6**.

![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![PySide6](https://img.shields.io/badge/UI-PySide6-green)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

## Features (v1)

- 📅 **Calendar navigation** — pick any date and write or edit that day's entry
- 📝 **Rich entries** — title, body text, mood, and comma-separated tags
- 🔍 **Full-text search** — instantly search across all entries by title, body, or tags (SQLite FTS5)
- 🗓️ **On This Day** — surface past entries written on the same day/month in previous years
- 💾 **Local storage only** — all data lives in a local SQLite database, nothing leaves your machine
- 🖍️ **Calendar highlighting** — dates with existing entries are bolded for quick reference

## Screenshot

*(add a screenshot of the running app here)*

## Getting Started

### Requirements

- Python 3.10+
- PySide6

### Installation

```bash
git clone https://github.com/yourusername/daily-diary.git
cd daily-diary
pip install -r requirements.txt
```

### Run

```bash
python main.py
```

Your diary data is stored locally at `~/.diary_app/diary.db` (SQLite).

## Project Structure

```
diary_app/
├── main.py                 # entry point
├── models/
│   └── entry.py             # Entry dataclass
├── database/
│   └── db.py                 # SQLite CRUD + full-text search
├── ui/
│   └── main_window.py         # calendar, editor, search UI
├── assets/
└── requirements.txt
```

## Roadmap (v2 ideas)

- [ ] Photo/attachment support per entry
- [ ] Local encryption / app lock (password-protected diary)
- [ ] Export entries to PDF or Markdown
- [ ] Writing streak & mood analytics charts
- [ ] Dark mode

## License

MIT
