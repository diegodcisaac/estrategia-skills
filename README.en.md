<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-en-dark.jpg">
  <img src="assets/banner-en.jpg" alt="Banner. On the left, the name Estratégia Skills and the line: Four skills that take a brand from the problem to what it should show. On the right, Chocolat the bear at work">
</picture>

# Estratégia Skills

**Think through your brand strategy with AI, from the problem to what to show, one step at a time.**

[Versão em português](README.md)

> **Language note.** The skills and their examples are written in Brazilian Portuguese.

## What it does

![Chocolat crosses four stones joined by a red thread](assets/chocolat-cena.jpg)

A skill is a set of instructions that teaches an AI how to do a job. With these four, it asks questions, reads your material, shows the proof and says what is still a guess. The decisions stay with you.

| What is going on | Which one helps |
|---|---|
| Something is not going well and you do not know why | [`problem-framing`](skills/problem-framing/SKILL.md) |
| You want to know what is changing in people's lives, or whether a trend is worth joining | [`trend-spotting`](skills/trend-spotting/SKILL.md) |
| You have reviews, interviews or comments nobody has read closely | [`tension-mining`](skills/tension-mining/SKILL.md) |
| You understand your customer and do not know what to do about it | [`four-points`](skills/four-points/SKILL.md) |

Each one works on its own. In a larger project, they can work in sequence: each saves a document and the next one starts from it. See the [Quintal case](exemplos/README.md), an invented brand (in Portuguese).

They do not make up proof and they do not write the campaign. Remove names and personal details before sending customer material.

## Installation

In Claude Code:

```
/plugin marketplace add diegodcisaac/estrategia-skills
/plugin install estrategia@estrategia-skills
```

In other agents, with [Node.js](https://nodejs.org) 22.20 or newer:

```bash
npx skills add diegodcisaac/estrategia-skills -g
```

In the Claude app, compress each folder inside `skills` that you want to use and upload it. See the [official help](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

## Just one of them

[`tension-mining`](https://github.com/diegodcisaac/tension-mining) and [`trend-spotting`](https://github.com/diegodcisaac/trend-spotting) also have their own repositories, with the same content.

## Credits and license

Four Points is by Mark Pollard. The Sriracha case is by Natalie Brinkman. The cultural strategy concepts are by Douglas Holt, partly with Douglas Cameron. Details in [CREDITOS.md](CREDITOS.md) (in Portuguese). Fixes and suggestions are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md).

Made by [Diego Isaac](https://diegoisaac.com.br), a brand strategist exploring AI, with the help of Chocolat, the personal AI assistant you see in the pictures. [MIT](LICENSE).
