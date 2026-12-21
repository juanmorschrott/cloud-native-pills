---
title: "Software factory: you can only automate what you already know how to do"
description: "What lies behind the buzzword, why it demands expertise in the process you automate, and a small factory built with the Claude Agent SDK that turns Linear tickets into pull requests."
pubDatetime: 2026-12-21T12:00:00+01:00
tags: [AI-Engineering, Agents, Python]
level: intro
readingTime: 5
---

Lately it's hard to read anything about AI-assisted development without running into the term _software factory_. Newsletters, teams explaining how their agents ship code to production, vendors already selling their own. It made me curious: is this really something new, or a new name for something we already know?

Today I'd like to share what I've understood, the conclusion I've reached, and the small experiment I built to test it.

## What is a software factory?

The term isn't new. Bob Bemer proposed it in 1968 and, in the 1970s, companies like Hitachi and SDC built their own "software factories". Interestingly, those factories relied more on standardised practices and team training than on automation.

In its current form, a software factory is an assembly line for software changes: a ticket goes in one end and a reviewed _pull request_ comes out the other. Along the way, AI agents analyse the request, write a specification, implement the change and check it. People decide at the points that matter: what gets built and what reaches production.

Two variants are usually distinguished:

- **"Light" factory**: people stay in the loop, approving the work and reviewing the code.
- **"Dark" factory**: code reaches production without anyone reading it, and trust is placed in tests and automated validation.

## You need to be an expert in what you want to automate

After reading quite a bit on the subject, my conclusion is simple: **a software factory can only automate a process you already master**.

The agent doesn't know what makes a good ticket, what a specification should include, which conventions your project follows or when a change is really finished. All of that has to be written down: in an `AGENTS.md`, in testable acceptance criteria, in the tests and in a CI that validates every change. The factory doesn't bring that knowledge; it executes it faster.

If you can't do the work well by hand, the factory will just produce mediocre code at a higher speed. Deep down, it's the same lesson the 1970s factories left behind: they worked thanks to their engineering practices, not the assembly line.

## My small factory

To really understand it, I built [Custom Software Factory](https://github.com/juanmorschrott/custom-software-factory): a minimal factory, meant as a proof of concept, but functional. It's written in Python with the [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview), runs with Docker Compose and works with Linear (or Jira) tickets on any GitHub repository.

<pre class="mermaid" aria-label="A ticket labelled factory goes through the triage agent; a person approves it; the implementer agent changes the code; the factory opens a pull request that a person reviews and merges.">
flowchart TD
    Ticket["Linear ticket labelled factory"] --> Triage["Triage agent: reads the repository and writes the spec"]
    Triage --> Approve{"Approved by a person?"}
    Approve -- "No" --> Drop["Dropped, or more information requested"]
    Approve -- "Yes" --> Implement["Implementer agent: changes the code and runs the checks"]
    Implement --> PR["The factory commits, pushes and opens the pull request"]
    PR --> Review{"Human review?"}
    Review -- "Merged" --> Done["Ticket done"]
    Review -- "Closed unmerged" --> Approve
</pre>

Let's walk through a ticket's journey:

1. **Intake:** an orchestrator polls Linear and picks up tickets labelled `factory`.
2. **Triage:** a read-only agent studies the repository (its `AGENTS.md`, the README and the affected code) and leaves a specification with acceptance criteria on the ticket, or the questions it needs answered.
3. **Approval:** a person decides whether it gets built by changing a label. Without that decision, the factory does nothing.
4. **Implementation:** another agent works on a clean checkout of the repository, follows its conventions and runs its checks.
5. **Delivery:** the factory's code, not the agent, commits, pushes and opens the _pull request_. When a person merges it, the ticket is closed.

A few decisions I consider key:

- **The orchestrator is deterministic:** agents propose and return structured results (validated JSON), but only code moves tickets and publishes changes.
- **Least privilege:** each agent only gets the tools it needs and can't leave its checkout of the repository.
- **Stack-agnostic:** the factory knows nothing about Java or Python. It learns each project by reading its own repository.

To try it out I chose [api-rest](https://github.com/juanmorschrott/api-rest), a microservices project with Spring Boot and React. Its first two tickets were precisely the ones that prepare the ground: adding CI and adding an `AGENTS.md`. The triage agent spotted details on its own, such as one of the services lacking the Maven Wrapper, and each analysis cost just a few cents.

## Security: treat the agent as potentially hostile

The implementer reads tickets, code and logs that cannot be trusted, and any of them can hide malicious instructions. That's why security does not rely on the prompt, but on code and the operating system, in layers:

- **A bubble per command:** every agent command runs in a [bubblewrap](https://github.com/containers/bubblewrap) sandbox, built into the Claude Agent SDK, with no secrets, network only to package registries (never GitHub) and writes only to its copy of the repository. If the bubble cannot start, the agent does not run.
- **Confined tools:** a _hook_ prevents reading or writing outside the repository copy.
- **Untouchable `.git`:** it is read-only for the agent, and the factory runs git with _hooks_ disabled, so nothing the agent leaves behind later runs with the factory's permissions.
- **Secrets out of reach:** the agent's environment holds no credentials, and the GitHub token is passed to each git command without ever being written to disk.
- **Least privilege:** triage only reads, and only the orchestrator writes to Linear and GitHub.
- **A constrained container:** Docker's seccomp profile plus just what is needed to create the bubbles, instead of running unconfined.

The lesson: **neither a prompt nor a regular expression is a security boundary**. The details are in the [project's README](https://github.com/juanmorschrott/custom-software-factory#security-model).

## What I learned

Building the factory was the easy part. The hard, and valuable, part is everything around it: describing the project well, defining when a change is done and having reliable checks. That is precisely the expertise you can't automate.

The code and instructions for trying it are on [GitHub](https://github.com/juanmorschrott/custom-software-factory).

## References

- [What's a "software factory" anyway?](https://newsletter.pragmaticengineer.com/p/what-is-a-software-factory), by Gergely Orosz: the history of the term, from 1968 to today's agents.
- [Software Factories, Light and Dark](https://addyosmani.com/blog/software-factories/), by Addy Osmani: factories with and without people in the loop, and the risk of no longer understanding the code.
- [How StrongDM's AI team build serious software without even looking at the code](https://simonw.substack.com/p/how-strongdms-ai-team-build-serious), by Simon Willison: a real-world "dark" factory.
- [Factory concepts and practices in software development: an historical overview](https://dspace.mit.edu/handle/1721.1/47992), by Michael A. Cusumano (MIT): the original software factories.
- [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview): the foundation of the factory's agents.
