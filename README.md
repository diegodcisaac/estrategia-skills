![estrategia-skills](assets/banner.png)

# Estratégia Skills

**Do briefing torto ao insight que só a sua marca assina, com a evidência à vista em cada etapa.**

Quatro skills para agentes de IA (Claude Code, Claude e outros compatíveis com o formato [Agent Skills](https://agentskills.io)) feitas para quem trabalha com estratégia e planejamento de comunicação. Em português.

Uma skill é uma pasta de instruções que o agente lê quando o assunto pede, e que ensina a ele um método de trabalho.

[English version](README.en.md)

## O que este pacote faz

É comum o pedido chegar com a solução já escolhida: "precisamos de uma campanha de awareness". Com estas skills, o agente faz o trabalho que vem antes da execução, nesta ordem:

```
  briefing ou demanda
          │
          ▼
┌──────────────────┐   01-problema.md
│ problem-framing  │   o problema em uma frase que pode ser provada errada
└────────┬─────────┘
         ▼
┌──────────────────┐   02-leitura-cultural.md
│ trend-spotting   │   o que a categoria repete e o que mudou na vida do público
└────────┬─────────┘
         ▼
┌──────────────────┐   03-tensoes.md
│ tension-mining   │   as tensões que a pesquisa sustenta, com evidência e peso
└────────┬─────────┘
         ▼
┌──────────────────┐   04-four-points.md
│ four-points      │   Problem, Insight, Advantage, Strategy e a narrativa
└──────────────────┘
```

Cada skill funciona sozinha. Juntas, cada uma lê os documentos das anteriores. A leitura cultural é a etapa que dá para pular: quando já existe pesquisa sobre o público, o trabalho vai do problema direto à `tension-mining`.

### Duas skills falam de tensão. Qual usar?

| | `trend-spotting` | `tension-mining` |
|---|---|---|
| Parte de | A categoria e a cultura, olhadas de fora | O material do projeto: entrevistas, dados, avaliações, relatórios |
| Pergunta | Que contradição o público vive e a categoria ignora? A marca tem direito a esse território? | Que tensões este material sustenta, e quanto cada uma pesa na decisão? |
| Entrega | Tensões culturais no formato "X, mas Y", testadas em seis perguntas | Inventário em ordem de peso, com a evidência, o peso e a palavra central de cada tensão |
| Também faz | Varredura de tendências (com os roteiros de análise de ambiente STEEP, PESTEL ou TAPESTRY) | Roteiro de prompts de pesquisa, quando ainda não há material |

Usadas juntas, a primeira alimenta a segunda: a tensão cultural entra na mineração como candidata e só ganha peso de decisão quando um dado mostra que ela muda escolha dentro da categoria.

## As skills

| Skill | Para que serve | Entrega |
|---|---|---|
| [`problem-framing`](skills/problem-framing/SKILL.md) | Descobrir qual é o problema antes de gastar tempo e dinheiro com a solução. Conversa uma pergunta por vez, vai do pedido até a causa e serve para o próprio negócio ou para trabalho de cliente | O problema em uma frase, o que é fato, o que é suposição, o que muda primeiro e o primeiro passo |
| [`trend-spotting`](skills/trend-spotting/SKILL.md) | Entender o que está mudando na vida das pessoas e o que isso quer dizer para a marca. Responde se vale entrar em uma tendência, faz a leitura cultural de um mercado ou monta um radar de mudanças | Uma sugestão com o motivo, uma contradição do público com a prova, ou três a cinco mudanças em ordem de prioridade |
| [`tension-mining`](skills/tension-mining/SKILL.md) | Extrair tensões de material bruto: pesquisas, transcrições, avaliações, dados de comportamento. Dez movimentos de mineração, peso pela melhor evidência e seis testes por tensão. Sem material, desenha a pesquisa | Inventário de tensões em ordem de peso, fatos exclusivos da marca achados no material, descartes com motivo, ou roteiro de prompts de pesquisa |
| [`four-points`](skills/four-points/SKILL.md) | Transformar tensão em proposição estratégica no framework Four Points, de Mark Pollard. Recusa gerar sem evidência e roda seis testes visíveis | Four Points aprovado, descartes com motivo e narrativa da estratégia em uma página |

## Veja funcionando

O pacote traz um caso completo com uma marca fictícia, a **Quintal**, assinatura de refeições congeladas caseiras. O pedido que chega:

> "As assinaturas pararam de crescer. Precisamos de uma campanha de awareness com influenciadores de vida saudável para o primeiro trimestre."

O que sai, quatro documentos depois:

> **Problem:** Servir comida pronta parece deixar de cuidar.
> **Insight:** Cuidar é escolher o que vai à mesa e estar nela, não ficar no fogão.
> **Advantage:** A Quintal é o cuidado de catorze cozinheiras de bairro, com nome na etiqueta.
> **Strategy:** Mostrar que servir Quintal é cuidar: a mesa de terça-feira, a família sentada e o nome de quem cozinhou na etiqueta.

No caminho, a campanha de awareness sai do plano, porque os dados mostram que o problema está em quem cancela, e não em quem ainda não conhece a marca.

Leia na ordem:

1. [O briefing](exemplos/README.md)
2. [Enquadramento do problema](skills/problem-framing/exemplos/quintal-01-problema.md)
3. [Leitura cultural](skills/trend-spotting/exemplos/quintal-02-leitura-cultural.md)
4. [Inventário de tensões](skills/tension-mining/exemplos/quintal-03-tensoes.md)
5. [Four Points e narrativa](skills/four-points/exemplos/quintal-04-four-points.md)

A Quintal não existe. Todos os números, falas e concorrentes do caso foram inventados.

## Instalação

### Claude Code (recomendado)

Dentro do Claude Code:

```
/plugin marketplace add diegodcisaac/estrategia-skills
/plugin install estrategia@estrategia-skills
```

Ou pelo terminal:

```bash
claude plugin marketplace add diegodcisaac/estrategia-skills
claude plugin install estrategia@estrategia-skills
```

### Qualquer agente compatível, com `npx skills`

```bash
npx skills add diegodcisaac/estrategia-skills
```

### Manual

Copie as pastas de `skills/` para a pasta de skills do seu agente. No Claude Code:

```bash
git clone https://github.com/diegodcisaac/estrategia-skills.git
cp -R estrategia-skills/skills/* ~/.claude/skills/
```

No aplicativo Claude, compacte cada pasta de skill em um arquivo `.zip` (a pasta inteira, e não só os arquivos de dentro) e envie como skill personalizada. O caminho do menu muda conforme a versão: veja a [ajuda oficial](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

## Como usar

Fale normalmente. As skills entram quando o assunto pede:

- "Minhas vendas caíram e não sei por quê. Me ajuda a entender?"
- "Recebi este briefing e acho que está torto. Qual é o problema real aqui?"
- "Vale a pena a minha marca entrar nessa trend?"
- "Faça a leitura cultural desta categoria e me traga as tensões."
- "Minere as tensões destas entrevistas e destes dados."
- "Só tenho o problema. Que pesquisa eu preciso pedir?"
- "Transforme estas tensões em um Four Points."
- "Critique este Four Points que eu escrevi."

No Claude Code, com o plugin instalado, também dá para chamar pelo nome: `/estrategia:problem-framing`, `/estrategia:trend-spotting`, `/estrategia:tension-mining`, `/estrategia:four-points`.

Para o trabalho em sequência, mantenha os documentos na mesma pasta com os nomes padrão (`01-problema.md`, `02-leitura-cultural.md`, `03-tensoes.md`, `04-four-points.md`). Cada skill procura os documentos das anteriores.

## O que estas skills não fazem

- **Não inventam evidência.** Sem dado, fala ou comportamento observado, a `four-points` recusa gerar e diz o que falta. A `tension-mining` não minera sem matéria-prima e rebaixa o peso de toda tensão que não tem dado de decisão. Sem ferramenta de busca, a `trend-spotting` trabalha com o material que você der e marca o resto como hipótese.
- **Não escrevem campanha.** Nada de tagline, texto publicitário ou peça. O pacote para na estratégia.
- **Não dão certeza onde falta prova.** Se você quiser parar antes da hora, a `problem-framing` entrega o que há e marca o resultado como provisório. Se o seu problema já está claro, ela avisa e sugere o próximo passo.
- **Não substituem pesquisa.** Elas organizam e testam o raciocínio, e o resultado depende da qualidade do material que você entrega.
- **Não executam a etapa seguinte sozinhas.** Cada uma sugere o próximo passo e espera você decidir.

## Cada skill em repositório próprio

Duas skills deste pacote também existem sozinhas, para quem quer só uma delas:

- [`diegodcisaac/tension-mining`](https://github.com/diegodcisaac/tension-mining)
- [`diegodcisaac/trend-spotting`](https://github.com/diegodcisaac/trend-spotting)

O conteúdo é o mesmo. Este pacote é a fonte: os repositórios avulsos são cópias geradas a partir daqui, e correções entram por aqui.

## Créditos

Estas skills aplicam métodos de outras pessoas com formulação própria. Four Points é de Mark Pollard. O caso Sriracha, usado como referência na `four-points`, é de Natalie Brinkman. Os conceitos de estratégia cultural são de Douglas Holt, em parte com Douglas Cameron. A lista completa, com o que é de cada autor e o que é formulação deste pacote, está em [CREDITOS.md](CREDITOS.md).

## Contribuições

Correções e sugestões são bem-vindas. Veja [CONTRIBUTING.md](CONTRIBUTING.md). O histórico de versões está em [CHANGELOG.md](CHANGELOG.md).

## Autor

Feito por [Diego Isaac](https://github.com/diegodcisaac), estrategista de comunicação. Estas skills saíram do uso diário no trabalho e foram reescritas para servir a qualquer pessoa da área.

## Licença

[MIT](LICENSE). Use, adapte e distribua, mantendo o aviso de autoria.
