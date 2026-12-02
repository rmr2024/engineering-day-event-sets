# Cook or Get Cooked: Event Platform and Question Bank

The question bank and live event platform for *Cook or Get Cooked*, a multi-round technical competition run at a college Engineering Day. The repository contains the competition content (multiple-choice question sets, C debugging problems and Human-or-AI rounds) and a Next.js application that runs the event in real time for the host and every participating team.

## Contents

| Path | Description |
|---|---|
| `ui/` | Next.js event platform: admin console, participant app and projector view |
| `round2-quiz-data.json` | Multiple-choice question bank, nested by set |
| `round2-quiz-questions-flat.json` | The same questions as a flat array, for seeding a database or random-mix modes |
| `round2-quiz-types.ts` | TypeScript type definitions matching the JSON |
| `round2-mcq.md` | Human-readable question sets with answers, for printing and review |
| `round5-human-or-ai.md` | Paired answers for the Human-or-AI identification round |
| `c-debug-testcases/` | C debugging problems: 4 sets of 5, each with buggy code, a reference solution, input and expected output |

## Event platform

The application in `ui/` runs the competition live and keeps the host's console and every team's device in sync through shared server-side state.

- **Admin console:** register teams (PINs are generated automatically), randomize and lock group and set assignments for each elimination phase, monitor live leaderboards, apply cut-offs, and control the later rounds.
- **Participant app:** teams sign in with their team name and PIN and play each round on their own device.
- **Projector view:** displays questions and results on the main screen.
- **Server-side integrity:** set assignments are randomized and locked on the server, answer keys for the debugging finale never reach the browser, and the "first team to unlock" check is atomic, so two teams cannot both win the same race.

### Technology

| Area | Technology |
|---|---|
| Framework | Next.js 14 (App Router), React 18 |
| Shared state | Upstash Redis |
| Hosting | Vercel |
| Authentication | Signed session cookies (admin password; team name and PIN) |

### Running the platform

```bash
cd ui
cp .env.example .env.local   # set ADMIN_PASSWORD, SESSION_SECRET, KV_REST_API_URL and KV_REST_API_TOKEN
npm install
npm run dev
```

The application runs at `http://localhost:3000`. See [ui/README.md](ui/README.md) for deployment to Vercel and full configuration.

### Limitations

The platform was built for a single live event, not as a hardened multi-tenant service:

- Eliminations are flagged on the leaderboard but confirmed manually by the host.
- Multiple-choice scores are computed in the participant's browser and submitted once; they are not re-verified answer by answer on the server.
- Sessions last 8 hours for the admin and 6 hours for teams.

## Question bank format

`round2-quiz-data.json` contains a `meta` object (quiz-level configuration, including scoring) and a list of `sets`, each holding its questions. Each question has the following shape:

```json
{
  "id": "A01",
  "set": "A",
  "number": 1,
  "category": "Python",
  "isBonus": false,
  "question": "What keyword is used to define a function in Python?",
  "options": [
    { "id": "A", "text": "def" },
    { "id": "B", "text": "func" },
    { "id": "C", "text": "function" },
    { "id": "D", "text": "define" }
  ],
  "correctOptionId": "A",
  "correctAnswer": "def",
  "timeLimitSeconds": 30,
  "points": 2
}
```

### Field reference

- `id` is globally unique (set letter plus a two-digit number) and safe to use as a key.
- `correctOptionId` is the source of truth for grading. `correctAnswer` is a display string and may be more descriptive than the option text, so it should not be used for grading.
- Every question has exactly four options with IDs `A` to `D`. Correct answers are evenly distributed across the four positions.
- Inline code in question and option text is wrapped in backticks and should be rendered as code.
- Text may contain superscripts and symbols; all files are UTF-8.
- `points` is 2 for standard questions and 4 for bonus questions; `isBonus` is true only for the Bonus category.

### Counts

- 15 sets (A to O), 35 questions each, 525 questions in total.
- Each set contains Python (7), C (6), Java (6), Logic (5), General Tech (6) and Bonus (5) questions.
- Sets A to E are the original sets; F to O were added later.

### Suggested scoring

Default values are stored in `meta.scoring`:

- 30 seconds per question, advancing automatically on timeout.
- +2 for a correct answer, −1 for an incorrect answer, 0 for a skipped question.
- Bonus questions score double and work well as tie-breakers.
