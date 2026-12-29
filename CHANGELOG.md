# Histórico de versões

## 0.3.1

- Revisão de linguagem na documentação e nas instruções das skills. O método e os critérios não mudaram.

## 0.3.0

- Página do pacote reescrita: começa pela situação da pessoa, e a instalação pelo aplicativo vem primeiro

- `problem-framing` 0.3.0: conversa em palavras comuns, com palpite em cada pergunta
- `problem-framing`: atende quem cuida do próprio negócio, com exemplo novo (confeitaria)
- `problem-framing`: para quando a pessoa quer e entrega o resultado como provisório
- `problem-framing`: cada passo da causa vem marcado como fato ou suposição
- `problem-framing`: o campo `altura` do documento agora se chama `foco`, com os valores negócio, mercado e cultura
- `trend-spotting` 0.3.0: novo caminho de resposta rápida para "vale entrar nessa trend?", com exemplo (pet shop)
- `trend-spotting`: os cinco critérios e os três testes de armadilha viraram seis perguntas, porque se repetiam
- `trend-spotting`: um retrato de hoje deixa de valer como prova de mudança
- `trend-spotting`: saíram as faixas de adoção em porcentagem, que não tinham fonte
- `trend-spotting`: `frameworks.md` agora é `roteiros-de-busca.md`
- `tension-mining` 0.3.0: começa pelo material que a pessoa já tem, com exemplo novo (avaliações de um café)
- `tension-mining`: resumo na conversa, com a prova e o que pode desmentir. O documento só é feito quando ajuda
- `tension-mining`: a sondagem virou um passo do planejamento da pesquisa, e a prontidão de flip saiu, porque a `four-points` já faz esse teste
- `tension-mining`: detalhes foram para `onde-procurar.md` e `planejar-pesquisa.md`
- `four-points` 0.3.0: conversa em palavras comuns, mostra opções de virada e a pessoa escolhe, com exemplo novo (café)
- `four-points`: começa com uma coisa real que o cliente disse ou fez. Com pouca prova, a estratégia sai como provisória
- `four-points`: o resultado traz o que pode dar errado e um teste pequeno. A história em uma página e o documento são feitos quando ajudam
- `four-points`: a avaliação começa pelo que funciona e considera o motivo de quem discorda
- `four-points`: `antipadroes.md` agora é `erros-comuns.md`, e o caso Sriracha ganhou versão em português
- Exemplo da Quintal: a causa passa a constar como suposição, porque o motivo mais citado responde por 38% dos cancelamentos

## 0.2.0

- Nova skill `tension-mining`: mineração de tensões em material bruto, com dez movimentos, hierarquia de evidência, bateria de seis testes e modo de desenho de pesquisa
- O pacote passa a ter quatro etapas. Os arquivos padrão mudaram de nome: a leitura cultural da `trend-spotting` agora é `02-leitura-cultural.md`, o inventário da `tension-mining` é `03-tensoes.md` e a saída da `four-points` é `04-four-points.md`
- A `trend-spotting` continua com os dois modos. O próximo passo sugerido por ela passa a ser a `tension-mining`, e a `four-points` aceita as duas entradas
- Exemplo da Quintal com quatro documentos
- `tension-mining` e `trend-spotting` também em repositório próprio, gerados a partir deste pacote

## 0.1.0

Primeira versão.

- `problem-framing`: enquadramento do problema em cinco fases, com três testes de fechamento e dois modos de uso
- `trend-spotting`: modo tensão cultural (seis passos, cinco critérios, três testes de armadilha) e modo varredura (STEEP, PESTEL, TAPESTRY)
- `four-points`: geração e crítica de Four Points, com porta de entrada por evidência, bateria de seis testes e narrativa da estratégia
- Exemplo completo com a marca fictícia Quintal, uma saída por skill
- Instalação como plugin do Claude Code, por `npx skills` ou por cópia manual
- Caso de referência Sriracha, de Natalie Brinkman, na `four-points`, com crédito e análise própria
- Revisão antes da publicação: créditos conferidos contra as fontes, exemplo da Quintal alinhado às regras das próprias skills
