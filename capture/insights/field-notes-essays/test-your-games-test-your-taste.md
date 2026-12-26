---
title: "Test your games. Test your taste."
page_title: "IA Prime - Test your games. Test your taste."
source_url: "https://www.ironstoneadvisory.com/insights/field-notes-essays/test-your-games-test-your-taste"
final_url: "https://www.ironstoneadvisory.com/insights/field-notes-essays/test-your-games-test-your-taste"
fetched_utc: "2026-12-26T21:16:56Z"
capture_method: "Signed-out remote browser, accessibility snapshot transcribed to Markdown"
site: "ironstoneadvisory.com (Google Sites)"
---

# Test your games. Test your taste.

Ironstone Field Note · December 9, 2026

A sheep tsunami is a good idea for a game. It’s less good when you can’t get a block to go where you want it.

[Ethan Mollick and his colleagues at Wharton](https://gail.wharton.upenn.edu/research-and-insights/pre-obsoleted-report-1/?utm_source=chatgpt.com) spent six months building a reusable way for AI agents to make games. Early models could write scripts, but the result often looked better than it played. The lab built tools for Unity and Blender and gave an agent a studio-like workflow: start with the concept, test the core mechanic with rough shapes, then add levels, art and sound. Build, play, revise. They wanted to see whether that structure would let agents make better games on their own.

The big error, in my view, was treating the model’s weakness as if it would last long enough to build around. The custom bridge made sense when they started. Then Unity shipped its own command-line tool. Newer models could make a coherent shooter from a prompt or operate Blender directly. Those capabilities didn’t improve on the lab’s schedule. If your six-month plan depends on what a frontier model can’t do today, the rate of change belongs in the plan.

Here’s the bit I’d keep. In one Wharton build, blocks snapped together in simulated play but were nearly impossible to place with a real mouse and keyboard. In another build from the same prompt, playtest feedback led to slower blocks and a shadow showing where they’d land. The builds used different workflows, so this doesn’t isolate what the playtest contributed. But the mouse found a problem the simulation missed. I’d spend more human time there.

Test your game. Then test your taste. Does the restart work without changing the ranked result? That’s a test for the software. Does a player who just lost want another round? That’s a test of what you thought would be fun. For a business app, the equivalent is watching someone do a real job without you narrating. If they export to Excel to finish, ask what Excel gave them that your app didn’t.

This is where I use the [Ironstone Creation Model](https://github.com/Ironstone-Advisory/neolibrary/blob/main/rfcs/RFC-0005-creation-model.md). Give the model the job, the constraints and what must be true when it’s done. Have it make the smallest thing someone can actually use. Watch it being used. Judge what happened, decide what changes and save the evidence for the next loop. Don’t make eight departments out of eight capabilities. Keep humans close to the evidence and accountable for what ships.

My challenge: pick one app you’re building. This week, put its roughest useful version in front of three people and watch without helping. Then pick one workaround you built for an older model. Run the same task with and without it on the best model you can use today. Keep the test fixed. Record what passed, what broke and how much human correction it took. Repeat at the next major release. That’s how you learn how fast capability is moving in your work.

## Further reading

### From Ironstone

- [You got better at AI. Did the company?](https://www.ironstoneadvisory.com/insights/field-notes-essays/you-got-better-at-ai-did-the-company) — The companion question: can someone else repeat the improvement, or does it still depend on the person who built it?
- [The Ironstone Creation Model](https://github.com/Ironstone-Advisory/neolibrary/blob/main/rfcs/RFC-0005-creation-model.md) — Public RFC v1.8. Start with the distinction between judging the evidence and deciding what to do about it.

### Elsewhere

- [Eric Provencher: Rethinking skills and prompts for GPT-6 Astra](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra?utm_source=chatgpt.com) — Where to cut obsolete instructions while keeping the assignment, constraints and definition of done.
- [METR: Measuring AI Ability to Complete Long Tasks](https://arxiv.org/abs/2503.14499?utm_source=chatgpt.com) — One way to measure capability change over time. A benchmark is a reason to rerun your own tests, not a substitute for them.
- [UK Government Digital Service: Using moderated usability testing](https://www.gov.uk/service-manual/user-research/using-moderated-usability-testing?utm_source=chatgpt.com) — How to give someone a real task and watch where the product gets in their way without coaching them through it.
