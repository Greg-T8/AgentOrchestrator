# Agent Orchestration trial

A public trial of agent orchestration tools. I'm kicking the tires on [Hermes Agent](https://hermes-agent.nousresearch.com/), [T3 Code](https://github.com/pingdotgg/t3code), and a few other options to see what each adds to running coding agents. It is a learning exercise, not a product.

## How the trial runs

- **Hermes Agent** runs self-hosted on a single Ubuntu VM in a home lab. It handles scheduled work, memory, and Telegram messaging.
- **One bounded coding task** from a separate application, the News Aggregator, runs twice: once with Hermes coding on its own, and once through T3 Code. The results are compared against [criteria agreed in advance](docs/benchmark-criteria.md).
- **GitHub issues** in this repository hold every decision and task, so the work can be followed in the open.

## Where to look

- [The map](https://github.com/Greg-T8/AgentOrchestrator/issues?q=label%3Awayfinder%3Amap): the route to the pilot and the decisions behind it.
- [The project board](https://github.com/users/Greg-T8/projects/8): every ticket by status, area, and dependency.
- [GLOSSARY.md](GLOSSARY.md): the project vocabulary.
- [docs/adr/](docs/adr/): architecture decision records.

## Status

The foundation is in place: the Hermes runtime, messaging, backup restore, memory, a diagnostics skill, and a daily scheduled health report. Planning is finished. The setup work before the pilot follows [docs/setup-order.md](docs/setup-order.md) and is tracked on [Pilot setup](https://github.com/Greg-T8/AgentOrchestrator/issues/32).
