# Harsh Nagoriya

Software Development Engineer II at **Amazon Web Services** · Amazon EC2 · Seattle area

[Research](https://harshnagoriya.dev/research.html) · [Google Scholar](https://scholar.google.com/citations?user=cI0ZKq0AAAAJ) · [ResearchGate](https://www.researchgate.net/profile/Harsh-Nagoriya) · [Website](https://harshnagoriya.dev) · [LinkedIn](https://www.linkedin.com/in/harshnagoriya) · [Email](mailto:harsh@harshnagoriya.dev)

## Independent research

I study how agents coordinate when they have different views of the same work. If one agent corrects a spending limit while another is preparing a booking, should the old quote still go through? If a supervisor sees no open tasks, can it safely stop?

**Try the [workflow simulator](https://github.com/harshnagoriya/delegated-workflow-simulator#try-the-failure-case).** In this [five-task example](https://github.com/harshnagoriya/delegated-workflow-simulator/blob/main/study/balance_witness.csv), the supervisor’s counter reaches zero at tick 8. One worker keeps running until tick 20. Run the example with Python 3.12 to see how waiting for the parent report changes the decision.

```sh
git clone https://github.com/harshnagoriya/delegated-workflow-simulator.git
cd delegated-workflow-simulator
python3 reproduce.py --quick
```

### Papers and code

| Paper | Code and examples | Status |
| --- | --- | --- |
| [Semantic Coherence in Agent Memory](https://harshnagoriya.dev/assets/papers/semantic-coherence-2026.pdf) | [Trace which memories stay valid after a correction](https://github.com/harshnagoriya/semantic-memory-coherence) | Published · [DOI](https://doi.org/10.21863/ijdcc/2026.14.1.001) |
| [Memory-Augmented LLM Agents at the Edge](https://harshnagoriya.dev/assets/papers/memory-augmented-llm-agents-2026.pdf) | [Calculate memory costs and test disconnected replicas](https://github.com/harshnagoriya/edge-agent-memory-benchmark) | Published · [DOI](https://doi.org/10.21863/jnis/2026.14.2.001) |
| [Handoff Correctness in LLM Multi-Agent Systems](https://github.com/harshnagoriya/agent-handoff-verification/blob/main/paper/handoff.pdf) | [Check whether a worker still has authority after reassignment](https://github.com/harshnagoriya/agent-handoff-verification) | In press |
| [Coordination Reliability in LLM Multi-Agent Systems](https://github.com/harshnagoriya/multi-agent-coordination-reliability/blob/main/paper/coordination.pdf) | [Distinguish repeated handoffs from verified progress](https://github.com/harshnagoriya/multi-agent-coordination-reliability) | In press |
| [Memory as Distributed State in Multi-Agent LLM Systems](https://harshnagoriya.dev/research.html#distributed-state) | [Test whether a delayed write can undo a deletion](https://github.com/harshnagoriya/distributed-agent-memory) | Accepted |
| [When a Source Changes](https://github.com/harshnagoriya/agent-memory-replay/blob/main/paper/source_changes-public.pdf) | [Replay a correction while a worker is using old data](https://github.com/harshnagoriya/agent-memory-replay) | Author manuscript |
| [When Is a Delegated Agent Workflow Finished?](https://github.com/harshnagoriya/delegated-workflow-simulator/blob/main/paper/delegated-public.pdf) | [Compare eight stopping rules under report delays and loss](https://github.com/harshnagoriya/delegated-workflow-simulator) | Author manuscript |

The first five repositories contain companion implementations and worked examples. The last two include experiments from the manuscripts. My [research page](https://harshnagoriya.dev/research.html) lists the full titles, coauthors, venues and BibTeX citations.

## Engineering

I joined **Amazon EC2** in October 2026. Before that, I was the tech lead for Content Quality at **Worldwide Prime**. I led development of the software that coordinated AI experiments across 18+ marketplaces. I also built a Figma preview service that let teams check localized content before launch, cutting the turnaround from eight weeks to one.

Before Amazon, I built backend services for mobile healthcare applications at **Audere**, supported academic computing and graduate courses at **Arizona State University**, and worked on Ethereum applications at the **Institute for Plasma Research**. My [earlier publications](https://harshnagoriya.dev/research.html#facemask) cover real-time computer vision.

**Tools** · Java, Python, TypeScript, SQL, Spring Boot, AWS, Docker, Kubernetes and Terraform

**Education** · M.S. in Computer Science, Arizona State University (2023) · B.Tech in Information Technology, Dharmsinh Desai University (2021)
