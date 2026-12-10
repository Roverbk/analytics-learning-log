## Real interview: YourDOST (Product Manager), Puneet (co-founder), 2026-10-29

### Tell me about your family background / where you grew up [2026-10-29]
**A:** (keep to ~1 min, end with what it gave you that's relevant to the role)
**Status:** ✅

### Our workload is heavy (3 PMs for the company). How's your workload now? [2026-10-29]
**A:** At PCL I already run several workstreams at once: client reporting, migration, BI rollout.
Show you can handle a heavy load before you're asked about pressure.
**Status:** 🔶

### Why do you want to leave? [2026-10-29]
**A:** I want to own a product end to end, from user problem to metric, not split my time across
everything a startup needs. YourDOST is a product I've used myself, so I'd be building for a user I understand.
**Status:** 🔶 (said "it's getting all-functional", which sounds like a complaint)

### How do you handle pressure? [2026-10-29]
**A:** STAR story. E.g. Redwood migration wiped a client's 5+ years of historical reports: I set priorities,
wrote the requirements, and delivered a SQL-based replacement with zero data loss.
I plan ahead, and when pressure comes anyway, I break it into the next concrete step.
**Status:** 🔶 (said "I avoid pressure, get a little anxious" right after hearing the workload is heavy)

### Do you know our app/website? [2026-10-29]
**A:** Yes, I used it at IIT Guwahati during a hard transition. Next round: add what worked,
what didn't, and one thing I'd change as PM.
**Status:** 🔶 (product opinions needed)

### Are you better with numbers or creative work? [2026-10-29]
**A:** Both, with one example each: numbers = fraud threshold tuning (false declines −98.6%);
creative = repositioning a stalled AI product into native OTBI/Power BI reporting.
**Status:** 🔶

### How were you academically on campus? [2026-10-29]
**A:** Top 50% of ~200. Lead with what else I built: 4i Labs submarine team, Inter IIT table tennis
(1–2 h/day of coaching alongside classes).
**Status:** ✅

## Real interview: Prowess (Data Analyst, consulting-style), 2026-10-27

### How many rows does a LEFT / INNER / RIGHT join return? (A has 10 rows, B has 5) [2026-10-27]
**A:** LEFT JOIN keeps every row of A, fills B's columns where the key matches, else NULL.
Row count is at least 10, and more if one A key matches several B rows (max 10 × 5 = 50).
INNER keeps only matching pairs: 0 to 50 rows. RIGHT is the mirror of LEFT: at least 5.
FULL OUTER keeps everything from both (MySQL has no FULL JOIN: use LEFT UNION RIGHT).
Payments example: transactions LEFT JOIN merchants, so transactions with an unknown merchant still appear.
**Status:** 🔶 (said "10 rows" in the interview; missed duplicate keys)

### VLOOKUP syntax [2026-10-27]
**A:** =VLOOKUP(lookup_value, table_array, col_index_num, FALSE). Use FALSE for an exact match.
Limits: can't look left, defaults to an approximate match, breaks when columns are inserted.
INDEX/MATCH or XLOOKUP fixes all three.
**Status:** ✅

### Have you used pivot tables? [2026-10-27]
**A:** (to learn) A pivot table is a drag-and-drop GROUP BY: Rows = group key,
Values = SUM/COUNT, Filters = WHERE.
**Status:** 🔶 (answered "no", so practice Excel 2.3)

### Python: how hands-on are you? [2026-10-27]
**A:** I used pandas in a data migration: I read the client Excel files, mapped their columns
to Oracle Spreadsheet Loader's columns, and matched records automatically
(10,000+ records, 95% accuracy, then 100% in the final load).
Give the result, not just the library name.
**Status:** 🔶

### Power BI: dashboard or report? [2026-10-27]
**A:** A report is multi-page and interactive, built in Desktop on one dataset.
A dashboard is a single page in Power BI Service made of tiles pinned from one or more reports.
My HR analytics work (7 pages) is a report.
**Status:** 🔶

### Why are you looking to change? [2026-10-27]
**A:** (better version) At PCL I've worked across a wide range of problems, and the work I enjoyed most
was the data work: the SQL reporting rebuild, the migration pipeline, the Power BI rollout.
I want to go deep in analytics full-time, in a team where data drives the decisions.
**Status:** 🔶 (said "random work", which sounds negative)

## Real interview: Shine.com, Oct 16

### What's your favourite product, and what feature would you change? [2026-10-16]
**What I said:** Had no prepared answer; pivoted to Shine.com and discussed
its strengths and gaps.

**A (what I'd say now):**
- **Product:** LinkedIn. I use it daily for jobs and learning.
- **Pain point:** Applying feels like a black hole. After Easy Apply, I
  usually get no signal whether anyone saw my application.
- **Change:** An application status tracker (Submitted -> Viewed by
  recruiter -> Shortlisted / Closed), with an auto "position closed" update.
- **Why it matters:** Candidates who get feedback come back; silence makes
  them apply less carefully and churn.
- **How I'd measure it (analyst angle):** A/B test. Primary: 30-day
  applicant return rate. Secondary: applications per active user,
  recruiter response rate. Guardrail: recruiter workload / time-to-respond.
- **Tie back:** The same idea would work on a job portal like Shine.

**Status:** 🔶 (prepared, not yet said aloud)

## Real interview: [Shine.com], Oct 19

### How can we increase candidate engagement on the platform? [2026-10-19]
**A (what I'd say now):**
1. **Clarify "engagement":** weekly active candidates? applications? return
   visits? Pick one north-star metric (e.g. weekly active applicants) first.
2. **Segment users:** freshers vs experienced; active job seekers vs
   passive (employed, just browsing). They need different things.
3. **Find the drop-off in the funnel:** sign-up -> profile complete ->
   search -> apply -> recruiter response -> return visit. Fix the
   biggest leak first, not every stage.
4. **Ideas per stage:**
   - Profile: completion nudges ("complete profiles get X% more views").
   - Search/alerts: more relevant job alerts (fewer, better matches).
   - After applying: status updates (the "black hole" problem).
   - Passive users: salary insights, skill tests, career content.
5. **Measure:** A/B test each idea. Guardrails: notification opt-out
   rate, uninstalls (too many alerts kill engagement).
6. **SQL angle:** weekly cohort retention: group users by sign-up week,
   count how many are active in week 1, 2, 3... That shows whether a
   change actually brings people back.

**Status:** 🔶

### Guesstimate: launching an Uber-like ride service in Mumbai (no other cab/ride service exists). How many rides booked by customers per day? [2026-10-27]
**What I said:** (fill in from memory, or "Don't remember")

**A (what I'd say now):** (DRILL SUN DEC 13 BEFORE READING THIS)
1. **Clarify:** Steady state or launch year? Cars only? Mumbai city or the whole MMR?
   "No other cab" means no app cabs, but do local trains, buses, autos and black-yellow
   taxis still exist? (Assume yes. They're the competition.)
2. **Approach:** demand side, because there's no existing supply to count from.
3. **Numbers (all ASSUMPTIONS, said out loud):**
   - Mumbai city population ≈ 1.3 crore
   - Age 15–65 ≈ 70% → ~90 lakh
   - Can afford a ₹200–300 ride ≈ 40% → ~36 lakh
   - Trips per person per day ≈ 2 → ~72 lakh trips
   - Share by app cab at steady state ≈ 10% (local trains and buses dominate Mumbai)
     → **~7 lakh rides/day**
   - Launch year: ~25% of steady state → **~1.5–2 lakh rides/day**
4. **Sanity check (supply side):** a car does ~12 rides/day → 7 lakh ÷ 12 ≈ 60k cars.
   That's plausible for a city Mumbai's size.
5. **What moves the number most:** the mode-share assumption (10%). I'd test it with
   a survey or by comparing with a similar city where ride-hailing exists.

**Status:** 🔶 (prepared, not yet said aloud)

## Real interview: ClearTax, [date]

### How would you control traffic in a city like Bengaluru? [date]
**What I said:** (fill in from memory, or "Don't remember")

**A (what I'd say now):** (DRILL SUN DEC 13 BEFORE READING THIS)
1. **Clarify the goal + metric:** reduce peak-hour travel time? Measure = average
   peak travel time on the top 10 corridors (e.g. ORR, Silk Board), from Google Maps data.
2. **Structure: traffic = too many vehicles × not enough capacity × poor flow:**
   - **Fewer vehicles (demand):** staggered office hours / WFH days for ORR tech
     parks; congestion pricing in CBD/ORR; higher parking charges.
   - **Shift to shared transport:** metro expansion + last-mile (feeder buses, bike
     taxis); more frequent BMTC buses; dedicated bus lanes on ORR; company shuttles.
   - **Better flow (efficiency):** adaptive traffic signals; redesigning the worst
     junctions; quick towing of breakdowns; fixing potholes and waterlogging;
     enforcement of wrong-side driving and illegal parking.
3. **Prioritise by impact × cost × time:**
   - Quick wins (weeks): signals, enforcement, staggered hours with big employers
   - Medium (months): bus lanes, feeder buses
   - Long (years): metro lines
4. **Measure:** pilot on one corridor and compare with a similar corridor without the
   change (DiD). Track peak travel time + bus/metro ridership.
5. **Risk:** induced demand. New road capacity fills up again, so prefer demand
   and shared-transport fixes over just widening roads.

**Status:** 🔶 (prepared, not yet said aloud)

### Amazon removed "Add to Cart"; only "Buy Now" remains. Sales went up 5% the next week. How do you find out what actually caused the increase? [date]
**What I said:** (fill in from memory, or "Don't remember")

**A (what I'd say now):** (FRI DEC 11 TIMED CASE FIRST, BEFORE READING THIS)
1. **Clarify:** Sales = revenue or orders? Which week vs which? App, web, or both?
   All categories? Rolled out to everyone at once, or as an A/B test with a holdout?
   Anything else that week (sale event, festival, marketing, price changes)?
   Any tracking/data change?
2. **Tree:** sales = visitors × conversion rate × average order value (AOV).
   Expectation: Buy Now makes buying faster, so conversion should go UP, but people
   buy single items instead of baskets, so AOV may go DOWN. Check which one moved.
3. **Auto-checks:** same days of the week? Same week last year (festival / sale
   timing)? Category mix? Size every other change that happened that week.
4. **Hypotheses → cut:**
   - Button change → if there's an A/B holdout, compare test vs control (gap = effect).
   - No holdout → DiD: compare with a group that didn't get the change (e.g. web if
     only the app changed, or a similar market), or with last year's same-week growth.
   - Seasonality/sale → compare with last year + check whether all groups rose equally.
5. **Step 6:**
   - **Conclusion:** before/after alone can't prove the button caused +5%.
   - **Action:** run a proper A/B test with a holdout for 2–4 weeks.
   - **Measure:** primary = net revenue per visitor (after returns/cancellations);
     secondary = conversion, AOV, items per order; guardrails = return rate,
     cancellations, repeat purchase rate.
   - **Risk:** a novelty effect (week 1 isn't the long run); losing multi-item
     shoppers (e.g. grocery); impulse buys → more returns.

**Status:** 🔶 (prepared, not yet said aloud)
