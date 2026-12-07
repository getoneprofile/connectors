# Oneprofile for Cursor

Oneprofile finds 100 people who fit your business and researches each with AI. Then it sends warm outreach that converts 2 to 4x better than cold. It also builds lists of companies and people, fills them in with researched facts, and runs email and LinkedIn outreach to the ones worth writing to. This plugin connects Cursor's agent to your Oneprofile workspace and teaches it the workflows that get good results there, so you can find leads, research them, run outreach and work your replies from Cursor's chat.

It bundles two things:

- **The Oneprofile MCP server**, Oneprofile's remote server at `https://api.getoneprofile.ai/mcp`. It gives the agent the everyday tools of the AI Assistant inside Oneprofile, acting as you, in the one workspace you pick when you sign in.
- **Seven skills** that tell the agent when and how to use those tools: which step comes first, what is free and what costs credits, and what to confirm with you before anything is sent or removed.

## Skills

| Skill | Use it when you want to |
| --- | --- |
| `set-up-your-first-sequence` | Set up a new workspace's first sequence from your website, in the five steps of Oneprofile's setup page |
| `find-leads` | Turn a description of who you sell to into a counted search, then a table of people or companies |
| `import-and-export` | Bring a CSV, a pasted list or records from a connected tool such as your CRM into a table, and send results back to your CRM or out as CSV |
| `enrich-a-table` | Fill in work emails, phone numbers, company details or AI research on a table's rows |
| `launch-a-sequence` | Turn a table into an email and LinkedIn sequence and get it through its launch checks |
| `triage-replies` | Work through replies in the inbox: read, label, draft answers and send the ones you approve |
| `outreach-review` | Get a plain summary of how your sequences, replies, tables and credits are doing |

You don't need to name a skill. Ask in your own words, such as "set up my first sequence from my website", "find heads of RevOps at Series B fintech companies in London", "find work emails for the people in my newest table" or "what replies came in this week, and who is interested?", and the agent picks the skill that fits. You can also call one directly, such as `/find-leads`.

## Set up

1. Install **Oneprofile** from the Cursor Marketplace: open **Customize**, search for Oneprofile and click **Install**.
2. Cursor asks you to sign in to Oneprofile the first time the server connects. Sign in from the browser tab it opens.
3. Pick the workspace Cursor should work in, and choose **Read and write** or **Read only**. Read only lets the agent look things up and never change them. Making changes spends your workspace's Oneprofile credits, and every new workspace starts with the free plan's 200 credits a month.

Email steps send from a Google Workspace or Microsoft 365 (Outlook) mailbox connected in Oneprofile, and LinkedIn steps run in your browser through the Oneprofile extension.

There is no API key or client ID to configure. You need a Oneprofile account. Sign up at [getoneprofile.ai](https://www.getoneprofile.ai). Setup details for each app are in the [AI apps guide](https://docs.getoneprofile.ai/integrations/ai-apps).

## What it costs

Searching, counting search matches and reading your workspace are free. Creating a table from a search, running enrichment or research columns, and launching sequences spend Oneprofile credits from your workspace balance. The skills tell the agent to say what a step will cost before it spends, and every priced change it makes comes back with the price it ran at.

## Safety and approvals

The agent works as you, so what it changes counts as your change. Each Oneprofile tool does one job and says whether it only looks things up, changes your workspace, or can send to people outside it, remove or overwrite something. Cursor asks before running MCP tools unless you have allowed them, so you can let the agent look things up freely and still approve every send. The skills also tell the agent to ask you before it launches a sequence, sends a reply or deletes anything.

## Data and privacy

The plugin itself stores nothing and runs no code. Its skills are instructions only. Everything the agent does in Oneprofile goes through the Oneprofile MCP server to `api.getoneprofile.ai`, over HTTPS, signed in with your own Oneprofile account through OAuth. What the agent sends there is what the task needs: search filters, table and column settings, rows from a file you ask it to import, message drafts and reply text. Oneprofile processes that data under its [privacy policy](https://www.getoneprofile.ai/privacy-policy) and [terms](https://www.getoneprofile.ai/terms). The plugin sends nothing to any other service.

To disconnect, open **Settings > Connections > Claude & ChatGPT** in Oneprofile and click **Disconnect** beside the connection, or uninstall the plugin in Cursor. A connection unused for 30 days signs out on its own.

## Support

- Documentation: [AI apps guide](https://docs.getoneprofile.ai/integrations/ai-apps)
- Email: support@getoneprofile.ai
- Security: [getoneprofile.ai/security](https://www.getoneprofile.ai/security)

## License

MIT. See [LICENSE](LICENSE).
