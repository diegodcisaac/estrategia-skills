<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-pt-dark.jpg">
  <img src="assets/banner-pt.jpg" alt="Banner. À esquerda, o nome Estratégia Skills e a frase: Quatro skills para conduzir a estratégia da marca, do problema à proposição. À direita, a ursa Chocolat em cena">
</picture>

# Estratégia Skills

**Conduza a estratégia da marca em quatro etapas: definição do problema, leitura cultural, tensões do público e proposição.**

[English version](README.en.md)

O pacote reúne quatro skills em português. Uma skill é um pacote de instruções que orienta um agente de IA na execução de um método. Aqui, a IA faz perguntas, lê o seu material, apresenta a evidência e identifica o que ainda é hipótese. As decisões são suas.

As skills atendem empresas que cuidam da própria marca e profissionais que trabalham com marcas de clientes.

## Por onde começar

| Situação | Pedido | Skill |
|---|---|---|
| Os resultados caíram, e a causa ainda não está clara | "Minhas vendas caíram. Me ajuda a entender?" | [`problem-framing`](skills/problem-framing/SKILL.md) |
| Você precisa avaliar uma tendência ou uma mudança cultural | "Vale a pena a minha marca entrar nesta trend?" | [`trend-spotting`](skills/trend-spotting/SKILL.md) |
| Há avaliações, entrevistas ou comentários sem análise | "O que estas avaliações dizem?" | [`tension-mining`](skills/tension-mining/SKILL.md) |
| O público está compreendido, e falta a proposição da marca | "O que a minha marca deveria mostrar?" | [`four-points`](skills/four-points/SKILL.md) |

Cada skill funciona de forma independente. Comece pela que corresponde à sua situação.

## Exemplo

A dona de um café leu as avaliações e descobriu que parte dos clientes tem vergonha de passar a tarde no local com um único café. Os cafés vizinhos limitam a permanência a uma hora. O dela nunca teve limite, e ela nunca comunicou isso. O caso é fictício.

> **O problema:** Ocupar a mesa com um café só parece abuso.
>
> **A virada:** Mesa ocupada é o que dá vida a um café.
>
> **O que a marca tem:** Aqui, mesa ocupada nunca teve hora para acabar.
>
> **O que mostrar:** Quem ocupa a mesa faz parte do lugar.

A IA também apontou o risco de faltar mesa no horário de pico e sugeriu um teste de duas semanas. Leia [a análise das avaliações](skills/tension-mining/exemplos/cafe-avaliacoes.md) e [a conversa sobre a estratégia](skills/four-points/exemplos/cafe-estrategia.md).

## O processo completo

![Chocolat atravessa quatro pedras ligadas por um fio vermelho](assets/chocolat-cena.jpg)

Em um projeto maior, as quatro skills trabalham em sequência. Cada uma grava um documento, que serve de base para a seguinte.

| Etapa | Skill | Documento | Resultado |
|---|---|---|---|
| 1 | `problem-framing` | `01-problema.md` | O problema em uma frase, com fatos e suposições separados |
| 2 | `trend-spotting` | `02-leitura-cultural.md` | O que o mercado repete e o que mudou na vida das pessoas |
| 3 | `tension-mining` | `03-tensoes.md` | O que o cliente quer e o que o impede, com a evidência |
| 4 | `four-points` | `04-four-points.md` | O que a marca pode mostrar e a estratégia em uma página |

Se você já tem pesquisa sobre o cliente, pode dispensar a etapa 2. Mantenha os documentos na mesma pasta, com esses nomes.

O [caso da Quintal](exemplos/README.md), marca fictícia de refeições congeladas, percorre as quatro etapas. A empresa pede uma campanha com influenciadores e descobre que o problema está nos cancelamentos.

## Limites

- **A evidência vem do material disponível.** Se falta uma fala, um número ou um comportamento, a skill informa a lacuna.
- **A criação da campanha está fora do escopo.** O pacote termina na definição do que mostrar. Slogan, anúncio e post são etapas posteriores.
- **Cada skill recomenda o próximo passo e aguarda a sua decisão.**

Antes de enviar material de clientes, remova nomes, telefones e qualquer dado que identifique alguém.

## Instalação

### No aplicativo Claude, sem terminal

1. Nesta página, clique em **Code** e em **Download ZIP**. Descompacte o arquivo.
2. Abra a pasta `skills`, escolha uma das quatro pastas e compacte-a.
3. No Claude, abra **Plugins**, clique em **Add** e em **Upload plugin** e envie o arquivo compactado. Se o menu exibir **Customize**, acesse Skills, clique em **+**, em **Create skill** e em **Upload a skill**.
4. Repita o processo para as outras skills que quiser usar.
5. Inicie uma conversa e descreva a situação.

A execução de código precisa estar ativada nas configurações. Se o menu for diferente, consulte a [ajuda oficial](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### No Claude Code

```
/plugin marketplace add diegodcisaac/estrategia-skills
/plugin install estrategia@estrategia-skills
```

### Em outros agentes, com terminal

```bash
npx skills add diegodcisaac/estrategia-skills -g
```

Requer [Node.js](https://nodejs.org) 22.20 ou superior. A opção `-g` instala as skills para todos os projetos.

## Instalação individual

A [`tension-mining`](https://github.com/diegodcisaac/tension-mining) e a [`trend-spotting`](https://github.com/diegodcisaac/trend-spotting) também têm repositório próprio, com o mesmo conteúdo. Quem instala o pacote não precisa deles.

## Créditos

O Four Points é de Mark Pollard. O caso Sriracha, usado como referência, é de Natalie Brinkman. A estratégia cultural vem de Douglas Holt, em parte com Douglas Cameron. A lista completa, com a contribuição de cada autor, está em [CREDITOS.md](CREDITOS.md).

Correções e sugestões são bem-vindas. Consulte [como contribuir](CONTRIBUTING.md) e o [histórico de versões](CHANGELOG.md).

## Autor

<img src="assets/chocolat.png" align="right" width="120" alt="Chocolat, uma ursa marrom com uma pequena flor branca junto à orelha">

[Diego Isaac](https://diegoisaac.com.br) é estrategista de marcas e desenvolve skills de IA para estratégia, marca e comunicação. A Chocolat, sua assistente pessoal de IA, colaborou no projeto. O conto [A ursa que sabia o norte e quis saber o destino](https://diegoisaac.com.br/chocolat.html) imagina como essa parceria começou.

## Licença

[MIT](LICENSE).
