---
name: find-companies-hiring
description: Finds US companies that are hiring for a role or in a state, and turns them into a short list worth calling. Use when someone asks who is hiring, which companies have open jobs for a role, whose jobs have been open a long time, or for companies a staffing or recruiting firm could call about its candidates.
---

# Find companies hiring

Use the `search_hiring` tool from the whos-hiring server. The list covers IT, engineering, trades, light industrial, accounting and healthcare jobs in the US, and is updated daily.

## Search

1. Search the shortest form of the role: "controls engineer", not "senior controls engineer with PLC experience". Every word must match the job title or the company name.
2. Set `state` only when they named one. The list has states, not cities or distances, so for a city search its state and read the place on each job.
3. Leave `field` out unless they want a whole field. The same role can sit in two fields.
4. With few results, try another common title for the role ("PLC programmer", "automation engineer") and say which titles you searched.

## Pick who to call

When the person sells staffing, rank what comes back:

- Open 30+ days is the best sign: the company has not filled it alone. Use `open_days: 30` with `order: longest_open`.
- Several openings for the same role comes next.
- Many jobs posted this week means a new push. Use `order: newest`.

Leave out staffing firms and job boards that slipped in, and say you did. Skip intern and co-op jobs unless asked for.

## Answer

Give a table of up to 10 companies: company, role, place, days open, and a link to the job post. Say in one line why the first is first. Give the date the list was updated.

Only report what the tool returned. It has no phone numbers, emails, pay or hiring managers, so never guess them. The company's page, linked in each result, has Find in Dreach for reaching the hiring manager.

## If the tool is missing

Ask the person to add `https://hiring.dreach.ai/mcp` as a connector; it needs no sign-in. Until then, any page can be read on the web: `https://hiring.dreach.ai/engineering/texas?q=controls+engineer`. The fields are `it`, `engineering`, `trades`, `light-industrial`, `accounting` and `healthcare`.
