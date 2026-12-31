# Oneprofile

Oneprofile finds 100 people who fit your business and researches each with AI. Then it sends warm outreach that converts 2 to 4x better than cold. It also builds lists of companies and people, fills them in with researched facts, and runs email and LinkedIn outreach to the ones worth writing to. The Oneprofile MCP server lets Copilot do that work from a conversation, in your Oneprofile workspace: find leads, research them, run outreach and work through the replies.

## Publisher: Oneprofile

## Prerequisites

- A Oneprofile account. Sign up at [getoneprofile.ai](https://www.getoneprofile.ai).
- To send email, a Google Workspace or Microsoft 365 (Outlook) mailbox connected in Oneprofile.
- For LinkedIn steps, the Oneprofile browser extension, signed in to the sender's own LinkedIn account.

## Supported operations

The server acts as you, in the one Oneprofile workspace you pick when you sign in, with every tool of the AI Assistant inside Oneprofile. Each tool says whether it only looks things up, changes the workspace, or can send, remove or overwrite something.

### Looks things up

| Tool | What it does |
| --- | --- |
| `get_first_sequence` | Read the first sequence |
| `show_first_sequence_steps` | Read every step |
| `search_help` | Search the help |
| `search_playbooks` | Check outreach guidance |
| `read_playbook` | Read outreach guidance |
| `get_pricing` | Check prices |
| `find_people` | Count and sample people |
| `find_companies` | Count and sample companies |
| `find_similar_companies` | Count similar companies |
| `list_search_filters` | Read a search's filters |
| `list_enrichment_options` | List enrichment options |
| `find_subdomains` | Look up subdomains |
| `read_lead_searches` | Look up lead searches |
| `get_buyer_search` | Read buyers |
| `get_ranking_run` | Read a scoring run |
| `read_ranking_details` | Read ICP fit scoring |
| `list_tables` | List the tables |
| `get_table` | Read a table |
| `read_table_rows` | Read table rows |
| `list_table_views` | List the views |
| `read_table_organization` | See folders and owners |
| `list_table_runs` | Read the table runs |
| `read_table_details` | Look into a table |
| `read_file_contents` | Read an uploaded file |
| `export_table_to_csv` | Export a table as CSV |
| `list_enrichment_catalog` | Read the enrichment catalog |
| `read_column_setup` | Read column options |
| `plan_new_column` | Plan a column |
| `list_connected_sources` | List the connected sources |
| `preview_connected_records` | Preview a connected tool's records |
| `read_table_updates` | Read how a table updates |
| `list_export_destinations` | List the export destinations |
| `preview_export_column` | Preview an export column |
| `get_export_column_summary` | Read an export column's pushes |
| `list_sequences` | List the sequences |
| `get_sequence` | Read the sequence |
| `read_sequence_steps` | Read the steps |
| `read_sequence_approaches` | Read the approaches |
| `list_sequence_contacts` | List the contacts |
| `list_sequence_approvals` | Read the sequence's approvals |
| `get_outreach_analytics` | Read the outreach numbers |
| `get_sequence_performance` | Read the sequence numbers |
| `read_sequence_details` | Read sequence details |
| `get_auto_experiments` | Read auto-experiments |
| `read_writing_setup` | Read writing setup |
| `check_message` | Check a message |
| `read_inbox` | Read the inbox |
| `read_conversation` | Read a conversation |
| `list_reply_labels` | List the inbox labels |
| `read_inbox_details` | Read inbox details |
| `list_approval_queue` | Read Tasks |
| `get_approval_task` | Read a task |
| `read_sending_rules` | Read sending rules |
| `list_company_accounts` | Read Accounts |
| `read_company_account` | Read an account |
| `read_agents` | Look at agents |
| `read_agent_learnings` | Read agent learnings |
| `get_business_context` | Read the business context |
| `list_reference_documents` | List the reference documents |
| `read_web_page` | Read a web page |
| `read_context_details` | Look up context details |
| `list_senders` | List the senders |
| `read_sender_details` | Read sender details |
| `read_mailboxes` | Read mailboxes |
| `get_sign_in_link` | Get a sign-in link |
| `get_credit_balance` | Check the credit balance |
| `read_credit_usage` | Read credit usage |
| `read_plan_and_invoices` | Read plan and invoices |
| `list_connections` | List the connections |
| `read_connection_details` | Read connection details |
| `read_workspace_settings` | Read workspace settings |
| `read_partner_programs` | Read partner programs |
| `describe_tool` | Look up tools |

### Changes the workspace

| Tool | What it does |
| --- | --- |
| `create_table_from_find_people` | Save found people to a table |
| `create_table_from_find_companies` | Save found companies to a table |
| `create_table_from_similar_companies` | Save similar companies to a table |
| `find_companies_hiring` | New table of companies hiring |
| `find_local_businesses` | New table of local businesses |
| `find_backlinks` | New table of sites linking to a domain |
| `find_google_results` | New table of Google results |
| `find_people_posting_about` | New table of people posting about a topic |
| `find_startup_launches` | New table of startup launches |
| `find_leads_by_activity` | Find leads by activity |
| `save_or_run_lead_search` | Save or run a lead search |
| `find_buyers` | Find buyers |
| `rank_leads` | Score leads by ICP fit |
| `bring_ranked_to_table` | Put scored leads in a table |
| `score_sequence_icp_fit` | Score a sequence's ICP fit |
| `create_table` | Create a table |
| `organize_tables` | Organize tables |
| `restore_from_trash` | Restore from Trash |
| `get_file_upload_link` | Get an upload link |
| `add_table_column` | Add a column |
| `add_special_column` | Add a linked or saved column |
| `arrange_table_columns` | Arrange columns |
| `reuse_http_column` | Test or save an HTTP request |
| `create_table_from_connected_tool` | Create a table from a connected tool |
| `create_table_from_other_source` | Create from webhook or subdomains |
| `add_export_column` | Add an export column |
| `suggest_sequence_approaches` | Suggest approaches for a sequence |
| `build_sequence_from_approach` | Build a sequence from an approach |
| `build_sequence` | Build a sequence |
| `pause_sequence` | Pause a sequence |
| `cancel_launch` | Cancel a launch |
| `find_missing_emails` | Find missing work emails |
| `verify_sequence_emails` | Verify a sequence's emails |
| `organize_sequences` | Organize sequences |
| `read_message_previews` | Read message previews |
| `rewrite_sequence_messages` | Rewrite typed messages |
| `draft_reply` | Draft a reply |
| `change_conversations` | Change conversations |
| `save_inbox_setup` | Save labels and views |
| `manage_meetings` | Manage meetings |
| `change_tasks` | Finish or redo tasks |

### Can send, remove or overwrite

| Tool | What it does |
| --- | --- |
| `start_first_sequence` | Set up the first sequence |
| `pick_first_sequence_audience` | Pick the first sequence's audience |
| `remove_first_sequence_people` | Take people out of the first sequence |
| `reshape_first_sequence_audience` | Change the first sequence's region or company size |
| `choose_first_sequence_business_line` | Choose what the first sequence sells |
| `set_first_sequence_sender` | Sign the first sequence's emails |
| `choose_first_sequence_approach` | Choose the first sequence's approach |
| `rewrite_first_sequence_approach` | Rewrite the first sequence's messages |
| `start_first_sequence_sending` | Start sending the first sequence |
| `delete_lead_search` | Delete a saved search |
| `preview_buyers` | Preview buyers |
| `change_buyer_search` | Change a buyer search |
| `change_ranking` | Control ICP fit scoring |
| `edit_table_rows` | Edit rows |
| `update_table` | Update a table |
| `update_table_settings` | Change a table's settings |
| `save_table_view` | Save or change view |
| `rerun_table_rows` | Run rows again |
| `copy_table_rows` | Copy or move rows to a table |
| `delete_table_rows` | Delete rows |
| `delete_tables` | Delete tables or folders |
| `stop_table_runs` | Stop a table's runs |
| `correct_table_cells` | Correct table cells |
| `import_file` | Import a file |
| `run_table_column` | Run a column |
| `run_table_columns` | Run columns |
| `update_table_column` | Update a column |
| `update_special_column` | Change a linked column |
| `delete_table_parts` | Delete columns or views |
| `change_table_search` | Change a table's search |
| `change_table_source` | Change a table's source |
| `disconnect_table_updates` | Stop table updates |
| `rewrite_sequence_approach` | Rewrite an approach's messages |
| `undo_sequence_approach` | Undo the sequence build |
| `edit_sequence_steps` | Set or rewrite a sequence's steps |
| `change_sequence_settings` | Change a sequence's settings |
| `change_sequence_audience` | Change audience and senders |
| `write_sequence_previews` | Preview every contact's messages |
| `send_test_email` | Send a test email |
| `launch_sequence` | Launch a sequence |
| `resume_sequence` | Resume a sequence |
| `add_contacts_to_sequence` | Add contacts to a sequence |
| `change_contact_journeys` | Stop, pause, resume or retry contacts in a sequence |
| `move_contact_to_sequence` | Move a contact to another sequence |
| `remove_contacts_from_sequence` | Remove contacts from a sequence |
| `set_step_approval` | Change whether a step asks first |
| `add_reply_type` | Add a reply type |
| `change_reply_type` | Change a reply type |
| `delete_sequence_items` | Delete sequence items |
| `change_browser_step` | Change a Browser use step |
| `change_step_test` | Change a step's A/B test |
| `change_auto_experiments` | Change auto-experiments |
| `change_writing_setup` | Change writing setup |
| `change_contact_message` | Change one contact's message |
| `run_writing_check` | Check the AI's writing |
| `revise_draft` | Revise a draft |
| `approve_and_send_draft` | Send a drafted reply |
| `send_reply` | Send a reply |
| `send_other_replies` | Send other replies |
| `mark_conversations_done` | Mark conversations done, or take the mark off |
| `mark_do_not_contact` | Add a contact to Do not contact |
| `set_conversation_labels` | Set a conversation's labels |
| `change_waiting_reply` | Change a waiting reply |
| `cancel_meeting` | Cancel a meeting |
| `handle_privacy_request` | Handle privacy requests |
| `delete_inbox_items` | Delete inbox items |
| `approve_tasks` | Approve tasks |
| `reject_tasks` | Reject tasks |
| `rewrite_task_message` | Rewrite a task's message |
| `allow_contact_again` | Allow contact again |
| `change_sending_rules` | Change sending rules |
| `change_company_account` | Change an account |
| `save_agent` | Create or change agents |
| `try_agent` | Try an agent |
| `change_mcp_servers` | Set up MCP servers |
| `mark_needs_work` | Mark what an agent wrote as Needs work |
| `change_agent_learnings` | Change agent learnings |
| `answer_needs_work` | Answer a Needs work |
| `delete_agent_items` | Delete agent items |
| `update_business_context` | Update the business context |
| `write_business_context_from_website` | Write the business context from a website |
| `change_context_items` | Change documents and Knowledge |
| `restore_business_context` | Restore business context |
| `delete_context_items` | Delete context items |
| `save_sender` | Create or change a sender |
| `send_linkedin_action` | Queue a LinkedIn step |
| `decide_linkedin_steps` | Cancel LinkedIn steps |
| `change_mailboxes` | Change mailboxes |
| `delete_sender_items` | Delete or disconnect sender items |
| `change_connections` | Check or connect apps |
| `change_workspace_settings` | Change workspace settings |
| `disconnect_apps` | Disconnect apps |
| `use_partner_programs` | Use partner programs |

## Obtaining credentials

Sign-in is OAuth 2.1, using the authorization code flow with PKCE. When you connect Oneprofile, a Oneprofile sign-in page opens. Sign in with your Oneprofile account, pick the workspace Copilot should work in, and choose **Read and write** or **Read only**.

## Getting started

1. Add the Oneprofile connector to your agent, or turn it on where your organization makes it available.
2. Sign in when asked, pick a workspace and choose the access to give.
3. Ask in your own words, such as "set up my first sequence from my website", "find heads of RevOps at UK software companies with 50 to 500 employees", "find work emails for the people in my newest table" or "what replies came in this week, and who is interested?".

Searching, counting search matches and reading your workspace are free. Creating a table from a search, running enrichment or research columns, and launching sequences spend Oneprofile credits from your workspace balance.

## Known issues and limitations

- Email sends from a Google Workspace or Microsoft 365 (Outlook) mailbox connected in Oneprofile.
- LinkedIn steps run in the sender's own browser through the Oneprofile extension.
- A connection works in one workspace. To work in another, connect again and pick it.
- A connection that goes unused for 30 days signs out, and you sign in again.
- The connector does what the AI Assistant inside Oneprofile does. Signing in to a mailbox or another tool happens in the app.
- The tool list grows as Oneprofile adds features. The server's own `tools/list` answer is always current.
- Some tool descriptions are long, because they carry the guidance the model needs to use the tool well.
- Lead searches and enrichment cover business data only. Oneprofile does not look up home addresses or private individuals.

## Frequently asked questions

### What does it cost?

The connector is free. Actions that spend credits use the credits your Oneprofile workspace already holds, and every priced change comes back with the price it ran at.

### How do I disconnect?

In Oneprofile, open **Settings > Connections > Claude & ChatGPT** and click **Disconnect** beside the connection, or remove the connector in Copilot.

### Where is my data processed?

Everything goes to `api.getoneprofile.ai` over HTTPS and is processed under Oneprofile's [privacy policy](https://www.getoneprofile.ai/privacy-policy) and [terms](https://www.getoneprofile.ai/terms).

## Support

- Documentation: [AI apps guide](https://docs.getoneprofile.ai/integrations/ai-apps)
- Email: support@getoneprofile.ai
- Security: [getoneprofile.ai/security](https://www.getoneprofile.ai/security)
