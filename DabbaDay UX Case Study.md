# DabbaDay — Trust before commitment

**UX case study | Workora Task 4 | Fictional practice project**

Role: UX researcher and UI designer (practice). Scope: mobile subscription onboarding and self-service meal skipping. Tools: supplied research kit, terminal-generated wireframes and UI mockups. All client data and participants are fictional; the proposed redesign has not yet been tested with users.

## 1. Overview and problem
DabbaDay delivers home-style monthly lunches to office workers in Pune, with about 1,900 subscribers. People value the food but face account barriers, confusing plans, late fees and a phone-only skip process. **Problem statement:** Office workers need to understand the food, full commitment and schedule before paying, and manage changes independently, because unexpected charges and rigid administration undermine trust.

| Goal | Baseline | Target | Measure |
|---|---:|---:|---|
| Sign-up completion by March 2027 | 39% (brief), 39.3% calculated | 55% | Paid / started signup |
| Reduce skip/pause support calls | ~140/week | ~70/week | Weekly categorized support calls |
| Preserve monthly subscription | Monthly plans | Monthly remains core | Track monthly subscriptions and product scope |

## 2. Research methods
- Five 30-minute video interviews: Neha (cancelled), Imran (abandoned), Kavya (competitor), Suresh and Aditi (subscribers). Coded motivations and pain points; not a representative sample.
- 40 reviews (Sep–Nov 2026): one primary theme per review; qualitative sample, not market prevalence.
- Eight-week funnel (5 Oct–23 Nov 2026): sum counts, calculate sequential drop-off and completion. It identifies where users leave, not why.
- Three competitors compared against DabbaDay across the nine supplied attributes. These are fictional competitors, not independent market validation.
- Baseline usability: six people attempting three tasks, measuring completion, elapsed time and errors. No redesign participants yet.

### Funnel analysis
| Stage | Count | Drop from previous |
|---|---:|---:|
| Plans page visits | 20,793 | — |
| Started signup | 8,347 | 59.9% |
| Created account | 5,554 | 33.5% |
| Chose plan | 4,926 | 11.3% |
| Delivery details | 4,637 | 5.9% |
| Start date chosen | 4,181 | 9.8% |
| Reached payment | 4,151 | 0.7% |
| Paid | 3,281 | 21.0% |

Of 8,347 starters, 2,793 were lost before account creation and 870 between reaching payment and paying. The overall start-to-paid rate is 39.3%. A 55% rate at the same starting volume would imply about 4,591 payments, approximately 1,310 more, not a forecast.

### Review synthesis
| Primary theme | Count (of 40) |
|---|---:|
| Food and service (praise) | 9 |
| Skipping lunches | 7 |
| Hidden fees | 6 |
| Sign-up and login | 5 |
| Choosing a plan | 3 |
| Trial lunch | 3 |
| Start date and cut-off | 2 |
| Delivery reliability | 2 |
| Account and address management | 2 |
| Lunch calendar | 1 |

The strong food/service praise (9 reviews) indicates that the underlying meal proposition is valued. Skipping, pricing and login are the leading UX friction themes. The coding is an interpretation of the provided fictional reviews.

### Competitive analysis
| Attribute | DabbaDay | LunchLoop | Ghar Ka Dabba | DeskBite |
|---|---|---|---|---|
| Ordering | App | App/web | WhatsApp | App |
| Plans | 6 monthly | 2 monthly | Weekly, cash | Per meal |
| Trial | None | ₹99 trial | One day | Single order |
| Full price before signup | No | Yes | Yes | Yes |
| Account before plans | Yes | No | No | No |
| Skip | Call by 9pm | In-app by 10pm | WhatsApp by 8pm | Not needed |
| Cut-off visibility | No | Home | WhatsApp | Checkout |
| Veg 22 lunches incl. delivery | ₹2,700 + ₹150 deposit | ₹2,750 | ₹2,200 | ~₹3,300 |
| Rating | 3.4 | 4.3 | No app | 4.0 |

Learn from LunchLoop's guest browsing and self-service skip, Ghar Ka Dabba's transparent price and DeskBite's visible cut-off. A trial is a research opportunity, not a committed feature: pay-per-meal is outside the client's current scope.

### Interview findings
- Neha: “Just tell me at the start.” She was surprised by the delivery fee and deposit; she cancelled mainly because skipping required calls.
- Imran: “I did not want to pay for a full month without trying even one meal.” OTP friction, dense cards and uncertainty affected commitment.
- Kavya: “I do not like doing maths on the payment page.” She chose a competitor with a ₹99 trial, visible pricing and easy skipping.
- Suresh: “Why do I need a password if there is an OTP?” He also needs a calendar and has trouble managing multiple plans.
- Aditi: “There is no confirmation. I just hope.” She wants skipped days and delivery history to be visible; the hidden 9pm rule confused her.

## 3. Evidence-led insights
1. **Account friction blocks exploration.** Funnel: 33.5% lost at account creation; Neha and Imran described registration/OTP barriers; reviews R04, R06 and R37 confirm the theme. How might we let visitors compare before verification?
2. **Unexpected charges damage trust.** 21.0% lost after reaching payment; Neha and Kavya wanted upfront prices; six reviews tagged hidden fees; T2 only 1/6 succeeded. How might we distinguish ongoing cost from first payment before commitment?
3. **Choice and commitment feel risky.** Imran described six verbose cards and desire for a trial; R09/R15/R31 concern plan choice and R23/R33/R40 trial concerns; all three competitors offer lower-commitment options. How might we simplify meal comparison without changing the monthly business model?
4. **Date rules are invisible.** Aditi encountered a vague error; R12 and R32 report date/cut-off confusion; 9.8% lost at start-date selection; P4 in T1 guessed why tomorrow was unavailable. How might we explain the 9pm rule before selection?
5. **Skip is a retention issue.** Neha cancelled, Suresh waited on calls, Aditi lacked confirmation; seven reviews tagged skipping; T3 only 1/6 succeeded via Help. How might we provide a calendar with a confirmed self-service skip?

## 4. Current design and journey
The provided before screens require an account before plans, use dense plan cards, report an unexplained unavailable date and reveal all fees at the payment stage.

![Original supplied signup screens](assets/before.png)

![Five-phase current journey map](assets/journey.png)

The lowest moments are registration, payment surprise and the uncertain skip call. Actor: prospective Pune office worker, inspired by the supplied interviews; scenario: subscribes then needs to skip a lunch.

## 5. Ideas and iterations
**Round 1 — structural sketches.** Move browsing ahead of registration, group diet and portion, show cost, combine delivery/date, add a monthly calendar and separate skip confirmation. The grayscale screens show the proposed sequence.

![Round 1 low-fidelity sketches](assets/wireframe-round-1.png)

**Round 2 — revised wireframes.** Research-based design review (not participant feedback): add first payment versus recurring breakdown, menu preview, OTP resend/change number, delivery window, explicit 9pm previous-day rule, date availability, and explain that the skipped lunch moves to the end. This addresses baseline observations P2, P4, P5 and P6.

![Round 2 revised wireframes](assets/wireframe-round-2.png)

**Round 3 — high-fidelity UI.** Use warm cream, forest green, high contrast body text, clear hierarchy, generous controls and consistent CTAs. Proposed OTP-only authentication requires engineering/security validation. Dates are illustrative, not real availability.

## 6. Final design
![Final screens 1–3: Explore plans, verify mobile, delivery and start](assets/final-signup-1.png)

1. **Explore plans:** browse as a guest, compare diet/portion, see ₹2,700 recurring and ₹2,850 first payment with deposit disclosed.
2. **Verify mobile:** password-free OTP proposal, resend/change number and saved selection.
3. **Delivery and start date:** collect office details and delivery window, display cutoff before selecting a start date.

![Final screens 4–6: Review and pay, My lunches, skip confirmation](assets/final-signup-2.png)

4. **Review & pay:** itemized food ₹2,400 + delivery ₹300 + refundable deposit ₹150; clearly separates ongoing ₹2,700 from ₹2,850 due today.
5. **My lunches:** visible upcoming dates, selected lunch, cutoff and delivery counts.
6. **Skip confirmation:** confirm the specific day, explain that one lunch moves to the end, or keep the lunch. After confirmation the calendar should show Skipped and an updated schedule; this is a proposed state, not a real backend action.

## 7. Usability test and results
| Task | Baseline success | Mean time (all attempts) | Errors (total) | Redesign |
|---|---:|---:|---:|---|
| T1 Subscribe to veg starting next Monday | 4/6 (66.7%) | 344.3s | 15 | Not yet tested |
| T2 Find full monthly cost including fees | 1/6 (16.7%) | 177.3s | 7 | Not yet tested |
| T3 Skip lunch this Friday | 1/6 (16.7%) | 173.8s | 13 | Not yet tested |

Baseline timing includes failed attempts, consistent with the supplied workbook. The proposed design has not been tested with real users. No actual conversion lift or support-call reduction can be claimed.

### Test plan
Recruit six office workers with mixed subscription experience. Give the same three task prompts without coaching, using a clickable prototype and simulated account/payment data. Keep the baseline limits (420s for T1, 180s for T2/T3), log completion, time and errors, and ask participants to explain the recurring charge, deposit refund and skip outcome. Proposed success threshold: at least 5/6 on each task; compare with baseline and iterate on failures. Validate keyboard/screen-reader accessibility, contrast, OTP delays, late cutoff and failed-payment states. Test both wireframe rounds before claiming feedback.

## 8. Expected impact and next steps
Prioritize guest browsing and transparent cost, then self-service skipping. Validate account and calendar states with engineering and operations; instrument funnel events and weekly support reasons. Pilot changes, monitor the 55% sign-up goal through March 2027 and target ~70 skip/pause calls per week. Preserve monthly subscriptions; research a trial separately only with business approval. This practice project demonstrates evidence-based prioritization, separating UX hypotheses from measured outcomes.

## Source notes
Workora Task 4 supplied client brief, guide, five interviews, 40 reviews, signup funnel, competitors, usability baseline and current screens. The wireframes, journey map, final mockups, review themes and proposed test criteria are original design interpretations of the fictional research. No live test or public link has been created.
