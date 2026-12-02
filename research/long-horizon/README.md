# Long-horizon agent (experiment)

In a new Copilot chat in this checkout, select **long-horizon**. Its primary model is **GPT-6 Astra**. In the CLI, run `copilot --agent long-horizon --model gpt-6-astra`.

For another trusted workspace, copy the [agent definition](../../.github/agents/long-horizon.agent.md) into `.github/agents/` at that workspace's root. Open a new Copilot chat there and select **long-horizon**; if the picker has not refreshed, run **Developer: Reload Window**. No new HIVE VSIX, lifecycle setup or Python is required. If the file was copied previously, update that copy too.

Start the request with **Collaborative:** (the default) to consult on decisions that would change direction, or **Autopilot:** to publish milestones and keep going. For example: `Autopilot: Fix the CSV exporter losing the last row. Prove the fix on a one-row input and run the existing export tests.` The mode describes how to handle milestones; it does not change host permissions.

## Mission Control variant

For dashboard tracking, copy [long-horizon-mc.agent.md](../../.github/agents/long-horizon-mc.agent.md) into the target workspace's `.github/agents/`. Use **Mission Control → New ask** (or continue the existing ask), switch the prefilled chat from **Collab** to **long-horizon-mc**, then send the prompt once. This variant needs the installed HIVE extension and Python 3.11+; no new VSIX is required.

**Plan** shows the working milestones and next check. **Progress** shows the contracted stage, timestamped journal and evidence receipts, including failed checks. A direct ask keeps its single `deliver` stage: intermediate milestones appear in the plan and journal, not as invented stages or feature-loop passes. Technical completion leaves human sign-off open. The standalone **long-horizon** agent is unchanged.

## Observing a run

Use the timestamped chat transcript, or select the chat in [Mission Control](../../docs/wiki/Mission-Control.md), even if it is not linked to an ask:

- For startup, measure from the request to the first task-relevant read, check or edit, not the first status message. Sum usage through that point **only if** per-call usage is available. End-of-session totals are not startup tokens.
- Compare primary and worker tool calls, repeated file ranges, verification attempts and their results. Pair worker briefs (intended tier) with observed models and the lead's disposition, including failed workers and declined expertise. Repeated reads suggest overlap; they do not prove wasted tokens.
- Compare timestamps on `Milestone:` notes for elapsed time between demonstrated changes. Resume the same chat to keep the notes and evidence references. In CLI, `--usage-output-file <file>` optionally saves final usage by agent and model; no telemetry setting is changed by the experiment.

This is a workspace agent, not a fifth packaged delivery agent. The host supplies tools, session persistence, available models and worker scheduling. Tier choices and recovery are instructions, not an enforced router or watchdog. Hosts without background workers cannot run a parallel scout. The agent adds no skill loader or hooks; existing host policies, skill descriptions and tool schemas can still occupy context. Missing measurements are unknown, not zero.
