# A two-minute ShiftReach AI interview walkthrough

The employee, roster, store shifts, wages and backup costs are hypothetical.

## 1. Simulator · How much of the day does a job take?

Open **Simulator → Demo example → Bus → Run simulation**. Alex lives near Southfield & 7 Mile and works an illustrative eight-hour shift at Seaway Marketplace in Detroit. On January 4–8, 2027, DDOT Route 46 works in both directions on every shift.

Select **To work**, then **To home**. Alex boards the same 7:56 AM bus every morning. After a 5 PM finish, the next bus is at 5:55 PM. Alex gets home at 6:13 PM.

> A round-trip score of 100% hides an hour of opportunity. Can the manager change the schedule without cutting paid hours?

Select **Try this shift**. The return map stays selected. The 8:45 AM–4:45 PM shift leaves enough time to walk to Chicago & Fitzpatrick and catch the 4:55 PM bus. Alex gets home at 5:13 PM. That saves an hour a day, including 45 minutes less between clock-out and boarding.

### Train alternative · Delaware

[Open the train example](https://shiftreach-ai.onrender.com/?demo=train) or choose **Simulator → Demo example → Train → Run simulation**. Alex rides from Newark DE to Wilmington on the 9:12 AM train. A 6:30 PM finish misses the 6:23 PM train, so Alex boards at 7:29 PM and reaches home at 7:47 PM. Select **To home → Try this shift**. The shift now ends at 6:15 PM. Alex catches the 6:23 PM train and reaches home at 6:39 PM. Both schedules work all five days, but the earlier one saves 68 minutes each day. Return to the [Detroit bus example](https://shiftreach-ai.onrender.com/?demo=bus) for the employer comparison.

## 2. Workforce · Would the same change work for everyone?

From the original Detroit shift choose **Workforce**. Or use **Workforce → Demo example → Bus → Optimize shifts**.

> Alex benefits from a 15-minute move. For the modeled team, moving 30 minutes earlier maximizes access. The share rises from 49.3% to 64.3%, or roughly 25 to 32 people on a hypothetical team of 50.

Scroll to **Risk analytics**. Some connections are tight. Check whether an earlier start is operationally possible before recommending a change. For a custom location, run the optimizer once. Opening the same result again reuses the calculation.

## 3. Location Intelligence · Would you choose the same site for a night shift?

Select **Location Intelligence → Demo example → Bus → Compare sites**. With the original 9 AM–5 PM shift on January 4, Site A leads at 99.1%. At 4 PM–midnight its share drops to zero and Site B leads at 33.0%. Select different bubbles to inspect the same population sample.

> The best site for daytime recruitment may be a poor fit for evening operations. This comparison uses sampled tract populations. The workforce calculation uses residential primary-job counts.

## 4. AI Advisor · Can one change serve both goals?

Choose **Simulator → Reset**, then **AI Advisor**. Pick the suggestion comparing the commute, team and three sites. This example uses observed Boston subway events for Oct 1–Dec 26, 2026. The employee baseline is 46/62. A 15-minute move reaches 61/62. The shared recommendation of **3:45 PM–12:15 AM** also reaches 61/62 for Alex and improves modeled workforce access from 61.3% to 96.1% across six sampled dates and 15 cells. The projection is roughly 31 to 48 of 50 employees.

Choose **Optimize the site and shift together for my team**. The original residential origins remain fixed. The best modeled reach for A, B and C is 96.1%, 91.7% and 57.0%, respectively. Explain that selecting a site for current employees is different from recruiting from neighborhoods around prospective locations.

## 5. Data Sources · Can we trust the numbers?

Open the network directory and show the distinction between Boston observations and other published schedules. DDOT January results are scheduled possibilities. No employer attendance data, live vehicle tracking or verified business savings are implied. The search allows at most one transfer on one network. A no-match result can also reflect incomplete service coverage.
