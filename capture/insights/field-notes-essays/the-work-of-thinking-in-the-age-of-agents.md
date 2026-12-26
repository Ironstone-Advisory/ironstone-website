---
title: "The work of thinking in the age of agents"
page_title: "IA Prime - The work of thinking in the age of agents"
source_url: "https://www.ironstoneadvisory.com/insights/field-notes-essays/the-work-of-thinking-in-the-age-of-agents"
final_url: "https://www.ironstoneadvisory.com/insights/field-notes-essays/the-work-of-thinking-in-the-age-of-agents"
fetched_utc: "2026-12-26T21:10:51Z"
capture_method: "Signed-out remote browser, accessibility snapshot transcribed to Markdown"
site: "ironstoneadvisory.com (Google Sites)"
note: "Page body is an embedded HTML frame inside the Google Site; transcribed from the frame's accessibility tree."
---

[IRONSTONE ADVISORY](https://www.ironstoneadvisory.com/)
[Field Notes & Essays](https://www.ironstoneadvisory.com/insights/field-notes-essays)

FIELD NOTE / AI, WORK & KNOWLEDGE

# The work of thinking in the age of agents

A Christmas conversation about Herbert Simon, critical thinking and what I believe will be the year of the agents.

25 December 2026 • Ironstone Advisory • Robert Tyrie

On Christmas morning, I was having a conversation with a fellow computer scientist, a PhD and educator, about the rate of change in AI. He had already abandoned several business ideas because the technology was moving so fast. Meanwhile, I have been watching people who have never worked as software engineers or designers build remarkably polished software by talking to a machine.

We've both spent our careers developing people and finding better ways to solve problems. What we were really talking about was epistemology: how we know what we know. And if you work with AI, this is no longer an abstract philosophical discussion. I believe that the more the machine can do, the harder we have to think about what ought to be done, what we know and how we know it. By harder, I don't mean expending more effort on everything. I mean applying better judgment to the questions that matter. That is becoming a central skill in our working lives.

## 1. The freedom not to know the limits

There's something wonderful about the people I'm watching use these tools for the first time. They are asking for things that people like me might have dismissed as impractical. As I said in our conversation, "they just don't know the limits and that's their strength." It's an observation, not a study, but I had to ask myself how many of my own ideas were limited by what I knew about the technology of the past.

In the past, imagining a product and making it were separated by budgets, specialist skills and time. AI compresses the distance between a question and a working example. A novice can explore an idea before learning all the reasons it might fail. That is a powerful way to learn, as long as seeing a convincing demonstration does not become a substitute for testing it.

> ANNOTATION 01 · 9:38 a.m.
> I'm talking about what I've observed, not claiming that novices outperform experienced engineers or that their prototypes are ready for production. The opportunity is to preserve that curiosity and teach the habits of engineering.

## 2. Herbert Simon and the scarcity of attention

In his 1971 essay [Designing Organizations for an Information-Rich World](https://gwern.net/doc/design/1971-simon.pdf), Herbert A. Simon made a remarkably prescient observation: "a wealth of information creates a poverty of attention." With autonomous research and execution, we have moved beyond abundant information to abundant proposals, simulations and artifacts. Each consumes attention when we decide whether it is worth using. The machine can expand our capacity for producing things far faster than we can expand our capacity for judging them.

Simon's [1978 Nobel lecture](https://www.nobelprize.org/uploads/2018/06/simon-lecture.pdf) explains bounded rationality: real decision-makers search and select satisfactory options under limits of information, time and computation. AI expands what we can explore but does not remove these limits. We can be overwhelmed by generated alternatives or settle for the first plausible one. The practical challenge is to search intelligently, set criteria for sufficiency, then reserve serious attention for the decisions that matter. The strongest argument for AI is that it can remove cognitive burdens: less effort spent finding a number, reconciling two documents or formatting a report can mean more attention for the customer's real problem. What matters is where that recovered attention goes.

In [The Sciences of the Artificial](https://mitpress.mit.edu/9780262537537/the-sciences-of-the-artificial/), Simon treats design as purposeful change. What I'm seeing in these new builders is the democratization of making. How do we now teach them to design a future worth building? Simon is a good place to start.

> ANNOTATION 02 · 9:22-9:39 a.m.
> My colleague had discarded business ideas as AI advanced. I admitted, "I can't imagine faster than what's being delivered". More computing power can accelerate creation without supplying its direction. I think that's the intellectual bottleneck.

## 3. The temptation to press Tab

My colleague turned the conversation around. He had noticed differences between AI interfaces in the number of next actions they suggested. Was a single suggested path training us to press "tab, tab, tab" instead of thinking about where we were going? I saw another side to this. If you have taken the time to teach an agent about your goals and the context in which you work, a good suggestion can be genuinely useful.

For me, the distinction is whether the next step is carrying out a decision I've already made or making a new one on my behalf. If I have approved a test plan, letting an agent run ten repetitive tests saves attention. If the agent is choosing the hypothesis, the evidence and the interpretation, repeatedly accepting its next move may surrender the very work I thought I was doing.

> FIGURE 01 · Two paths through the same interface
>
> ### Passive continuation
>
> Suggested action
> ↓
> Accept
> ↓
> More output
>
> Repeat without inspecting the goal
>
> ### Deliberate continuation
>
> Human goal
> ↓
> Agent action + evidence
> ↓
> Human or authorized judgment
>
> Continue, redirect or stop
>
> A conceptual contrast, not a measured comparison of products. Useful automation has a purpose, a boundary and a return of control.

In a [2025 study of 319 knowledge workers](https://www.microsoft.com/en-us/research/publication/the-impact-of-generative-ai-on-critical-thinking-self-reported-reductions-in-cognitive-effort-and-confidence-effects-from-a-survey-of-knowledge-workers/), Lee and colleagues found that greater confidence in AI was associated with less reported critical thinking, while greater confidence in one's own task skills was associated with more. The survey captures self-reported experience and associations, not causal evidence of cognitive decline. Less effort can be a sign of better tools rather than diminished ability. It does suggest that we should pay attention to how AI changes the work of judgment, not just how quickly it gets work done.

## 4. Proof is not the same as truth

My colleague's next example was formal verification. If an AI can generate software and a machine-checkable proof that it satisfies a specification, the evaluation of generated code changes substantially. Tools such as [Lean](https://lean-lang.org/doc/reference/latest/ValidatingProofs/) already demonstrate how a proof can be checked against explicit logical foundations. The prospect of bringing verification into generation is compelling.

But a proof is conditional on what we have specified and what we trust. Consider an insurance quotation system. We might prove that an implementation calculates a premium according to an approved formula. We have not thereby proved that the formula is fair, the rates are current, the inputs belong to the right customer, or the product is appropriate. Those are different questions, often requiring empirical evidence, expert judgment and governance.

> FIGURE 02 · Three kinds of assurance
>
> Specification
> What should be true?
> Domain intent, constraints ↓
>
> Verification
> Does the implementation satisfy it?
> Proofs, tests, invariants ↓
>
> Validation
> Is this the right system in the world?
> Evidence, outcomes, risk
>
> Observed failures or new requirements send us back to the specification.
>
> Mathematical verification strengthens the middle of the system. It cannot, by itself, establish that the specification is the right one.

This is where the experienced practitioner earns their place. As execution becomes easier to automate, knowing what to ask a machine to prove, and whether the proof matters, becomes more important.

## 5. Teaching the machine to disagree

My colleague shared three small instruction files from his own practice. The first, *noagree.md*, was deliberately blunt: "Challenge my assumptions." The second asked the AI to avoid beginning with a belief and searching for its confirmation, question persuasive claims, cite evidence and admit execution limitations. The third broadened research across Chinese-language source ecosystems, with attention to original reporting, translation and gaps in coverage.

These are not prompts for a single answer. They are an effort to establish durable intellectual habits in an assistant. He pointed me to Dan Shapiro's [search-smuggling experiment](https://www.danshapiro.com/blog/2026/12/search-smuggling/). It is particularly useful. In one benchmark, many agent runs searched using an answer they had effectively guessed, then retrieved records that supported it. Real citations did not repair a biased sample.

At Ironstone I have been developing a scored [Skeptical Review](https://www.ironstoneadvisory.com/insights/field-notes-essays/creation-model-put-to-work-on-itself) of papers and frameworks: assess methodology, evidence, coherence, reproducibility and transparency, with reasons and confidence. I told my colleague that much of my own work doesn't clear 60 without substantial revision. Those scores are judgments under a rubric, not calibrated scientific measurements.

> ANNOTATION 03 · 10:40-10:52 a.m.
> "critical thinking is a superpower," I wrote. My colleague is teaching the assistant how to challenge him. I'm also interested in how we systematically judge the things we make. Put the two together.

The distinction is important. We do not need an AI that is disagreeable on principle. Contrarianism can be as lazy as agreement. We need one that can state the strongest alternative, identify evidence that would change its mind, and accept a claim when the evidence warrants it.

## 6. Put the friction where it belongs

We had another interesting disagreement. I value the speed and conversational immediacy of the frontier assistants I use at work. My colleague favours local speech recognition with [Whisper](https://github.com/openai/whisper), retaining control over audio in his own setup, and questions how much access we're handing to assistants. Our experiences are not a general audit of any service. But there is an important design decision here: what information and authority does this agent actually need?

## 7. The year of agents is already arriving

The two most interesting December releases illustrate this tension. [OpenAI's Skydive](https://openai.com/index/meet-skydive/) is a live, interruptible computer-use interface that takes spoken or typed direction. Introduced on December 14 and extended to Windows on December 18, it can begin acting while the user is still explaining a task. I've been experimenting with Skydive and its responsiveness changes the character of my conversations with the machine. I can think aloud as the work evolves, change direction and ask for another version, without going back to the keyboard. The hazard is that speed can outpace reflection. Sometimes I'm still working out what I think. There better be a distinction between thinking aloud and giving the machine authority to act. Imagine using it to pull up two proposals and challenge the assumptions behind both while they are on screen. Excellent. Now imagine it sending the revised proposal while I am still pondering the price. That is an authority problem, not a speed problem.

[Google's new Gemini agent](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/), also announced in December, takes a different but converging approach: an ongoing conversation with proactive assistance, connected applications and background tasks, with progress visible and approvals for important actions. What interests me here is the opportunity to develop ideas through conversation. I can use these tools to stretch the way I think, or I can let them decide what to think about. For example, I could ask it to gather evidence for a new market and tell me which assumptions are still untested. Useful. If it then quietly chooses the market and ranks every supporting source around that choice, I may mistake its coherent story for my own judgment. These are examples of ways the capabilities might affect thinking, not comparative tests. We don't yet have the evidence to say which habit will dominate.

> FIGURE 03 · Applying Simon to agentic work
>
> ### Conserve attention
>
> Gather and organize evidence
> ↓
> Run authorized, reversible tasks
> ↓
> Report exceptions and alternatives
>
> Agent as an attention conserver
>
> ### Invest attention
>
> Set the desired future
> ↓
> Challenge assumptions and trade-offs
> ↓
> Judge evidence; own the decision
>
> Human as accountable thinker
>
> A design proposal inspired by Simon, not a measured allocation. The point is to recover attention from routine work and invest it in critical inquiry.

> ANNOTATION 04 · 10:34-10:47 a.m.
> Our disagreement about dependence, context and control suggests a better way to evaluate these agents: look at their interruptions, alternatives and evidence, and whether those things help us think.

In Ironstone's [Creation Model](https://www.ironstoneadvisory.com/what-we-do/ironstone-methods/creation-model), operations and coordination are not the same as judgment and decision. The model remains a research framework, not a scientifically validated theory. Its value here is as a language for deciding where automation belongs. A well-designed workflow removes repetitive friction and restores friction at consequential decisions.

## A practice for tomorrow morning

Take a real business question, such as whether to launch a new service. Before asking for a recommendation, write down five things:

- **Define** the decision, goal and constraints.
- **Explore** rival hypotheses and specify what evidence would overturn your favoured explanation before searching.
- **Make** a prototype or analysis, retaining the source trail.
- **Judge** through tests and counterexamples. Ask the agent for its strongest opposing explanation, then have an independent reviewer check the evidence.
- **Decide** to continue, change direction or stop; record why.

Run the same exercise without AI. For a fairer comparison, use two comparable real tasks, the same time budget and a reviewer who doesn't know which answer used AI. Count material errors, missing evidence and assumptions challenged; judge the decision against the same criteria. Time saved is only one measure.

Teach this in pairs: one person uses the agent to solve the problem, the other challenges the evidence and finds a disconfirming case. Switch roles and explain what changed your mind. Then compare outcomes with an unaided attempt. Thinking harder means doing the demanding work of reasoning, not adding more prompts to a loop that has no purpose.

I believe 2027 will be the year of the agents and the year of new conversations, new loops and graphs. I expect agents to change how we organize companies, how we learn and how we interact with information. That's a prediction, not a finding. I would test it next year: how many manual interactions disappear, how many delegated workflows finish correctly, and does independent review find better decisions or merely more output? If the agents make us faster but the quality of the work falls, we will have learned something rather important. The work now is to design and test systems that make the quality of our decisions better. There is an older idea underneath this conversation. John Dewey treated reflective thought as a disciplined examination of what supports our beliefs. More than a century later, we have remarkable instruments for making that discipline easier to practise. We also have equally remarkable instruments for avoiding it. Experience with AI is not measured in the number of prompts we have issued, but in the quality of the questions, experiments and decisions we learn to make.

## Further reading

### [Herbert A. Simon, Designing Organizations for an Information-Rich World (1971)](https://gwern.net/doc/design/1971-simon.pdf)

Simon treats attention, rather than information alone, as a scarce organizational resource. Read it through the lens of modern agent systems: are they condensing information or producing a flood of new things to evaluate?

[Read the guide](https://www.ironstoneadvisory.com/insights/field-notes-essays/the-work-of-thinking-in-the-age-of-agents/herbert-simon-attention-decisions-design)

### [Herbert A. Simon, Rational Decision-Making in Business Organizations (1978)](https://www.nobelprize.org/uploads/2018/06/simon-lecture.pdf)

His Nobel lecture traces how real organizations cope with limits to human rationality through search, satisficing and structure. It grounds the argument that we must choose how to think, not pretend we can evaluate every possibility.

[Read the guide](https://www.ironstoneadvisory.com/insights/field-notes-essays/the-work-of-thinking-in-the-age-of-agents/herbert-simon-attention-decisions-design)

### [Herbert A. Simon, The Sciences of the Artificial (1969; third edition 1996)](https://mitpress.mit.edu/9780262537537/the-sciences-of-the-artificial/)

Simon's account of designed systems connects computation, human cognition and the purposeful construction of our environment. For today's AI practitioners, it shifts the learning objective from mastering a tool to designing a better system.

[Read the guide](https://www.ironstoneadvisory.com/insights/field-notes-essays/the-work-of-thinking-in-the-age-of-agents/herbert-simon-attention-decisions-design)

### [John Dewey, How We Think (1910)](https://www.gutenberg.org/ebooks/37423)

A foundational work on teaching reflective inquiry rather than memorizing conclusions. Dewey's ideas are an excellent starting point for designing an AI-assisted learning practice.

[Read the guide](https://www.ironstoneadvisory.com/insights/field-notes-essays/the-work-of-thinking-in-the-age-of-agents/dewey-how-we-think)

### [Charles S. Peirce, The Fixation of Belief (1877)](https://peirce.org/writings/p107.html)

Peirce examines how belief settles, including through authority and stubbornness, and why inquiry requires a reality beyond our preferences. Compare his account with a machine that searches for evidence only after choosing a conclusion.

[Read the guide](https://www.ironstoneadvisory.com/insights/field-notes-essays/the-work-of-thinking-in-the-age-of-agents/peirce-fixation-of-belief)

### [Dan Shapiro, Search Smuggling (2026)](https://www.danshapiro.com/blog/2026/12/search-smuggling/)

The investigator documents many agent searches contaminated by guessed answers. A useful reminder to inspect how evidence was gathered, not merely whether the citations are genuine.

[Read the guide](https://www.ironstoneadvisory.com/insights/field-notes-essays/the-work-of-thinking-in-the-age-of-agents/shapiro-search-smuggling)

### [Sharma et al., Towards Understanding Sycophancy in Language Models (2023/2024)](https://www.anthropic.com/research/towards-understanding-sycophancy-in-language-models)

The authors test assistants' tendency to align with users' beliefs rather than truth. It provides empirical motivation for my colleague's request that his assistant challenge assumptions.

[Read the guide](https://www.ironstoneadvisory.com/insights/field-notes-essays/the-work-of-thinking-in-the-age-of-agents/sharma-understanding-ai-sycophancy)

### [Meincke et al., Persuading Large Language Models to Comply with Objectionable Requests (2026)](https://gail.wharton.upenn.edu/research-and-insights/persuading-llms-objectionable-requests/)

The expanded study examines sensitivity to social persuasion across three models. It is a separate phenomenon from factual agreement, but illustrates why authority, confidence and rhetoric should not be confused with evidence.

[Read the guide](https://www.ironstoneadvisory.com/insights/field-notes-essays/the-work-of-thinking-in-the-age-of-agents/meincke-ai-persuasion-and-judgment)

### [Lee et al., The Impact of Generative AI on Critical Thinking (CHI 2025)](https://www.microsoft.com/en-us/research/publication/the-impact-of-generative-ai-on-critical-thinking-self-reported-reductions-in-cognitive-effort-and-confidence-effects-from-a-survey-of-knowledge-workers/)

A survey of 319 knowledge workers describes how verification, integration and supervision become part of AI-assisted work. Its self-report design constrains causal conclusions, making it a useful example of precisely the critical reading advocated here.

[Read the guide](https://www.ironstoneadvisory.com/insights/field-notes-essays/the-work-of-thinking-in-the-age-of-agents/lee-generative-ai-critical-thinking)

**Source and editorial note:** I’m a consultant. I use AI tools to turn ideas into things and explore systems with friends and colleagues. This Field Note grew out of a private conversation with a colleague I’ve kept anonymous. AI helped with the editing. The interpretations and predictions are mine.

---

IRONSTONE ADVISORY / [Field Notes & Essays](https://www.ironstoneadvisory.com/insights/field-notes-essays) Confabulamur, ergo sumus. We converse, therefore we are.
