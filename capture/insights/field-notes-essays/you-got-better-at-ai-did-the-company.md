---
title: "You got better at AI. Did the company?"
page_title: "IA Prime - You got better at AI. Did the company?"
source_url: "https://www.ironstoneadvisory.com/insights/field-notes-essays/you-got-better-at-ai-did-the-company"
final_url: "https://www.ironstoneadvisory.com/insights/field-notes-essays/you-got-better-at-ai-did-the-company"
fetched_utc: "2026-12-26T21:17:15Z"
capture_method: "Signed-out remote browser, accessibility snapshot transcribed to Markdown"
site: "ironstoneadvisory.com (Google Sites)"
---

# You got better at AI. Did the company?

December 5, 2026 · By Rob Tyrie · Special Field Note

Your best AI user can get better while the company learns very little. I think that gap deserves more attention than it gets.

I’m developing the AI Practitioner Maturity Model, AIP-MM, at Ironstone Advisory to examine what people can reliably do with these tools, and how that capability becomes useful beyond their own desk. It is a working model. I’m testing it against the work.

Six verbs:

- Ask: frame a useful question.
- Reason: examine the evidence and challenge the answer.
- Create: make something people can use and test.
- Build: turn it into a repeatable, dependable capability.
- Orchestrate: coordinate people and agents, with clear authority.
- Evolve: use evidence to improve the system, then check whether it improved.

Why call it maturity? I want to know what you can reliably do with AI today that you couldn’t do a month ago. A prototype that lets a sales manager try an idea shows Create. For Build, I’d want to see a colleague run it on a fresh order without the builder’s help. That tells me something about this workflow. I’d still want to see how well the builder framed the question and checked the answer. Each capability needs its own evidence.

I wrote about the model in the [November 20 Weekly Signal](https://www.ironstoneadvisory.com/insights/weekly-signal-archive/2026-11-20). The original December 5 Field Note is also available as a [three-page PDF](https://drive.google.com/file/d/1iAZVfy4cKrSdKrVyMuz4srW838OakFNk/view).

## What happens to half a sales order?

I spent part of Saturday morning with ChatGPT arguing about half a sales order. Suppose a customer pushes half an order into next quarter and our shiny new forecast moves the whole thing. The arithmetic is impeccable. Shame about the forecast. What I wanted to know was who would catch it the second time.

In November I built Account Intelligence Studio with AI to investigate a portfolio of advertising accounts. I used synthetic data so I could change the conditions and see which of my recommendations still made sense. More than once, running the software gave me a better question. That experience is why I put prototyping on the boundary between Reason and Create.

Back to the forecast. I can ask why it fell, work through the orders with the AI and give Finance a report it can challenge. Put a prototype in front of a sales manager, though, and she can move one delivery date and show me exactly where my reasoning fell apart. Now I need dates by line item. We revise the specification, rerun the split order and keep it as a test. One design turn. The sales manager taught the builder something.

Build is a bigger promise. Finance can call that same forecasting function from its planning system, under its own permissions. Whoever inherits the code can find the reason for the rule and the test that goes with it. Orchestrate means the work can run across Sales and Finance, recover when a feed goes down, and bring in a person when a decision exceeds its authority. At Evolve, evidence from those runs changes the way the system works. Somebody still has to check whether the change helped.

Did the sales manager also teach the company? Give the next split order to somebody who wasn’t in the room. Four readings helped me think through what happens between the first person learning something and the next person being able to use it.

## 1. Who said you could show them the draft?

Someone asked how a poster was coming along. Its author said it was looking good. Before the author was ready to show it, the team’s AI supplied the link. The file was in the right folder. The agent had access. If your acceptance test was “can it find the poster?”, congratulations.

Ethan Mollick uses that incident in his November 30 essay to get at the difficulty of moving AI from one person’s desk into a team. Who gets to decide when a draft is ready to travel? Most colleagues learn that rule by working together. The agent learned where the folder was. Read Mollick alongside the original field study, especially the part where tightening privacy also made the agent less useful. The team had to work out what help it actually wanted.

[Read Ethan Mollick’s The Organizational AI Gap](https://www.oneusefulthing.org/p/the-organizational-ai-gap)

[Read the workplace study behind the poster](https://arxiv.org/abs/2609.29901)

## 2. Where does the next senior partner come from?

BCG’s account of using AI in its own consulting practice contains an admission I’d put in the budget. Case teams can get to a first answer faster. They can also generate enough material to give the senior people more reviewing to do. Ask the analyst and the partner how much time AI saved. Leave room for two answers.

One of the law firms in Anthropic’s November interviews faced the apprentice’s side of that bargain. AI could write the first draft of certain documents. How would a junior lawyer learn what a bad one looks like? The firm had the associate and a senior lawyer mark it up together. The interesting moment is the sentence that both the model and the associate are perfectly happy with, right up until the partner picks up a pen.

These are accounts of changes to the work. BCG describes its own teams. Anthropic interviewed people at 58 US customer companies, including the unnamed firm. The outcome I’d want to see is whether the associate catches that sentence in the next file.

[Read BCG on what happened inside its case teams](https://www.bcg.com/publications/2026/bcg-ai-transformation-client-zero)

[Read the three law firms in Anthropic’s Working with AI](https://www.anthropic.com/research/working-with-ai)

## 3. At P&G, whose question made it into the proposal?

Fabrizio Dell’Acqua and colleagues gave 791 Procter & Gamble professionals real product problems and randomly assigned them to work alone or in pairs, with or without AI. On average, individuals working with AI matched the performance of pairs working without it. I can imagine which slide from that paper makes it to the budget meeting.

Read on. Without AI, R&D people leaned towards technical solutions and commercial people towards commercial ones. With AI, both groups produced proposals that brought the two perspectives together more often. The researchers measured the quality of the work. I’d run another round a week later, on a fresh problem. Does the engineer ask the customer question unprompted? Does the commercial lead catch the production constraint? That would tell me something about what the people took home.

[Read The Cybernetic Teammate in Organization Science](https://doi.org/10.1287/orsc.2025.20702)

## 4. Uber gives a mistake somewhere to go

One Uber deployment routine sent a timestamp in seconds to a system expecting milliseconds. A thousandfold disagreement about what time it is. Both systems had a perfectly good number. Sales and Finance may recognise the arrangement.

Uber’s engineers describe what happened to failures like that one. The agent records what it tried, what it expected and what happened. Someone owns the fix. The team tests it and checks the result after release. Rejected code changes can become test cases for later runs. There’s the bit I’d borrow. The next engineer can benefit from the correction without knowing who lost an afternoon finding it. Read the list of failures and then look at what has to happen before Uber closes one.

[Read how Uber tests and repairs its shared agent skills](https://www.uber.com/us/en/blog/optimizing-ubers-agent-skills/)

## The connection

On Monday, take one correction your best AI user made last week. Give a fresh case to a colleague who missed the original conversation. If they catch it, ask what helped. If they miss it, follow the trail. Maybe the two people never compared notes. Maybe the rule lives in somebody’s chat history. Maybe everybody knows the rule and the software still does the old thing. Those are three different places to spend the next training dollar.

And put half the order back in this quarter. Finance would appreciate it.

Developed in conversation with ChatGPT, with AI assistance on research and drafting.

[Download the Field Note (PDF, 3 pages)](https://drive.google.com/uc?export=download&id=1iAZVfy4cKrSdKrVyMuz4srW838OakFNk)

[![Cover of Rob Tyrie’s December 5, 2026 Field Note, You got better at AI. Did the company?, showing warehouse racks, cartons and packing areas. Opens the complete three-page PDF.](image-src-not-captured)](https://drive.google.com/file/d/1iAZVfy4cKrSdKrVyMuz4srW838OakFNk/view)

[Photo: Rsherwin · CC BY-SA 4.0](https://commons.wikimedia.org/wiki/File:Warehouse_distribution-center-1136510.jpg)

[Read the complete Field Note (PDF, 3 pages)](https://drive.google.com/file/d/1iAZVfy4cKrSdKrVyMuz4srW838OakFNk/view)
