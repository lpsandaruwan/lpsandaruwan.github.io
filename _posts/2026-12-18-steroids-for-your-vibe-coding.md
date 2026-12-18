---
author: lpsandaruwan
categories: [Posts, AI Assisted coding, Software Engineering]
date: 2026-12-18
img: /assets/images/content/posts/vibe-coding/thumbnail.png
tags: [posts, ai, vibe coding, claude code, software engineering]
title: "Steroids for Your Vibe Coding: What Real Teams Do, and How to Give It to Your AI"
dek: "Guidelines, skills, sub-agents and a workflow. The structure real teams use, handed to your AI."
redirect_from:
  - /posts/steroids-for-your-vibe-coding/
---

Week 1 of vibe coding feels like magic. You type a sentence and an app appears. Week 3, the same AI is breaking things it built last week, ignoring your rules, and you're pasting the same instructions for the tenth time.

The AI didn't get worse. Your project got bigger, and nothing around the AI kept up. Better prompts don't fix that. Structure does.

This is the written version of my video. If you'd rather watch it, here it is:

<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; margin: 24px 0;">
  <iframe src="https://www.youtube.com/embed/0F3IcZOd95U" title="Steroids for Your Vibe Coding" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: 0;" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

I explain everything with Claude, but the theory is the same for any coding agent: Copilot, Codex, Cursor or whatever you use. Only the file names change. What you'll see here is a simplified version of how teams work, enough to level up your AI coding. Real teams add code review, CI/CD, QA, monitoring and a lot of other practices on top.

All the files from this post are in the demo repo: [softiva/demo-booking-api](https://github.com/softiva/demo-booking-api).

## Start with the map: what real teams do

Real software teams work in five steps, and each one is a role an AI can learn to play.

1. **Plan.** Requirements, research, planning and budget. With AI, the budget also means tokens and your own hours.
2. **Design.** How the app looks and flows, how the pieces fit together, and where it runs. If I had to pick the most important step, it's this one.
3. **Organize.** The software development life cycle, an agreed process, and the work divided and orchestrated.
4. **Build.** Version control and documentation, the two safety nets.
5. **Ship.** Automatic tests, builds, deployment and monitoring, so releasing becomes boring and safe.

Design matters even more with AI. An AI writes code in seconds, which means it can also build the wrong thing in seconds. Before any code, decide what the pieces are, what the data looks like and how the pieces talk to each other.

If you're coding alone with an AI, you are every one of those people at once. That's exactly where projects get messy. The four pieces below hand those roles to the AI.

## The four pieces at a glance

| Piece | What it is | What it fixes | When it loads |
|---|---|---|---|
| Guidelines | One file of project rules (CLAUDE.md, AGENTS.md, Cursor rules) | The AI forgetting your conventions | Every session |
| Skills | Folders of instructions for one kind of job | Retyping the same long prompts | On demand, when the task matches |
| Sub-agents | Specialist assistants with their own context and tools | A bloated chat, and code nobody reviewed | When the main agent hands off a task |
| Workflow | The order you use them in: plan, design, build, review, verify, commit | Skipping steps when you're excited | You drive it |

## Guidelines: the rules that are always on

Guidelines are one short file the AI reads at the start of every session. Think of it as the onboarding document for a new teammate who never forgets a rule, but has no memory of yesterday.

Put in what is always true: your stack, the commands to run the tests, where the business logic lives, and what must never be touched.

```markdown
# Booking API guidelines
- Stack: TypeScript, NestJS (in-memory store for this demo)
- Run tests with `npm test`, lint with `npm run lint`
- Business logic lives in services, never in controllers
- Never change the response shape of an existing endpoint
- Every new endpoint gets a validated DTO and one e2e test
- Workflow for any feature: ask the planner for a plan and a design, wait for approval, build, run the code-reviewer, then run tests and lint before committing
- Commit one change at a time, with a message that says why
```

Keep it short. Every line is read in every session, so every line has a cost. Here's a rule for adding lines: if you correct the AI twice for the same thing, that correction goes in the file. And skip vague rules like "write clean code". Write down what the AI can't guess.

## Skills: playbooks the AI loads when needed

Guidelines tell the AI what is always true. A skill tells it how to do one specific job. Every team has these: how we add an endpoint, how we write a database migration, how we run a release.

A skill is a folder with a `SKILL.md` file: a short description at the top, then the steps. Here's the clever part: the AI only reads the description up front, and loads the full steps when your task matches. So you can keep dozens of skills without filling up its memory.

```markdown
---
name: add-endpoint
description: Adds a new REST endpoint to the booking API following the project's module layout. Use when asked to add or change an API endpoint.
---
# Add an endpoint

1. Find the module the endpoint belongs to under `src/`. Create a new module only if none fits.
2. Add a DTO with validation decorators for the request body.
3. Put the business logic in the module's service. The controller only validates and delegates.
4. Add the route to the controller, with a clear status code for each outcome.
5. Add one e2e test for the happy path and one for the main failure case.
6. Run the tests and lint, and fix anything that fails.
```

How do you know when to make a skill? If you have pasted the same prompt three times, it should be a skill.

## Sub-agents: specialists with their own context

A sub-agent is a specialist assistant with its own instructions, its own tools and its own separate memory. The main AI hands it a task and gets back only a short report.

Two reasons this matters. First, the main conversation stays clean: a sub-agent can read fifty files, and your main chat only sees the summary. Second, fresh eyes: a reviewer who never saw how the code was written is less likely to just approve it. It's the same reason real teams do code review.

In the demo I use two: a planner, which only reads code and writes a plan and a design, and a reviewer, which reads the changes and reports problems but doesn't edit anything.

```markdown
---
name: code-reviewer
description: Reviews a diff for bugs, missing tests and guideline violations. Use after any non-trivial change.
tools: Read, Grep, Glob, Bash
---
You are a strict reviewer. Read the diff and the project guidelines.
Report only real problems, ordered by severity, each with file and line.
Do not edit files.
```

Notice the `tools` line. Giving a sub-agent only the tools it needs is a safety feature. The planner can't change your code by accident, because it was never given the ability to.

## The workflow: plan, design, build, review, verify, commit

The workflow is the order you use everything in, and it's what turns the other three pieces into a habit.

<img src="/assets/images/content/posts/vibe-coding/workflow.png" alt="The workflow: plan, design, build, review, verify, commit. Design, review and verify are the gates, and a failed review or test run goes back to build." style="max-width: 800px; width: 100%; height: auto; display: block; margin: 20px auto;" />

The three highlighted steps are the gates: you approve the design, a reviewer checks the change, and the tests pass. If the review or the tests fail, you go back to build. The design step is where you stay in charge: nothing gets built until you approve it.

## Example: one feature end to end

Take a new cancel-booking endpoint on a booking API (mine is NestJS, yours can be any stack).

1. **Plan.** Ask the planner sub-agent for a plan. It reads the guidelines and the booking module, then comes back with the files to change, the edge cases and the tests needed.
2. **Design.** Before any code, the plan answers the design questions: what the endpoint looks like, how the data changes, and what happens when a booking is already cancelled. Read it, change it, and approve it.
3. **Build.** The main agent implements the plan using the add-endpoint skill, so the new code matches the rest of the project.
4. **Review.** The reviewer reads only the changes and reports problems.
5. **Verify.** Tests, lint, type check. If anything fails, go back to build.
6. **Commit.** One change, with one clear message.

Notice what just happened. It's the same map we started with: plan, design, build, test, ship. Only this time, an AI is playing the team.

## Build your own starter kit

Don't rebuild all of this for every project. Build a generic set once: the guidelines, skills, agents and workflow that suit how you work. Then save it in one common place, like a Git repository, so any new project and any AI tool can start from it. Each tool uses different file names, but the ideas behind them are the same.

Write the files by hand at least once, so you understand what goes in them. Then make the kit yours.

Here's an example of such a kit. I built [aicgen](https://aicgen.github.io/) to help me work across different AI assistants, many languages and different architectures. It's open source. You run `npx @aicgen/aicgen configure` in your project, pick your assistant, your architecture and a profile level, and it writes the guidelines, plus skills, sub-agents and workflow commands at the higher levels. It supports Claude Code, GitHub Copilot, Antigravity and Codex.

## Start small

You don't have to build it all today.

1. Write ten lines of guidelines.
2. Turn your most repeated prompt into a skill.
3. Add one reviewer sub-agent.
4. Save what works for you in one common place.

That alone changes how AI coding feels.

## One last note

Software engineering is much bigger than this post. There are principles, patterns and best practices that take years to learn, and I've only covered a small part. But I believe these are the most important hints to improve your code and your delivery: design first, give the AI structure, review with fresh eyes, and let tests decide. Keep learning from there.

Watch the video: [Steroids for Your Vibe Coding on YouTube](https://youtu.be/0F3IcZOd95U)

Get the demo repo: [softiva/demo-booking-api](https://github.com/softiva/demo-booking-api)
