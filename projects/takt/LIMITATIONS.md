# TAKT — limitations

- Not deployed. Hosting behaviour has not been verified.
- Not verified against large accounts: long date ranges, Poster rate limits, cold-cache speed.
- The login rate limiter lives in process memory and resets on restart.
- An authorized employee sees all venues of the account, because Poster does not report per-venue rights.
- Depends on Poster API availability.
- P&L, stock, labels and display modules are not built.
- Some documentation inside the repository lags behind the code.
- No external security audit and no real-user feedback data are presented here.
