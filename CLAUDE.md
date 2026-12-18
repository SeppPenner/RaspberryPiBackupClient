# Project rules for Claude

## What this is

RaspberryPiBackupClient is a Python 3 script that zips a set of directories and uploads each archive
to a WebDAV server, meant to run from a cron job on a Raspberry Pi. There is no package and no build
step. `README.md` is the user documentation.

- `backup.py`: the whole program. The `folders` dict, the WebDAV root and the credentials sit at the
  top as placeholders. `iterateFolders` zips each folder, `PUT`s the archive under a timestamped name
  and removes the local zip again.
- `bin/lang.py`: a small `Lang` class with a German and an English string table, selected by the
  `language` variable in `backup.py`.
- `install.sh` runs the pip install, `run.sh` runs the script. `requirements.txt` pins `multimethod`,
  `requests` and `urllib3`.

## Running it

```bash
pip install -r requirements.txt
python3 backup.py
```

**Never commit real WebDAV credentials.** `webdavuser` and `webdavpassword` stay placeholders.

## Known quirks

- **TLS verification is disabled** (`verify=False` plus `urllib3.disable_warnings`). That is on
  purpose for self signed WebDAV servers, the readme tells the user to remove it otherwise. Do not
  silently flip it.
- **The language strings in `bin/lang.py` are German and English**, that is the one place German text
  is expected. Keep both tables in step.

## Releasing

1. Make the change.
2. Add an entry at the top of `Changelog.md` in the existing format:
   `* **Version 1.0.3.0 (2026-12-18)** : Short description.`
3. Commit that.
4. Tag the commit with the plain version number, no `v` prefix (`1.0.3`, `1.0.2`, ...). The existing
   tags are lightweight tags, create new ones the same way.
5. Push the commits and the tag.

## Git

- **Never amend a commit.** No `git commit --amend`, not for a typo in the message, not to add a
  forgotten file, not even when the commit is still local. Write a follow-up commit instead. The
  release tags sit on exact commits, so rewriting history moves the ground under a tag. Keep the
  history append-only.

## Writing style

- Commit messages are written **in English only**: short, precise subject line, explanatory body
  when needed.
- Code comments and comments in project or configuration files are **English**, regardless of the
  language used in the conversation.
- **No em dashes or en dashes**, neither in prose, commit messages, code comments nor documentation.
  Use a regular hyphen, comma, colon, parentheses or a separate sentence.
- German texts (documentation, chat replies) always use real umlauts and ß, never ASCII
  transliterations such as `ae`, `oe`, `ue` or `ss`. Identifiers, file names and configuration keys
  stay unchanged where umlauts are technically undesirable.
