# Call Review: customer–driver cancellation analysis

This app listens to a customer–driver phone call about a cancelled ride and **recommends** who, if anyone, caused the cancellation:

- Driver responsible
- Customer responsible
- Neither responsible
- Human review required

A person always makes the final decision. **The system never applies a penalty.**

## Why this exists: who pressed Cancel ≠ who caused it

**Today's NURA rule:** whoever presses Cancel gets the penalty.

This is often unfair. Example: the driver asks for ₹150 extra, the customer refuses, and the customer presses Cancel. The old rule penalises the customer, even though the driver caused it.

**This system decides by the root cause, not by who pressed Cancel.** Every result shows three separate fields:

| Field | Values | Meaning |
|---|---|---|
| Cancellation initiated by | CUSTOMER / DRIVER / MUTUAL / UNKNOWN | Who started or pressed the cancel |
| Actual root cause | CUSTOMER / DRIVER / NEITHER / UNKNOWN | Whose action really caused it |
| Recommended responsible party | CUSTOMER / DRIVER / NEITHER / UNKNOWN | Who should get the penalty (always follows the root cause) |

Rules the server enforces:

- The penalty follows the **root cause**, never the initiator.
- If the root cause is **UNKNOWN**: no customer penalty, no driver penalty, and **human review is required**.
- If the model's responsible party doesn't match its root cause, the case goes to human review.

The dashboard also shows a **"Current rule vs. this system"** panel. It says who the old rule would penalise and who this system recommends. When they differ, it is marked **"Unfair penalty corrected"**.

The full business context given to the model is in `prompts/business-context.md`.

## Two separate decisions: who caused it, and can a penalty be applied

A missing booking record is **not** a reason to say "Unknown".

1. **Who caused it (from the conversation).** The AI always gives its best evidence-based answer from what was said. It uses Unknown only when the call itself is unclear, cut off or contradictory.
2. **Can a penalty be applied (booking record + policy).** The server allows a penalty only when ALL of these are true:
   - a booking record shows the ride was accepted,
   - the booking record shows who actually cancelled,
   - the AI cites a rule ID that really exists in the policy file (for example `F1`),
   - the AI raised no other doubts (for example "confirm the waiting-time policy").

   Otherwise the result is **Penalty pending verification**: the responsible party is still shown, but the penalty is **No (on hold)**, with a list of what to check.

**Example:** the driver says "I have reached", the customer asks him to wait 10–15 more minutes, the driver says that is too long, and the customer says "Then I will cancel". There is no booking record. The result is:
- Root cause: customer asked the driver to wait longer
- Responsible party: **Customer**
- Penalty: **No, pending verification** (booking record, the driver's arrival, the waiting-time policy)

Other safeguards:
- Facts only one side claims (for example "I have reached the pickup") are listed as **"Said in the call, not verified"**.
- "I will cancel" or "I am cancelling" is not treated as proof that the cancellation happened.
- **Human review:** if the penalty is pending, the reviewer must tick "I checked the booking record and the policy" before the penalty is recorded. If they don't tick it, the decision is saved and the penalty stays on hold.

The rules given to the model are in `prompts/responsibility-vs-penalty.md`. The server checks are in `checkPenaltyEligibility()` in `server/src/modules/analysis/validate.ts`.

## How it works

```
Upload ─▶ Speech-to-text ─▶ Identify speakers ─▶ Analyse ─▶ Generate decision ─▶ Human review
         (separate module)  (customer / driver)   (LLM +     (server-side checks)
                                                   policy)
```

1. **Upload.** MP3, WAV, M4A or WebM, up to 25 MB and 15 minutes. The server checks that the file really contains audio and reads its duration.
2. **Speech-to-text** (`server/src/modules/transcription/`). Returns timestamped lines, with voices labelled `S1`, `S2`… and nothing more. It never guesses who is the customer.
   - The provider is set with `TRANSCRIPTION_PROVIDER`:
     - `openrouter` (an audio model, default Gemini 3.1 Flash Lite)
     - `openai`
     - `deepgram`
   - To add another provider, implement one function.
3. **Identify speakers** (`modules/speakers.ts`). A small model decides which voice is the customer and which is the driver, using what each person says. Gender, accent and tone are not used.
   - If there is only one voice, or the roles are unclear, the role is set to **Unknown**.
4. **Analyse** (`modules/analysis/analyze.ts`). The analysis model gets:
   - the speaker-labelled transcript,
   - the call quality notes,
   - the cancellation policy,
   - the **booking record**, if you give one (app fare, whether the ride was accepted, who cancelled in the app).

   Prompts and format:
   - The business context is `prompts/business-context.md`.
   - Responsibility vs. penalty rules are in `prompts/responsibility-vs-penalty.md`.
   - The system prompt is `prompts/analysis-system-prompt.md`.
   - `prompts/analysis-output-rules.md` adds app-specific notes, for example timestamps on every quote.
   - The model must return the exact JSON in `modules/analysis/schema.ts`.

   The model works out three things separately:
   - who **caused** the cancellation (the root-cause category and the responsible party),
   - who first **suggested** cancelling,
   - who **pressed cancel**, and whether that is confirmed.

   Without a booking record, "pressed cancel" is confirmed only if someone says it clearly on the call.
5. **Generate decision** (`modules/analysis/validate.ts`). The server checks the model's answer before anyone sees it:
   - The JSON must match the schema. Misplaced sections are moved back into place automatically. A cut-off answer is asked for again, and other errors get one repair attempt.
   - The dashboard outcome follows `responsible_party`: DRIVER, CUSTOMER, NEITHER, or UNKNOWN (which means human review).
   - The penalty can only name the responsible party, or none.
   - The analysis's own speaker roles are compared with the speaker step. If they disagree, the call goes to human review.
   - Every evidence quote is checked against the transcript (same time, same words, same speaker). Quotes that don't match are marked **Not verified**.
   - The case goes to **Human review required** if any of these happen:
     - confidence is below `CONFIDENCE_THRESHOLD`
     - no evidence can be matched to the transcript
     - the customer and driver can't be told apart

     The model's original suggestion stays visible to the reviewer.
6. **Human review** (`modules/review.ts`). The reviewer listens to the call next to a synced transcript, then confirms or changes the decision.
   - Changing it requires a written reason.
   - Every decision goes into an audit log.

## Run it on your computer

**1. Install the tools (one time)**
- **Node.js 20 or newer** from https://nodejs.org. Check it with `node -v`.
- **ffmpeg**:
  - Mac: `brew install ffmpeg`
  - Windows: `winget install ffmpeg`
  - Linux: `sudo apt install ffmpeg`

  Check it with `ffmpeg -version`. You may need to reopen the terminal after installing.

**2. Unzip and open a terminal in the folder**
```bash
cd call-analyzer
```

**3. Add your OpenRouter key**
```bash
cp .env.example .env          # Windows PowerShell: copy .env.example .env
```
Open `.env` in any text editor and set `OPENROUTER_API_KEY=sk-or-v1-...`, then save. Leave the other lines as they are.

**4. Install the packages (one time)**
```bash
npm run install:all
```

**5. Start the app**
```bash
npm run dev
```
Wait until you see `Call analysis server on http://localhost:8787`, then open **http://localhost:5173** in your browser.

**6. Try it**
- Click **Analyse audio** on any sample call, or upload your own MP3, WAV, M4A or WebM file.
- Each call takes about 10–20 seconds.

**7. Stop it** with `Ctrl + C` in the terminal.

**Optional: check the accuracy from the terminal**
```bash
npm run test:samples -- --audio
```
This runs all 7 sample calls and prints the result, cost and time for each.

**Optional: run it as one server** (for example on a shared machine)
```bash
npm run build
npm start                     # app and API together on http://localhost:8787
```

**If something goes wrong**

| You see | Fix |
|---|---|
| "The server has no OPENROUTER_API_KEY" | `.env` is missing or the key is empty. Fix it and restart `npm run dev`. |
| "ffmpeg not installed" in the sidebar | Install ffmpeg (step 1) and restart. |
| "No allowed providers are available" | Your OpenRouter privacy settings block that model. Pick another model in `.env`, or allow the provider in OpenRouter settings. |
| Port 5173 or 8787 already in use | Close the other app using it, or change `PORT` in `.env`. |
| "Rate limited" | Wait a minute. The app retries on its own and then switches to the backup model. |

The OpenRouter key stays in the backend `.env`:

- The browser only calls `/api/...` on your own server.
- The key never appears in frontend code or in browser network requests.

## Models: cheaper, faster, with backups

Each stage uses a small, fast model, and has a backup model. OpenRouter switches to the backup on its own if the main model is down, busy or blocked. All models can be changed in `.env`.

| Stage | Main model | Backup |
|---|---|---|
| Speech-to-text | `google/gemini-3.1-flash-lite` | `google/gemini-3.5-flash-lite` |
| Customer / driver identification | `anthropic/claude-haiku-5.5` | `openai/gpt-5.6-luna` |
| Analysis and decision | `anthropic/claude-haiku-5.5` | `openai/gpt-5.6-luna` |

`PROVIDER_SORT=latency` asks OpenRouter to use the fastest provider for each model.

Each call's results show which models were used, the AI cost and the time taken.

**How the defaults were chosen.** Every option was tested on the 7 sample calls in December 2026. All of these got 7 of 7 right:

| Option | Cost per call | Time per call |
|---|---|---|
| First version: Gemini 3.8 Flash + Claude Sonnet 5.5 | about $0.027 | ~18 s |
| **Current default: Gemini 3.1 Flash Lite + Claude Haiku 5.5** | **about $0.003** | **~13 s** |

The current default was run twice on all the sample audio: 14 of 14 correct, and every evidence quote was matched to the transcript.

**Options tested but not chosen:**
- **GPT-5.6 Luna for analysis.** About as cheap and a little faster, but it gave 96–99% confidence on nearly every call, including the unclear one. That makes the "send to a person when confidence is low" check useless, so it is only the backup.
- **DeepSeek V4.1 Flash.** About 50 seconds per call.
- **Voxtral Small for speech-to-text.** About 4 times slower.

For hard calls (very noisy, heavy Tamil), you can switch to the stronger models in `.env`:

- `TRANSCRIPTION_MODEL=google/gemini-3.8-flash`
- `ANALYSIS_MODEL=anthropic/claude-sonnet-5.5`

## Try it with the sample calls

The app includes 8 **sample** calls. They are written scripts read by synthetic voices (see `scripts/generate_samples.py`), so no real people are involved. The samples are clearly labelled everywhere in the app.

| Sample | Language | Booking record | Expected | Penalty |
|---|---|---|---|---|
| Driver asks for extra money | English + some Tamil | Yes | Driver responsible | Allowed (driver) |
| Customer changes plan | Tamil–English mix | Yes | Customer responsible | Allowed (customer) |
| Driver refuses the destination | Tamil–English mix | No | Driver responsible | Pending verification |
| Road closed, both agree to cancel | English | Yes | Neither responsible | Not applicable |
| Vehicle breaks down on the way | English + some Tamil | Yes | Neither responsible | Not applicable |
| Poor line and cut-off call | English + some Tamil | No | Human review required | Not applicable |
| Wrong pickup and too many people | Tamil–English mix | Yes | Customer responsible | Allowed (customer) |
| Customer asks driver to wait 15 minutes | English + some Tamil | No | Customer responsible | Pending verification |

The samples vary which person speaks first and which voice belongs to whom, to check that speaker identification doesn't take shortcuts.

In the app, each sample has two buttons:

- **Analyse audio** runs the full pipeline.
- **Use transcript** skips speech-to-text and analyses the written script.

From the command line:

```bash
npm run test:samples              # transcripts only
npm run test:samples -- --audio   # full pipeline from audio
npm run test:samples -- --both
```

Results are saved to `data/sample-test-results.json`.

**Test results with the current prompt and default models (December 2026):**

| Run | Decision | Root cause | Suggested by | Pressed cancel | Penalty status |
|---|---|---|---|---|---|
| From audio, with booking records | 8/8 | 8/8 | 8/8 | 8/8 | 8/8 |
| From transcripts, with booking records | 8/8 | 8/8 | 8/8 | 8/8 | 8/8 |
| From transcripts, no booking records | 8/8 | 8/8 | 8/8 | 8/8 | 8/8 |

- **No booking records:** every call still got the right responsible party. Every penalty went to "pending verification". No cancellation was marked confirmed just because someone said "I will cancel".
- **Old rule vs. this system:** in 3 of 8 calls the old rule would penalise the wrong person. This system corrects them:
  - Driver asks for extra money: old rule penalises the customer (who pressed Cancel) → this system: driver.
  - Road closed: old rule penalises the driver → this system: no one.
  - Vehicle breaks down: old rule penalises the driver → this system: no one.
- Every evidence quote was matched back to the transcript.
- Each call took about 15–25 seconds and cost about $0.003–0.005.

Add `--no-booking` to the test command to test from the call alone. The previous prompt is kept in `prompts/archive/`.

Seven scripted calls is a small test. Run your own real, labelled calls before trusting the accuracy.

## Privacy safeguards

- Recordings, transcripts and decisions are stored only on this server, in `data/`.
- **Retention.** Calls are deleted automatically after `RETENTION_DAYS` (default 30). The check runs at start-up and every hour.
- `DELETE_AUDIO_AFTER_ANALYSIS=true` removes the recording as soon as the analysis finishes. Reviewers can also delete the audio, or the whole call, from the app at any time.
- **PII masking.** `REDACT_PII=true` (the default) masks phone numbers, emails, UPI IDs and OTPs before the transcript is sent for analysis. The audio itself still goes to the speech-to-text provider. Choose a provider whose data terms you accept.
  - With OpenRouter, you can turn on zero-data-retention routing in your account's privacy settings.
- `ACCESS_TOKEN` puts a shared token in front of the API.
- **Audit log.** `data/audit.log` records uploads, analyses, review decisions and deletions. It contains no transcript text or audio.

## Fairness rules built in

- Who pressed cancel is recorded separately from who caused the cancellation.
- Tone and emotion are shown only as context, and the model is told never to decide on them. The same goes for accent, language, code-mixing and speaking style.
- Allegations ("he asked for more money") are treated differently from direct evidence ("give 100 rupees extra").
- Policy violations may only cite rules that exist in the policy file.
- Unclear, cut-off or contradictory calls go to human review.

## Important before real use

- `policy/cancellation-policy.md` is a **sample policy**. Replace it with your company's approved policy.
- Tamil-heavy and noisy real calls are harder than the samples. Test with real, labelled calls, and keep the human review step.
- The `openai` and `deepgram` providers are written to their public APIs but were not tested here, because no keys were available. The default `openrouter` provider was tested end to end.

## Project layout

```
prompts/                   system prompts (analysis, transcription, speaker roles)
policy/                    cancellation policy given to the AI (sample)
samples/                   sample audio + ground-truth transcripts (synthetic)
scripts/generate_samples.py  rebuilds the sample audio (offline TTS)
server/src/
  config.ts                all settings from .env
  lib/openrouter.ts        OpenRouter client: timeouts, retries, rate limits, JSON fallback
  modules/transcription/   speech-to-text providers (openrouter, openai, deepgram)
  modules/speakers.ts      customer / driver identification
  modules/analysis/        prompt + schema + server-side validation
  modules/review.ts        human decision + override
  pipeline.ts              runs the stages and saves progress
  store.ts                 file storage, retention, audit log
  routes.ts                REST API
  tools/runSamples.ts      sample accuracy test
web/src/                   React app (upload, progress, transcript, results, review)
```

## API

| Method | Path | What it does |
|---|---|---|
| GET | `/api/health` | Server status and non-secret settings |
| GET | `/api/samples` | List the sample calls |
| POST | `/api/calls` | Upload audio (form field `audio`). Optional fields: `bookingId`, `displayedFare`, `rideAccepted` (YES/NO), `cancelledBy` (CUSTOMER/DRIVER/PLATFORM) |
| POST | `/api/calls/from-sample/:id` | Create a call from a sample. Body: `{ "mode": "audio" \| "transcript", "withBooking": true }` |
| POST | `/api/calls/:id/analyze` | Start the pipeline (runs in the background) |
| GET | `/api/calls/:id` | Status, transcript, analysis and review |
| GET | `/api/calls/:id/audio` | Stream the recording |
| POST | `/api/calls/:id/review` | `{ decision, reason, reviewer }`. Records the final decision only. |
| DELETE | `/api/calls/:id/audio` | Delete the recording, keep the rest |
| DELETE | `/api/calls/:id` | Delete everything for this call |
