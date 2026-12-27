<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-pt-dark.jpg">
  <img src="assets/banner-pt.jpg" alt="Banner. À esquerda, o nome Estratégia Skills e a frase: Quatro skills que levam a marca do problema até o que ela deve mostrar. À direita, a ursa Chocolat em cena">
</picture>

# Estratégia Skills

**Pense a estratégia da sua marca com a IA, do problema até o que mostrar, uma etapa de cada vez.**

[English version](README.en.md)

São quatro skills em português. Uma skill é um conjunto de instruções que ensina a IA a fazer um trabalho. Com estas, ela pergunta, lê o seu material, mostra a prova e diz o que ainda é palpite. As decisões ficam com você.

Servem para quem cuida do próprio negócio e para quem trabalha com marcas de outras pessoas.

## Por onde começar

| O que está acontecendo | O que pedir | Quem ajuda |
|---|---|---|
| Algo não vai bem, e você não sabe por quê | "Minhas vendas caíram. Me ajuda a entender?" | [`problem-framing`](skills/problem-framing/SKILL.md) |
| Você quer saber o que está mudando na vida das pessoas | "Vale a pena a minha marca entrar nesta trend?" | [`trend-spotting`](skills/trend-spotting/SKILL.md) |
| Você tem avaliações, entrevistas ou comentários parados | "O que estas avaliações dizem?" | [`tension-mining`](skills/tension-mining/SKILL.md) |
| Você entendeu o cliente e não sabe o que fazer com isso | "O que a minha marca deveria mostrar?" | [`four-points`](skills/four-points/SKILL.md) |

Cada uma funciona sozinha. Comece pela que parece com o seu momento.

## Veja funcionando

A dona de um café leu as avaliações e descobriu que parte dos clientes tem vergonha de passar a tarde ali com um café só. Os cafés vizinhos têm limite de uma hora na mesa. O dela nunca teve, e ela nunca contou isso a ninguém. O caso é inventado.

> **O problema:** Ocupar a mesa com um café só parece abuso.
>
> **A virada:** Mesa ocupada é o que dá vida a um café.
>
> **O que a marca tem:** Aqui, mesa ocupada nunca teve hora para acabar.
>
> **O que mostrar:** Quem ocupa a mesa faz parte do lugar.

A IA também avisou o que pode dar errado, que é faltar mesa no horário cheio, e sugeriu um teste de duas semanas. Leia [a leitura das avaliações](skills/tension-mining/exemplos/cafe-avaliacoes.md) e [a conversa sobre a estratégia](skills/four-points/exemplos/cafe-estrategia.md).

## Instalação

### No aplicativo Claude, sem terminal

1. Nesta página, clique em **Code**, depois em **Download ZIP**, e descompacte o arquivo.
2. Abra a pasta `skills`. Escolha uma das quatro pastas que estão dentro dela e compacte.
3. No Claude, abra **Plugins**, clique em **Add** e em **Upload plugin**, e envie o arquivo. Se o seu menu mostrar **Customize**, vá em Skills, clique em **+**, em **Create skill** e em **Upload a skill**.
4. Repita com as outras que quiser usar.
5. Abra uma conversa e conte o que está acontecendo.

A execução de código precisa estar ligada nas configurações. Se o menu estiver diferente, veja a [ajuda oficial](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### No Claude Code

```
/plugin marketplace add diegodcisaac/estrategia-skills
/plugin install estrategia@estrategia-skills
```

### Em outros agentes, com terminal

```bash
npx skills add diegodcisaac/estrategia-skills -g
```

Precisa do [Node.js](https://nodejs.org) 22.20 ou mais novo. O `-g` instala para todos os seus projetos.

## O que elas não fazem

- **Não inventam prova.** Se falta uma fala, um número ou um comportamento, elas dizem o que falta.
- **Não escrevem a campanha.** O pacote para em o que mostrar. Slogan, anúncio e post vêm depois.
- **Não decidem por você.** Cada uma sugere o próximo passo e espera.

Antes de enviar material de clientes, tire nomes, telefones e o que possa identificar alguém.

## Para um trabalho completo

![Chocolat atravessa quatro pedras ligadas por um fio vermelho](assets/chocolat-cena.jpg)

Em um projeto maior, as quatro podem trabalhar em sequência. Cada uma grava um documento, e a seguinte começa por ele.

| Etapa | Skill | Documento | O que sai |
|---|---|---|---|
| 1 | `problem-framing` | `01-problema.md` | O problema em uma frase, com o que é fato e o que é suposição |
| 2 | `trend-spotting` | `02-leitura-cultural.md` | O que o mercado repete e o que mudou na vida das pessoas |
| 3 | `tension-mining` | `03-tensoes.md` | O que o cliente quer e o que o segura, com a prova |
| 4 | `four-points` | `04-four-points.md` | O que a marca pode mostrar, e a história em uma página |

Se você já tem pesquisa sobre o cliente, pode pular a etapa 2. Mantenha os documentos na mesma pasta, com esses nomes.

Para ver o caminho inteiro, leia o [caso da Quintal](exemplos/README.md), uma marca inventada de refeições congeladas. Ela pede uma campanha com influenciadores e descobre que o problema está em quem cancela.

## Só uma delas

A [`tension-mining`](https://github.com/diegodcisaac/tension-mining) e a [`trend-spotting`](https://github.com/diegodcisaac/trend-spotting) também têm repositório próprio, com o mesmo conteúdo. Se você instalar o pacote, não precisa deles.

## Créditos

O Four Points é de Mark Pollard. O caso Sriracha, usado como referência, é de Natalie Brinkman. A estratégia cultural vem de Douglas Holt, em parte com Douglas Cameron. A lista completa, com o que é de cada um, está em [CREDITOS.md](CREDITOS.md).

Correções e sugestões são bem-vindas. Veja [como contribuir](CONTRIBUTING.md) e o [histórico de versões](CHANGELOG.md).

## Autor

<img src="assets/chocolat.png" align="right" width="120" alt="Chocolat, uma ursa marrom com uma pequena flor branca junto à orelha">

Feito por [Diego Isaac](https://diegoisaac.com.br), estrategista de marcas explorando a IA, com a ajuda da Chocolat, a assistente pessoal de IA que aparece nas imagens desta página.

## Licença

[MIT](LICENSE).
