# Savas Tutumlu

Software engineer at **[Stratagem Systems](https://stratagem-systems.com/)**. I build web and mobile products, AI integrations, and tools that make everyday workflows easier.

My work spans the interface, application logic, and supporting services. Most of my product code lives in private repositories; the case studies below explain selected implementations without publishing that source.

## Selected work

| Project | What I built | Read more |
| --- | --- | --- |
| Document capture & async analysis | Camera capture, cropping, ordered uploads, and job tracking integrated with an assessment portal. | [Case study](case-studies/document-capture.md) |
| Legal research & drafting | Structured document ingestion, exact and semantic retrieval, streaming research, and an editable drafting workspace. | [Case study](case-studies/research-workspace.md) |
| Mobile AI journal | Voice capture, reference-assisted interpretation, background media generation, and optional social matching. | [Case study](case-studies/mobile-ai-journal.md) |

Each case study includes an architecture diagram and explains the implementation decisions behind the workflow.

## Open source

**[Repository Visibility Audit](https://github.com/savastutumlu95/repo-visibility-audit)** — a read-only Python CLI that checks which repositories in your GitHub account are public. Includes JSON output and an allowlist check for automation.

## What would your seventh test check?

In this code review exercise, two requests share a job that fails. One caller clears the cache. The other is still logging the error when a retry creates ticket `#401`.

Two proposed patches pass the same six tests. In the first, the slow caller finally runs this line.

```js
jobs.delete(eventId)
```

**If the same event arrives again, do you get `#401` or a new ticket?**

[Run the seventh test](https://savastutumlu.com/tr/akademi/ekip/en/) or [download the single Node.js file](https://savastutumlu.com/tr/akademi/ekip/en/#file). It uses fictional tickets and runs locally with Node.js 22 or newer and no extra packages.

<details>
<summary>See the fix</summary>

The old handler deletes the retry’s result. The next delivery opens `#402`. Check which promise owns the entry before removing it.

```js
if (jobs.get(eventId) === failed) jobs.delete(eventId)
```

That protects this in-memory cache in one process. Two workers with separate caches can still write twice.

</details>

I teach code review with AI agents. [Bring your own bug to a private lesson or try the exercise with your team](https://savastutumlu.com/tr/akademi/ekip/en/#lesson).

## Working with me

I work with TypeScript, JavaScript, Python, React, and mobile application tooling. I care about clear interfaces, maintainable code, and checking that the complete workflow behaves as intended.

[Stratagem Systems](https://stratagem-systems.com/) · [LinkedIn](https://linkedin.com/in/savas-tutumlu) · [GitHub](https://github.com/savastutumlu95)
