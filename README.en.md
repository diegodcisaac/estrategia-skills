# Estratégia Skills

**From a crooked brief to an insight only your brand can sign, with the evidence in plain sight at every step.**

Four skills for AI agents (Claude Code, Claude, and others that support the [Agent Skills](https://agentskills.io) format), made for communication strategists and planners.

A skill is a folder of instructions that the agent reads when the subject calls for it, and that teaches it a working method.

[Versão em português](README.md)

> **Language note.** The skills are written in Brazilian Portuguese, and so are their outputs by default. The agent will follow them in any language, but the instructions, templates and examples are in Portuguese.

## What this package does

Requests often arrive with the solution already chosen: "we need an awareness campaign". With these skills, the agent does the work that comes before execution, in this order:

```
     brief or request
          │
          ▼
┌──────────────────┐   01-problema.md
│ problem-framing  │   the problem in one sentence that can be proven wrong
└────────┬─────────┘
         ▼
┌──────────────────┐   02-leitura-cultural.md
│ trend-spotting   │   what the category repeats and what changed in people's lives
└────────┬─────────┘
         ▼
┌──────────────────┐   03-tensoes.md
│ tension-mining   │   the tensions the research supports, with evidence and weight
└────────┬─────────┘
         ▼
┌──────────────────┐   04-four-points.md
│ four-points      │   Problem, Insight, Advantage, Strategy and the narrative
└──────────────────┘
```

Each skill works on its own. Together, each one reads the documents produced by the previous ones. The cultural reading is the step you can skip: when research about the audience already exists, the work goes from the problem straight to `tension-mining`.

### Two skills deal with tension. Which one?

| | `trend-spotting` | `tension-mining` |
|---|---|---|
| Starts from | The category and the culture, seen from outside | The project's material: interviews, data, reviews, reports |
| Question | What contradiction do people live that the category ignores? Does the brand have a right to that territory? | Which tensions does this material support, and how much does each weigh in the decision? |
| Output | Cultural tensions in the form "X, but Y", tested with six questions | An inventory ordered by weight, with the evidence, the weight and the core word of each tension |
| Also does | Trend scanning (with the STEEP, PESTEL or TAPESTRY environment analysis frameworks) | A set of research prompts, when there is no material yet |

Used together, the first feeds the second: a cultural tension enters the mining as a candidate and only gains decision weight when data shows it changing choices inside the category.

## The skills

| Skill | What it is for | What you get |
|---|---|---|
| [`problem-framing`](skills/problem-framing/SKILL.md) | Finding out what the problem is before spending time and money on a solution. It asks one question at a time, goes from the request to the cause, and works for your own business or for client work | The problem in one sentence, what is fact, what is assumption, what changes first and the first step |
| [`trend-spotting`](skills/trend-spotting/SKILL.md) | Understanding what is changing in people's lives and what it means for the brand. It tells you whether a trend is worth joining, reads the culture around a market, or builds a radar of changes | A suggestion with the reason, a contradiction people live with the proof, or three to five changes in order of priority |
| [`tension-mining`](skills/tension-mining/SKILL.md) | Extracting tensions from raw material: research, transcripts, reviews, behavioral data. Ten mining moves, weight set by the best evidence, and six tests per tension. With no material, it designs the research | An inventory of tensions ordered by weight, facts unique to the brand found in the material, discards with reasons, or a set of research prompts |
| [`four-points`](skills/four-points/SKILL.md) | Turning a tension into a strategic proposition with Mark Pollard's Four Points framework. It refuses to generate without evidence and runs six visible tests | An approved Four Points, discards with reasons, and a one-page strategy narrative |

## See it working

The package includes a complete case with a fictional brand, **Quintal**, a subscription of home-style frozen meals. The request that comes in:

> "Subscriptions have stopped growing. We need an awareness campaign with healthy-lifestyle influencers for the first quarter."

What comes out, four documents later (translated here; the example files are in Portuguese):

> **Problem:** Serving ready-made food feels like you stopped caring.
> **Insight:** Caring is choosing what goes on the table and being at it, not standing at the stove.
> **Advantage:** Quintal is the care of fourteen neighborhood cooks, with their names on the label.
> **Strategy:** Show that serving Quintal is caring: a Tuesday table, the family seated, and the cook's name on the label.

Along the way, the awareness campaign leaves the plan, because the data shows the problem is with those who cancel, not with those who have not heard of the brand.

Read in order:

1. [The brief](exemplos/README.md)
2. [Problem framing](skills/problem-framing/exemplos/quintal-01-problema.md)
3. [Cultural reading](skills/trend-spotting/exemplos/quintal-02-leitura-cultural.md)
4. [Tension inventory](skills/tension-mining/exemplos/quintal-03-tensoes.md)
5. [Four Points and narrative](skills/four-points/exemplos/quintal-04-four-points.md)

Quintal does not exist. Every number, quote and competitor in the case was made up.

## Installation

### Claude Code (recommended)

Inside Claude Code:

```
/plugin marketplace add diegodcisaac/estrategia-skills
/plugin install estrategia@estrategia-skills
```

Or from the terminal:

```bash
claude plugin marketplace add diegodcisaac/estrategia-skills
claude plugin install estrategia@estrategia-skills
```

### Any compatible agent, with `npx skills`

```bash
npx skills add diegodcisaac/estrategia-skills
```

### Manual

Copy the folders in `skills/` to your agent's skills folder. For Claude Code:

```bash
git clone https://github.com/diegodcisaac/estrategia-skills.git
cp -R estrategia-skills/skills/* ~/.claude/skills/
```

In the Claude app, zip each skill folder (the whole folder, not just the files inside it) and upload it as a custom skill. The menu path changes between versions: see the [official help](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

## How to use

Just talk. The skills come in when the subject calls for them:

- "I got this brief and I think it is off. What is the real problem here?"
- "Do a cultural reading of this category and bring me the tensions."
- "Mine the tensions in these interviews and this data."
- "All I have is the problem. What research should I ask for?"
- "Turn these tensions into a Four Points."
- "Critique this Four Points I wrote."

In Claude Code, with the plugin installed, you can also call them by name: `/estrategia:problem-framing`, `/estrategia:trend-spotting`, `/estrategia:tension-mining`, `/estrategia:four-points`.

To work in sequence, keep the documents in the same folder with the default names (`01-problema.md`, `02-leitura-cultural.md`, `03-tensoes.md`, `04-four-points.md`). Each skill looks for the previous documents.

## What these skills do not do

- **They do not invent evidence.** Without data, a quote or an observed behavior, `four-points` refuses to generate and says what is missing. `tension-mining` does not mine without raw material and lowers the weight of any tension that has no decision data. Without a search tool, `trend-spotting` works with the material you provide and marks the rest as hypothesis.
- **They do not write campaigns.** No taglines, copy or creative work. The package stops at strategy.
- **They do not claim certainty without proof.** If you want to stop early, `problem-framing` delivers what there is and marks it as provisional. If your problem is already clear, it says so and suggests the next step.
- **They do not replace research.** They organize and test the reasoning, and the result depends on the quality of the material you provide.
- **They do not run the next step on their own.** Each one suggests the next step and waits for you to decide.

## Each skill in its own repository

Two skills from this package also exist on their own, for those who want just one:

- [`diegodcisaac/tension-mining`](https://github.com/diegodcisaac/tension-mining)
- [`diegodcisaac/trend-spotting`](https://github.com/diegodcisaac/trend-spotting)

The content is the same. This package is the source: the standalone repositories are copies generated from here, and fixes come in through here.

## Credits

These skills apply other people's methods in an original formulation. Four Points is by Mark Pollard. The Sriracha case, used as a reference in `four-points`, is by Natalie Brinkman. The cultural strategy concepts are by Douglas Holt, partly with Douglas Cameron. The full list, with what belongs to each author and what is this package's own formulation, is in [CREDITOS.md](CREDITOS.md) (in Portuguese).

## Contributing

Fixes and suggestions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). Version history is in [CHANGELOG.md](CHANGELOG.md).

## Author

Made by [Diego Isaac](https://github.com/diegodcisaac), communication strategist. These skills came out of daily use at work and were rewritten to serve anyone in the field.

## License

[MIT](LICENSE). Use, adapt and distribute, keeping the authorship notice.
