My Lexicon v1.0 — GitHub Pages
1. Create a PUBLIC GitHub repository named my-lexicon (do not upload personal backup files).
2. Upload all files in this ZIP to the repository ROOT (not a nested folder). Commit.
3. Settings > Pages > Build and deployment > Deploy from a branch > main / (root) > Save.
4. Open the published HTTPS URL shown under Pages. On iPhone use Safari > Share > Add to Home Screen. Open the installed app before saving real words.
5. Test a search (wistful), save it, review it, close/reopen, then try offline review after the first online launch.
Data: IndexedDB, local to the browser/app. Settings exports/imports JSON; restore replaces current data. Keep backups off public GitHub. No account or paid API key needed. English lookup uses dictionaryapi.dev; Chinese uses MyMemory translation (not a full bilingual dictionary, may miss meanings, anonymous rate limits). Network lookup is not verified in this development environment. No original sentences or review history are transmitted by lookup. Offline app shell and saved words use service worker and IndexedDB. For updates keep the same URL and database name; increment cache version when changing files.
Review: daily Hard=1 day, OK=max(2,2*interval), Easy=max(4,3*interval), cap 90. Extra practice never changes dates or intervals. Free review never extends dates; Hard can bring a future date forward to tomorrow. Daily dates use device local calendar.
