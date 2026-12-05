# Contributing to LUMIQ

Thanks for wanting to help. LUMIQ has one rule above the rest: **every number comes from code, never from the model.**
A change that lets a model's wording carry a figure the engine didn't calculate and check won't be merged.

## Found a wrong number?

That is the most useful thing you can send. Use the
[**"LUMIQ read my file wrong"** form](https://github.com/Saksham653/LUMIQ/issues/new?template=wrong-number.yml):
what you asked, what LUMIQ showed, what it should have been, and a few rows in the same format as your file.
**Never attach your real file**; change names and amounts, but keep the format (₹, Rs. 480/-, (120), lakhs,
13/10/2026) exactly as it was, because the format is usually the bug.

## Where things live

| Folder | What it is |
|---|---|
| `src/` | The calculation engine shared by the phone and the web app: reading files, column types, plans run on every row, insights, forecast, what-if, file check and the number checker. Most fixes belong here. |
| `mobile/` | The Android app (Expo, React Native, TypeScript) and its design system, Roshni. |
| `supabase/` | Ask's server function, with daily limits per phone and for the whole app. |
| `landing/` | The website (plain HTML, CSS and JavaScript). |

## Run it and check it

```bash
npm install
npm test                 # the engine and the web app (Vitest); must pass
npm run dev              # the web app at http://localhost:3000

cd mobile && npm install
npx tsc --noEmit         # the phone app's types; must pass
npx expo lint
npx expo start           # run it in Expo
```

`npm run test:e2e` runs the browser checks with Playwright (`npx playwright install` once first).

## Making a change

1. Open an issue first for anything bigger than a small fix, so we agree on the approach before you write it.
2. Work on a branch and open a pull request against `main`.
3. A fix to how a file is read comes with a test in `src/` that uses the exact cells that failed: the rows from the
   issue, names and amounts changed.
4. Keep the privacy promise: rows stay on the phone. Only the question, the column names with a short summary and the
   calculated result may leave it, and only after the user allows it.
5. Say in the pull request what you changed and how you checked it (the tests you ran, and the screen on a phone or
   emulator if the app's look changed).

By contributing you agree that your contribution is licensed under the project's [MIT License](LICENSE).
