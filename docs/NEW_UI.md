# New UI (branch `new-ui`)

The new design lives in ONE file: `static/new/index.html` (HTML + CSS + JS, no build step).
It uses the app's existing endpoints, so no Python changes are needed to try it:

* `POST /search` (form fields `stock`, `force_refresh`) - stock / market search
* `GET /api/news?index=NIFTY50|DOWJONES` - index headlines
* `/results` - the existing results board (unchanged)

Open it at `/static/new/index.html` (the old UI at `/` is untouched).
`?q=TCS` opens it with a search already done.

## Make it the home page
```
copy templates\index.html templates\index_old_backup.html
copy static\new\index.html templates\index.html
```
To go back: `copy templates\index_old_backup.html templates\index.html`
(or `git checkout master -- templates/index.html`).

## Notes
* Recent searches and the theme choice are saved in the browser (localStorage).
* "Clear History" clears this browser's recent searches only - it never wipes shared server history.
* "Status" tries `/api/health`, `/health` and `/api/status`.
* Trending stocks are counted from the headlines on screen; nothing is invented.
