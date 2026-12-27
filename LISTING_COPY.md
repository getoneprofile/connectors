# Oneprofile listing copy

The one source for every listing in this repo: Claude (`claude/`), ChatGPT (`chatgpt/`), Microsoft 365 Copilot (`microsoft/`) and the MCP Registry (`registry/`). Change the wording here first, then copy it into each package and raise every package's version together.

## Name

Oneprofile. Always one word, lower-case "p".

## Where the wording comes from

The main hook is locked in oneprofile's `marketing/config/positioning.md` (CEO, 2026-11-30): the category line every listing carries is "Find buyers and reach them warm, with AI research", the one-liner is "Oneprofile finds 100 people who fit your business and researches each with AI. Then it sends warm outreach that converts 2 to 4x better than cold.", and the ChatGPT store subtitle is "Find and reach 100 buyers". Say "100" plainly, never "up to 100" or "as many as your credits cover". Store metadata says no price and no "free".

## Tagline (25 characters, fits ChatGPT's 30)

Find and reach 100 buyers

Used as the ChatGPT short description (shown as the subtitle). It is positioning.md's ChatGPT store subtitle.

## Short description (80 characters, fits the Registry's 100)

Find buyers and reach them warm, with AI research, in your Oneprofile workspace.

Used for the ChatGPT `description` field and the Registry. Claude's `description` takes it too (1.2.3), and the Claude README opens with positioning.md's Claude line ("Ask Claude to find 100 people who fit your business. Oneprofile researches each one and writes them warm emails."). Claude's skills leave out web addresses, email addresses, non-plain links and the word "download", which its directory policy refuses (the Claude words in `shared/build.py`).

## Short description for Microsoft (64 characters, fits the manifest's 80)

Find buyers and reach them warm, with AI research, in Oneprofile

## Long description

Replace `[App]` with Claude, ChatGPT or Copilot, and `[package]` with plugin or connector.

> Oneprofile finds 100 people who fit your business and researches each with AI. Then it sends warm outreach that converts 2 to 4x better than cold. This [package] lets [App] do that from a conversation, along with the rest of the work in your Oneprofile workspace: lists of companies and people, filled in with researched facts, and email and LinkedIn outreach to the ones worth writing to.
>
> What you can ask for:
> - Set up your first sequence from your company website: Oneprofile suggests who to reach, finds 100 people who fit, researches each one with AI and writes three approaches to choose from, then starts sending from your Google or Outlook mailbox when you say so.
> - Find people or companies by title, seniority, industry, size, location, technology or funding, or find companies that look like your best customers. Most searches are counted for free before anything is saved.
> - Bring the accounts you already have, say who you sell to, and get the best people to contact at each one, with the reason and the proof.
> - Save the matches to a table, or bring in a pasted list, a file or records from a connected CRM such as HubSpot, Salesforce, Pipedrive or Attio, and send results back to your CRM or out as CSV.
> - Fill in work emails, phone numbers and company details, or research each row with AI: fit against your ideal customer, company and person research, and personalized openers.
> - Build an email and LinkedIn sequence for a table, preview the messages it will send, and clear what blocks its launch. By default, each message the AI writes waits for your approval.
> - Work through replies: summarize what came in, label conversations, and draft answers.
> - Report how your outreach is doing, including replies, positive replies, bounces and credits left.
>
> How it works: [App] acts as you, in the one Oneprofile workspace you pick when you sign in, with the everyday tools of the AI Assistant inside Oneprofile. Each tool does one job and says whether it only looks things up, changes your workspace, or can send to people or remove something, so you can approve each one on its own. Actions that spend your workspace's Oneprofile credits say the price they ran at, and Oneprofile asks [App] to tell you the price and wait for your go-ahead before spending.
>
> Requirements: You need a Oneprofile account. A read-only connection can look things up; making changes spends your workspace's credits, and every new workspace starts with the free plan's 200 a month. Email sends from a connected Google Workspace or Microsoft 365 (Outlook) mailbox, and LinkedIn steps run in your browser through the Oneprofile extension.

ChatGPT variant: OpenAI's metadata check asks listings to leave out pricing and plan offers, and its listing carries no performance figure, so the first sentence ends "Then it sends warm outreach." In the ChatGPT copy, the search bullet (the second) ends "Most searches are counted before anything is saved.", the reporting bullet ends "including replies, positive replies and bounces.", the credits sentence at the end of "How it works" is left out, capability 8 reads "Report on outreach results", and the requirements paragraph reads:

> Requirements: You need a Oneprofile account. When you connect, choose read only to let ChatGPT look things up without changing anything, or read and write. Email sends from a connected Google Workspace or Microsoft 365 (Outlook) mailbox, and LinkedIn steps run in your browser through the Oneprofile extension.

Claude variant (2026-11-24): Claude's directory refuses acting on LinkedIn through a person's browser session, so Claude connections build and launch email steps only. In Claude's copy (README, plugin.json, skills via `shared/build.py`), sequences are email sequences, the README carries "Where contact data comes from" (sources, legal basis, removal address), which the directory requires. Images: an update must keep every image in `claude/` exactly as in the live version, `assets/icon.png` included, or its policy check refuses it (2026-12-26, 48cd181). A new logo goes in the portal, under Listing, and screenshots need an appeal.

## Capabilities

1. Set up your first sequence from your website
2. Find people, companies and the right buyers at your accounts
3. Save search results, pasted lists, files or CRM records to a table
4. Fill in work emails, phone numbers and company details
5. Research and score accounts with AI
6. Build email and LinkedIn sequences and clear their launch checks
7. Summarize, label and draft answers to replies
8. Report on outreach results and credits left

## Starter prompts

General:

- Set up my first sequence from my website.
- Find heads of RevOps at UK software companies with 50 to 500 employees.
- Find work emails for the people in my newest table.
- What replies came in this week, and who is interested?

One per skill:

| Skill | Display name | Prompt |
| --- | --- | --- |
| `set-up-your-first-sequence` | Set up your first sequence | Set up my first sequence from my website. |
| `find-leads` | Find leads | Find heads of RevOps at UK software companies with 50 to 500 employees. |
| `import-and-export` | Import and export | Turn this list of companies into a Oneprofile table. |
| `enrich-a-table` | Enrich a table | Find work emails for the people in my newest table. |
| `launch-a-sequence` | Launch a sequence | Build an email sequence to my UK fintech table. |
| `triage-replies` | Triage replies | What replies came in this week, and who is interested? |
| `outreach-review` | Outreach review | How are my sequences doing this month? |

The skill descriptions live in each skill's `SKILL.md` front matter and are the same on every platform. The skill bodies are written once in `shared/skills/` and built into each package with `python3 shared/build.py` (`--check` fails when one is out of date or names a tool no app is listed). Never edit a package's `SKILL.md` by hand.

## Microsoft extras

The Microsoft manifest has two fields the other listings don't.

Features (`description.features`):

| Title | Description |
| --- | --- |
| Find and save leads | Search people and companies by title, industry, size or location, or find the buyers at accounts you already have. |
| Enrich and research | Fill in work emails, phone numbers and company details, or research and score each account with AI. |
| Run outreach and work replies | Build email and LinkedIn sequences, clear their launch checks, and summarize, label and answer replies. |

Connector description (`agentConnectors[0].description`):

> Oneprofile's MCP server: lead search, enrichment and AI research, tables, email and LinkedIn sequences, the reply inbox and outreach reporting, acting as the signed-in person in the one Oneprofile workspace they pick. Each tool does one job and says whether it only reads, changes the workspace, or can send or remove something.

`microsoft/mcptools.json` is the server's `tools/list` answer for a read and write connection. Refresh it whenever the server's tools change.

The manifest's long description (`description.full`) is the long description above with Copilot and connector, word for word.

## Keywords

sales, prospecting, lead-generation, enrichment, outreach, cold-email, crm, go-to-market

## Categories

| Platform | Category |
| --- | --- |
| ChatGPT | Business & Operations |
| Microsoft (Partner Center) | Sales |

## Links

| Field | URL |
| --- | --- |
| Homepage, website | https://www.getoneprofile.ai |
| Documentation | https://docs.getoneprofile.ai/integrations/ai-apps |
| Support URL | https://docs.getoneprofile.ai |
| Support email | support@getoneprofile.ai |
| Privacy policy | https://www.getoneprofile.ai/privacy-policy |
| Terms of service | https://www.getoneprofile.ai/terms |
| Security | https://www.getoneprofile.ai/security |
| Repository | https://github.com/getoneprofile/connectors |
| MCP server | https://api.getoneprofile.ai/mcp |

## Writing rules

- Say "each tool does one job", never "doors", "runner tools" or "any tool by name".
- Say "changes where a payout goes", not "moves money".
- No em dashes, en dashes or spaced hyphens used as dashes.
- Don't promise that nothing happens without confirmation. Say each kind of tool can be approved on its own, and that the skills ask before launching, sending or deleting.
