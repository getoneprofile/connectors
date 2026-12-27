---
name: set-up-your-first-sequence
description: Set up a new workspace's first email sequence from the company website, in the five steps of Oneprofile's setup page (research your company, choose who to reach, find people, review the messages, connect your mailbox). Use when the user has just connected Oneprofile or signed up, says they are new, asks how to get started, or asks to set up outreach from their website.
---

# Set up your first sequence

A new workspace (nothing launched yet) can have its first sequence set up from the company website, the same setup Oneprofile's own page at `/start` runs. The conversation and the page work on one setup: a link in any answer opens the page on the step it has reached, and what the person does there shows up here. So say each step the way the page says it, by its name, with the numbers the answers give.

## The tools

The first sequence tools are on the Oneprofile connector's list: `start_first_sequence`, `get_first_sequence`, `pick_first_sequence_audience`, `choose_first_sequence_approach`, `rewrite_first_sequence_approach`, `set_first_sequence_sender` and `start_first_sequence_sending`. Each answer says which step the setup is at and gives the link to that step. For changes the user spells out there are also `choose_first_sequence_business_line` (which of several businesses they sell for), `reshape_first_sequence_audience` (an audience's region or company size), `remove_first_sequence_people` (people or companies to leave out) and `show_first_sequence_steps` (every step of an approach, as one person reads it).

## The five steps

1. **Research your company.** Confirm the company website with the user, then call `start_first_sequence` with it as `domain`. Reading the website is free and takes about a minute; `get_first_sequence` with `wait` answers once the audiences are in. Called with no website while a setup is under way, it answers where that one stands.
2. **Choose who to reach.** Show the audiences as the answer lists them: three at a time, each with why these people, its Ideal customer profile, its Buyer persona and about how many people match. Ask which one. When none fits, `pick_first_sequence_audience` with `describe` takes who they want to reach in their own words. A pick finds 100 people who fit, researches the first five with AI right away and needs about 120 credits left in the workspace: say so, with the price the answer gives, before `pick_first_sequence_audience` with the audience's number.
3. **Find people.** The people are found and researched, and three approaches are written for them. `get_first_sequence` with `wait` answers once the approaches are in.
4. **Review the messages.** Each approach is one warm sequence for all 100 people, every message in 2 variants. Show the three approaches as the answer lists them, with their labels (such as Recommended), and `show_first_sequence_steps` for every step of one as a sample person reads it. A change the user asks for goes to `rewrite_first_sequence_approach` with that approach's number and the user's own words as `note`: every message of the approach is written again with it. For three new approaches toward another goal, `choose_first_sequence_approach` with `goal`; for their own idea, `own`. When they pick one, `choose_first_sequence_approach` with its number builds it: free, and nothing sends yet. If the answer says nobody signs the emails yet, ask for the user's name and title and call `set_first_sequence_sender`.
5. **Connect your mailbox.** Starting is the user's call: ask before it. When they say to start sending, `start_first_sequence_sending` connects the mailbox of their own sign-in (Google, or Outlook with `outlook` where the answer says Outlook can send) and starts the sequence; `dry_run` first says whom it sends to and what it spends. If that sign-in has not allowed mail yet, nothing sends and the answer gives the link where they allow it. Or the link in the answer opens Connect your mailbox, where the user presses "Continue with Google" (or "Continue with Outlook", where the page offers it). Either way it sends to every person it found, about 20 a weekday, and they can pause any time. Anything the AI writes for one person waits for their approval in Tasks first: say so, and offer to go through what waits with the `triage-replies` skill.

Until `get_first_sequence` says it is sending, it is not. Once it is, the same tool says whether it is sending, not sending yet or paused, as the sequence's own page does.

## Words

- What it builds is a **sequence**, who it goes to is an **audience**, the people it finds are **people**, and the three ways of writing to them are **approaches**.
- Say "100 people" plainly, never "up to 100" or a covered count. Never promise how many of them reply or become customers. Say it is free only when an answer says so; otherwise give the price the answer gives.
- There is no Launch button: the Connect your mailbox button, or `start_first_sequence_sending`, starts sending.

## Switching the audience

`pick_first_sequence_audience` with `switch` finds new people for another audience and suggests three approaches again, for the price the answer gives. The people and approaches of the audience picked before are removed, so confirm the switch first.
