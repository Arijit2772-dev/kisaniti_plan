# Hand-over: website redesign and live demo (4 December 2026)

Read this, then `AGENTS.md` and `docs/BUILD_LEDGER.md`. Repos: `~/Documents/kisaniti` (planning), `~/Documents/kisaniti_implementation` (product), `~/Documents/kisaniti_research_paper`. Never use `~/Documents/sem_7/kisaniti` (old copy).

## Prompt to paste into a new agent

> Continue KisanNiti from `~/Documents/kisaniti/docs/HANDOFF_REDESIGN_2026-12-04.md`. The real repos are in ~/Documents (kisaniti, kisaniti_implementation, kisaniti_research_paper); sem_7/kisaniti is an old copy, don't use it. Pull all three (`git pull --rebase --autostash`), read kisaniti/AGENTS.md, kisaniti/docs/BUILD_LEDGER.md and this hand-over file, then run `git status` in kisaniti_implementation: uncommitted redesign work may be in the working tree; finish it, do not throw it away. Do the "Still to do" list in order. Rules: never repeat passwords, tokens or phone numbers in chat or git; I click every confirm dialog myself; no new npm packages (installing them was refused; icons are hand-drawn in `frontend/src/components/Icon.tsx`); do not write "fictional" anywhere visible; commit only your own files, push, check CI, update BUILD_LEDGER.md at the end. Hardware (HW-E, HW-F, salt jar) is out of scope.

## State at the latest update (4 Dec, later)

- Live: `5d1937a` (simple version with hold-or-sell). Pushed and CI green: `a63a91f` (red redesign: icons, one-line answers, map, WhatsApp buttons). Pushed: `2b1f120` **green harvest branding** from the owner's emblem (made by a parallel agent that could not use git or SSH; committed from the Claude session). **Green is now the brand**; red is superseded. A background job deploys `2b1f120` when its CI is green.
- Next: check `/api/v1/meta` shows `2b1f120…`, then `python3 scripts/seed_public_demo.py` **once**, then the live checks (items 10–12 below).
- Only one agent may deploy or seed at a time. The demo seed is append-only.

## What the owner asked for (4 Dec, in their words, condensed)

- Build everything except hardware; it must be ready to present.
- Use the most reasonable values where a number is UNKNOWN (recorded as **CHAT-62**: transport ₹35.00/quintal prefilled and editable, labelled "assumed usual cost"; selling step 100.000 kg; hold-or-sell holding parameters stay unset because no model is promoted, so they would change nothing).
- WhatsApp: the manager sends with one tap per farmer through a wa.me link (CHAT-58), with a **WhatsApp icon** on those buttons.
- The website must be **intuitive for an FPO manager**: only what the manager needs, every page tells in one line what it means ("one-line answer"), visual decisions (tiles, bars, map) over tables, same branding everywhere.
- **Do not show "fictional" anywhere.** One small DEMO strip at the top is kept (the data stays marked SYNTHETIC in the database, as AGENTS.md requires).
- **Brand** = the owner's design zip `~/Desktop/KisanNiti farmer policy app.zip` ("Modernist": Archivo + Noto Sans Gurmukhi, red `#ec3013` on off-white `#f3f2f2`, square corners, 2 px rules, K logo, red favicon). Its screens (`KisanNiti.dc.html`) are the reference for every page; its Mandi Map used Leaflet, replaced here by an SVG map with no dependency.
- **Punjab map** with mandis.

## Done and pushed (product repo `kisaniti_implementation`, main)

- `10b526a` hold-or-sell box follows the live lot list (was the CI failure of b045ec1/b4f903f).
- `32db8ba` manager-first wording: step-by-step home, shorter menu (models, messages, status moved to an "About the data" line), prices page leads with the newest price, transport prefilled 35.00 (CHAT-62), messages intro points to "Send to farmers"; `seed_public_demo.py --local` now uses the local API.
- `18c66c9` forms never wider than the screen (phone-width hold-or-sell button was covered).
- `5d1937a` empty commit to make CI run (GitHub did not start a run for 18c66c9). A background job was waiting for its CI and would run `deploy/deploy.sh 5d1937a…` if green. **Check** `curl -s https://app.kisaniti.in/api/v1/meta` for `build_commit` and `holdsell/v1`; if it is still `1acbbf7…`, deploy the newest green commit yourself.
- Planning repo: CHAT-62 row added to `docs/blueprint/09_CHAT_DECISION_STATUS.md` (not yet committed at the time of writing; commit it).

## Redesign work in progress (working tree of kisaniti_implementation/frontend, may be uncommitted)

Done in the working tree:
- `src/app/globals.css` rewritten in the brand (old class names kept, so every page already takes the brand): `.answer` (one-line answer box), `.tiles/.tile` (key numbers, `.alert` = red), `.chip.good/.warn/.bad/.neutral` (status with word), `.meter`, `.stack` (free/reserved/sold bar), `.steps` grid, `.btn.wa` (WhatsApp green), `.map-*`, `.signin*`, `.demo-strip`, `.kicker`, `.page-head`.
- `src/components/Icon.tsx`: hand-drawn icons (home, farmers, phone, sack, rupee, plan, sale, sensor, users, logout, globe, arrow, back, check, x, warn, info, pin, truck, trend, clock, lock, store, message, scale, chart, hold, plus) and a `whatsapp` icon.
- `src/components/NavLinks.tsx` (menu with icons, current page marked) and `Shell.tsx` (K logo, FPO name, menu, "About the data" line).
- `src/app/[lang]/layout.tsx`: Google Fonts link (Archivo, Noto Sans Gurmukhi/Devanagari), DEMO strip from `/api/v1/meta` mode. `src/app/icon.svg` (red K favicon) replaces `favicon.ico`.
- Sign-in page as in the design (red hero with tagline in English and Punjabi; form; demo box with "Use this account" button via `DemoFill.tsx` + a `kn-demo-fill` event in `SignInForm.tsx`). CI's AD-T05 still greps `demo-username` and "Try the public demo": keep them.
- Dictionaries: no "fictional"/"ਕਾਲਪਨਿਕ" left; new keys `app.demoStrip`, `app.taglineShort`, `signIn.demoUse`, `home.*` steps.
- `src/components/PunjabMap.tsx`: SVG map, simplified hand-drawn Punjab outline (caption must say "simplified outline"), dots at mandi coordinates from `/mandis?limit=500` (latitude/longitude), colour by net price, best mandi ringed and starred, tap a dot to see price − transport = net, top-5 list.
- `src/lib/outlook.ts`: `mandiValues(forecastSet, "35.00")` → per-mandi price/transport/net in exact paise from `/forecasts?variety=1121` (NAIVE method, nearest horizon, eligible mandis only).

## Still to do, in order

1. **Home decision board** (`src/app/[lang]/page.tsx`): one-line answer (what to do first: plans waiting → "1 plan is waiting for your approval"; none → "make a plan"), tiles (plans waiting [alert], stock ready to sell in quintals from `/lots` `balance.available_kg`, farmers, newest price age from `/prices/summary`, sensors from `/devices`), "Best mandis today" top 3 from `mandiValues`, the step grid with icons. Keep h1 "Welcome, {name}" (e2e checks it).
2. **Prices page**: one-line answer ("Best mandi after transport today: X, ₹N per quintal"), the PunjabMap (needs map text keys in both dictionaries), then the price browser; dataset details stay folded.
3. **Lots page**: tiles (farmers, total available, reserved, sold) and a `.stack` bar per lot; hold-or-sell answer as a big word with chip.
4. **Forecast models page**: one-line answer "We tested N methods; none was clearly better than 'tomorrow ≈ today's price', so plans use today's price" from `/models/registry`; keep details below.
5. **Plans list and plan page**: status chips; new-plan form as numbered steps (1 Variety, 2 Price outlook, 3 Mandis on the map with transport, 4 Days ahead, 5 Selling step); plan page answer "Sell X kg on DATE: mandi A …, each farmer sells about N %"; fairness `.meter`; **WhatsApp icon** and `.btn.wa` on "Send to farmers" and on each "Open WhatsApp" link (`HandoverPanel.tsx`).
6. Sales, contacts, sensors, users: page head with icon + one-line answer + chips.
7. Demo data without "fictional": `scripts/seed_public_demo.py` names (`MEMBERS`, FPO name "KisanNiti public demo FPO (fictional)", admin display name, location "Demo collection centre (fictional)") → plain Punjabi names and villages, e.g. FPO "Patiala Basmati Growers FPO (demo)"? **Avoid "fictional"**; keep `--synthetic` origin. The live demo is append-only: **seed only once, after the names are final**.
8. Tests: `npm run lint && npm run typecheck && npm run i18n:check && npm run build`; e2e in CI (`frontend/e2e/workflows.spec.ts` checks headings, labels, `footer.build`, sign-out button name, hold-or-sell panel `section.card` with heading `t.holdSell.title` and label `t.holdSell.transport`). Look at every page in the in-app browser at 375 px and 1280 px (local stack: `docker compose up --build -d --wait backend frontend`, local demo: `python3 scripts/seed_public_demo.py --local --username demo.localNNN`, password is the script default).
9. Commit, push, CI green, `deploy/deploy.sh <full sha>`, check `/api/v1/meta`.
10. `python3 scripts/seed_public_demo.py` once (writes KN_DEMO_* to the server .env, restarts). Do not print the password in chat (it is public by design on the sign-in page, but the rule stands).
11. Live check: sign-in shows "Try the public demo"; demo.visitor sees lots and plans; saving is refused and change-password gives 403 `DEMO_ACCOUNT`; "Hold or sell?" with transport 35.00 gives "No reliable signal".
12. Update `kisaniti/docs/BUILD_LEDGER.md` (done table, the redesign, the deploy, the live check, CHAT-62), commit both repos, push.

## Traps found today

- GitHub did not start a CI run for one push and its jobs API returned 502 for a while: use `gh api repos/Arijit2772-dev/kisaniti_implementation/commits/<sha>/check-runs` and `gh api …/actions/jobs/<id>/logs`.
- `npm install` of new packages is refused by the permission classifier: draw icons, no packages.
- The in-app browser cannot screenshot `file://` pages; read design HTML from source.
- `seed_public_demo.py --local` must be given nothing else; it now targets http://localhost:8000.
