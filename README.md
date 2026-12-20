# BrandSwarm

*Many minds. One brand. Real growth.*

BrandSwarm is a marketing workspace for Codex. Give it a product brief and it helps you decide who to reach, what to say, where to say it, and how to measure the response. You can plan a full launch or ask one specialist to review a single piece of copy.

**12 specialist profiles · 8 skill guides · 1 shared campaign brief**

[Get started](#quick-start) · [Meet the team](#the-team) · [Explore the skills](#skill-library) · [Run a campaign](#campaign-workflow) · [Try an example](#example-campaign) · [FAQ](#faq)

## Quick start

> [!IMPORTANT]
> The agent profiles and skill guides are inside **[BrandSwarm.zip](./BrandSwarm.zip)**. Download and extract this file before opening the project. A Git clone or GitHub’s **Code → Download ZIP** still contains the inner archive.

1. **Download the package.** Open [BrandSwarm.zip](./BrandSwarm.zip) and select **Download raw file**. Extract it to a working folder.
2. **Open the project in Codex.** Choose the extracted folder that contains `AGENTS.md`, `BRIEF.md`, `.codex/` and `.agents/`. The last two folders may be hidden in your file manager.
3. **Create a campaign.** Ask Codex to copy [BRIEF.md](./BRIEF.md) to `campaigns/launch/brief.md`. Fill in what you know. Leave missing figures blank and flag any claims that need evidence.
4. **Start with a draft.** Paste the prompt below into Codex.

```text
Run BrandSwarm using campaigns/launch/brief.md and AGENTS.md.
Use the specialist agents in the campaign workflow.
First summarize the audience, offer, primary action and missing evidence.
Then draft a 14-day calendar, three social posts, one email and a
measurement plan. Save the work in campaigns/launch/.
Label assumptions and list decisions that still need my approval.
Keep everything in draft.
```

**What you need:** Codex with access to the extracted folder. No advertising account is needed to draft a campaign. For current market research, provide source material or enable access to the relevant research tools. Publishing, analytics and ad management require separate integrations and authorization.

## How BrandSwarm works

The **brief** records the facts and constraints. **Agents** contribute specialist judgment. **Skills** describe how to carry out recurring tasks. The **coordinator** follows [AGENTS.md](./AGENTS.md), combines the findings and writes the campaign files.

For example, a strategist might recommend a free trial while a writer drafts an invitation to book a demo. If the brief specifies a demo, the coordinator uses that action across the ads, landing page and email, then defines success in terms of completed bookings.

## The team

| Specialist | Responsibility | Typical deliverable |
| --- | --- | --- |
| Marketing Agent | Choose the audience, offer and primary action | Positioning statement and campaign strategy |
| Trend Researcher | Investigate customer needs and competitor messaging | Research notes with sources and open questions |
| Brand Guardian | Define tone and check claims against evidence | Voice rules and copy revisions |
| Growth Hacker | Identify acquisition opportunities worth testing | Prioritized experiments with success criteria |
| Content Creator | Turn the strategy into copy for each format | Posts, scripts and landing page drafts |
| Visual Storyteller | Show how the message unfolds visually | Storyboard, shot list or creative brief |
| Social Media Strategist | Select channels, formats and posting cadence | Channel calendar and distribution plan |
| SEO Specialist | Match content to search intent | Keyword map and on-page recommendations |
| AI Citation Strategist | Review whether key facts are clear and easy to verify | Source gaps and suggested page revisions |
| Email Marketing Strategist | Plan follow-up around the reader’s next decision | Email sequence and subject line variants |
| PPC Campaign Strategist | Plan paid acquisition within agreed limits | Ad variants, budget split and stop criteria |
| Tracking & Measurement Specialist | Define events and how results will be calculated | Tracking plan and metric definitions |

## Skill library

Each guide lives at `.agents/skills/<skill-name>/SKILL.md` inside the extracted package.

| Skill | When to use it |
| --- | --- |
| `market-research` | Compare alternatives, investigate demand and document audience needs. |
| `brand-discovery` | Establish what the brand stands for and how it differs from competitors. |
| `brand-voice` | Turn approved writing samples into repeatable tone and wording rules. |
| `marketing-campaign` | Coordinate positioning, copy, launch assets and a content calendar. |
| `content-engine` | Build a publishing plan from a small set of themes and source materials. |
| `article-writing` | Develop a long-form article from an outline, evidence and editorial direction. |
| `crosspost` | Adapt one message to the conventions of different platforms. |
| `seo` | Review search visibility, page structure, metadata and technical issues. |

## Campaign workflow

The coordinator works with up to three specialists at a time. If delegation is unavailable, the coordinator can use the profiles as review checklists. Each stage builds on the decisions recorded in the previous one.

| Stage | Output | What to review |
| --- | --- | --- |
| 1. Research | `research.md` | Which findings have sources? Which assumptions still need testing? |
| 2. Strategy | `strategy.md` | Is there one audience, one offer, one action and one primary metric? |
| 3. Creative | `creative.md` | Do the copy and visual direction support the same promise? |
| 4. Distribution | `distribution.md` | Does each channel give the audience a clear next step? |
| 5. Measurement | `measurement.md` | Are events, costs, conversion formulas and stop criteria defined? |
| 6. Final review | Campaign calendar | Does each item have a date, owner, dependency and approval status? |

Keep each campaign in its own folder. To revise a campaign, update the brief first, then ask Codex to identify affected files and revise only those sections.

## Example campaign

Imagine a small software company launching a tool that lets clients review design proofs. The team wants bookings for a live demonstration. It has a product walkthrough and no verified customer results yet.

| Brief field | Example input |
| --- | --- |
| Audience | Print shop owners who manage approvals through email |
| Offer | A 15-minute walkthrough using a sample proof |
| Primary action | Book a demo |
| Channels | LinkedIn and an opt-in newsletter |
| Evidence | Product walkthrough, screenshots and booking page |
| Constraints | Organic distribution only. No claims about time saved. |
| Primary metric | Completed demo bookings divided by unique landing page visitors |

**Example calendar excerpt**

| Day | Channel | Draft concept | Review before release |
| --- | --- | --- | --- |
| 1 | LinkedIn | “Which attachment did the client approve?” Show how a proof moves from review to approval. | Verify the screenshots contain only sample data. |
| 4 | Newsletter | Invite readers to bring one approval question to a 15-minute demo. | Check the booking link and audience permissions. |
| 8 | LinkedIn | Walk through a revision request using two versions of the same proof. | Check the sequence against the current product. |
| 14 | Internal review | Compare completed bookings with unique visitors over the same period. | Exclude test bookings and document tracking gaps. |

If 8 bookings came from 200 unique visitors, the booking rate would be **4%**. These figures illustrate the calculation. Set targets using your own baseline.

## Focused prompts

### Audit a landing page

```text
Use the Brand Guardian and SEO Specialist to review the landing page
copy I provide. Quote each passage that needs work, describe the issue
and propose a replacement. Flag any claim that needs a source.
```

### Adapt a product announcement

```text
Use brand-voice and crosspost to adapt the approved announcement into
a LinkedIn post, an Instagram caption and a newsletter introduction.
Keep the offer, deadline and destination consistent. Draft only.
```

### Design a measurable experiment

```text
Ask the Growth Hacker and Tracking & Measurement Specialist to design
one test for our booking page. Specify the hypothesis, one variable,
the conversion event, the denominator and a decision rule. List any
missing baseline data before recommending a test duration.
```

## Project layout

After extraction, your working folder should look like this. The campaigns directory appears when you create your first brief.

```text
BrandSwarm/
├── .codex/agents/       12 specialist profiles (.toml)
├── .agents/skills/       8 folders containing SKILL.md guides
├── AGENTS.md            Coordination and review instructions
├── BRIEF.md             Reusable campaign template
├── README.md            Project overview
├── .gitignore           Local file exclusions
└── campaigns/           Your working files
    └── launch/
        ├── brief.md
        ├── research.md
        ├── strategy.md
        ├── creative.md
        ├── distribution.md
        └── measurement.md
```

## Privacy and approvals

- Keep client briefs, analytics exports and unpublished assets outside the public repository. The included `.gitignore` excludes `campaigns/` from normal Git staging. It cannot protect files already tracked or manually uploaded.
- Keep passwords, API keys and customer lists out of prompts and project files. Use aggregated or anonymized examples where possible.
- Verify claims, testimonials, rights to creative assets, links, prices and dates before release.
- The workflow requires explicit authorization before publishing, contacting leads or spending money. Review the destination, audience, timing and budget before approving an action.

## FAQ

**Do I need to use all 12 specialists?**  
No. For a single deliverable, name the relevant specialist, provide the source material and specify the output you want.

**Why can’t I see the agents?**  
Check that you extracted the inner archive and opened the folder containing `.codex/agents/`. If your environment cannot delegate, ask Codex to read the relevant profile and apply its review criteria directly.

**Does BrandSwarm run on a schedule?**  
The package contains instructions and templates. Scheduling, live reporting and automatic publishing require separate tools and configuration.

**Can I customize the team?**  
Edit a profile in `.codex/agents/` to change a role, a skill guide to change a method, or `AGENTS.md` to change the handoffs. Test changes with a fictional brief before using client data.

**Can I redistribute the package?**  
The profiles and guides were assembled from an existing Codex collection. Check the applicable upstream licenses and attribution requirements before redistributing them.
