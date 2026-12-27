# Awesome RL Environments [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Simulators and tools for training agents to act in browsers, workplaces and physical environments.

Can an agent learn to check a receipt before approving payment? Start with a small environment where you can change one fact, replay the task and inspect the final ledger. Move to a browser only when navigation is part of the skill.

## Contents

- [Environment interfaces](#environment-interfaces)
- [Task runners and graders](#task-runners-and-graders)
- [Workplace and browser tasks](#workplace-and-browser-tasks)
- [Desktop and mobile interaction](#desktop-and-mobile-interaction)
- [Physical and social simulation](#physical-and-social-simulation)
- [Related lists](#related-lists)
- [About](#about)

## Environment interfaces

- [Gymnasium](https://github.com/Farama-Foundation/Gymnasium) - Define observations, actions and rewards, keeping a genuine terminal outcome separate from a time limit.
- [PettingZoo](https://github.com/Farama-Foundation/PettingZoo) - Model a requester and approver as separate agents that can act in turns or in parallel.
- [Minari](https://github.com/Farama-Foundation/Minari) - Store and revisit offline episodes with their observations, actions and termination flags.
- [MiniGrid](https://github.com/Farama-Foundation/Minigrid) - Test memory and partial observability in small worlds before paying for browser rollouts.

## Task runners and graders

- [Verifiers](https://github.com/PrimeIntellect-ai/verifiers) - Compose language tasks, tool interactions and reward functions for evaluation or training.
- [Harbor](https://github.com/harbor-framework/harbor) - Package a task with its execution environment and tests so a different agent can try it.
- [Archipelago](https://github.com/Mercor-Intelligence/archipelago) - Run agents against simulated professional workspaces and inspect how their outputs are graded.

## Workplace and browser tasks

- [BrowserGym](https://github.com/ServiceNow/BrowserGym) - Put browser actions and observations behind a common interface across web tasks.
- [WebArena](https://github.com/web-arena-x/webarena) - Test workflows across self-hosted sites when success depends on persistent state.
- [WorkArena](https://github.com/ServiceNow/WorkArena) - Try knowledge work in ServiceNow, checking instance requirements before budgeting a pilot.
- [τ²-Bench](https://github.com/sierra-research/tau2-bench) - Study support cases where the simulated user and the assistant can both change the state.

## Desktop and mobile interaction

- [OSWorld](https://github.com/xlang-ai/OSWorld) - Check whether a desktop agent actually changed the requested document or application state.
- [Windows Agent Arena](https://github.com/microsoft/WindowsAgentArena) - Compare agents on Windows tasks where application behavior matters to the outcome.
- [AndroidWorld](https://github.com/google-research/android_world) - Generate parameterized jobs in Android apps and evaluate the resulting device state.

## Physical and social simulation

- [AI2-THOR](https://github.com/allenai/ai2thor) - Test object interaction and perception in furnished indoor scenes.
- [ALFWorld](https://github.com/alfworld/alfworld) - Compare language plans in text with the same kinds of household tasks in an embodied world.
- [Habitat Lab](https://github.com/facebookresearch/habitat-lab) - Build navigation and rearrangement experiments in simulated indoor spaces.
- [Meta-World](https://github.com/Farama-Foundation/Metaworld) - Measure how a manipulation policy transfers across related robotic tasks.
- [DeepMind Control](https://github.com/google-deepmind/dm_control) - Vary physical control tasks while keeping a common simulation stack.
- [Melting Pot](https://github.com/google-deepmind/meltingpot) - Change the other players to test whether cooperation survives unfamiliar partners.

**Try an environment design exercise.** Run the [one-step finance task in RL-studio](https://github.com/ipto-ai/RL-studio#reproduce-the-book-experiment) from [The Data Merchants, Chapter 9](https://github.com/ipto-ai/the-data-merchants#try-chapter-9-with-the-tools). Now hide the receipt. Which environment above could let an agent request it, wait for a reply and check the ledger after payment?

## Related lists

[Human Feedback](https://github.com/ipto-ai/awesome-human-feedback#readme) · [Agent Evaluation](https://github.com/ipto-ai/awesome-agent-evaluation#readme) · [AI Data Provenance](https://github.com/ipto-ai/awesome-ai-data-provenance#readme)

## About

Maintained by [Dipankar Sarkar](https://github.com/dipankar) and [IPTO](https://github.com/ipto-ai) contributors. IPTO builds [RL-studio](https://github.com/ipto-ai/RL-studio) and has an interest in this field. Selection and descriptions were prepared with AI assistance. Linked projects and datasets have their own terms. Inclusion does not establish permission to train on a dataset.

[Suggest a resource](CONTRIBUTING.md) · [Changelog](CHANGELOG.md) · [Release plan](RELEASES.md) · [CC0](LICENSE)

[Shared IPTO roadmap](https://github.com/ipto-ai/.github/blob/main/ROADMAP.md#one-delivery-across-11-projects) · [Show how an environment time limit changes returns](https://github.com/ipto-ai/awesome-rl-environments/issues/3)
