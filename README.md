# Email Agents and Assistants — Study

## The question

> How do open-source email agents and assistants decide **when** to look at
> mail (schedule, push, or on demand), **how** they express triage rules
> (written rules, model judgment, or both), **what** they are allowed to do
> alone versus only propose, and **how** they keep email content from acting
> as instructions to the agent?

This study serves `ai-labs/kay-os`. kay-os already archives Michael's mail,
exposes it to Claude through the KayOS connector (read and search only; the
one write is a calendar event), and has a draft rulebook in
`kay-os/context-v/specs/Email-Triage-Decision-Rules.md`. The decision on the
table is how an agent should run those rules several times a day and report
back: as a Claude skill used by Claude Duet, a cloud scheduled task, or a
kay-os worker of its own.

This is not mail sync or storage (kay-os already does that), and not agent
runtimes in general (that's [[../agent-harnesses]]).

## Pins (2026-12-12)

All pinned at the head of their default branch on 2026-12-12.

| Repo | Maintainer | Pinned commit date | Why it's here |
|---|---|---|---|
| [inbox-zero](https://github.com/elie222/inbox-zero) | Elie Steinbock | 2026-12-12 | The most-starred open-source AI email assistant (~13k stars). Plain-English rules that the model applies to each email, with actions like label, archive, draft and forward; a learned "cold email blocker"; a full product, so it shows how rules, history and approvals are stored. |
| [Zero](https://github.com/Mail-0/Zero) | Mail-0 | 2026-11-15 | An open-source AI-native email client (~11k stars). Shows how an assistant sits inside a mail client rather than beside it. |
| [executive-ai-assistant](https://github.com/langchain-ai/executive-ai-assistant) | LangChain | 2026-02-27 | LangChain's reference "executive assistant" that triages, drafts and schedules, run on a cron. Archived, but it is the design many later projects copied. |
| [agents-from-scratch](https://github.com/langchain-ai/agents-from-scratch) | LangChain | 2026-08-11 | A step-by-step build of an email assistant with human-in-the-loop approval and memory that learns from the user's corrections. |
| [claude-email-triage](https://github.com/saginova-stack/claude-email-triage) | saginova-stack | 2026-05-20 | An email triage agent for Claude Code that runs on a schedule and classifies Gmail. The closest match to running kay-os's rules from Claude. Small (11 stars). |
| [private-triage-agent](https://github.com/haruval/private-triage-agent) | haruval | 2026-09-04 | Privacy-first triage: a local model (gemma3:27b) handles most mail, and only some goes to a cloud model. Relevant to what kay-os sends off the machine. Small (2 stars). |
| [inbox-agent](https://github.com/AleBrito124356/inbox-agent) | AleBrito124356 | 2026-07-18 | A minimal triage agent for your own inbox over IMAP: fetch, classify, list action items. Small enough to read end to end. Small (2 stars). |

The submodules are pinned but were not cloned when the study was created
(low bandwidth). To check one out:

```bash
git submodule update --init --depth 1 inbox-zero
```

## What to look at, repo by repo

- **Trigger.** Cron or polling interval, push (Gmail watch / IMAP IDLE), or
  on demand? Does it remember where the last run stopped?
- **Rules.** Where do the triage rules live (prompt, database, config file,
  markdown)? Who writes them, and can the agent change them?
- **Actions and approval.** What can the agent do alone? What waits for a
  human, and where does the human approve it?
- **Reporting back.** How does the user hear about results: digest, chat
  message, notification, a queue in the app? How does it decide something is
  urgent?
- **Untrusted content.** Does it guard against instructions hidden in
  email (prompt injection)? Does it keep email text away from tool calls?
- **Privacy.** What leaves the machine, and to which model?

## Related

- `ai-labs/kay-os/context-v/specs/Email-Triage-Decision-Rules.md`
- `ai-labs/kay-os/context-v/specs/Agentic-Email-Superpowers.md`
- [[../agent-harnesses]], [[../memory-layers-for-agents]]
