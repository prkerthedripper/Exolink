# Related Technologies

> **Status:** Research survey — the technologies described here are existing work by other people. EXOMIND builds none of them yet.

EXOMIND sits at the intersection of several fields that are each active on their own: speech interfaces, language-model agents, autonomous computer operation, wearable hardware, personal knowledge management, and agent security. This document surveys what already exists in each, states what EXOMIND proposes to borrow, and is explicit about the parts of the concept that are not new.

A note on sourcing: consumer assistant products change their names, features, and pricing faster than any document can track, so this survey cites research papers, peer-reviewed venues, and dated reporting rather than marketing pages. Where a claim depends on a vendor's own announcement, the source is labeled as such.

## 1. Traditional voice assistants

The first generation of voice assistants — Amazon Alexa, Apple Siri, Google Assistant — established the interaction primitive EXOMIND depends on: a wake action, a spoken request, a short spoken answer. They also established its limits. The dominant pattern is intent classification against a fixed catalog of skills: the assistant maps an utterance to one of a few thousand predefined actions and fills slots.

That architecture is reliable inside its catalog and brittle outside it. "Turn off the kitchen lights" works; "cancel the thing I agreed to on Tuesday and tell the people coming" does not, because it is not one intent but a small plan involving a calendar, a message thread, and a judgment call.

The relevant lesson for EXOMIND is that voice is a durable input modality with a low tolerance for latency and a high tolerance for brevity. Users speak in short, context-dependent fragments and expect an answer within a second or two. Any system that introduces a planning loop between speech and response must budget for that expectation explicitly, or it will feel broken even when it is correct.

## 2. Speech recognition and synthesis

Modern speech recognition is largely a solved-enough problem in quiet conditions and an unsolved one in noise. The Whisper work by Radford et al. demonstrated that a single model trained on 680,000 hours of weakly supervised multilingual audio generalizes across benchmarks without dataset-specific fine-tuning, and approaches human accuracy and robustness [4]. That result is the reason a small team can plausibly build a voice interface today: the acoustic layer can be treated as a component rather than a research program.

Two caveats matter for a pocket device. First, the model sizes that achieve the best accuracy are not free to run; there is a real trade between on-device latency and privacy on one side and accuracy on the other. Second, recognition accuracy on short, domain-specific, proper-noun-heavy requests — "the water-treatment assignment," "the exomind repo" — is worse than benchmark numbers suggest, and personal vocabulary adaptation is a genuine engineering requirement rather than a nice-to-have.

## 3. Language-model agents

The shift from assistants to agents is the shift from classification to planning. An agent receives an objective, decomposes it, selects tools, observes results, and iterates. This is the pattern EXOMIND's Core is proposed to implement.

Two production examples define the current state of the art in *computer operation*. Anthropic released computer use in public beta with Claude 3.5 Sonnet in October 2024, letting a model look at screenshots and move a cursor, click, and type — while describing the capability as experimental and error-prone [7]. OpenAI's Computer-Using Agent, powering the Operator research preview in January 2025, reported 38.1 percent success on OSWorld for full computer-use tasks, 58.1 percent on WebArena, and 87 percent on WebVoyager [5][6].

Those numbers are the most useful thing in this document. A system that succeeds on roughly four in ten full desktop tasks is a system that requires verification, retry, and a human in the loop; it is not a system that can be trusted to act unattended on consequential operations. Any honest architecture has to be built around that failure rate, not around the aspiration that the next model will fix it.

## 4. Autonomous computer operation and desktop automation

Beneath the model layer, desktop automation is an old and fragile craft. Accessibility APIs, window managers, and application scripting interfaces differ across operating systems and change between versions. Browser automation through tools such as Playwright is more stable because the browser is a controlled environment, but it still breaks when a site changes its markup.

The practical consequence: automation reliability is a function of the *surface* being automated, and the most reliable surfaces are explicit APIs. A design that prefers a declared tool over a screenshot-and-click loop will be more reliable, more auditable, and cheaper — at the cost of coverage. EXOMIND's Connect layer is proposed to prefer declared integrations and use computer operation as a fallback, with the fallback's lower reliability reflected in its permission level.

## 5. Wearable AI hardware

The last three years provide a compact natural experiment in what happens when a voice-first AI device meets a real market.

Humane's AI Pin launched in April 2024 to poor reviews, reportedly saw returns outpacing sales, and in February 2025 the company sold most of its assets to HP for $116 million and shut the Pin's service down, leaving purchased devices non-functional [8][9]. Rabbit's R1, announced at CES 2024 and sold at $199, drew criticism for shipping with unfinished features and unreliable integrations; it remains on sale with the company pivoting toward licensing its software [10][11].

The pattern in both cases is not that the hardware was disliked. It is that the device asked users to accept a worse interface than the phone in their pocket in exchange for a promise about future capability. Latency, battery life, and the number of things the device could actually do were each individually survivable and collectively fatal.

The counterexample is instructive in the other direction. Meta's Ray-Ban Display glasses, launched in September 2025 at $799 with a neural wristband for input, succeeded by pairing a familiar object (glasses) with a narrow, immediately useful capability rather than proposing to replace the phone [13]. And Limitless, which built an always-recording pendant with a strong memory premise, was acquired by Meta in 2025; the pendant continues for existing customers while new sales stopped [12].

The design lesson EXOMIND takes: a small device should be an *input and presence* accessory to a system that already works, not a standalone computer that must justify itself every time it is used.

## 6. Human-computer interaction research

The intellectual lineage is old and well documented. Vannevar Bush's 1945 essay described a device in which a person "stores all his books, records, and communications" and which acts as "an enlarged intimate supplement to his memory" [1]. Mark Weiser's ubiquitous computing work argued that the most profound technologies disappear into everyday life, and that computation should be distributed into the environment rather than concentrated in a beige box on a desk [2][3].

EXOMIND is closer to Bush's memex than to Weiser's disappearing computation: it proposes a personal, queryable store of one's own material, accessed through a physical object. The difference from both is that the store is now active — it can be *acted upon*, not merely consulted — which is precisely where the security literature becomes relevant.

## 7. Personal knowledge systems and local-first software

Personal knowledge management has converged on a set of practices: plain-text or markdown files, bidirectional links, local storage, and a graph of notes. The associated tooling ecosystem is large and the important architectural claim is the one made by the local-first software essay: that users should retain ownership and control of their data even when collaboration features exist, with the data living primarily on the user's own devices [21]. The essay, published at Onward! 2019, formalizes this around seven ideals including fast local operation, multi-device access, offline work, and long-term preservation.

EXOMIND's Memory subsystem is proposed to follow that stance: the index is local by default, documents are the user's files in their original locations rather than an ingested copy, and cloud inference is an explicit per-request choice rather than an architectural assumption.

## 8. Brain-computer interfaces — and why EXOMIND is not one

Implanted BCIs are the most technically impressive and least relevant adjacent field. Neuralink has published accounts of trial participants controlling cursors through attempted movement, with 21 participants enrolled across its trials as of January 2026 [16]. Synchron's Stentrode is implanted through the jugular vein rather than through the skull, and has been in clinical trials aimed at restoring communication for people with paralysis [15]. MIT Technology Review's 2025 assessment described the field as facing a critical test as trials expand toward products [14], and in November 2026 WIRED reported that Synchron had paused trials of its second-generation device after it underperformed in early participants [17].

**EXOMIND is not a brain-computer interface.** It does not read neural signals, requires no implant or surgery, and makes no claim about decoding intention from brain activity. It captures *speech*, which is a deliberate, external, culturally universal act. This distinction is stated prominently because conflating a voice device with a BCI would misrepresent both the technology and its risks.

The BCI field is nonetheless relevant in one respect: it demonstrates how much of the value of a direct interface comes from *reducing the gap between intention and action*, which is the framing EXOMIND borrows without borrowing the mechanism.

## 9. Agent security and privacy

The security literature for LLM-integrated systems is younger than the capability literature and considerably less comfortable. Greshake et al. showed in 2023 that an LLM-integrated application can be compromised by instructions embedded in content it retrieves — a web page, a document, an email — rather than by the user's own prompt [18]. This *indirect* prompt injection is the central threat to any system that acts on retrieved material, and EXOMIND's entire premise is acting on retrieved material.

The OWASP GenAI LLM Top 10, in its 2026 edition published August 4, 2026, ranks prompt injection first, sensitive information disclosure second, and excessive agency third, with vector and embedding weaknesses and improper output handling also listed [19]. "Excessive agency" is worth naming directly: the risk is not only that an agent is manipulated, but that it was given more capability than the task required in the first place.

The Model Context Protocol has become a common way to expose tools to models, with a specification covering tools, resources, and prompts and an explicit security section on trust and safety [20]. MCP makes integration easier and simultaneously enlarges the attack surface: every connected server is a party that can offer a tool with a misleading description. EXOMIND's Connect layer is proposed to treat every integration as untrusted input and every tool description as a claim to be verified against policy.

## What EXOMIND proposes to combine

| Category | Source of the idea | Subsystem it informs |
| --- | --- | --- |
| Push-to-talk voice interaction | First-generation assistants, ASR research [4] | Pocket Interface, Mobile Bridge |
| Objective decomposition and planning | LLM agent research and production agents [5][6][7] | Core |
| Tool use with declared capabilities | MCP [20], function-calling interfaces | Connect, Executor |
| Computer operation as a fallback | Computer-use models [5][7] | Desktop Agent |
| Persistent personal context | Memex [1], local-first software [21] | Memory |
| Ambient, low-friction computing | Ubiquitous computing [2][3] | Pocket Interface, Control Center |
| Narrow, useful wearable form factor | Wearable market evidence [8]–[13] | EX-01 industrial design |
| Least privilege and approval gates | Agent security literature [18][19] | Sentinel |
| Reduced intention-to-action distance | BCI framing, without the implant [14]–[17] | Whole-system objective |

## What is not claimed

EXOMIND does not claim to be the first personal assistant, the first AI wearable, the first agentic system, or scientifically novel in any component. Every capability in the proposal has a prior art in the table above. What is proposed as distinctive is the *combination*: a deliberately narrow physical interface, a persistent personal memory, a permission model that treats autonomous action as the default risk, and a local-first data stance.

Whether that combination is novel enough to matter is a question for evidence, not assertion. The project's research objectives are written to be falsifiable for exactly that reason.

## References

1. Vannevar Bush, "As We May Think," *The Atlantic Monthly*, July 1945. <https://www.theatlantic.com/magazine/archive/1945/07/as-we-may-think/303881>
2. Mark Weiser, "The Computer for the 21st Century," *Scientific American* 265(3), September 1991. <https://www.scientificamerican.com/article/the-computer-for-the-21st-century>
3. Mark Weiser, "The Computer for the 21st Century," *ACM SIGMOBILE Mobile Computing and Communications Review* 3(3), 1999. <https://dl.acm.org/doi/10.1145/329124.329126>
4. Alec Radford, Jong Wook Kim, Tao Xu, Greg Brockman, Christine McLeavey, Ilya Sutskever, "Robust Speech Recognition via Large-Scale Weak Supervision," *Proceedings of the 40th International Conference on Machine Learning*, PMLR 202:28492–28518, 2023. <https://proceedings.mlr.press/v202/radford23a.html>
5. OpenAI, "Computer-Using Agent," 23 January 2025. <https://openai.com/index/computer-using-agent>
6. OpenAI, "Introducing Operator," 23 January 2025. <https://openai.com/index/introducing-operator>
7. Anthropic, "Developing a computer use model," 22 October 2024. <https://www.anthropic.com/news/developing-computer-use>
8. Reuters, "AI startup Humane to wind down wearable pin business, sell assets to HP," 19 February 2025. <https://www.reuters.com/markets/deals/ai-startup-humane-wind-down-wearable-pin-business-sell-assets-hp-2025-02-19>
9. TechCrunch, "Humane's AI Pin is dead, as HP buys startup's assets for $116M," 18 February 2025. <https://techcrunch.com/2025/02/18/humanes-ai-pin-is-dead-as-hp-buys-startups-assets-for-116m>
10. The Verge, "Rabbit R1 review: an unfinished, unhelpful AI gadget," 2 May 2024. <https://www.theverge.com/2024/5/2/24147159/rabbit-r1-review-ai-gadget>
11. WIRED, "Revisiting the 3 Biggest Hardware Flops of 2024," 27 December 2024. <https://www.wired.com/story/revisiting-the-three-biggest-flops-of-2024/>
12. Limitless, statement on acquisition by Meta, 2025. <https://www.limitless.ai/>
13. Meta Quest Blog, "Meta Ray-Ban Display: Breakthrough AI Glasses Available Now," September 2025. <https://www.meta.com/blog/meta-ray-ban-display-ai-glasses-connect-2025>
14. Antonio Regalado, "Brain-computer interfaces face a critical test," *MIT Technology Review*, 1 April 2025. <https://www.technologyreview.com/2025/04/01/1114009/brain-computer-interfaces-10-breakthrough-technologies-2025>
15. Synchron, product and clinical trial overview. <https://www.synchronbci.com/>
16. Neuralink, "Two Years of Telepathy," 28 January 2026. <https://neuralink.com/updates/two-years-of-telepathy/>
17. WIRED, "Synchron Pauses Trials of Its Brain Implant Due to Performance Issues," 12 November 2026. <https://www.wired.com/story/synchron-pauses-trials-of-its-brain-implant-due-to-performance-issues>
18. Kai Greshake, Sahar Abdelnabi, Shailesh Mishra, Christoph Endres, Thorsten Holz, Mario Fritz, "Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection," arXiv:2302.12173, 2023. <https://arxiv.org/abs/2302.12173>
19. OWASP GenAI Security Project, "OWASP GenAI LLM Top 10 2026," published 4 August 2026. <https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026>
20. Model Context Protocol, specification. <https://modelcontextprotocol.io/specification>
21. Martin Kleppmann, Adam Wiggins, Peter van Hardenberg, Mark McGranaghan, "Local-first software: you own your data, in spite of the cloud," *Onward! 2019*. <https://www.inkandswitch.com/local-first/>

## Related documents

- [Technical challenges](technical-challenges.md)
- [Research objectives](research-objectives.md)
- [System overview](../architecture/system-overview.md)
- [Threat model](../security/threat-model.md)
- [Vision](../../VISION.md)
