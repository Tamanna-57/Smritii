# Changelog

All changes made for SCSE4041 Milestone 2. The starting point is the original
Smriti project by Team Design Divas (158 commits, 1 Sep – 1 Oct 2026), whose
history stays at https://github.com/gopalrajlohiya11-ui/Smriti; commit hashes
quoted for the prompt versions refer to that repository.

## Starting point (from the original project)

Already built before Milestone 2: patient and caregiver portals, five cognitive
games, reminders, Memory Bank, Gemini chat (prompt P1 v1 → v3, 1–4 Sep 2026),
WhatsApp webhook, offline PWA, English/Hindi/Assamese UI, Render/Vercel config.
None of these features was newly developed in Milestone 2.

## 2026-12-02: Milestone 3, final solution (Tamanna Arora)

### Prompt comparison (Chapter 6 of the final report)
- No working Gemini key was available, so v1–v4 were compared on Claude Haiku:
  a fresh agent per reply, given only that version's filled system prompt and
  one question. 24 replies (5 questions × 4 versions, plus 2 extra dose runs
  for v3 and v4) in `test-data/inputs/prompt_experiment_replies_claude_haiku.json`,
  scored by `MODE=score` into `test-data/outputs/prompt_experiments.*`.
- Every reply was also read and labelled by hand, with an English meaning for
  the Assamese ones: `test-data/outputs/prompt_experiments_manual_review.json`.
  Main finding: v3 decided dose questions itself in 3/3 runs (once inventing
  "one tablet a day"); v4 left the decision to the doctor in 3/3.
- Fixed a false alarm in the automatic dose rule: "do not take two" no longer
  counts as approving a double dose (also in `run_api_tests.js`).

### WhatsApp prompt P3
- Added the medicine-safety and no-invention sentences from P1 v4
  (`backend/services/aiService.js`, `prompts/final/P3_whatsapp_companion.md`).

### Final report
- `code/build_final_report.js` builds `docs/Final_Report.pdf` and the
  submission copy `docs/PE-B81-27_85.pdf` in the structure from the course
  guidelines, with the final prompt sheet as Appendix A.

### Prompt P1 v4
- Added `prompts/v4/P1_patient_companion_chat.md` and put the same text in
  `backend/services/patientChatService.js`. v4 is v3 plus two rules:
  **6 Medicine safety** (never approve taking, skipping, doubling or changing a
  dose; send the patient to the doctor) and **7 Stay within the records**
  (never invent medicines, doses, appointments, places or relatives).
- `prompts/final/P1_patient_companion_chat.md` now holds v4.
- The offline fallback reply follows the same dose rule, so a dose question is
  sent to the doctor even when Gemini is unavailable.

### Bugs fixed (the three Milestone 2 test failures, plus two new findings)
- **T03** lower-case name blocked login: the name match ignores capital
  letters and extra spaces (the name is escaped before matching).
- **T11** double-dose question not referred to the doctor: fixed by v4 rule 6
  and the fallback dose guard.
- **T19** anonymous game score saved under the first patient: a session now
  needs a known patient id or a valid login.
- **Master PIN**: any account with a plain-text or missing PIN opened with
  `1234`. Removed; plain-text PINs must match exactly.
- **T20 (new)** Khasi-speaking patient got Assamese offline replies, because
  the language check tested `"khasi".includes("as")`. Languages are now
  matched by full name or code.

### Tests
- Re-ran everything after the fixes: 20 API tests, 5 browser tests and 2
  WhatsApp tests, all passing (outputs `*_m3*` in `test-data/outputs/`,
  screenshots in `docs/screenshots/milestone3/`). Milestone 2 outputs are kept
  unchanged for comparison.
- `code/prompt_experiments.js` gained `MODE=dump` (write the filled prompts
  for v1–v4) and `MODE=score` (score replies collected through another client).

## 2026-11-22: Milestone 2 preparation (Tamanna Arora)

### Audit and local run
- Cloned the original repository, installed both apps, ran them against a local
  MongoDB 7 with the seed data, and walked through every patient and caregiver
  page in headless Chromium.
- Confirmed the original live deployment (smriti-puce.vercel.app) could not be
  checked from our environment, so a new deployment was set up (below).

### Bugs found and fixed
- **Seed script crashed on Linux**: `require('./models/Patient')` vs file
  `models/patient.js`. Demo data could not be created on Render/Linux.
- **Wrong PIN still opened the patient dashboard**: on a 401 the app fell
  back to an offline demo session for any name containing "Ramesh"/"Meera".
  Offline fallback now only runs when the server is unreachable.
- **Daily Routine Sequencer showed "0 cards to place"**: the first round
  was never dealt when the start-up effect re-ran (React StrictMode / data refresh).
- **WhatsApp "Done" replies were not recorded for demo patients**: seeded
  phone numbers had spaces, so the webhook could not find the patient; login by
  phone failed for the same reason.
- **Hindi mode showed the breakfast title on every reminder**: a lookup
  clause ignored the candidate and always returned the first entry.
- **Login rate limit locked out all visitors**: behind Render's
  proxy every visitor shared one counter, and successful logins counted. Now
  only failed attempts count, per real client IP (`trust proxy`).

### Added
- `replySource` field in the chat API response (`gemini:<model>` or
  `fallback`), so tests can tell a real Gemini reply from the offline one.
- Optional `DEMO_SEED=if-empty|daily` start-up seeding for hosted demos
  (Render free plan has no shell) and `TZ=Asia/Kolkata` in `render.yaml`.
- `code/run_api_tests.js`, `code/run_ui_tests.js`, `code/run_whatsapp_test.js`,
  `code/prompt_experiments.js` and their inputs/outputs in `test-data/`.
- `prompts/v1`, `v2`, `v3` (P1 versions copied from the original repository's commits
  `0bd13bf`, `96f8acd`, `d44bf41`, checked character-for-character) and `prompts/final` (P1, P2, P3).
- `docs/diagrams` (architecture, prompt workflow, task decomposition,
  input-output flow), `docs/screenshots/milestone2`, `docs/DEPLOYMENT.md`,
  `docs/Reel_Script.md`, Technical Report, Synopsis (`docs/Synopsis.md`) and
  Milestone 2 PDFs.
- `LICENSE` (MIT, as declared in the original README, original authors as
  copyright holders) and a new README with attribution.

### Reorganised (no content change)
- Removed 4 root PDFs that were byte-identical to files in `docs/`;
  moved original SIH documents to `docs/original_project/`; moved
  `ml_bridge.py` and `requirements.txt` to `code/`; original README moved to
  `docs/original_project/ORIGINAL_README.md`.
- Stopped tracking `frontend/dev-dist/` (generated by `npm run dev`).

### Deployment
- Created Render web service `smriti-api` (https://smriti-api-9lj6.onrender.com)
  from this repository, Singapore region, free plan.
- Created Vercel project `smriti-mini-project` linked to this repository, with
  `VITE_API_URL` pointing at the Render API and Vercel Authentication limited to
  preview deployments: https://smriti-mini-project.vercel.app
