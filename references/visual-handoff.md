# Visual handoff: from the work to the proof

## Shared board: explain the situation first

Use one stable task ID throughout the board, code, PR, artifact, and trace. Make the first screen answer who is doing what, what triggered it, why the old workflow fails, and what decision or owner is needed next. Keep the durable task tracker authoritative; the storyboard is a view on it, not a second place to update status.

1. **Person and trigger.** Name the role, likely seniority, organization type, trigger and desired output. Cite a primary job description or direct observation for responsibilities. Use a labeled composite unless a named person explicitly agreed to be featured. Do not imply a real firm or customer uses the software.
2. **Current workflow.** Walk through actual steps, handoffs, and source documents. Link public sources at the relevant page or section; keep licensed, personal or internal evidence behind its original permissions. Label anonymized, synthetic and illustrative artifacts on the frame itself. Show the point of failure rather than narrating a generic pain point.
3. **Stakes.** Report active operator and reviewer minutes separately from elapsed time. Units: per accepted case and cohort/time range. Compute labor value from minutes × loaded rates and subtract execution/rework costs only once; include rejected runs and retries in total run cost. No invented baseline, customer proof, TAM, or savings; label user-entered calculator values hypothetical.
4. **Proposed workflow.** Draw one parent and ordered child stages. Each node shows: owner, trigger, example input/output, source versions, relevant record IDs and schema, tool call and endpoint, existing vs proposed, failure/blocker and human approval. Put detailed contracts in expandable panels, not the hero. Keep internal IDs, endpoints and traces off public copies unless explicitly public.
5. **Proof and next decision.** Each task’s append-only versions list date, exact builds, evidence category, source/artifact/trace receipts, verdict, remaining gap and next owner. Keep the one-minute overview; use a timeline only when it clarifies handoffs or dependencies.

## Pull request: prove the smallest change that matters

- Lead with the one user-visible claim, failure or task link, and how the matched after changes it. Prefix interface-changing PR titles with `[UI]` in this portfolio.
- For each changed behavior, inline a real **before and after** image pair in the **PR body**, not only the commit text; include a short caption explaining the meaningful difference. Capture both from the actual running app using the same role, fixture, route, viewport, state and capture procedure, with exact frontend/backend revisions and receipt or trace. Use a permitted preview, QA or local runtime as appropriate; never call it production unless verified. Report mismatches. Add a clip only when timing, a transition or a multistep interaction cannot be judged from stills.
- A wireframe may be the expected target only. A public landing screenshot is entry-screen evidence only. An inaccessible or unmatched state is **unverified**, with the missing condition stated. Do not recreate old pixels or treat “green CI” as visual or behavioral proof.
- For no-UI changes, write **No UI impact** and show the closest actual differential proof: contract check, trace, log or benchmark. Separate pass, fail, skipped and unverified.
- Verify the GitHub PR’s rendered body and asset links for the intended audience. On public PRs use public-safe images/references only. A public PR or HTML export must not include work screenshots, company names tied to customer usage, raw chats, secrets, private prompts, or restricted traces.

## Cloud-code artifacts, HTML, and Notion

- Keep the stable task ID, captions, evidence category, date, revisions, state and links even when translating between surfaces. Use a compact evidence ledger with identical status labels: **Production observed**, **QA/preview observed**, **Local observed**, **Illustrative**, **Unverified**.
- In HTML, native scrolling, direct anchors, keyboard navigation, mobile and reduced-motion/static fallbacks come first. Animate one relationship at a time; do not gate comprehension on animation or autoplay. The evidence pack includes the local/hosted build labels, capture dates, alt text and artifact ownership.
- In Notion, keep a readable static story index and private source links. Link out to an interactive artifact instead of implying an embed works. Use the same readiness status and task links; check the real audience. Never broaden a page or attachment's sharing as a side effect.
- On a hosted coding artifact, attach the reviewable ZIP/export and reproducible run evidence, not just an ephemeral preview URL. Check exact before and after, and record an honest gap when a protected fixture cannot be opened.
