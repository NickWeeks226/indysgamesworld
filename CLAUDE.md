# Hattie's Worlds

Nick works on this website with his daughter Hattie, who comes up with the ideas.
Hattie's Worlds is her business idea: designing imaginary worlds and bringing them to life.

## How the project works

- `site/index.html` is the landing page: it asks which world to join (George's or Hattie's) and
  shows how many times each has been picked. The shared totals come from `site/counter.php`, which
  keeps them in `counts.json` on the server (that file is not in the repo).
- Hattie's world is one file: `site/hattie.html` (HTML, CSS and JavaScript together).
- George's world is `site/george.html`: George's Brain-Twister Arcade, which George made.
  It has its own look (Bungee and Nunito fonts, bright arcade colours), so rule 3 below is for
  Hattie's pages only. Its saved data uses the keys `pinhi`, `robotdesign`, `lbname`, `codelevel`, `fishsave` (fishing bank points and rod/hook upgrades) and the game high scores.
- Robot Rumble is George's fighting game, kept friendly on purpose: springy boxing gloves, comic
  BOING!/BONK! words, and robots run out of battery and nap (zzz) instead of getting hurt.
- Robo Coder levels 14+ are "crack coder" puzzles with a trick (jump over rocks, wrap through
  portals, ice bounces, a broken turn-left block via `no:'L'`). The kids love these. Before adding
  a level, check it can be solved within its block limit using only the repeat numbers the game
  offers (2-8, 10, 20, 50).
- Every scoring game on George's page has a shared leaderboard (best 10, one entry per name).
  `site/leaderboard.php` checks names (letters, numbers and spaces, 12 characters, no rude words)
  and keeps the scores in `scores.json` on the server (not in the repo). Nick chose typed names, so
  keep the "use your first name or a nickname" reminder. Deleting `scores.json` clears every board.
- When a change is committed and pushed to `main`, GitHub Actions (`.github/workflows/deploy.yml`)
  uploads `site/` to the IONOS webspace folder `/hattiesworlds`. Do not edit the workflow.
- The site runs on Hattie's iPad as a home-screen web app, so it must work well on touch screens
  and on an iPad in both orientations.

## Rules for every change

1. Only edit the page the change is for unless Nick asks otherwise.
2. Keep each page a single self-contained file. No new external scripts, and no images loaded from other
   websites. Draw pictures with inline SVG or embed them as data URIs.
3. Keep the look consistent: the Gaegu font, wobbly hand-drawn boxes with dark ink outlines, and
   Hattie's favourite colours (pink, purple and blue) on the light blue background.
4. Never break her saved data. These localStorage keys must keep the same names and formats:
   `hattie-worlds-saved`, `hattie-mixer`, `hattie-ninja`, `hattie-stacker`, `hattie-jar`,
   `hattie-drawings`, `hattie-orders`, `hattie-pizza`, `hattie-bake`. If a format has to change, migrate old data on load.
5. Everything must be friendly and suitable for a young child: no scary, violent or grown-up
   content, no links to other websites, and nothing that collects personal information.
6. Wrap new storage reads and writes in try/catch, and respect `prefers-reduced-motion`.
7. Before finishing, check the page still loads without JavaScript errors.

## Talking about changes

- Explain what you changed in short, simple, cheerful sentences, so Nick can read them out to Hattie.
- If an idea is unclear, ask one simple question before building it.

## Publishing

- When a change is finished and checked, commit it yourself to `main` with a short, plain message
  (for example "Beat Bakery: harder recipes and sneaky socks"). Commit only the files for that change.
- Do not push until Nick says "push" or "publish". Pushing sends the site live about a minute later.
  When he asks, push everything that is committed. Nick can still review or push in GitHub Desktop.
- `git` is not on the PATH. Use GitHub Desktop's copy:
  `$env:LOCALAPPDATA\GitHubDesktop\app-*\resources\app\git\cmd\git.exe` (pick the newest `app-*`
  folder, since GitHub Desktop updates change it). Its saved GitHub login handles pushing.
  The commit name and email are already set up.
- Never force-push, rewrite history, or change git settings.
