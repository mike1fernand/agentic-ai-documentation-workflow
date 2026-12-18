# DocPilot Studio

**An agentic AI workflow application for technical documentation**

> **Public demonstration only.** This README illustrates the workflow with a real example. The full application, source code and internal agent instructions remain private to protect them from unauthorized copying. This repository contains no runnable version of Studio.

DocPilot Studio helps technical writers turn a brief into a reviewed Markdown guide. It keeps the source passages, editorial decisions and approved text together so an author can see what supports an instruction and decide when it is ready to publish.

## From a brief to an approved guide

An earlier test used Studio’s Live mode with the OpenAI API. The brief asked for a one-section guide for beginners who already had the Kubernetes settings page open in Rancher Desktop 1.25. It called for the exact setting, its effect on the application and what happens to existing resources.

**Approved output from the test**

> **Enable Kubernetes in Rancher Desktop 1.25**
>
> To enable Kubernetes in Rancher Desktop 1.25, select the **Enable Kubernetes** checkbox on the open Kubernetes settings page.
>
> Rancher Desktop restarts when you enable or disable Kubernetes. If you disable Kubernetes, existing resources are not deleted. They become available again when you re-enable Kubernetes.

The [Rancher Desktop 1.25 manual](https://docs.rancherdesktop.io/1.25/ui/preferences/kubernetes/) documents these effects. The test covered the documentation workflow and export. It did not run Kubernetes.

**What happened during review**

- Asking what happens to existing resources produced an explanation and left the draft unchanged.
- A request to remove a repeated “again” in the last sentence produced a proposed edit. The previous wording stayed in place until the edit was applied.
- Studio rechecked the revised section and required fresh approval. The exported Markdown matched the copy inside the ZIP archive.

## The six stages

| Stage | What Studio does | What the author does |
| --- | --- | --- |
| Planning | Identifies the audience, starting point and intended result. | Clarifies requirements and starts Research. |
| Research | Checks sources, records supporting passages and identifies gaps. | Can inspect findings, ask questions or suggest a source. |
| Outline | Organizes supported material into sections, subsections and points to cover. | Requests changes or accepts the outline to begin Writing. |
| Writing | Drafts and reviews one section at a time. | Requests edits or accepts each section. |
| Reviewing | Checks the assembled guide after the last section is accepted. Rechecks affected sections after edits. | Reviews the complete guide and approves the final text. |
| Finalization | Prepares the approved documents for download. | Saves Markdown files individually or in a ZIP archive. |

## How the agents work together

The Windows application runs a local browser interface. A Python controller coordinates three AI roles through the OpenAI API. The **writer** identifies what the guide needs to explain, the **researcher** checks the evidence, and the **reviewer** checks the draft against the requirements and sources. The writer evaluates the reviewer’s feedback and revises the draft before the author sees it.

The researcher can consult Rancher Desktop and Kubernetes manuals through a read-only Model Context Protocol (MCP) server. For custom Live tasks, Studio can also search approved publishers’ documentation when a relevant fact is missing.

If a procedure lacks support, Studio can leave it out, identify the omission and continue with the supported material. Some problems, such as damaged source records, still require attention. Studio does not run the documented commands on the reader’s computer. The author remains responsible for testing product behavior.

## Project and access

[@mike1fernand](https://github.com/mike1fernand) designed the documentation workflow, specified the author approval steps and evaluated Studio with documentation tasks. Development used AI-assisted coding.

You can request a walkthrough or workflow diagram from the maintainer through the **Issues** tab. Requests are public, so leave out confidential information.

## Rights

All rights reserved in the original DocPilot Studio source code. This overview grants no permission to reuse, modify or redistribute that code. Third-party materials remain subject to their respective terms.
