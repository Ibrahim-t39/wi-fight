# Wi-Fight

Proof of the internet speed you pay for.

Wi-Fight is a web app that checks a home internet connection for two weeks, compares each day with the typical speed on the provider's broadband label, and turns the result into a plain verdict and a report the household can send. It supports UN Sustainable Development Goal 9 (targets 9.1 and 9.c).

- Live app: https://wi-fight.vercel.app
- Team DiJITZ (Team 3), CS 410 Senior Seminar, Alabama A&M University
- Jordan Barnes (Team Lead), Thabo Ibrahim Traore (Co-Lead), Zizwe Mtonga, Daniel Lambo, Tapiwa Musinga

## What it does

| Part | What it does |
|---|---|
| Measurement engine | Scores each day by its median speed, sets a fair line at 80% of the plan, and sets aside one-off dips with a robust outlier test |
| Diagnosis | A transparent evidence score that separates a provider problem from a home Wi-Fi problem |
| Proof AI | Reads a photo of the bill, explains results, answers questions, and drafts the letter. Our own code checks every number the models write |
| Security | Consent first, AES-GCM encryption on the device, approval before anything is sent, and a SHA-256 fingerprint on each report |

## Added after the midterm demo

1. The real M-Lab speed test is the default. If a network blocks it, a simulated test runs instead and is labelled.
2. A guided router check with two steps and a result card that explains the gap.
3. A "Why 80%?" card on the Verdict page that explains the fair line and previews 70% and 90%.
4. A quick guided demo with six stops that takes about 90 seconds.

## Run it on your computer

```
cd app
npm install
npm start
```

Then open http://localhost:4810. The AI features need a key in `app/.env` (see `app/README.md`). Without a key the app still runs and uses its built-in writer.

## Test it

```
cd app
npm test                  # the statistics, on four known cases
python3 tests/e2e.py      # 49 browser checks, with the app running (needs Playwright and Chrome)
```

## What is in this repository

| Folder | What it holds |
|---|---|
| `app/` | The web app, the small Node.js server, and the tests. Start with `app/README.md` |
| `demo-files/` | Fictional practice bills for the bill reading demo |
| `design/` | Product blueprint, naming and design notes, and the logo |

## Honest limits

The two weeks of results in the demo are sample data from one example home. Sign-in is a demonstration flow. Tests run only while the app is open. The 80% line and the evidence weights are our own design choices and have not been checked against real households yet. The full list is on the app's About page.
