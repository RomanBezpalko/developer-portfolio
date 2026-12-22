# MOOD Banquet — limitations

- Data is stored in files on one server: one instance only, no database.
- Security tokens and rate limits live in memory and reset on restart.
- The bot uses long polling, so two copies must not run at once.
- Telegram is the only channel for managers.
- No continuous integration; tests are run by hand.
- Some tests depend on a prior build and on file timestamps.
- Dependencies need an update before the next release.
- The interface is in Ukrainian only.
- The live site was not tested for this portfolio; no traffic or conversion figures are claimed.
