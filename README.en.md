<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-en-dark.jpg">
  <img src="assets/banner-en.jpg" alt="Banner. On the left, the name Estratégia Skills and the line: Four skills to lead brand strategy, from the problem to the proposition. On the right, Chocolat the bear at work">
</picture>

# Estratégia Skills

**Lead brand strategy in four stages: problem definition, cultural reading, audience tensions and proposition.**

[Versão em português](README.md)

> **Language note.** The skills and their examples are written in Brazilian Portuguese.

The package brings together four skills in Portuguese. A skill is a package of instructions that guides an AI agent through a method. Here, the AI asks questions, reads your material, presents the evidence and identifies what is still a hypothesis. The decisions are yours.

The skills serve companies that manage their own brand and professionals who work on client brands.

## Where to start

| Situation | Request | Skill |
|---|---|---|
| Results have dropped, and the cause is not yet clear | "My sales have dropped. Can you help me understand why?" | [`problem-framing`](skills/problem-framing/SKILL.md) |
| You need to assess a trend or a cultural shift | "Is this trend worth joining for my brand?" | [`trend-spotting`](skills/trend-spotting/SKILL.md) |
| There are reviews, interviews or comments with no analysis | "What do these reviews say?" | [`tension-mining`](skills/tension-mining/SKILL.md) |
| The audience is understood, and the brand proposition is missing | "What should my brand show?" | [`four-points`](skills/four-points/SKILL.md) |

Each skill works independently. Start with the one that matches your situation.

## Example

The owner of a café read the reviews and found that some customers feel embarrassed to spend the afternoon there with a single coffee. Neighboring cafés limit stays to one hour. Hers never had a limit, and she never communicated that. The case is fictional.

> **The problem:** Occupying a table with just one coffee feels like abuse.
>
> **The flip:** An occupied table is what gives a café life.
>
> **What the brand has:** Here, an occupied table has never had a closing time.
>
> **What to show:** Whoever occupies the table is part of the place.

The AI also pointed out the risk of running out of tables at peak hours and suggested a two-week test. Read [the analysis of the reviews](skills/tension-mining/exemplos/cafe-avaliacoes.md) and [the conversation about the strategy](skills/four-points/exemplos/cafe-estrategia.md), both in Portuguese.

## The complete process

![Chocolat crosses four stones joined by a red thread](assets/chocolat-cena.jpg)

In a larger project, the four skills work in sequence. Each one saves a document, which serves as the basis for the next.

| Stage | Skill | Document | Result |
|---|---|---|---|
| 1 | `problem-framing` | `01-problema.md` | The problem in one sentence, with facts and assumptions separated |
| 2 | `trend-spotting` | `02-leitura-cultural.md` | What the market repeats and what has changed in people's lives |
| 3 | `tension-mining` | `03-tensoes.md` | What customers want and what stops them, with the evidence |
| 4 | `four-points` | `04-four-points.md` | What the brand can show and the strategy on one page |

If you already have customer research, you can skip stage 2. Keep the documents in the same folder, with these names.

The [Quintal case](exemplos/README.md) (in Portuguese), about a fictional brand of frozen meals, goes through the four stages. The company asks for an influencer campaign and discovers that the problem lies in cancellations.

## Limits

- **The evidence comes from the available material.** If a quote, a number or a behavior is missing, the skill reports the gap.
- **Creating the campaign is out of scope.** The package ends with the definition of what to show. Taglines, ads and posts are later stages.
- **Each skill recommends the next step and waits for your decision.**

Before you send client material, remove names, phone numbers and any data that identifies someone.

## Installation

### In the Claude app, without a terminal

1. On the [main page of the repository](https://github.com/diegodcisaac/estrategia-skills), click **Code**, then **Download ZIP**. Unzip the file.
2. Open the `skills` folder, choose one of the four folders and compress it.
3. In Claude, open **Plugins**, click **Add**, then **Upload plugin**, and send the compressed file. If the menu shows **Customize**, go to Skills, click **+**, then **Create skill** and **Upload a skill**.
4. Repeat the process for the other skills you want to use.
5. Start a conversation and describe the situation.

Code execution must be enabled in the settings. If the menu differs, see the [official help](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### In Claude Code

```
/plugin marketplace add diegodcisaac/estrategia-skills
/plugin install estrategia@estrategia-skills
```

### In other agents, with a terminal

```bash
npx skills add diegodcisaac/estrategia-skills -g
```

Requires [Node.js](https://nodejs.org) 22.20 or later. The `-g` option installs the skills for all projects.

## Individual installation

[`tension-mining`](https://github.com/diegodcisaac/tension-mining) and [`trend-spotting`](https://github.com/diegodcisaac/trend-spotting) also have their own repositories, with the same content. If you install the package, you do not need them.

## Credits

Four Points is by Mark Pollard. The Sriracha case, used as a reference, is by Natalie Brinkman. The cultural strategy comes from Douglas Holt, partly with Douglas Cameron. The full list, with each author's contribution, is in [CREDITOS.md](CREDITOS.md) (in Portuguese).

Corrections and suggestions are welcome. See [how to contribute](CONTRIBUTING.md) and the [version history](CHANGELOG.md), in Portuguese.

## Author

<img src="assets/chocolat.png" align="right" width="120" alt="Chocolat, a brown bear with a small white flower by her ear">

[Diego Isaac](https://diegoisaac.com.br) is a brand strategist who develops AI skills for strategy, branding and communication. Chocolat, the author's personal AI assistant, collaborated on the project. The tale [A ursa que sabia o norte e quis saber o destino](https://diegoisaac.com.br/chocolat.html), in Portuguese, imagines how that partnership began.

## License

[MIT](LICENSE).
