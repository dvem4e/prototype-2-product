# P2P · Prototype to Product

**Compare interactive prototypes for the same screen and turn the chosen design into a working feature.** P2P is a skill for Codex and Claude Code. It guides you from a short brief through prototype selection, refinement, and integration planning. Implementation starts after you explicitly approve it.

![Three order-tracking variants with shared data and a delivery delay toggle](examples/order-tracking-desktop.png)

## Installation

You need Node.js 22.20 or later and either Codex or Claude Code. Install P2P using the command for your tool. For the full workflow, install the three dependencies below as well.

### Codex

```sh
npx skills add dvem4e/prototype-2-product --skill p2p --agent codex --global
```

Start a new chat and enter `$p2p init`.

### Claude Code

```sh
npx skills add dvem4e/prototype-2-product --skill p2p --agent claude-code --global
```

Start a new session and enter `/p2p init`.

### Dependencies

1. **Impeccable** helps the variants follow a shared visual direction. Run `npx impeccable install` from your project directory. [Impeccable installation guide](https://impeccable.style/docs).
2. **Ponytail** helps you choose the simplest implementation that meets the brief.
   - For **Codex**, run `codex plugin marketplace add DietrichGebert/ponytail` and then `codex plugin add ponytail@ponytail` in your terminal.
   - In **Claude Code**, run `/plugin marketplace add DietrichGebert/ponytail` and then `/plugin install ponytail@ponytail`.
   - [Ponytail installation guide](https://github.com/DietrichGebert/ponytail/blob/main/INSTALL.md).
3. **Superpowers** supports planning, verification, and integration.
   - In **Codex**, look for **Superpowers** under **Plugins**. In the Codex CLI, use `/plugins`.
   - In **Claude Code**, run `/plugin install superpowers@claude-plugins-official`.
   - [Superpowers installation guide](https://github.com/obra/superpowers#installation).

After installation, open a new session in your project. If a dependency is missing, P2P tells you which skill the current stage needs.

## Example · Order tracking

Start with this prompt in Codex.

```text
$p2p init Create three mobile order-tracking variants in the project's existing style. Show the estimated arrival time and what customers see when a delivery is delayed.
```

In Claude Code, use the same prompt with `/p2p init`.

1. **Confirm the brief.** P2P confirms the scenario, number of variants, and visual direction. In an existing project, it checks the current screen and available data.
2. **Compare the variants.** All three prototypes use the same order and delivery states. Switch between on-time and delayed delivery to see which layout makes the status, arrival time, and next step easiest to find.
3. **Choose and refine.** Try “I choose the timeline. Make the estimated arrival time more prominent.”
4. **Approve and plan.** Try “I approve this version. Prepare a Markdown integration plan.” When you're ready to make changes in the project, say “Implement the approved plan.”

Download the [standalone HTML demo](examples/order-tracking.html) and open it in your browser. You can change the delivery state and select a variant. The demo uses sample data and has a Bulgarian interface.

<img src="examples/order-tracking-delay.png" width="360" alt="Mobile status-first variant showing a delayed delivery and an updated arrival time">

## More prompts to try

- **Catalog filters** · `/p2p init Create two variants for product catalog filters. Reuse the current components and show how shoppers clear selected filters on mobile.`
- **Appointment booking** · `$p2p init Create three appointment booking variants. Follow the project style and show what happens when the selected time slot becomes unavailable.`

To resume the same task, use `$p2p` in Codex or `/p2p` in Claude Code.

[Skill workflow](skills/p2p/SKILL.md) · [Integration plan guide](skills/p2p/references/integration-plan.md)
