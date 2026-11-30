# IF.Link Team Agent

> **Archive notice (2026-11-30):** IF.Link's production Team Agent has migrated to [IF.Platform](https://github.com/IF-Link-Tech-Team/IF.Platform) and [IF.Loom v2](https://github.com/IF-Link-Tech-Team/IF.Loom). This DSH-based implementation is retained as a research prototype and migration reference, not as the active IF.Link production runtime. See the [migration and verification record](https://github.com/IF-Link-Tech-Team/AI-Native-Organization-Infra/blob/main/docs/06-implementation-and-verification.md).
>
> **Research prototype for reference only, not an official DeepSeek product.** This code grew out of our team's day-to-day development work, with much of the engineering done by coding agents. Treat it as research code, not production-ready software. It may still contain bugs, and its coding style and engineering practices may be inconsistent. Review and adapt it before using it in your own environment.
>
> We have adapted it for publication, so it is not identical to our internal version or the implementation described in *Exploring Super-agent Design: Towards a More Autonomous Agent System*. Some designs discussed in the article are directions for future development and are not implemented in this prototype.
>
> The package name stays `dsh-superagent` for compatibility with the DSH bundle and the state directory; the panel calls it **IF.Link Team Agent**.

IF.Link Team Agent is a proactive team agent for one GitHub repository and, optionally, Feishu, packaged as a bundle for [DeepSeek Harness](https://www.deepseek.com/en/harness/). It listens to GitHub and, optionally, Feishu. When someone allowed asks the agent for work, it opens a work item, works on it in its own agent session and directory, and answers in the original conversation, for example with a pull request. A web panel shows what needs a person.

It is also a way of working with an agent: **take as little human attention as possible, and give as much value as possible.** An agent that can act for a whole team can also waste a whole team's attention, so it acts only when asked or when a rule the team wrote allows it, and speaks only when someone must act or can use a result. [docs/000-philosophy.md](docs/000-philosophy.md) explains the principle and what it asks of the operator.

## Setup

Setup has many steps, so an agent does it with you. Ask your coding agent:

> Read SETUP.md in this repository and set up dsh-superagent with me.

It asks one short question at a time, shows the full plan once, and then installs and configures everything. [SETUP.md](SETUP.md) is what it follows.

## Documentation

Read the numbered documents in order; each builds only on the ones before it.

- [000 Philosophy](docs/000-philosophy.md)
- [001 Domain model](docs/001-domain.md)
- [002 Authorization](docs/002-authorization.md)
- [003 Execution](docs/003-execution.md)
- [004 Prompts](docs/004-prompts.md)
- [005 Panel](docs/005-panel.md)
- [006 Deployment](docs/006-deployment.md): manual setup, configuration, upgrades and troubleshooting
- [007 Architecture](docs/007-architecture.md)
- [008 Cookbook](docs/008-cookbook.md): adding a Source
- [009 DSH primer](docs/009-dsh-primer.md): the harness concepts this bundle uses
- [Scheduling map](docs/scheduling-map.md): where the bundle reads the clock, and where it deliberately does not

The names used across code and documents are in [docs/GLOSSARY.md](docs/GLOSSARY.md). To change the code, read [CONTRIBUTING.md](CONTRIBUTING.md) first: it lists the four ends of a setting, the five invariants, and the tests that fail when the paperwork is missing.

## IF.Link practice notes

The [IF.Link](https://iflink.tech/) team adapted this prototype into a Feishu-based team agent for a
several-thousand-person AI community. Their requirements, upgrade plan, memory design and prompt
conventions are collected in [docs/iflink/](docs/iflink/README.md). These are notes on their own
experience, not part of the prototype's documentation.

## Development

`pnpm check` runs the typecheck, the tests and the build.

## License

[MIT](LICENSE)
