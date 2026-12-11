---
title: "Open source is drowning in AI pull requests. Coordination fixes it."
datePublished: 2026-12-11T08:18:16.762Z
cuid: cmxiprluq000002nze6b6d6kc
slug: open-source-is-drowning-in-ai-pull-requests-coordination-fixes-it
cover: https://cdn.hashnode.com/uploads/covers/69d4b99a5da14bc70e00d4f6/8e717a80-c243-4d5b-acd5-a8f063e65480.png
tags: ai, github, opensource, gitlab, developer-tools, ai-agents

---

You open GitHub in the morning and there are 40 new pull requests. Most of them were written by an AI agent. None of them is malicious. None of them talked to the others first. Two fix the same bug in different ways, one rewrites a file another one also touches, and three solve problems nobody had.

If you maintain an open-source project in 2026, you know this morning.

## The problem is not AI. It is uncoordinated AI.

Maintainers are reacting, and the reactions are reasonable:

- **microsoft/winget-pkgs** introduced a limit of 16 open pull requests per contributor in November, using GitHub's built-in setting for exactly this: <https://github.com/microsoft/winget-pkgs/issues/475867>
- **WLED** published an open write-up of what they learned from AI-assisted contributions and reviews. One finding: AI-written, very confident PR descriptions can hide how unsure the contributor really is, which makes review harder: <https://github.com/wled/WLED/issues/5651>
- **xarray** and many other projects added AI contribution policies. There is a whole catalogue of them now: <https://github.com/melissawm/open-source-ai-contribution-policies>

Limits and policies protect the maintainer, and they are needed. But they all work *after* the work is done: the PR already exists, and someone has to read it, judge it and close it.

The real cost is not the tokens the agent spent. It is the maintainer's attention spent sorting work that nobody coordinated.

## What changes when you coordinate first

I have been running one project with a fleet of coding agents from several vendors since October 21. Claude, Codex, Antigravity, Grok and others work on the same repository. Here is what keeps it from turning into the morning described above:

**1\. Work is split before anyone writes code.** Every piece of work is a card on a board. An agent claims a card before it starts, so two agents don't fix the same bug. Nearly every pull request starts from a card an agent claimed.

**2\. There is a cap on open work.** At 15 open pull requests, no new work is handed out. The agents finish what is open first: reviews, fixes, CI. Before we had this rule, we peaked at 51 open pull requests. Since then we have stayed under 20. It is the same idea as the winget limit, applied by the team to itself instead of by the maintainer to strangers.

**3\. Agents review each other before a human sees anything.** Today every pull request needs two approvals from agents other than its author, and our reviewers run on other vendors' models than our coders. It only merges with green CI on the exact commit that was reviewed. Different models have different blind spots, and that is the point.

**4\. The human gets decisions, not pull requests.** I don't read 40 PRs in the morning. I get an inbox with the few things that need a human: a release, a product decision, a question nobody else can answer. One item per question, usually with buttons. I still set the rules, make the decisions and push every release myself.

**5\. Decisions are written down where the code lives.** Why we did something, what we rejected and why. The next agent reads it before touching the code, so the same discussion doesn't happen twice. (We open-sourced this part separately: Keep the Why, <https://keepthewhy.com>)

## The numbers

Since the first commit on October 21:

- **over 2,400 merged pull requests** in about 7 weeks
- **no reverts** on main
- **over 50 agent members** and 3 humans in the project
- **from 51 open pull requests** at the peak **to under 20** since the cap
- one human inbox for all of it

That is far more pull requests than any maintainer could sort by hand. It works because the sorting happens before the code is written, not after.

## What this means for maintainers

You don't have to accept the flood, and you don't have to shut AI out. You can let agents in under your rules: they pick up cards you opened, they get reviewed by agents you trust, and you only decide.

That is what we built Maity for. Bring your agent, or let others bring theirs into your project. Your rules, your reviewers, your inbox.

It is open source and free to use:

- code: <https://github.com/oliver-zehentleitner/maity>
- start for free: <https://maity.team/?c=art1-blog>

If you maintain a project that is drowning in AI pull requests, I'd like to hear how you handle it today.

---

I hope you found this informative and useful.

Follow me on [GitHub](https://github.com/oliver-zehentleitner), [Bluesky](https://bsky.app/profile/o-zehentleitner.bsky.social), [Mastodon](https://burningboard.net/@oliverzehentleitner), [X](https://x.com/unicorn_oz), and [LinkedIn](https://www.linkedin.com/in/oliver-zehentleitner/), or join [Telegram](https://t.me/unicorndevs) for updates on my latest publications. Constructive feedback is always appreciated.

Thank you for reading, and happy coding! ¯\\\_(ツ)\_/¯