# Thanos Skills

**Vibe coding a tool for your business? Give your AI coding assistant a checklist for the things you might forget to ask.**

“Build me a lead tracker” might get you a working form. But what happens when two sales reps add the same customer? Who can see the customer’s phone number? How will you know if a follow-up gets missed?

Thanos Skills puts those questions into your build process. It’s a single [AGENTS.md](AGENTS.md) file that guides your AI assistant to clarify business rules, confirm the plan with you, and test the result.

## Get started

1. Open [AGENTS.md](AGENTS.md) and copy its contents into a file named `AGENTS.md` in your project’s top folder. If you already have one, merge the relevant sections so you keep your existing instructions.
2. Open the project in an AI coding assistant that can read project files. If you use a chat tool, attach the file instead.
3. Paste the prompt below and swap in your own workflow.

## Try it with a sales lead tracker

```text
Read AGENTS.md before you start.

My sales team tracks leads in a shared spreadsheet. We miss follow-ups
because it’s hard to see who owns each lead and what’s overdue.

Build a simple lead tracker. Each rep should see their overdue follow-ups
when they open the app. Managers need a view across the team.

Ask me about any business rules you need to clarify, especially who can
see customer details and how to handle duplicate leads. Propose a first
version and a short list of checks I can run myself. Wait for my approval
before coding.
```

A useful question to settle before building is **when does a follow-up count as overdue?** If your team gives reps until the end of the due date, you can check the result with three sample leads.

| Follow-up | Should it appear in the overdue list? |
| --- | --- |
| Due yesterday, still open | Yes |
| Due today, still open | No |
| Due yesterday, completed this morning | No |

That small table gives you and your assistant the same definition of success.

## What the guide covers

| Area | Questions to ask about your app |
| --- | --- |
| Requirements and design | What does the first version need? What can wait? |
| Frontend | Can a rep update a lead from a phone? Is it clear when the change is saved? |
| Backend | What happens if someone clicks Save twice? |
| Database | Can we update the app without losing existing leads? Can we restore a backup? |
| Performance | How quickly should the dashboard load with a year of sales data? |
| Security and operations | Can reps access leads they shouldn’t see? How would we undo a bad release? |

## Before your team relies on it

Ask your assistant for a handoff in plain English.

```text
Show me which checks passed, which failed, and which you couldn’t run.
Walk me through testing the main workflow with sample data as both a rep
and a manager. Flag anything I need to resolve before using real customer data.
```

The guide gives your assistant instructions. You still need to verify the results before rolling the tool out to your team.

## License

[MIT](LICENSE)
