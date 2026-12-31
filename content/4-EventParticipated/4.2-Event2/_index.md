---
title: "The Software Factory"
date: 2026-12-19
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Report on "The Software Factory: What will future engineers do when AI writes the code?"

| Item | Details |
| --- | --- |
| Event name | The Software Factory: What will future engineers do when AI writes the code? |
| Date and time | 09:00, Saturday 19 December 2026 |
| Location | AWS office, Floor 26, Bitexco Financial Tower, Sai Gon Ward, Ho Chi Minh City |
| Organiser | Durrow Jones and First Cloud AI Journey (FCAJ) |
| Role | Attendee |

Event post: [AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2371811303583828/)

### Purpose of the event

A talk for technology students on one question: as AI agents take over more of the programming, what must engineers be good at to stay in control of the software they ship?

### Speakers

- **Durrow Jones**: presented the Software Factory model
- A surprise guest speaker joined the Q&A

### Key takeaways

- **From coding assistant to "software factory".** The path runs from AI-assisted coding (AI suggests snippets), to agentic development (an agent completes a whole task), to the Software Factory and the Dark Factory. At the far end, agents, orchestration, verification and people run as one system, rather than one person chatting with one tool.
- **Three skills for the next generation of engineers.** Engineers may write less code but need to be better at three things: **Systems Thinking** (seeing the whole system and how its parts affect each other), **Engineering Judgement** (telling when AI output is right and when it only looks right) and **System Ownership** (being responsible for the running system, including the parts AI wrote).
- **Look at practice, not hype.** The talk compared how teams such as Stripe, Shopify and OpenAI bring agents into their workflow, with views from Anthropic and The Pragmatic Engineer. What they share is that none of them drop verification; they invest more in tests, review and observability.
- A Q&A with the guest speaker and networking with other students at the AWS office.

### Lessons and how they apply to the project

- **Our team already ran a small "factory" without naming it.** In the project each AI tool had its own role: one main agent planned and wrote code, another could only review (it was not allowed to change code), and a third handled the interface within a given scope. These role rules are written down in the repository. After this talk I see that as the orchestration part of a Software Factory, and that the boundaries between roles matter more than the number of tools.
- **Engineering judgement cannot be handed to AI.** I rejected several AI-proposed interface designs because they looked like template dashboards, and AI review findings also had to be checked before anything was fixed. The Heartbeat alarm bug (chapter 5.7) is the clearest example: the configuration looked reasonable, and only cutting the real data source showed the alarm was four hours late.
- **System ownership.** As repository owner I approved each phase, set the deploy-turn rule and merged branches into the integration build. Whoever or whatever wrote the code, the reviewer still has to understand it and answer for it when the stack misbehaves.
- What I want to do better: write tests and acceptance criteria before handing work to AI, so checking is faster than rereading every line.

### Check-in photo

![Check-in photo, 19 December 2026](/images/4-Event/event2.jpg)

*Me (circled in red) with a friend at the AWS office.*

![Session From Coding Agents towards the Software Factory](/images/4-Event/event2-talk.jpg)

*Me (circled in red) during the session "From Coding Agents towards the Software Factory".*
