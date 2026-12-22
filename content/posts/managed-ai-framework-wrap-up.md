---
title: "Where My AI Framework Ended Up"
date: 2026-12-22T11:21:28-08:00
draft: false
description: "What held up and what changed since I started writing about managing AI agents like a team, and where I'd start today."
tags: ["ai", "llm", "productivity", "agents", "managed-ai-framework"]
---

In March 2026, I said [this series](https://oneillo.com/posts/managed-ai-framework-overview/) would end with how I've implemented the Managed AI Framework in Kiro CLI at work and Claude Code at home, plus a post on what I've learned. I wound up running out of time to write it all, and I was changing my setup quickly as I learned more.

I think most of what I wrote still holds. I ended the series after [the feedback loop post](https://oneillo.com/posts/managed-ai-framework-feedback-loop/) because the posts up to that point contained all of the core content in the framework. The rest would have been my examples of it in use. This short post closes it out.

If you're new to it, the framework treats AI agents as a team you manage. First you build the team: define the roles, create the personas, and set up the agents. Then you manage it: work with your agents, spot the gaps, and fix each one at the right level.

That idea has only been reinforced since I started writing about it in March. In October, Anthropic [reported](https://www.anthropic.com/research/employment-at-anthropic) that its employees increasingly see their work as managing teams of Claudes. They no doubt have the most access to AI agents and use them every day.

## What held up

The basic pieces are still there. I've now built the framework in two different tools, and both versions have the same parts: roles with persona prompts, team rules, skills (reusable instructions for specific tasks), and a knowledge base.

The team is still small. I suggested sticking to about eight agents or fewer. In October, I had six at work, and I was considering cutting one. At home I have three: a writer, a trainer, and a financial advisor.

## What changed

My team at home is set up differently. In April, I only had one agent there, and I changed how it behaved by starting Claude Code in different folders: one for my finances, one for my blog, and one for planning my workouts. Now the writer, trainer, and financial advisor are separate agents, like the ones I've set up at work.

I found that I prefer having agents that I can work with and call as subagents (helpers that another agent hands a task to). It fits how I use agents and run multi-agent workflows better than launching in specific folders. I also like the simplicity of always starting my sessions in the same folder (my workspace) and organizing everything around it.

The Friday feedback review never became a habit at home. I don't work with my agents at home as much as I do with my agents at work, so I don't accumulate as much feedback. I'm not on my computer consistently enough at home to do it every Friday. And I only started building out my home setup to be more robust, like my work setup, this fall.

My agents still collect my corrections at the end of a session, but those go into my rules files and Claude Code's memory instead of a log. I review them when I tune up the whole setup. The review is still valuable.

I can also test my changes now. In March, I didn't have an objective way to measure whether my team was producing better work. By October, I had built in a simple set of automated tests. They compare a proposed change to an agent or skill with the current version, and the change only goes in if it's no worse.

I missed a gap, too. The series covers knowledge gaps (an agent doesn't know something) and behavioral gaps (it doesn't behave the way you'd like). In June, I added [capability gaps](https://oneillo.com/posts/agentic-ai-capability-gap/), when an agent isn't able to do something you want it to do, like connect to your email.

And my agents can start work without me. I've added a scheduled job, an idea I stole from OpenClaw, that checks for work my agents can do in the background.

## See both setups

- [My AI Setup at Work](https://oneillo.com/posts/my-ai-setup-at-work/) is a tour of my apps, agents, and automations, written in October.
- [AI Setup](https://oneillo.com/ai-setup/) covers my setup at home, including the text of my rules, skills, and two of my three agents. AI generates the pages from my actual files.

## Where to start

If you're just getting started with AI agents, do what I suggested in October: pick one annoying problem, have your agent help you solve it, and build from there. It gives you a practical way to see what agents are capable of, in a scenario where you know what success looks like.

When you're ready to graduate to custom agents and a more robust setup, I think [my original advice](https://oneillo.com/posts/managed-ai-framework-build-your-team/) from March holds: list the things you do and group them into roles. Context engineering is the work of giving an AI the right information and instructions for a task. Starting with roles is still a good way to move into its best practices without knowing about it.
