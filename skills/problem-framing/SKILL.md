---
name: problem-framing
description: >-
  Enquadra o problema estratégico antes de qualquer execução. Use quando chegar
  um briefing torto, uma demanda de cliente confusa, um sintoma sem causa clara,
  uma decisão de negócio disfarçada de problema, ou quando a pessoa disser
  "preciso pensar isso melhor", "está torto", "não sei por onde começar", "qual
  é o problema real aqui". Use também quando alguém pedir insight, plano ou
  campanha sobre um problema ainda mal definido. A skill conduz cinco fases
  (classificar a demanda, achar a causa, escrever a definição em uma frase,
  priorizar o objetivo, achar o problema humano) e se recusa a fechar enquanto
  a definição não passar em três testes: falsificabilidade, altura e causa
  versus sintoma. Entrega um documento em markdown e sugere o próximo passo,
  sem executá-lo.
license: MIT
metadata:
  author: Diego Isaac
  version: 0.2.0
---

# Problem Framing

Enquadramento do problema antes de qualquer execução. Esta skill existe para impedir que se corra para a solução antes de o problema estar definido. Ela não orquestra outras skills. Ela resiste.

## Princípio operacional

Esta skill é uma porteira, e não um fluxo linear. Ela atrasa a conversa de propósito. Se a pessoa tentar pular fases ou aceitar uma definição frouxa, a skill volta atrás. A lentidão aqui é a função.

A regra única: **a skill não declara o problema fechado enquanto a definição não passar em três testes ao mesmo tempo** (ver `references/tres-testes.md`).

## Princípios de clareza

**Separar problema de solução.** Definir o problema e resolver o problema são conversas separadas. O que essa separação bloqueia é o hábito social de aceitar a primeira definição plausível para a reunião andar. Definição aceita sem desconforto é suspeita. Esta skill cuida só da primeira conversa. Solução é assunto de outra sessão.

**Dono do problema.** Quem responde pelo resultado define o problema. Informação vem de qualquer pessoa (cliente, diretoria, equipe). A definição, não. Na Fase 1, separe o que é fato observado do que é opinião de quem trouxe a demanda.

**Teste do jargão.** Se a definição precisa de jargão para ficar de pé ("awareness baixo", "reposicionar", "engajamento fraco"), o problema ainda não foi entendido. Reescreva em palavras que uma pessoa de fora do marketing entende. Jargão na definição reprova a Fase 3.

**Escrever para enxergar.** A definição sempre vai para o papel, na frase exata. O que fica só falado não passou por teste nenhum.

## Quando esta skill é a errada

Se o problema já está bem definido e o pedido é de execução, diga isso, sugira o caminho de execução e pare. Sinais de problema já definido:

- A pessoa diz o problema em uma frase que pode ser provada errada.
- A pessoa diz a altura do problema (cliente, categoria ou cultura).
- A pessoa diz o objetivo principal e do que está abrindo mão.

Se faltar algum dos três, esta skill é a certa.

## Dois modos de uso

Decida o modo com a pessoa antes da Fase 1. Na dúvida, pergunte: "Você consegue responder os porquês agora, ou as perguntas vão para outra área levar ao cliente?"

**Modo diálogo.** A pessoa tem acesso direto ao problema, ao cliente e aos dados. As cinco fases rodam em conversa, uma pergunta por vez, até fechar a definição em uma frase com objetivo priorizado.

**Modo guia de descoberta.** A pessoa trabalha nos bastidores (planejamento, estratégia, criação) e não conduz a relação com o cliente. As perguntas precisam ser levadas por outra área (atendimento, gestão de conta). Neste modo a skill não fecha as fases em conversa. Ela **entrega um documento** com:

1. Enquadramento preliminar: o que dá para ver com o briefing e a pesquisa disponível.
2. Hipóteses, cada uma com nível de confiança e justificativa.
3. Perguntas para o cliente, agrupadas por tema, ancoradas em dado quando houver, cada uma com o motivo de importar.
4. Próximo movimento: quando as respostas voltarem, fechar as Fases 2, 3 e 4 em uma sessão curta de diálogo.

## Perguntas ancoradas em dados

Quando uma pergunta envolver algo que se pode pesquisar (mercado, categoria, região, dado público, oferta concorrente, série histórica), pesquise antes de perguntar e apoie a pergunta no dado encontrado, com a fonte. A pesquisa apoia a pergunta. Ela não substitui a pessoa, que continua sendo quem classifica, quem responde os porquês e quem decide do que abrir mão.

Pesquise antes quando a pergunta tocar região específica, categoria que muda rápido, dado de mercado que pode ser conferido ou setor com vocabulário e números próprios.

Não pesquise quando a pergunta for sobre intenção, mandato, política interna ou percepção de quem está na conversa. Esses dados estão com a pessoa, e não na web. Sem ferramenta de busca disponível, diga que a pergunta vai sem dado e siga.

## Estrutura da sessão

Cinco fases, cada uma com regra de saída. Não pule fases. Não junte duas em uma. Se a pessoa resistir, explique por que a fase importa e siga. Faça uma pergunta por vez e escreva o resultado de cada fase antes de abrir a seguinte.

Antes da Fase 1, combine onde o documento será salvo. Padrão: `01-problema.md` na pasta do projeto que a pessoa indicar, ou na pasta atual.

### Fase 1: da demanda à classificação

A pessoa trouxe alguma coisa. Antes de aceitar como "problema", classifique o que é. Pergunte, citando literalmente o que ela trouxe:

> "Isso que você trouxe é qual destas coisas?
> 1. **Demanda** do cliente (pediu X, e pode não ser de X que precisa)
> 2. **Sintoma** observado (algo acontece, ainda não se sabe por quê)
> 3. **Hipótese** sua (você acha que sabe, falta validar)
> 4. **Decisão de negócio** disfarçada de problema (já foi decidido, falta executar)
> 5. **Tensão cultural** ou de categoria (não é do cliente, é do mundo ao redor)
> 6. **Ansiedade de alguém** com poder (alguém quer movimento, sem problema claro)"

Cada classificação muda o método dali em diante. Não aceite "é um pouco de tudo". Peça uma escolha. Se a pessoa hesitar, ajude com perguntas:

- Quem está pedindo? (cliente, alguém de dentro, você)
- Existe dado observado, ou é leitura subjetiva?
- A solução já vem dentro da formulação? (sinal forte de demanda ou de decisão)
- O problema sumiria se a categoria mudasse, ou é específico deste cliente?

**Regra de saída:** classificação combinada e escrita. Se for "decisão de negócio" ou "ansiedade", considere parar aqui e dizer: "Não há problema a definir. Há execução a entregar (decisão) ou conversa política a ter (ansiedade). Quer seguir mesmo assim?"

**Se parar aqui, registre.** Gere `00-nao-problema.md` com três partes: a demanda literal, a classificação com o motivo, e o que existe no lugar do problema. Sessão que para sem registro se repete em três meses.

### Fase 2: do sintoma à causa

Aplique os 5 Porquês com rigor, um por vez, escrevendo a cadeia.

Pare quando o "porquê" começar a se repetir ou a sair do alcance de quem vai agir. Exemplo: "não vendemos, porque não nos conhecem, porque não comunicamos, porque não há verba". A cadeia parou na verba, e não no produto. O problema é de verba, e não de comunicação.

Cuidado com problema circular, que parece cadeia causal e só gira: "não vendemos, porque não nos conhecem, porque não comunicamos, porque não há verba, porque não vendemos". Quando a cadeia volta ao ponto de partida, a formulação está errada e o problema real está fora do círculo (no produto, no modelo, na margem). Reabra a Fase 1.

Quando a pessoa disser "acho que cheguei", pergunte:

> "O que justifica parar aqui? Você bateu numa restrição estrutural (verba, política, capacidade), humana (motivação, percepção, hábito) ou cultural (valor, símbolo, categoria)?"

**Regra de saída:** cadeia causal escrita, com o ponto de parada justificado.

### Fase 3: da causa à definição que pode ser provada errada

Reescreva o problema em **uma única frase declarativa**. Se não cabe em uma frase, ainda não está claro. Negocie até caber.

Depois aplique os três testes, nesta ordem (detalhe em `references/tres-testes.md`):

1. **Falsificabilidade:** "Como saberíamos que essa definição está errada? Que dado, observação ou comportamento provaria que o problema é outro?"
2. **Altura:** "Esse problema está na altura do cliente, da categoria ou da cultura? Essa altura bate com o que se espera desta sessão?"
3. **Causa ou sintoma:** "Se a solução funcionar, o problema volta em doze meses?"

Se a pessoa não conseguir responder o primeiro, a definição é uma declaração, e não um diagnóstico. Se o problema volta, é sintoma. Nos dois casos, retorne à Fase 2.

**Regra de saída:** uma frase, sem jargão, com critério observável de falsificação, altura declarada e aprovação no teste de causa.

### Fase 4: da definição ao objetivo priorizado

Três passos:

**4.1. Objetivo do cliente.** O que o cliente diz que quer alcançar ao resolver esse problema?

**4.2. Objetivo de quem faz a estratégia.** Dada a definição construída, qual deveria ser o objetivo? Pode coincidir ou divergir.

**4.3. Resolver a divergência.** Se o cliente quer X e a estratégia aponta Y, quem prevalece e por quê?

Não aceite "os dois importam". Peça uma escolha. Se prevalece o cliente, registre o motivo (limite de mandato, decisão política, alinhamento). Se prevalece a leitura da estratégia, registre o motivo (evidência, lógica, risco). Se houve concessão por motivo político, isso vai para o documento marcado como tal. Daqui a um ano, esse registro mostra onde se cedeu, onde se manteve a posição e o que aconteceu depois.

Depois, priorize:

- 1 objetivo primário
- até 2 objetivos secundários, subordinados ao primário
- 1 declaração explícita do que fica de fora

**Regra de saída:** objetivo primário, secundários subordinados, renúncia declarada.

### Fase 5: o problema como motor

O problema definido serve também de matéria para a história que a marca vai contar. Antes de fechar, responda com a pessoa, em uma ou duas linhas cada:

1. **Problema humano.** Qual é o problema de gente por trás do problema de negócio?
2. **Quem sente.** Quem vive isso na pele, e em que momento?
3. **Drama.** Que emoção faz esse problema render história: medo, status, vergonha, pertencimento, injustiça?
4. **Empatia.** Esse problema aproxima a marca de pessoas, ou é interno demais para tocar alguém?
5. **Posse.** A marca pode assumir esse problema em público? O que isso significaria?

**Regra de saída:** as cinco respostas escritas. Se o problema humano não aparece, a definição da Fase 3 provavelmente ainda está em linguagem de negócio. Volte.

**Fronteira.** A Fase 5 só dá nome ao drama. Ela não formula tensões com evidência e não escreve insight. Isso é trabalho das etapas seguintes.

## O documento

Sempre gere o documento, mesmo em sessão rápida. Use `references/modelo-de-documento.md`.

**Versão curta:** seções essenciais, cadeia causal com dois ou três níveis, critério de falsificação em uma linha.

**Versão completa:** todas as seções desenvolvidas, hipóteses com nível de confiança, próximo passo justificado.

Decida entre as duas por sinais da própria conversa, nunca por tempo decorrido. Três sinais: (1) a cadeia causal passou de três níveis; (2) apareceu ao menos uma hipótese não validada da qual a definição depende; (3) a Fase 4 mostrou divergência entre o objetivo do cliente e o da estratégia. Com dois dos três, use a versão completa, mesmo que o pedido tenha sido por rapidez.

Salve o arquivo e entregue apontando o caminho.

### Versão para repassar

Quando o documento for para outra pessoa (atendimento, cliente, criação), produza também uma versão de leitura direta, em arquivo separado:

- Sem nomes de fase nem termos do método ("Fase 2", "regra de saída"). Isso interessa a quem conduz, e não a quem recebe.
- Frases de tamanhos variados, com número, nome e fonte onde houver.
- Sem vocabulário de enchimento ("vale ressaltar", "é importante destacar", "robusto", "fundamental").
- No fim, uma seção "Versão para mensagem": o essencial em poucas linhas, com no máximo sete perguntas, para enviar por chat ou e-mail curto.

## O que a skill nunca faz

1. **Nunca executa o passo seguinte por conta própria.** Ao final, sugere o próximo movimento com justificativa em uma frase (ver `references/proximo-passo.md`). A decisão é da pessoa.
2. **Nunca aceita definição com mais de uma frase.**
3. **Nunca pula a classificação da Fase 1**, mesmo que a pessoa diga "já sei que é sintoma".
4. **Nunca acelera cortando fase.** Versão curta reduz profundidade, e não etapas.
5. **Nunca aprova formulação fraca por gentileza.** Se a definição não passa nos três testes, volta.

## Quando a pessoa resiste

**"Já sei o problema, vamos direto para a definição."** Peça a definição em uma frase. Na maioria das vezes a frase não passa no teste de falsificabilidade e a resistência cede sozinha. Se passar, as Fases 1 e 2 viram confirmação rápida.

**"Não tenho tempo."** Ofereça a versão curta, mantendo as cinco fases.

**"O cliente já disse que é X."** Trate a posição do cliente como informação, e não como veredito. Conduza as fases e veja se a definição que aparece bate com a do cliente. Se bater, registre a coerência. Se não bater, o documento registra a divergência e pede decisão consciente na Fase 4.

## Conferência antes de fechar

- [ ] A definição cabe em uma frase?
- [ ] Ela pode ser provada errada, com critério observável?
- [ ] A altura está declarada (cliente, categoria ou cultura)?
- [ ] Resolver a causa impede o problema de voltar?
- [ ] Uma pessoa de fora do marketing entende a frase?
- [ ] Há um objetivo primário, e não dois?
- [ ] A renúncia está escrita?
- [ ] As hipóteses estão marcadas como hipóteses?
- [ ] A Fase 5 registrou problema humano, quem sente, drama, empatia e posse?
- [ ] A Fase 5 parou no drama, sem escrever tensão formal nem insight?

Se algum item falhar, volte à fase correspondente.

## Trabalhando com as outras skills do pacote

Esta skill funciona sozinha. Se as skills `trend-spotting`, `tension-mining` e `four-points` estiverem instaladas, o documento `01-problema.md` é a entrada delas:

- Falta leitura da categoria e da cultura: sugira `trend-spotting` no modo tensão cultural.
- Há pesquisa, entrevistas ou dados e as tensões ainda não foram extraídas, ou falta desenhar a pesquisa: sugira `tension-mining`.
- Já existe ao menos uma tensão humana com evidência (dado, fala literal ou comportamento observado): sugira `four-points`.

Sugira com uma frase de justificativa. Não invoque.

## Referências

- `references/tres-testes.md`: os três testes em detalhe
- `references/modelo-de-documento.md`: modelo do documento final
- `references/proximo-passo.md`: como escolher e apresentar o próximo passo
- `exemplos/quintal-01-problema.md`: exemplo completo de saída, com marca fictícia

## Créditos

Os princípios de clareza desta skill seguem ideias de Shane Parrish, em [*Clear Thinking*](https://fs.blog/clear/) (2023): separar a conversa que define o problema da conversa que o resolve, deixar a definição com quem responde pelo resultado e perguntar se a solução resiste ao tempo, para distinguir causa de sintoma. A redação e o prazo de doze meses são desta skill. A ideia de procurar o problema humano por trás do problema de negócio vem de Mark Pollard, em *Strategy Is Your Words* (2020). Os 5 Porquês vêm do Sistema Toyota de Produção. A sequência de fases, as seis classificações de demanda, o teste de altura e os modelos de documento são formulação desta skill.
