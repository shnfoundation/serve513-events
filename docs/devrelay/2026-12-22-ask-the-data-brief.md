---
status: done
created: 2026-12-22
---

# Implementation brief: Ask the data

**Goal:** Let someone ask a plain-language question in Serve513 Events and get an answer, with the visuals updating to match, so they don't have to read every chart.

**Scope**
- A question box with example questions, Ask and Stop.
- A short answer from the service day totals the app has loaded.
- When useful, focus the dashboard on the day asked about.
- When useful, draw a "Your chart" comparing one measure, item or service across days, with Clear.
- Update the repo copy and readme.

**Constraints**
- Totals only. Nothing about individual guests; say so when asked.
- Chart numbers are computed by the page from connector data, never taken from the answer.
- Uses the viewer's own Claude usage, on their click only. No memory between questions.
- No change to what the existing charts show.

**Gaps found in review, and how they're filled**
- Before data loads: Ask is disabled.
- Claude unavailable or not allowed: the box is hidden; the rest works.
- Rate limit or other failure: a plain message, no automatic retry.
- Unknown day, item or measure in a reply: ignored, answer still shown.
- Refresh: old answer and chart are cleared.
- Long questions: capped at 300 characters.

**Acceptance criteria**
- [x] A question returns an answer as plain text.
- [x] A chart request draws values matching the loaded data.
- [x] A day named in the reply focuses the dashboard.
- [x] Unknown names draw no chart and cause no error.
- [x] With Claude unavailable, the box is hidden and charts still work.

**Delivery:** Updated app, commit in shnfoundation/serve513-events, test evidence. Checks were run with stand-in data and a stand-in for Claude, not live.

**Approval:** Given by Shawn in advance ("go from start to finish").
