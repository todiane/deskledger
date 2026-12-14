---
name: install-deskledger
description: Download DeskLedger (free, open-source, Windows-only bookkeeping app for sole traders) from GitHub, install it on the user's own Windows computer and get it running. Use when the user asks to install, set up, or run DeskLedger.
---

# Install DeskLedger for the user

You are helping a person install **DeskLedger**, a free, open-source (MIT) bookkeeping app for
one-person businesses. It runs entirely on their own computer. Source:
https://github.com/todiane/deskledger

Work through the steps below in order. Explain what you are doing in plain, friendly language.
Assume the person is not technical.

## Disclaimer: tell the user this first

Before doing anything, show the user this notice in your own words and make sure they are happy to go ahead:

> DeskLedger is free, open-source software provided "as is" under the MIT License, with no warranty of any kind. It is bookkeeping software, not accounting, tax or legal advice. You are choosing to let an AI assistant download and install it on your computer, and you use both the AI's actions and DeskLedger **entirely at your own risk**. The author is not responsible for any loss, damage, incorrect figures, lost data or tax consequences. Keep your own backups and check your figures with a qualified accountant.

If the user does not agree, stop and do not install anything.

## Before you start: can you run commands?

- **If you can run commands on the user's computer** (for example Claude Code, Codex, Cursor, or
  another agent with a terminal): do the steps yourself, and tell the user what you are doing as you go.
- **If you cannot** (a normal chat window): do not pretend. Walk the user through the same steps one
  at a time, tell them exactly what to click or type, and wait for them to confirm each step.
  The friendlier non-technical guide is `HOW-TO-OPEN-DESKLEDGER.md` in the repository.

## Rules

- DeskLedger is **Windows 10 and 11 only**. Check the operating system first. If it is macOS or
  Linux, stop and tell the user it is not supported. Do not try to work around this.
- Install only what is listed here. Ask before installing anything else.
- Do not run as Administrator and do not change system settings.
- Do not touch any files outside the DeskLedger folder, except installing Python if it is missing
  (ask first).
- Do not send the user's files, passwords or any data anywhere.
- DeskLedger is bookkeeping software, not accounting, tax or legal advice. If the user asks for
  tax advice, say so and suggest a qualified accountant.

## Steps

1. **Check the system.** Confirm Windows 10 or 11.

2. **Check Python 3.11 or newer.** Run `python --version`.
   - If missing or too old, ask the user, then install it from https://www.python.org/downloads/
     (or `winget install Python.Python.3.13`). The installer option **Add Python to PATH** must be ticked.
     Open a new terminal afterwards so the change is picked up.

3. **Ask where to put it.** Suggest the user's Documents folder. Do not overwrite an existing
   `deskledger` folder: if one exists, ask whether to use it or pick another name.

4. **Get the code.**
   - If Git is installed: `git clone https://github.com/todiane/deskledger.git`
   - Otherwise download https://github.com/todiane/deskledger/archive/refs/heads/main.zip and extract it.

5. **Start it.** In the DeskLedger folder, run **`start.bat`**. It creates a private `venv` folder,
   installs the libraries from `requirements.txt`, sets up the database, creates the first login
   and opens the browser at http://localhost:8000.
   - `start.bat` keeps running while the app is open, so launch it in its own window
     (for example `start "" start.bat`) rather than waiting for it to finish.
   - Prefer a desktop window instead of a browser tab? Use `start_desktop.bat`.

6. **Find the first login.** The email is `demo@example.com`. The password is random and is saved in
   `data\first_login.txt` inside the DeskLedger folder. Read it and show it to the user once.

7. **Look after the password.** Tell the user to:
   - log in, open **Settings**, click **Change password** and choose their own;
   - then **delete `data\first_login.txt`**, because it holds the original password in plain text;
   - keep the new password in a password manager or somewhere safe. Nobody can reset it for them
     except by running `python manage.py create_default_user --reset` in the DeskLedger folder.

8. **Confirm it works.** Check that http://localhost:8000 shows the DeskLedger login page.
   If something failed, read the error, fix it if you can, and explain in plain words what went wrong.

## Finish by telling the user

- How to open DeskLedger again: double-click `start.bat` (or `start_desktop.bat`) in the folder.
- Their data lives in the `data` folder inside the DeskLedger folder, and a backup is saved there
  automatically each day the app is opened. It stays on the same disk, so they should copy that folder
  to an external drive or encrypted cloud folder now and then.
- DeskLedger uses UK tax dates (6 April to 5 April), is built for one person and one business per
  copy, and is used at their own risk.
- Full documentation: https://github.com/todiane/deskledger#readme
