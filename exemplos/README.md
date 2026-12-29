# Exemplo completo: Quintal

O caso percorre as quatro etapas e mostra o que cada skill entrega e como cada documento alimenta o seguinte.

**A Quintal é uma marca fictícia.** Marca, concorrentes, números, falas e fontes foram inventados. Qualquer semelhança com empresa real é coincidência.

## O briefing

**Marca:** Quintal, assinatura de refeições congeladas caseiras, com entrega semanal em capitais do Sudeste.

**O pedido original:**

> "As assinaturas pararam de crescer. Precisamos de uma campanha de awareness com influenciadores de vida saudável para o primeiro trimestre."

**Os dados enviados com o pedido:**

| Dado | Valor |
|---|---|
| Assinantes ativos | 4.200, parado há três trimestres |
| Novos assinantes por mês | cerca de 600 |
| Cancelamento até o terceiro mês | 46% |
| Motivos de cancelamento | "quero voltar a cozinhar" 38%, preço 21%, sabor 9%, outros 32% |
| Conhecimento de marca no público-alvo | 61% |
| Ocasião de uso | quem usa no jantar de família cancela duas vezes mais do que quem usa no almoço do trabalho |
| Produção | 14 cozinheiras de bairro. O nome de quem cozinhou vai impresso em cada embalagem |
| Entrevistas de saída | 12, com falas como "Eu tiro da embalagem antes de minha sogra chegar" e "A comida é boa, mas não fui eu que fiz, e na mesa isso pesa" |

## Os quatro documentos

| Etapa | Skill | Documento | Resultado |
|---|---|---|---|
| 1 | `problem-framing` | [quintal-01-problema.md](../skills/problem-framing/exemplos/quintal-01-problema.md) | O pedido de campanha aguarda a definição da causa. A perda está nos cancelamentos, e o problema é formulado em uma frase, ainda provisória |
| 2 | `trend-spotting` | [quintal-02-leitura-cultural.md](../skills/trend-spotting/exemplos/quintal-02-leitura-cultural.md) | A categoria se dirige apenas a quem come sozinho. Três tensões são testadas, e uma é aprovada |
| 3 | `tension-mining` | [quintal-03-tensoes.md](../skills/tension-mining/exemplos/quintal-03-tensoes.md) | A base de cancelamentos e as entrevistas são lidas por inteiro. O resultado é uma tensão decisiva, duas de apoio e a indicação do que poderia refutá-las |
| 4 | `four-points` | [quintal-04-four-points.md](../skills/four-points/exemplos/quintal-04-four-points.md) | A tensão com a melhor evidência dá origem à estratégia, que é aprovada em seis testes e recebe a narrativa "O cuidado senta à mesa" |

## Como reproduzir o caso

Crie uma pasta vazia, cole o briefing acima em um arquivo `briefing.md` e peça ao agente:

1. "Leia o briefing.md, me ajude a entender o problema e grave o documento." Responda às perguntas com os dados da tabela. A skill grava `01-problema.md`.
2. "Faça a leitura cultural da categoria." A skill grava `02-leitura-cultural.md`.
3. "Minere as tensões deste material." A skill grava `03-tensoes.md`.
4. "Transforme a tensão principal em estratégia e grave o documento, com a história em uma página." A skill grava `04-four-points.md`.

O resultado não será idêntico ao exemplo. O que se repete é o método: perguntar, apresentar a evidência e identificar o que ainda é suposição. Como os concorrentes são inventados, a leitura da categoria na etapa 2 depende do que você informar.
