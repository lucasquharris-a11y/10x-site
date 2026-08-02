# Departure Risk — Global Flight Delay Predictor

**Concept brief · Idea 4 in `STARTUP_IDEAS.md` (Idea 1 in the Drive doc) · 02 Aug 2026**

Every flight search sells you price and time. Neither one tells you if you'll get there. A schedule is a promise, not a forecast. The idea is to price the promise — a calibrated probability of delay on every commercial flight on earth, shown before you book, next to the fare.

> An interactive version of this brief, with a working two-flight comparator, is at [`flight-delay-predictor.html`](flight-delay-predictor.html).

---

## The thesis, in one comparison

Same route, same day, same airline, $5 apart. **All figures below are illustrative** — plausible-shaped model output, not real predictions.

| | **UA 611** EWR→ORD 06:15 | **UA 1523** EWR→ORD 18:40 |
|---|---|---|
| Fare | $214 | $209 |
| Risk score | **12** — low | **71** — high |
| Chance of 30+ min delay | 9% | 54% |
| 90th percentile delay | +14 min | +2 h 05 |

**UA 611 — score 12**

| Factor | Reading | Points |
|---|---|---|
| Inbound rotation | Airframe overnighted at EWR — no inherited delay | +2 |
| Airport congestion | 06:15 pre-bank — 22% of peak departure demand | +3 |
| Convective risk | No thunderstorm activity forecast in window | +1 |
| Carrier record, this slot | 84% on time on this route in this time band | +3 |
| Airframe signature | 2 significant delays in trailing 41 legs | +2 |
| Downstream exposure | Four later options if this leg fails | +1 |

**UA 1523 — score 71**

| Factor | Reading | Points |
|---|---|---|
| Inbound rotation | Tail is at IAH, departed 38 min late — slack exhausted | +26 |
| Convective risk | 61% thunderstorm probability at ORD, 19:00–21:00 | +15 |
| Airport congestion | 18:40 evening bank — 96% of demonstrated throughput | +14 |
| Carrier record, this slot | 58% on time on this route in this time band | +8 |
| Airframe signature | 9 significant delays in trailing 38 legs | +5 |
| Downstream exposure | Last EWR–ORD departure — misconnect means overnight | +3 |

Same airline, same aircraft type, twelve hours later, and it is a materially different product. Most of that risk was observable at lunchtime. The traveller sees only a $5 saving.

---

## The gap

Delay risk is the one variable in travel that nobody prices at the moment of decision.

Flight search has spent twenty years optimising two numbers: fare and elapsed time. Both are stated with false precision. A 06:15 departure and an 18:40 departure on the same aircraft type, same carrier, same city pair are presented as equivalent products separated only by convenience — when in reality one of them is structurally two to five times more likely to strand you.

The information to know the difference exists. It is simply never assembled at the moment a traveller is choosing, because the parties who hold it — carriers, airports, the FAA, the aggregators — have no commercial reason to show a customer that the flight they are about to buy is a bad bet.

That asymmetry is the whole opportunity. It is also the whole difficulty: the incumbent distribution channels are structurally hostile to the product.

---

## The insight worth building on

**The strongest predictor of your delay isn't weather. It's where your aircraft is right now.**

Commercial aircraft fly four to six legs a day in a rotation. Your 18:40 departure is somebody else's 06:00 departure four flights earlier. Delay accumulates down that chain: a 25-minute slip in the morning is rarely recovered, it is *inherited*, and by the evening bank the aircraft is an hour behind with a crew approaching duty limits.

This is why the first departure of the day is the safest seat in commercial aviation, and why it has almost nothing to do with the weather forecast for your departure time. The aircraft that flies your evening leg is already in trouble at lunchtime — and that fact is observable, in public ADS-B data, hours before the airline posts a delay.

The product is that observation, made legible and made early. Not "this route is often delayed" — a retrospective average anyone can compute — but "the specific airframe assigned to your flight is currently 38 minutes behind in Houston, and the recovery window at Newark closes at 17:20."

---

## What the score is made of

Ordered by signal strength, not by how impressive they sound. The first two carry most of the model; the rest are corrections.

| # | Factor | What it measures | Strength | Data |
|---|---|---|---|---|
| 01 | **Inbound rotation state** | Where the assigned airframe is now, how far behind it is, and how much slack remains before your leg | Strong | ADS-B and public position data. Continuous; sharply predictive ~6h out. Free-to-cheap |
| 02 | **Airport congestion at scheduled departure** | Departures scheduled in your slot band vs. the field's demonstrated throughput in the prevailing runway configuration | Strong | Published schedules plus historic throughput. The evening bank at a constrained hub is a queue, not a schedule. Cheap |
| 03 | **Convective & ceiling risk in the arrival window** | Thunderstorm probability and low-visibility risk at origin and destination during the operating window | Medium | Strong in summer at convective hubs, weak most other days. Useful 0–36h out. Cheap |
| 04 | **Carrier performance on this route, this slot** | On-time record narrowed to carrier, city pair and time band — not the airline's headline number | Medium | Historical on-time data. Reliable but slow-moving; a prior, not a signal. Cheap to licensed |
| 05 | **Airframe maintenance signature** | Recent cancellation and long-delay rate for the specific tail and type over a trailing window | Weak, high-variance | Small samples per tail. Real for a handful of aircraft, noise for most. Weight low, watch for spurious fit. Cheap |
| 06 | **Downstream exposure** | Last-flight-of-day status, curfew limits, crew duty headroom, whether a misconnect means overnight | Modifier | Barely changes delay probability; changes the *cost* of the delay enormously. This is what travellers actually care about. Free |

**A deliberate omission:** no scraping of carrier crew or maintenance systems. Everything above is derivable from public position data, published schedules, weather, and licensed historical on-time records — which keeps the data supply chain defensible and the legal exposure boring.

---

## Three things to build, in this order

**1. The score, as an API.** One endpoint: flight number and date in, calibrated risk distribution out. Everything else is a client of this. Building the consumer app first is the standard mistake — it makes you a media property with a model attached, rather than a model with distribution.

**2. The overlay.** A browser extension and mobile app that injects the score directly into Google Flights, Kayak and airline booking pages. This exists to build the calibration record in public and to prove travellers change their choice — not to be the business.

**3. Risk-priced products.** Once the score is calibrated, it prices things: delay insurance, guaranteed-arrival fares, automatic rebooking triggered before the airline announces. The score stops being information and starts being an underwriting input.

---

## Who pays — ranked by how much I believe it

The honest answer is that travellers won't pay for this, and the idea only works if you accept that early.

| Buyer | What they buy | Why they pay | Read |
|---|---|---|---|
| **Travel insurers & parametric underwriters** | Per-flight risk pricing at quote time | Already writing delay cover and pricing it coarsely. A better prior is directly worth margin | **Strongest** |
| **Corporate travel platforms** | Risk scores inside the booking policy engine | A missed client meeting costs far more than the fare difference. They can *mandate* the safer flight — the score becomes a policy rule, not a suggestion | **Strong** |
| **OTAs & metasearch** | A trust badge and a ranking signal | Differentiation on something other than price. But they may fear surfacing risk suppresses conversion, and the largest players will build it internally once it matters | Real but fragile |
| **Consumers, directly** | A subscription or per-trip fee | People book a handful of times a year and forget the pain in between. Low frequency, low recall, near-zero willingness to pay for information alone | **Weakest** |

The consumer product still gets built — it just isn't the revenue line. It is the proof, the distribution, and the reason an underwriter takes the call. Free tool, paid API.

The one consumer model that does work is not selling information at all: selling the *remedy*. Charge $18 on a flight the model scores high-risk, and if it slips past a threshold, rebook the traveller automatically and eat the cost. That is a product with a price, and the score is what makes it underwritable.

---

## The landscape

This ground is occupied.

| Who | What they already do | What they don't |
|---|---|---|
| **Google Flights** | Flags routinely-delayed flights inline at search, free, at enormous scale | Coarse historical labels rather than a live, aircraft-specific probability — and no incentive to make delay risk a first-class sort dimension |
| **FlightAware / Cirium** | Predictive arrival estimates and deep aviation data, sold to operators | Aimed at operations and industry, not at a traveller at the point of booking |
| **Hopper** | Consumer prediction plus paid disruption products, with real distribution | Prediction serves their own booking funnel; it isn't a neutral score anyone else can consume |
| **Insurers & claims services** | Pay out after a delay; automate compensation claims | Everything happens after the loss. Nothing helps you avoid it at booking |

**The seam:** everyone credible is either operator-facing or captive to their own booking funnel. Nobody sells a neutral, calibrated, per-flight risk number that any party can embed — and nobody publishes their calibration where a buyer can audit it. That combination is the position worth taking.

---

## Pre-mortem — what kills this

**Google closes the gap for free.** *(Existential.)* They already show delay hints. If they upgrade to live aircraft-aware probability, the consumer product is dead overnight and the API loses its shop window.
→ *Mitigation:* Don't compete on the consumer surface. Own the calibration record and the underwriting relationships — Google will not sell a risk score to an insurer's pricing engine.

**The prediction changes no decision.** *(Existential.)* Most travellers are constrained by schedule, price and loyalty. Being told the 18:40 is risky may not stop anyone booking the 18:40, in which case the score is trivia.
→ *Mitigation:* Measure decision-change rate from week one. If it's low, pivot immediately from advice to remedy — insurance and rebooking, which pay off whether or not the traveller changes their mind.

**Data licensing eats the margin.** *(Serious.)* Public feeds carry you a long way, but comprehensive global schedule and historical on-time coverage is commercially licensed, and pricing scales with the very coverage that makes the product credible.
→ *Mitigation:* Prove the model on a narrow, public-data-rich market first. Only buy global coverage against signed demand — never in advance of it.

**You are visibly wrong in public.** *(Serious.)* A confident low-risk score on a flight that cancels is the screenshot that travels. Probabilistic products are judged on their loudest individual failure.
→ *Mitigation:* Never show a binary verdict. Publish probabilities with intervals, and make the public calibration scoreboard the brand — being well-calibrated is a defensible claim; being right every time isn't.

**Airlines withdraw cooperation.** *(Manageable.)* A product whose whole premise is "this carrier's evening bank is unreliable" is not a natural partner for that carrier.
→ *Mitigation:* Stay on public and licensed data so no carrier holds a switch you depend on. Frame output around flights, never league tables of airlines.

---

## The 30-day proof

Before writing any product, answer one question: **can a model built only from public data beat the naive baseline — the carrier's own published on-time rate for that route — by a margin large enough that someone pricing risk would pay for it?**

| Week | Task | Deliverable |
|---|---|---|
| **W1** | **Assemble one market.** Pick a constrained hub with rich public data and real congestion. Pull historical on-time records and archived position data for a full season | A labelled dataset of legs with the inbound rotation state reconstructed as it would have been visible **6h before departure** |
| **W2** | **Backtest against the naive baseline.** Gradient-boosted model on the six factor families, compared against route-level historical on-time rate | **Brier score** and a reliability curve, both against baseline. If the lift is marginal, the idea is over — cheaply, in two weeks |
| **W3** | **Ship the overlay to 100 travellers.** Extension injecting the score into a search page. Instrument which flight they viewed and which they booked | **Decision-change rate** — the number that determines whether this is an information business or an insurance business |
| **W4** | **Take the calibration curve to two underwriters.** Don't pitch a product. Show the reliability curve and ask what it would have to look like to be worth paying for | A stated price, a stated accuracy bar, or a clear no. Any of the three beats another month of building |

---

## Metrics that decide this, and the ones that don't

| Metric | What it is | Why |
|---|---|---|
| **Brier score** | Calibration | When you say 30%, does it happen 30% of the time? The only number an underwriter cares about |
| **Δ vs baseline** | Lift over naive | Beating the published route on-time rate is the entire technical claim. Report it or you're guessing |
| **Switch %** | Decision change | Share of users who book a different flight after seeing the score. Determines which business you're in |
| **MAU** | *Vanity* | Travellers book a few times a year. Monthly actives will look terrible and mean nothing. Ignore it |

---

## The call

Worth two weeks, not two quarters. The backtest is cheap and genuinely decisive: either public rotation data beats the naive baseline by a real margin, or it doesn't. Almost every other question — distribution, pricing, competition — is unanswerable and irrelevant until that one is settled.

The reframe worth keeping: **this is not a travel app, it's an underwriting input with a consumer front end.** Idea 5 — conversational navigation — is a harder, more crowded fight against parties who already own the map. This one has a narrow, testable technical claim at its centre, which is the better property to have.

| | |
|---|---|
| **Verdict** | Run the backtest. Decide on evidence in four weeks |
| **Kill criterion** | If the model doesn't beat published route on-time rates by a margin an underwriter calls material, stop |
| **First hire** | Nobody. One person, one season of data, four weeks |
| **Open question** | Does the inbound-rotation signal survive at booking horizon — days out, when the tail assignment isn't published yet? If it only works 6 hours ahead, this is a day-of-travel product, not a booking product. That changes everything downstream |
