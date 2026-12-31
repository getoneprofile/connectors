---
name: find-leads
description: Find people or companies who match a description, or the right buyers at companies the user already has, and save them to a Oneprofile table. Use when the user asks to find leads, prospects, accounts or contacts, who to talk to at a list of accounts, build a prospect or target list, search by job title, seniority, department, industry, company size, location, technology or funding, or find companies similar to ones they already sell to.
---

# Find leads

Turn a description of who the user sells to into a counted search, then into a table they own. Counting matches is free and landing rows costs credits, so shape the search first and spend once.

## The tools

Every tool named here is on the Oneprofile connector's list under its own name. Send each argument as its JSON type: `true`, never `"true"`. A job with no tool here is done in Oneprofile: say so, with the link an answer gave.

Each search is two tools: one that counts and samples for free, and one that saves what it found to a new table.

## 1. Read the workspace first

Call `get_business_context` and `list_reference_documents`. Use what they say about the product, the market and the ideal customer to fill gaps in the request instead of asking.

Ask one question only when the request could mean two different searches and the context does not settle it, such as Apple the employer against Apple as a keyword.

When the user wants advice on who to target rather than a specific search, call `search_playbooks` and then `read_playbook` on what fits (for example `oneprofile-lead-finders`) before you answer.

## 2. Pick the search

| The user wants | Count for free | Save to a table |
| --- | --- | --- |
| People by title, seniority, department, place, employer or past roles | `find_people` | `create_table_from_find_people` |
| Companies by industry, headcount, location, technology, funding or a new executive | `find_companies` | `create_table_from_find_companies` |
| Companies like up to ten domains they name | `find_similar_companies` | `create_table_from_similar_companies` |
| The right people at companies they already have | `preview_buyers` | `find_buyers` |

To see every filter a search accepts, call `list_search_filters` with that search. Other searches (open roles, local businesses, buying signals, social posts) are on the Find leads page in Oneprofile: tell the user they run there.

## 3. Count for free

Call the search. It answers with the number of matches and a sample of up to five rows. The sample is a preview, not the result.

- Tell the user the count and what the sample looks like (titles, companies, places).
- If the count is far too large or too small, say which filter you would tighten or loosen, then count again. Counting again is still free.
- If nothing matches, say so and offer to widen a filter. Never create a table to stand in for a search that found nobody.

Similar companies cost 5 credits a row and have no sample.

**People by funding round** ("heads of sales at Series B companies"): `find_people` has no round filter. Offer the user the two ways and let them pick:

- Now, for free: `find_people` with a headcount range and the `company_funding_amount` or `company_funded_after` filter, which comes close to a stage. Say it is an approximation.
- Exact: `find_companies` by round, save those companies to a table for the price quoted, then `find_people` with the `company_table` filter on it.

Never check companies' rounds one by one on the web, and never name a round from memory.

### Only the best fits

When the user asks for the best fits, a ranked list or "20 good fits among these", `rank_leads` scores the search's people or companies against the business context (Strong, Possible or Poor, with why) until it has found the number of Strong fits asked for. Pass the search and filters the free count printed. It charges per person scored, and `dry_run` quotes it first: give that price and wait for a go-ahead. It runs in the background: follow it with `get_ranking_run`, then `bring_ranked_to_table` saves the Strong fits to a table (`bring_when_done` on `rank_leads` does that when it ends).

### Buyers at companies they already have

When the user has accounts and asks who to contact there ("find the buyers at these companies", "who should I talk to at Acme"):

1. `preview_buyers` with `companies` (or `companies_table_id` for a table) and `who` in the user's own words, best first. It starts a search and looks at one company, for free, up to 20 companies a day.
2. `get_buyer_search` with the `search_id` and `wait_seconds` shows who fits there, each Strong or Possible, with the reason and the proof. Show it, and change `who` with `preview_buyers` and the same `search_id` until the user is happy.
3. `find_buyers` with `dry_run: true` gives the price for every company. It charges for each company it adds people from and for each person added; looking is not charged. Give that price and wait for a go-ahead.
4. `find_buyers` adds them to a table in the background. Follow it with `get_buyer_search` and its `run_id`.

This path has its own price and saves its own table, so skip sections 4 and 5 below.

## 4. Choose what to fill in

Call `list_enrichment_options` for the search. It gives the price per row of each detail Oneprofile can fill in, whether it is available, and whether the table would already cover it.

- Never propose an option marked not available or already covered.
- If the user named what they want, use exactly that.
- If they named nothing, choose yourself without asking: `find_email` when the list is for outreach, otherwise the cheapest option that fits the goal.

## 5. Quote, then land the table

Before you spend, tell the user in a few lines:

- how many rows you will add (`row_limit`)
- what will be filled in
- the most it can cost: the rows times the per-row price. Call `get_pricing` if you need a price you don't have, and `get_credit_balance` when the total is large

Wait for a go-ahead unless the user already told you to go ahead and spend.

Then call the saving tool beside that search with exactly the same filters, plus `table_name`, `row_limit` and `enrichments`. Using the same filters keeps the rows in line with the count the user approved.

- People already in one of the workspace's tables are skipped. Set `include_known_people` only when the user asks for them.

## 6. Report

The answer to a saving call starts with its price line and ends with an "Open in Oneprofile" link. Pass both on. Then say:

- the table's name, as a link
- how many rows are being added, and how many people were skipped because they were already in the workspace
- what is filling in, and that it runs in the background

Do not report enrichment values from the saving call. Rows and details keep arriving after it returns. To check on them, read the table later with `read_table_rows`.

A people table has no company size or revenue column, even when those were filters. Say so when they were, and offer to add company details with the `enrich-a-table` skill.

### Example

> Found 1,240 heads of RevOps at UK fintech companies with 50 to 500 employees. The sample has Heads of Revenue Operations at Northwind Pay, Ledgerly and Fernbank.
>
> To save the first 100 with work emails: up to [100 × the per-row price from `list_enrichment_options`] credits, charged only for the emails found. Shall I go ahead?

After the user agrees:

> Price: [the price line the tool returned].
>
> Created **UK fintech RevOps** with 100 people (12 skipped, already in your tables). Work emails are filling in now. Open it in Oneprofile with the link the answer gives.
>
> Next I can score each company against your ideal customer, or build a sequence to them.

## Next steps

- Research, scoring or more details on the new rows: the `enrich-a-table` skill
- Outreach to the list: the `launch-a-sequence` skill
