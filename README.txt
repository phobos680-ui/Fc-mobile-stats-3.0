# FC Mobile OCR Career Tracker

## Included
- Mobile-first installable PWA frontend
- Unlimited-by-design match history using browser IndexedDB (not a 100-match in-memory list)
- Lifetime wins, losses, draws, win rate, goals scored/conceded and goal difference
- Goals scored vs conceded trend graph for the latest 20 recorded matches
- Player leaderboards: goals, assists and POTM awards
- Per-match player stat entry, edit and delete
- Full JSON backup/restore and CSV export
- Local Python PaddleOCR service for screenshot text extraction

## Important OCR limitation
PaddleOCR detects text; it does not know the meaning of every FC Mobile screen. This first version extracts readable text from a screenshot and shows it for review. It does **not** automatically infer scores, player names, goals, assists or POTM from arbitrary screenshots. Confirm and enter those values in the match form before saving. A future screen-specific parser can be added once representative screenshots are available.

## Run the PWA
For a quick test, open `index.html` in a modern browser. IndexedDB works locally, but PWA installation/service-worker support requires HTTPS or localhost.
For installation on Android, host the files in this folder on an HTTPS static host (GitHub Pages, Netlify, Cloudflare Pages), open the URL in Chrome, then choose **Install app** / **Add to Home screen**.

## Run PaddleOCR locally
1. Install Python 3.9–3.11 (recommended for broad PaddlePaddle wheel compatibility).
2. Open a terminal in the `paddleocr_service` folder.
3. Run `python -m pip install -r requirements.txt`.
4. Run `python -m uvicorn server:app --host 0.0.0.0 --port 8000`.
   Windows: double-click `start_windows.bat` (it installs dependencies and starts the service).
5. The first start may download PaddleOCR model files and take a while.
6. In the app, open Backup → PaddleOCR setup. Default service URL is `http://127.0.0.1:8000`.
7. Choose a screenshot and tap **Run PaddleOCR**.

If you open the PWA on a different device than the computer running OCR, `127.0.0.1` refers to that device, not the computer. Set the OCR service URL to the computer's LAN IP and ensure both devices are on the same trusted network. Avoid exposing the OCR service to the public internet.

## Data persistence and backups
The app stores all matches in IndexedDB in the browser profile. There is no hard-coded 100-match limit. Browser storage can still be cleared by the OS/browser, so export the JSON backup regularly and keep a copy somewhere safe. Moving to another browser/device does not automatically move local data; import the backup there.

## Privacy and affiliation
Screenshots are sent only to the local PaddleOCR service URL you configure. The project is unofficial and not affiliated with EA SPORTS or FC Mobile.
