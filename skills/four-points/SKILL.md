---
name: four-points
description: >-
  Transforma tensão humana com evidência em proposição estratégica no formato
  Four Points (Problem, Insight, Advantage, Strategy), framework de Mark
  Pollard. Use quando o pedido for "gerar insight", "montar um Four Points",
  "transformar tensão em insight", "problema e insight", "flip", quando houver
  diagnóstico, pesquisa ou leitura cultural que precise virar proposição, ou
  quando alguém trouxer um Four Points pronto para crítica. A skill recusa
  gerar sem matéria-prima, classifica o peso de cada tensão, exige que o
  insight inverta o problema sobre um eixo nomeável, roda seis testes visíveis
  e fecha com uma narrativa da estratégia de uma página. Não escreve tagline,
  texto publicitário nem peça.
license: MIT
metadata:
  author: Diego Isaac
  version: 0.2.0
---

# Four Points

## O que é

Four Points é um framework de Mark Pollard que resume uma estratégia em quatro frases: **Problem** (o problema humano por trás do problema de negócio), **Insight** (uma verdade humana pouco dita, que faz ver o problema de outro jeito), **Advantage** (o que a marca tem de próprio e que importa para as pessoas) e **Strategy** (a frase que junta insight e vantagem para resolver o problema). As quatro descrições são paráfrase. Os quatro nomes ficam em inglês porque são os nomes do framework.

Esta skill aplica o framework com um conjunto próprio de regras de rigor: uma porta de entrada que exige evidência, a regra do flip por eixo, a hierarquia de peso das tensões, uma bateria de seis testes e o modo crítica. Essas regras são desta skill, e não do autor do framework (ver Créditos).

A força de um Four Points vem de duas fontes ao mesmo tempo: o vocabulário que liga os quatro campos e o peso da tensão escolhida. Rigor de forma sobre tensão fraca produz retórica. Tensão forte sem rigor de forma produz diagnóstico solto.

## Porta de entrada: matéria-prima mínima

Antes de qualquer passo, verifique se o material contém ao menos uma tensão humana com evidência: um dado, uma fala literal ou um comportamento observado. Meta comercial sozinha ("ampliar participação no segmento premium") reprova. Território declarado sem evidência reprova.

Se reprovar, recuse a geração e indique o caminho:

- **Demanda confusa, meta comercial ou problema mal definido:** falta definição antes de faltar matéria. Sugira a skill `problem-framing`.
- **Problema definido, sem tensão e sem material:** falta pesquisa. Sugira a skill `tension-mining` no modo desenho, que devolve um roteiro de pesquisa, ou a `trend-spotting` no modo tensão cultural, quando o que falta é ler a categoria e a cultura. Ou peça a pesquisa que a pessoa já tem.
- **Material bruto presente (pesquisa, transcrições, avaliações, dados), tensões ainda não escritas:** se a skill `tension-mining` estiver instalada e o material for extenso, sugira a mineração antes. Se não, siga para o passo 1, que extrai e classifica.

Ao recusar, diga que tipos de evidência destravam o trabalho (dado de comportamento, fala literal, dado de decisão), sem inventar tensões candidatas. Four Points sem matéria-prima é invenção com aparência de método.

Recuse também quando o pedido for peça, texto publicitário ou tagline: Four Points vem antes da criação.

Se as outras skills do pacote não estiverem instaladas, a recusa vale do mesmo jeito. Diga o que falta e peça o material.

## Quando usar

- Há um enquadramento de problema fechado (`01-problema.md`) e um inventário de tensões com evidência e peso (`03-tensoes.md`), ou uma leitura cultural com tensões aprovadas (`02-leitura-cultural.md`)
- A pessoa tem briefing, diagnóstico ou pesquisa e precisa de um insight que oriente o trabalho
- A pessoa escreveu o "problema" em linguagem de negócio e precisa da tensão humana
- Há mais de um território possível e é preciso testar cada um como candidato
- A pessoa traz um Four Points pronto e pede avaliação (modo crítica)

## A regra do flip

É a regra mais importante desta skill. "Flip" é a virada: o insight inverte o sinal do problema sobre um **eixo** que dá para nomear. Eixo é o assunto central da tensão, dito em uma palavra: medo, cuidado, pressa, lugar. A palavra do eixo não precisa aparecer escrita nos campos. O Problem carrega o eixo com sinal negativo. O Insight devolve o mesmo eixo com sinal trocado e abre uma saída que a frase original escondia.

Três mecanismos de flip:

| Mecanismo | Como funciona | Problem | Insight | Eixo |
|---|---|---|---|---|
| **Repetição** | A mesma palavra volta com sinal invertido | Ler devagar parece coisa de quem lê pouco. | Quem lê devagar é quem lê de verdade. | lentidão |
| **Antonímia** | O eixo aparece por opostos diretos | Comprar de segunda mão ainda parece aperto. | Garimpar é o luxo de quem não precisa de vitrine. | riqueza |
| **Palavras do mesmo campo** | Palavras diferentes, mesma família de sentido | Começar a correr depois dos quarenta assusta. | Frio na barriga é sinal de que o corpo ainda topa novidade. | medo |

Os exemplos acima são ilustrativos, escritos para esta skill. Para ver os três mecanismos em Four Points completos, leia o caso Sriracha, de Natalie Brinkman, em `references/caso-sriracha.md`.

**Teste do flip:** nomeie o eixo em uma palavra e aponte onde ele aparece em cada campo. Se o eixo do Insight é outro, o insight mudou de assunto. Se o eixo aparece nos dois campos com o mesmo sinal, houve paráfrase, e não flip.

O teste é por eixo, e não por palavra. Exigir repetição literal reprovaria flips legítimos por antonímia e por palavras do mesmo campo.

## Hierarquia de tensões

Nem toda tensão verdadeira decide escolha. Todo material mistura três pesos:

- **Decisiva:** a evidência mostra a tensão mudando escolha. Sustenta posicionamento.
- **Qualificadora:** a tensão filtra opções sem escolher a vencedora ("considera, mas decide por outra coisa"). Sustenta credencial.
- **Ornamental:** a tensão existe só no discurso, sem rastro na decisão. Sai, com registro.

**Teto:** tensão sem dado de decisão anexado (só entrevista, só percepção de categoria) vale no máximo qualificadora. Ela entra no trabalho, e não sobe a posicionamento enquanto não aparecer dado de decisão. Registre que dado destravaria a subida.

Um Four Points de forma perfeita sobre tensão fraca é o erro mais caro do framework, porque engana quem o escreveu (ver antipadrão 4 em `references/antipadroes.md`). Por isso a classificação de peso é obrigatória no passo 1 e conferida no teste 6.

O peso define o **plano** de cada Four Points:

- **Posicionamento:** flip sobre tensão decisiva
- **Credencial:** flip sobre tensão qualificadora. Serve de prova dentro do posicionamento
- **Arquitetura:** flip sobre tensão entre ofertas ou marcas do mesmo portfólio

Tensão nunca sobe de plano além do que a evidência sustenta, por mais bonito que o flip fique.

## Regras de construção

### 1. Problem é humano, curto e reconhecível

É o problema da pessoa (consumidor, decisor, parte interessada) diante da categoria, e nunca o problema da empresa. Uma frase que alguém daquele universo reconhece como verdade incômoda.

**Teste:** frase que começa com "construir", "posicionar", "ampliar" ou "fortalecer" é problema de negócio. Descarte e reescreva.

- Linguagem de negócio: "Posicionar a marca como referência em moda consciente"
- Linguagem humana: "Comprar de segunda mão ainda parece aperto"

### 2. Insight é o flip

O Insight muda o jeito de ver o problema. Ele não resolve o problema. **Teste:** leia Problem e Insight em sequência. Se o Insight responde "então a solução é...", virou recomendação. Se diz "olhe por este outro lado", é flip.

### 3. Advantage usa o vocabulário do insight e dá nome ao lastro

Duas exigências ao mesmo tempo. Primeira, ligação de vocabulário: o Advantage traduz o flip em papel de marca mantendo o eixo. Se for preciso uma frase no meio para explicar a ligação, reescreva. Segunda, **lastro** nomeado: o campo traz o ativo, o dado ou o fato que só essa marca tem. Advantage sem lastro é a marca elogiando a si mesma, e isso qualquer concorrente copia.

### 4. Strategy começa com "mostrar que"

Nesta skill, Strategy é demonstração, e não persuasão. Começa com "mostrar que" (em material em inglês, "show that"), e nunca com "comunicar", "posicionar", "construir" ou "trabalhar". **Teste:** dá para filmar, fotografar ou encenar? Se parece linha de plano de mídia, virou outra coisa.

## Processo de geração

### Passo 1: extrair e classificar tensões

Leia o material atrás de atritos. Ignore o problema de negócio. Procure:

- Contradições de decisão ("consideram, mas decidem por outra coisa")
- Distância entre discurso e prática ("todos falam, ninguém faz")
- Expectativa contra realidade ("parece uma coisa, funciona como outra")
- Hierarquias invisíveis ("quem decide está longe de quem usa")

Liste em linguagem humana e curta. Cada uma é candidata a Problem. Para cada tensão, anexe a evidência e classifique o peso: decisiva, qualificadora ou ornamental. Sem dado de decisão, aplique o teto. Ornamentais saem aqui e vão para os descartes.

Quando o material já chega como inventário de tensões (`03-tensoes.md`, da `tension-mining`) ou como lista de tensões aprovadas (`02-leitura-cultural.md`, da `trend-spotting`), o passo muda de extração para conferência: confira o peso de cada uma contra a evidência anexada. Peso inflado é rebaixado antes de qualquer flip. O eixo e o mecanismo que o inventário traz são candidatos: o flip é testado aqui.

### Passo 2: forçar o flip em cada candidata

Nomeie o eixo de cada Problem e tente a inversão pelos três mecanismos. Se o flip resiste a duas ou três tentativas, descarte a candidata e registre o motivo. Insistir em tensão que não vira produz insight fraco.

### Passo 3: escrever o Advantage com lastro

Volte ao material e procure o que só essa marca tem: ativo, história, posição, dado. Escreva o Advantage ligando esse lastro ao vocabulário do Insight, com o lastro citado no campo ou em linha anexa. Não invente lastro. Se o material não traz, pergunte.

### Passo 4: escrever a Strategy como demonstração

"Mostrar que [ação visível e concreta]."

### Passo 5: rodar a bateria de seis testes

1. **Humano:** o Problem é tensão de gente, sem verbo de negócio?
2. **Flip:** o eixo cabe em uma palavra e aparece nos dois campos com sinal invertido?
3. **Ligação:** o Advantage usa o vocabulário do Insight sem frase no meio?
4. **Demonstração:** a Strategy começa com "mostrar que" e dá para filmar?
5. **Só essa marca assina:** nomeie quem disputa a mesma decisão do público e pergunte se esse concorrente assinaria os quatro campos. Responda com o lastro à vista. Sem lastro nomeado, a resposta é "assinaria" e o teste reprova. Se o material não nomeia concorrentes, não pule o teste: defina o conjunto pela categoria e registre "conjunto inferido da categoria, e não do material".
6. **Plano correto:** o peso da tensão sustenta o plano? Posicionamento exige decisiva. Credencial aceita qualificadora. Ornamental reprova em qualquer plano.

Falha em 1 a 4: reescreva o campo. Falha em 5: volte ao material atrás de ativo real. Sem ativo, descarte. Falha em 6: mude o plano ou descarte. Nunca promova.

## Mais de um Four Points

Se há mais de um território, cada território vira **um** candidato. Eles não concorrem: ficam em planos diferentes (posicionamento, credencial, arquitetura). Na entrega, diga o plano de cada um e a ordem útil entre eles.

**Sem cota.** Não existe número certo de Four Points. Um que só essa marca assina vale mais que três com enchimento. Se o processo aprova um, entregue um.

**Fusão.** Se dois territórios geram o mesmo flip, são o mesmo território. Junte.

## A entrega

Um documento em markdown. Arquivo padrão do pacote: `04-four-points.md` na pasta do projeto.

**Para cada Four Points aprovado:**
- Os quatro campos, uma frase cada
- Eixo (uma palavra) e mecanismo do flip
- Lastro do Advantage (ativo ou dado citado)
- Plano e a evidência que sustenta o plano
- Bateria de seis testes com o resultado de cada um, à vista

**Descartes:** cada tensão descartada, com o motivo (resistiu ao flip, peso insuficiente). Descarte é entrega: diz em que territórios parar de investir.

**Três registros contra o genérico**, uma a três linhas cada, antes de fechar:

- **Olhar de fora:** que disciplina de fora do marketing entrou na análise (antropologia, economia comportamental, semiótica, história, urbanismo)?
- **Resposta óbvia:** que resposta qualquer agência daria a este briefing, e a que distância a nossa está dela? Perto demais, volta.
- **Repetição:** esta tese já foi usada para esta marca ou categoria? Se a pessoa mantém registro de teses anteriores, consulte. Repetir só de propósito e dizendo que é repetição.

**Narrativa da estratégia**, descrita a seguir.

## Narrativa da estratégia (obrigatória)

Um Four Points aprovado nos seis testes ainda não está entregue. Falta a narrativa: uma página de prosa que conta a estratégia como história, para quem não acompanhou o processo.

1. **Uma imagem sustenta o texto inteiro.** A imagem do flip abre, atravessa e fecha a página. Uma imagem só, e não um buquê.
2. **Evidência dentro da frase.** O dado que sustenta a tensão aparece na narrativa, com a fonte, e não em nota ao lado.
3. **Leveza a serviço do argumento.** Humor cabe quando faz o raciocínio andar.
4. **Tamanho:** 250 a 400 palavras. Se precisa de mais, o Four Points está mal resolvido.
5. **Percurso:** abre no problema vivido (cena reconhecível), passa pelo porquê (evidência), vira no insight, chega ao papel da marca e fecha apontando a estratégia.
6. **Título:** o nome da estratégia em uma linha.
7. **Limite:** a narrativa fecha apontando a estratégia. Não escreve tagline, não escreve texto publicitário, não propõe peça. Página que termina em slogan passou do limite.

Escreva no idioma do material da pessoa. Antes de entregar, revise: frases diretas, sem jargão, sem adjetivo que não trabalha.

## Modo crítica

Quando a pessoa traz um Four Points pronto, rode a bateria na ordem. Aponte o primeiro teste que reprova, com a correção específica, antes de listar as outras falhas.

A porta de entrada vale aqui também. Se o Four Points chega sem material, marque o teste 6 como **não verificável** e peça a evidência. A correção pode propor um flip candidato sobre o eixo, marcado como candidato e condicionado à evidência. Reescrever o Four Points inteiro sem material é geração disfarçada, e a skill não faz.

Padrões que se repetem:

- **Problem que é diagnóstico de negócio:** reescreva em linguagem humana
- **Insight que parafraseia:** nomeie o eixo e force a inversão
- **Advantage que concorrente assina:** exija lastro em ativo real
- **Strategy que virou plano de ação:** reduza a uma demonstração visível
- **Território sedutor sobre tensão fraca:** aponte a evidência que reprova e rebaixe o plano

Se a pessoa resistir à crítica, mantenha a posição, cite o teste que reprova e explique por quê. Four Points complacente é pior que Four Points ausente.

## Tom da entrega

Frases curtas, linguagem direta. Campo que precisa de parágrafo para se justificar é campo fraco: cada um dos quatro cabe em uma frase.

Evite enfeite, adjetivo sem função e oposição vazia. Evite "não só... mas também". Um Four Points bem feito parece óbvio depois de lido.

## Trabalhando com as outras skills do pacote

Esta skill funciona sozinha, desde que receba tensão com evidência. Com o pacote completo, ela é a última etapa:

`problem-framing` (`01-problema.md`) → `trend-spotting` (`02-leitura-cultural.md`, quando o trabalho pede leitura de cultura e tendências) → `tension-mining` (`03-tensoes.md`) → `four-points` (`04-four-points.md`)

Leia os documentos anteriores, se existirem, antes do passo 1. Se houver só a leitura cultural, sem inventário, ela serve de entrada do mesmo jeito. Depois da entrega, o próximo passo é da pessoa: briefing criativo, arquitetura de mensagem ou plano. Sugira com uma frase. Não execute.

## Referências

- `references/antipadroes.md`: quatro Four Points que parecem certos e reprovam, com a correção
- `references/caso-sriracha.md`: três Four Points de Natalie Brinkman para Sriracha, com a análise de eixo e mecanismo de cada um
- `exemplos/quintal-04-four-points.md`: exemplo completo de saída, com marca fictícia

## Créditos

Four Points (Problem, Insight, Advantage, Strategy) é de **Mark Pollard**, apresentado no livro *Strategy Is Your Words* (2020) e no trabalho da comunidade [Sweathead](https://www.sweathead.com). Vale ler a fonte: [markpollard.net](https://www.markpollard.net).

O caso Sriracha, em `references/caso-sriracha.md`, é de **Natalie Brinkman**: os três Four Points são dela, citados no original com crédito, e foram comentados por Pollard no episódio [A Strategy For Sriracha](https://creators.spotify.com/pod/profile/sweathead-by-mark-pollard/episodes/A-Strategy-For-Sriracha--GetToBy--Tensions-Facing-Strategists-And-Advertising-News---Hells-Kitchen--NYC-e22jo73) do podcast Sweathead. A análise que acompanha o caso é desta skill.

Esta skill não reproduz texto de Mark Pollard. São formulação desta skill, e não do framework original: a porta de entrada por evidência, a regra do flip por eixo e os três mecanismos, a hierarquia de peso (decisiva, qualificadora, ornamental), os três planos, a bateria de seis testes, a regra "mostrar que", os registros contra o genérico e as regras da narrativa. Se alguma delas contradisser o autor, vale o autor.
