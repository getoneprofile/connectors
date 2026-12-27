# Oneprofile for Claude

**Find buyers and reach them warm, with AI research.**

Ask Claude to find 100 people who fit your business. Oneprofile researches each one and writes them warm emails. You choose who to reach and how to write to them, and your sequence starts only when you ask.

![Three audiences Oneprofile suggests from a company website, each with its ideal customer profile, buyer persona and number of matches](./assets/screenshots/choose-who-to-reach.png)

## What you can ask Claude

- "Set up my first sequence from my website."
- "Find heads of RevOps at UK software companies with 50 to 500 employees."
- "Who should I contact at these 20 accounts?"
- "Find work emails for the people in my newest table."
- "What replies came in this week, and who is interested?"

## What it does

### Goes from your website to a first sequence

Give Claude your company website. Oneprofile suggests who to reach, finds 100 people who fit, researches each one with AI and writes three approaches. You pick one, and it sends from your own Google or Outlook mailbox once you ask it to start.

### Finds the right buyers

Search people and companies by title, industry, size, location, technology or funding, and see the count before you save anything. Or bring the accounts you already have, say who you sell to, and get the best people at each one, with the reason and the proof.

![Find buyers: a list of companies, and who to look for in your own words](./assets/screenshots/find-buyers.png)

### Writes to them, and helps you answer

Turn a table into an email sequence, read the real messages before anything goes out, then sort the replies and draft answers. On the default setting, each message the AI writes waits for your approval until you tell that step to stop asking.

![An email sequence in Oneprofile, with its steps, waits and results](./assets/screenshots/sequence.png)

## What's in the plugin

- **The Oneprofile connector**, Oneprofile's remote MCP server at `https://api.getoneprofile.ai/mcp`. It gives Claude the everyday tools of the AI Assistant inside Oneprofile, acting as you, in the one workspace you pick when you sign in.
- **Seven skills** that tell Claude which step comes first, what is free and what costs credits, and what to confirm with you before anything is sent or removed.

| Skill | Use it when you want to |
| --- | --- |
| `set-up-your-first-sequence` | Set up a new workspace's first sequence from your website, in the five steps of Oneprofile's setup page |
| `find-leads` | Turn a description of who you sell to into a table of people or companies, or find the buyers at accounts you already have |
| `import-and-export` | Bring a CSV, a pasted list or records from a connected tool such as your CRM into a table, and send results back to your CRM or out as CSV |
| `enrich-a-table` | Fill in work emails, phone numbers, company details or AI research on a table's rows |
| `launch-a-sequence` | Turn a table into an email sequence and get it through its launch checks |
| `triage-replies` | Work through replies: read, label, draft answers and send the ones you approve |
| `outreach-review` | Get a plain summary of how your sequences, replies, tables and credits are doing |

You don't need to name a skill. Ask in your own words, and Claude picks the one that fits.

## Set up

1. Install the plugin from the Claude directory. In Claude Code, run `/plugin install oneprofile --marketplace getoneprofile/connectors`.
2. Open the plugin's **Connectors** tab and connect **Oneprofile**. In Claude Code, run `/mcp`, choose the Oneprofile server and sign in from the browser tab it opens.
3. Sign in to Oneprofile, pick the workspace Claude should work in, and choose **Read and write** or **Read only**. Read only lets Claude look things up and never change them. Making changes spends your workspace's Oneprofile credits, and every new workspace starts with the free plan's 200 credits a month.

Sequences built from Claude send by email only, from a Google Workspace or Microsoft 365 (Outlook) mailbox connected in Oneprofile. Claude cannot add or launch LinkedIn steps.

You need a Oneprofile account. Sign up at [getoneprofile.ai](https://www.getoneprofile.ai). Setup details for each app are in the [AI apps guide](https://docs.getoneprofile.ai/integrations/ai-apps).

## What it costs

Searching, counting search matches and reading your workspace are free. Creating a table from a search, running enrichment or research columns, and launching sequences spend Oneprofile credits from your workspace balance. The skills tell Claude to say what a step will cost before it spends, and every priced change Claude makes comes back with the price it ran at.

## Safety and approvals

Claude works as you, so what it changes counts as your change. Each Oneprofile tool does one job and says whether it only looks things up, changes your workspace, or can send to people outside it, remove or overwrite something. Your app can ask before each kind, so you can let Claude look things up freely and still approve every send. The skills also tell Claude to ask you before it launches a sequence, sends a reply or deletes anything. A message the AI writes for one person waits for your approval in Tasks, unless you set its step to send without asking.

## Where contact data comes from

Searches and enrichment return named people's business contact details: work emails, phone numbers, job titles and company details. Oneprofile gets them from licensed B2B data providers and from public professional profiles. It holds this business contact data on the basis of legitimate interest (GDPR Art. 6(1)(f)): reaching professionals about products relevant to their work. If you are listed and want to be removed, email support@getoneprofile.ai.

## Data and privacy

The plugin itself stores nothing and runs no code. Its skills are instructions only. Everything Claude does in Oneprofile goes through the Oneprofile connector to `api.getoneprofile.ai`, over HTTPS, signed in with your own Oneprofile account through OAuth. What Claude sends there is what the task needs: search filters, table and column settings, rows from a file you ask it to import, message drafts and reply text. Oneprofile processes that data under its [privacy policy](https://www.getoneprofile.ai/privacy-policy) and [terms](https://www.getoneprofile.ai/terms). The plugin sends nothing to any other service.

To disconnect, open **Settings > Connections > Claude & ChatGPT** in Oneprofile and click **Disconnect** beside the connection, or remove the connector in Claude. A connection unused for 30 days signs out on its own.

## Support

- Documentation: [AI apps guide](https://docs.getoneprofile.ai/integrations/ai-apps)
- Email: support@getoneprofile.ai
- Security: [getoneprofile.ai/security](https://www.getoneprofile.ai/security)

## License

MIT. See [LICENSE](LICENSE).
