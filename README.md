# Agentic AI Workflow Application for Technical Documentation

This application helps technical writers create and improve documentation using existing sources. The author describes what readers need to accomplish. A **writing agent** plans the guide and drafts the instructions, a **research agent** investigates gaps in the evidence, and a **review agent** independently checks each draft.

The writing agent uses the research findings and review feedback to revise the guide. The author can inspect the sources and request changes at each stage. The workflow requires the author’s approval of the outline, each section and the complete guide.

> **Public demonstration only.** This repository illustrates how the agents collaborate. The full application, source code and agent instructions remain private to protect the implementation.

## How the agents work together

The application coordinates the three agents and keeps the supporting passages and the author’s decisions with each draft. It retrieves relevant documentation through a local **Model Context Protocol (MCP) server**.

During research, the **writing agent** compares the available information with the plan. If guidance is missing or contradictory, the **research agent** investigates a specific question and returns findings, citations and any remaining uncertainty. The writing agent uses those findings to decide which instructions the sources support.

During writing, the **review agent** checks each draft against the requirements, outline and sources without seeing the writing agent’s rationale. The writing agent evaluates the feedback and corrects confirmed problems. The review agent checks each revision before the author receives the section for approval.

```mermaid
sequenceDiagram
    participant R as Research agent
    participant W as Writing agent
    participant V as Review agent
    Note over R,V: The author sets the goal. The writing agent proposes a plan.
    Note over R,V: The application retrieves passages through the MCP server.
    W->>R: Focused question if needed
    R-->>W: Findings, sources and gaps
    Note over R,V: The writing agent proposes an outline for author approval.
    W->>V: Section draft and evidence
    V-->>W: Independent review
    W->>V: Revised section if needed
    V-->>W: Fresh review of revisions
    Note over R,V: The author can accept the section or request changes.
```

## Where the information comes from

In this example, the MCP server provides a searchable collection of **Rancher Desktop and Kubernetes** documentation. Each passage includes its heading, source link and manual version so the agents can check whether the instructions apply to the reader’s environment.

The server also catalogs links and notes from issue trackers, **SUSE Forums** and **Discuss Kubernetes**. These are leads for investigation. The application’s MCP connection selects official manual passages and excludes forum entries. During research, the application can also search approved publishers’ websites for missing information.

Suppose a draft tells readers how to disable Kubernetes but omits the consequences. The [Rancher Desktop 1.25 manual](https://docs.rancherdesktop.io/1.25/ui/preferences/kubernetes/) confirms that Rancher Desktop restarts and retains existing resources. The writing agent can add this information, and the review agent can check that the restart warning appears **before** the step that triggers it.

## How the author guides the work

1. **Planning** — The author defines the audience and task. The writing agent clarifies decisions that affect the instructions and proposes a plan.
2. **Research** — The author starts research. The agents check the sources and can flag and omit unsupported steps while continuing with the supported material.
3. **Outline** — The writing agent can begin the outline automatically when research is complete. The author reviews the proposed sections, subsections and points to cover, then requests changes or approves the outline.
4. **Writing** — The author reviews one checked section at a time, asks questions, requests revisions or accepts the section.
5. **Reviewing** — After the last section is accepted, the application assembles the guide and checks internal links. The writing agent checks for contradictions, omissions and steps in the wrong order. Edited sections require fresh review and approval. The author approves the complete guide.
6. **Finalization** — The author downloads the approved Markdown files individually or in a ZIP archive.

The agents check instructions against documentation. The author remains responsible for testing the procedure in the target environment.

## Tools and technologies

- The **OpenAI API** connects the application to the AI model used for writing, research and review.
- The **local MCP server** provides access to the documentation collection.
- **DocPilot Studio** provides the browser interface authors use on Windows to review drafts and approve changes.

## Project and rights

[@mike1fernand](https://github.com/mike1fernand) designed the workflow, defined the author’s approval steps and evaluated the application. Development used AI-assisted coding.

To request a walkthrough, use the **Issues** tab. Requests are public, so leave out confidential information.

All rights reserved in the application’s original source code. This overview grants no permission to reuse, modify or redistribute that code. Third-party materials remain subject to their respective terms.
