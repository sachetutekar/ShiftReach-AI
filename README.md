<div align="center">
  <img src="logo.svg" width="64" height="64" alt="ShiftReach AI route icon">
  <h1>ShiftReach AI</h1>
  <p><strong>Can someone get to work on time and still get home after clocking out?</strong></p>
  <p>Public transit analysis for employees, workforce planners and site selection teams</p>
  <p><b>v1.4.3</b> &nbsp;·&nbsp; Python 3.12 &nbsp;·&nbsp; All U.S 50 states</p>
  <p>
    <a href="https://shiftreach-ai.onrender.com">Live Website</a> &nbsp;·&nbsp;
    <a href="INTERVIEW.md">Demo walkthrough</a> &nbsp;·&nbsp;
    <a href="METHODS.md">Methods</a> &nbsp;·&nbsp;
    <a href="SOURCES.md">Data sources</a>
  </p>
    <p>
    <a href="https://shiftreach-ai.onrender.com/?demo=bus"><strong>Detroit bus demo</strong></a> &nbsp;·&nbsp;
    <a href="https://shiftreach-ai.onrender.com/?demo=train"><strong>Delaware train demo</strong></a>
  </p>
</div>

> **Public project showcase.** This repository contains the original project documentation, technical report, data and visual evidence. The application source, tests and deployment configuration are maintained separately in a private repository. Historical implementation and development descriptions below provide technical context; they are not runnable from this public repository.

[**Live application**](https://shiftreach-ai.onrender.com/) · [**Technical documentation**](Technical-Documentation.pdf) · [**Public datasets**](DATASETS.md) · [**Dashboard preview**](Dashboard.png)



## Detroit · How a 15-minute shift change gets Alex home an hour earlier

Alex takes Detroit’s **DDOT Route 46** to Seaway Marketplace at 18330 W Chicago St. The 9 AM–5 PM shift looks fine on a commute planner. Both directions work every weekday. The catch is the **4:55 PM** bus home. By the time Alex clocks out, it has already left.

| Detroit · January 4–8, 2027 | Original | 15 minutes earlier |
| --- | ---: | ---: |
| Eight-hour shift | 9:00 AM–5:00 PM | 8:45 AM–4:45 PM |
| Board at Southfield & 7 Mile | 7:56 AM | 7:56 AM |
| Arrive at work after walking | 8:15 AM | 8:15 AM |
| Board at Chicago & Fitzpatrick | 5:55 PM | **4:55 PM** |
| Clock-out to boarding, including walk | 55 min | **10 min** |
| Arrive home | 6:13 PM | **5:13 PM** |
| Complete round trips | 5 of 5 | 5 of 5 |

Both schedules have a 100% match rate. The earlier shift saves 45 minutes between clock-out and boarding. Together with the 15-minute shift change, that gives Alex **five hours back over the workweek**. The morning departure stays the same.

> The worksite comes from the USDA retailer dataset. The employee, home pin and shifts are fictional. The times are scheduled DDOT trips and estimated walks, displayed to the minute. They do not represent actual arrivals or the store’s staffing schedule.

## Delaware · A 15-minute change catches a train 66 minutes earlier

Alex takes the SEPTA Wilmington/Newark Line from Newark, Delaware, to a sample shift at Riverfront Produce Inc, 3 S Orange St, Wilmington. The 6:23 PM train leaves seven minutes before the original shift ends. The earlier shift leaves eight minutes to reach it, including an estimated five-minute walk. The earlier train also spends two fewer minutes on the rails.

| Newark ↔ Wilmington · January 4–8, 2027 | Original | 15 minutes earlier |
| --- | ---: | ---: |
| Eight-hour shift | 10:30 AM–6:30 PM | 10:15 AM–6:15 PM |
| Board at Newark DE | 9:12 AM | 9:12 AM |
| Arrive at work after walking | 9:32 AM | 9:32 AM |
| Board at Wilmington | 7:29 PM | **6:23 PM** |
| Clock-out to boarding, including walk | 59 min | **8 min** |
| Arrive at Newark DE | 7:46 PM | 6:38 PM |
| Arrive home | 7:47 PM | **6:39 PM** |
| Complete round trips | 5 of 5 | 5 of 5 |

That is **68 minutes earlier per day**, or **5 hours 40 minutes** over the week. The home pin and shifts are fictional. SEPTA times come from the bundled GTFS schedule, with walks estimated by the engine. The editable $2.50 one-way assumption is unverified. Check the actual fare and platform access with SEPTA.

## Explore the five tabs

| Tab | Decision | What to try |
| --- | --- | --- |
| **Simulator** | Can I sustain this commute? | Set home, workplace, shift hours and workdays. Replay a missed connection, inspect fares and test a different shift. |
| **Workforce** | Which schedule works for more people? | Set team size and operating constraints. Compare fixed-duration shifts, estimated travel costs and transfer risks. |
| **Location Intelligence** | Which site can more residents reach? | Edit three candidate sites, compare their map bubbles and test 15-, 30-, 45- or 60-minute inbound limits. |
| **AI Advisor** | Which change helps both the worker and the team? | Compare the active commute, shifts and sites using the same routing and optimization functions. |
| **Data Sources** | What supports this result? | Filter the directory by state, inspect service dates and open the underlying fare or feed reference. |

**Set the hours once in Simulator.** Workforce and Location Intelligence show the active shift in their subtitles. Bundled examples open with precomputed results. For a new scenario, choose **Optimize shifts** or **Compare sites** to start a calculation. You can switch tabs while it runs. The current page reuses matching results, including when only the employee’s home or pay changes. Select a comparison row to make that schedule the new baseline. The interactive maps remain in Simulator and Location Intelligence.

### Two ways to test a business decision

**Keep the workplace and change the shift.** Choose **Simulator → Reset → Workforce**. For the Boston example, moving the shift from 4:15 PM–12:45 AM to 3:45 PM–12:15 AM raises estimated access from **61.3% to 96.1%**. That represents about 31 to 48 people on a hypothetical 50-person team. The estimate uses 15 residential job cells across six sampled dates.

**Keep the shift and compare workplaces.** Choose **Location Intelligence → Demo example → Bus → Compare sites**. For Monday, January 4, Site A leads at 9 AM–5 PM with 99.1% modeled access. Site B leads at 4 PM–midnight with 33.0%. Select a bubble to see which sampled neighborhoods match, then test the site in Workforce.

These analyses answer different questions. Workforce weights residential areas by primary jobs. Location Intelligence weights a shared sample of Census tracts by population. To compare relocations while keeping the original workforce fixed, ask the Advisor to **“Optimize the site and shift together for my team.”**

## How the analysis works

```mermaid
flowchart TD
  A["Published schedules or observed Boston trips"] --> B["Time-dependent transit graph"]
  C["Pins, workdays and travel limits"] --> B
  B --> D["Check arrival and return for each shift"]
  D --> E["Employee replay and delay tests"]
  D --> F["Workforce shift optimization"]
  D --> G["Site comparison"]
  H["Census residential job counts"] --> F
  I["Census tract populations"] --> G
  E --> J["Advisor recommendations"]
  F --> J
  G --> J
```

- **Routing** checks direct rides and one transfer within a single network. It accounts for walking, arrival buffers, calendar exceptions and after-midnight service.
- **Shift optimization** compares equal-duration schedules. Simulator looks for the smallest change that gains at least five percentage points. Workforce can maximize access, minimize the change or balance access, travel time and cost.
- **Delay testing** runs 2,000 seeded Monte Carlo trials. The delay assumptions are hypothetical. Eligible Boston historical runs also include a weekday forecast and a Brier score.
- **Advisor** uses a local rule-based parser to call the analysis tools. It can compare employee and team outcomes, test specific changes and rank sites. An optional local model can explain the calculated results. Review the displayed assumptions, especially for complex questions.

See [Methods and validation](METHODS.md) for the sampling rules, objective functions, time limits and risk thresholds.

## Data coverage

The transit snapshot was collected through **December 27, 2026**. Agency coverage varies by geography and date. Select **Analysis dates → Next week** to examine published future service. The public demo uses bundled dates. Run `python3 app.py` locally to refresh a supported agency timetable.

| Layer | Bundled coverage |
| --- | --- |
| Transit | 131 GTFS schedule datasets across all 50 states and Washington, D.C., plus one Boston historical dataset |
| Published extensions | 130 schedules extending past the snapshot, with some service through March 31, 2027 |
| Historical operations | MBTA LAMP subway events from October 1 through December 26, 2026 |
| Fare examples | 127 of 132 datasets, with an editable assumption for the remaining five |
| Workplace search | 246,260 USDA SNAP retailer records, plus custom pins |
| Local place search | 208,782 additional entries covering campuses, ZIP areas, localities and named places |
| Workforce | Census LEHD LODES residential primary jobs, generally 2024 and Michigan 2021 |
| Site selection | 83,848 populated 2020 Census tract centers |

[Network coverage](coverage.csv) · [Future service windows](future-coverage.csv) · [Source links and rebuild instructions](SOURCES.md)

### Reading results responsibly

- A **0% match** means no tested round trip met the selected constraints. Other transit providers, routes with more transfers or missing observations could change that result.
- The model approximates walking distance. It does not verify sidewalks, wheelchair access or station entrances. Confirm critical trips with the operator.
- Employer headcounts and savings are projections from a residential sample and the selected costs. Map bubbles represent comparative scores. They do not trace exact travel boundaries.
- Online suggestions may send partial queries to Photon and street addresses to the U.S. Census Geocoder. Online maps share the viewed area with tile providers. The hosted app sends analysis inputs to the server. Use sample data there. For sensitive locations, run locally, turn off online suggestions and use the offline map.
- Check publisher terms in the coverage directory before redistributing bundled transit data.

## Developer guide

Run `python3 app.py` for the desktop version. The Render service runs the public Waitress server through the same entry point with dependencies from `requirements.txt`. Readiness is available at [`/healthz`](https://shiftreach-ai.onrender.com/healthz).

Run `python3 -m scripts.build_previews` after changing the example inputs, data or routing logic. The script calculates the demo results from the bundled networks. The browser reuses them only for matching analysis inputs. A fresh page clears custom results.

| Component | Responsibility |
| --- | --- |
| `app.py` | Local HTTP server, browser assets and analysis endpoints |
| `engine.py` | Transit graph, journey search, replay, delay simulation and forecasting |
| `intelligence.py` | Shift objectives, risk and impact estimates, and site comparison |
| `planning.py` | Schedule extensions, feed refresh and online location lookup |
| `advisor.py` | Optional local model explanations |
| `web/` | Responsive interface, dark mode, Leaflet maps, autocomplete and Advisor tools |
| `scripts/` · `tests/` | Dataset preparation, coverage checks and regression tests |

### Run the tests

```bash
python3 -m unittest discover -s tests -v
```

The suite checks transfer boundaries, overnight travel, calendar coverage, fare defaults, optimizer constraints and the packaged demo results.

### Optional integrations

The built-in optimizer evaluates every allowed shift. To run the same discrete decision with **Google OR-Tools CP-SAT**, install the optional dependencies in your project environment and restart.

```bash
python3 -m pip install -r requirements-optional.txt
```

For **Ollama** explanations, start Ollama locally and choose a locally installed model from `ollama list`. On macOS or Linux, replace the example model name below with yours.

```bash
SHIFTREACH_MODEL=gemma3:1b python3 app.py
```

The optional integration sends the question and calculated summary to the local Ollama service on port 11434. The built-in Advisor works without it.

---

**Made by Sachet Sandeep Utekar** · © 2027 Sachet Sandeep Utekar


### Source access

The original implementation is maintained privately by Sachet Sandeep Utekar. The public documentation, data, architecture and live demo are available for evaluation. Original application source is not licensed for redistribution by this showcase. Third-party data and other material remain governed by their own applicable licenses.
