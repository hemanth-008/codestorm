<!-- fleettwin-readme: project drawing-sheet palette (paper/ink/signal-orange, see AGENTS.md #13), Space Grotesk + JetBrains Mono -->

<img src="./docs/readme-assets/masthead.svg" width="100%" alt="FleetTwin. PNR1 Robot Fleet Digital Twin, built for CodeStorm 2K26. A real-time digital twin for a heterogeneous robot fleet (rover R1, drone D1, AGV G1): twin prediction versus observed telemetry drives spoof, noise and dropout detection, failure prediction and a mission what-if sandbox. 5 Hz HMAC-signed telemetry. Live demo, 10 of 10 attack scenarios pass, built in 36 hours.">

**[Live demo](https://codestorm-alpha.vercel.app)** &nbsp;·&nbsp; **[API health](https://codestorm-bthf.onrender.com/health)** &nbsp;·&nbsp; PNR1, Robot Fleet Digital Twin &nbsp;·&nbsp; CodeStorm 2K26, NRCM, 30 Sept-1 Oct 2026

FleetTwin tracks a rover, a drone and an AGV against a live digital twin. When a sensor freezes, jumps, drifts, drops out or gets noisy, the twin notices before the fleet does, and a decision engine says what to do about it — with a reason, a confidence, and a 15-second window to override it.

<img src="./docs/readme-assets/system.svg" width="100%" alt="How it works: a telemetry packet from rover R1, drone D1 or AGV G1 arrives, the twin predicts one step ahead and corrects against the observed packet, spoof/noise/deviation detectors run, health is estimated, and a decision (continue, reroute, or return to base) is made with a reason and a confidence, overridable for 15 seconds.">

<img src="./docs/readme-assets/h-features.svg" width="100%" alt="Section: Selected capabilities. What it actually does. 6 systems.">

<img src="./docs/readme-assets/features.svg" width="100%" alt="Capabilities. Digital twin with predict-then-correct estimation and residual gating. Spoof and noise guard. Dropout recovery via dead reckoning. Failure prediction (remaining useful life). A mission sandbox. An automated attack scorecard.">

<img src="./docs/readme-assets/h-scorecard.svg" width="100%" alt="Section: Verified, not claimed. Results. run_suite, seeds 1-5.">

<img src="./docs/readme-assets/scorecard.svg" width="100%" alt="Attack-suite scorecard, run_suite seeds 1 through 5, all pass: freeze, jump, drift, battery-spoof, noise, dropout detection, clean-run false alarms, and RUL error, each against its target.">

Every target above is from `CONTRACT.md` section 6 and is re-checked by `backend/app/evalsuite/runner.py` (`run_suite`), not hand-measured. See [`docs/EVAL_RESULTS.md`](docs/EVAL_RESULTS.md) for the full run across 5 seeds.

<img src="./docs/readme-assets/h-api.svg" width="100%" alt="Section: Reference. API. 9 endpoints.">

<img src="./docs/readme-assets/api.svg" width="100%" alt="HTTP API reference: stream, fleet, robots, decision, override, missions simulate and deploy, attacks inject, eval run.">

<img src="./docs/readme-assets/stack.svg" width="100%" alt="Stack and build. FastAPI/SQLite backend, React 19/Vite frontend, JWT and HMAC-signed telemetry, Docker and Kubernetes. Built in 36 hours as four parallel agent lanes against one typed contract.">

## Run it locally

```bash
# backend
cd backend
pip install -r requirements.txt
uvicorn main:app --reload

# frontend, in a second terminal
cd frontend
npm install
npm run dev
```

The frontend defaults to a built-in mock telemetry stream (`VITE_USE_MOCK=1`) so it runs with no backend at all. Point it at a real backend with `VITE_API_URL`; see [`docs/DEPLOY.md`](docs/DEPLOY.md) for Render and Vercel, and [`docs/SECURITY_ENV.md`](docs/SECURITY_ENV.md) for enabling auth and signed telemetry.

Built by,
 [HemanthSurya](https://github.com/hemanth-008) for CodeStorm 2K26. Project layout and the lane contract are in [`CONTRACT.md`](CONTRACT.md) and [`AGENTS.md`](AGENTS.md).
