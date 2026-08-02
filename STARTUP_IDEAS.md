# Startup Ideas

A running log of startup ideas. Append new ideas to the end.

---

## 1. AI-Displacement Career Transition Service

Help people transition out of jobs being overtaken by AI into roles that are more AI-proof — particularly jobs that lean on human relatability, empathy, and in-person connection.

- **Problem:** Workers in AI-vulnerable roles (admin, copywriting, support, entry-level analysis, etc.) need a structured path out before displacement hits.
- **Solution:** Assessment of current skills + AI-exposure, mapping to resilient career tracks (care work, skilled trades, therapy-adjacent, community-facing roles), and guided retraining / placement.
- **Possible wedges:** Employer-sponsored outplacement, union partnerships, government workforce programs, direct-to-consumer coaching.

---

## 2. AI-Native Investing API / SDK

A developer platform — APIs and SDKs — that lets investment apps like Robinhood, SoFi, Wealthfront, etc. spin up AI-controlled investment strategies for their users with minimal engineering lift.

- **Problem:** Consumer fintechs want "AI portfolio manager" features but building compliant, performant AI-driven strategy infra from scratch is hard.
- **Solution:** A suite of APIs/SDKs providing model-managed strategies, risk controls, rebalancing, explainability, and audit trails — embeddable in any brokerage/robo-advisor product.
- **Possible wedges:** Start with one narrow strategy type (e.g. tax-loss harvesting or thematic baskets), expand into full strategy marketplace; compliance-first positioning for regulated partners.

---

## 3. Evidence-Graded Health Intervention Engine

An answer engine for the body where every answer is assembled strictly from primary research, and every claim carries a visible quality grade. You ask a practical question — how to fix afternoon energy crashes, shorten sleep latency, improve focus, address a gut issue, raise VO2 max — and instead of a confident blog-style answer you get ranked interventions with effect sizes, evidence grades, and an explicit statement of what is still unknown.

- **Problem:** Health and nutrition advice is delivered with uniform confidence regardless of what's behind it. A single unreplicated n=20 crossover trial and a well-powered meta-analysis reach the reader looking identical. The appraisal step — study design, sample size, replication, effect size vs. statistical significance, funding conflicts — is exactly what a non-specialist cannot do and exactly what determines whether the advice is worth acting on.
- **Solution:** A retrieval and appraisal layer over the primary literature covering nutrition, supplementation, exercise, sleep, and other biological interventions. Every response decomposes into: the intervention, the graded evidence behind it, the size of the effect in terms a person can act on, the population it was demonstrated in, and the honest uncertainty. Grading is systematic and published, not vibes — the grade rubric is the product.
- **Possible wedges:** Start with one domain where the literature is dense and the consumer demand is high (sleep or focus/cognition) rather than all of human health; sell to clinicians and coaches who need defensible citations before selling to consumers; license the graded-evidence layer to existing health apps that have distribution but no rigor.
- **Open questions:** Does the grading survive contact with a motivated reader who wants a yes? Regulatory line between information and medical advice. Whether "we'll tell you the evidence is weak" is a product people return to, or one they bounce off in favour of someone who sounds certain.

---

## 4. Global Flight Delay Predictor

A calibrated probability of delay on every commercial flight on earth, shown before you book, next to the fare. Flight search optimizes for price and elapsed time; both are stated with false precision. The same carrier, city pair and aircraft type at 06:15 and at 18:40 are presented as equivalent products separated only by convenience, when one is structurally far more likely to strand you.

- **Problem:** Delay risk is the one variable in travel that nobody prices at the moment of decision. The information to know the difference exists, but is never assembled when a traveller is choosing — the parties who hold it have no commercial reason to show a customer that the flight they're about to buy is a bad bet.
- **Solution:** A per-flight risk score built from six factor families, ordered by real signal strength: inbound rotation state, airport congestion at scheduled departure, convective and ceiling risk in the operating window, carrier record on that route and time band, airframe maintenance signature, and downstream exposure. All derivable from public position data, published schedules, weather, and licensed historical on-time records — no scraped carrier systems.
- **Core insight:** The strongest predictor isn't weather, it's where your aircraft is right now. Aircraft fly 4–6 legs a day and delay is inherited down the rotation, not recovered. Your evening airframe is already in trouble at lunchtime, observable in public ADS-B data hours before the airline posts anything. Not "this route is often delayed" — a retrospective average anyone can compute — but "the specific tail assigned to your flight is 38 minutes behind in Houston."
- **Possible wedges:** Ship the score as an API first and treat the consumer overlay as proof and distribution rather than revenue. Buyers ranked by real willingness to pay: travel insurers and parametric underwriters, then corporate travel platforms, then OTAs. Consumers won't pay for delay information — the consumer model that works is selling the remedy (automatic rebooking, guaranteed arrival), which the score makes underwritable.
- **Open questions:** Does the inbound-rotation signal survive at booking horizon, days out, when the tail assignment isn't published yet? If it only works ~6 hours ahead this is a day-of-travel product, not a booking product, which changes the entire business. Also: Google Flights already ships free delay labels and could close the gap; and if travellers don't actually switch flights, the score is trivia.
- **Next step:** Four-week backtest on one hub against the naive baseline (published route on-time rate), reporting a Brier score and reliability curve. Kill it if the lift isn't material.
- **Full brief:** [`ideas/flight-delay-predictor.md`](ideas/flight-delay-predictor.md) — same content as the interactive version at [`ideas/flight-delay-predictor.html`](ideas/flight-delay-predictor.html)

---

## 5. Conversational AI Navigation

A navigation app with a fully conversational voice layer on top. You keep the normal visual map and turn-by-turn guidance, but can talk to it in real time while driving — asking about traffic ahead, alternate routes, ETA, what's along the way — and get a genuine back-and-forth rather than rigid prompts.

- **Problem:** Navigation is one of the most common hands-busy, eyes-busy contexts there is, and the interface is still one-directional. The app talks, you tap. Every question a driver actually has mid-trip ("is this jam clearing?", "somewhere to stop that isn't a detour?") requires either pulling over or unsafe screen interaction.
- **Solution:** A conversational layer over live routing and traffic state, with the latency budget of a real conversation rather than a request-response assistant.
- **Possible wedges:** Aftermarket and rental fleets rather than a head-to-head consumer maps launch; commercial drivers and delivery fleets where hands-free time savings are directly costed; or an assistant layer licensed into existing nav rather than a standalone map.
- **Open questions:** The hardest fight on this list. It is a direct attack on parties who already own the map, the traffic data and the dashboard — and the incumbents ship voice assistants of their own. Building credible routing and live traffic from scratch is the real cost, and the conversational layer is the thin, most copyable part. Needs a sharper wedge than "Maps but you can talk to it" before it's worth work.

---
