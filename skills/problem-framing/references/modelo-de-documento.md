# Modelo do documento de enquadramento

Use esta estrutura, nesta ordem. Ajuste a profundidade à versão (curta ou completa). O arquivo é markdown simples e abre em qualquer editor.

## Cabeçalho

```yaml
---
tipo: enquadramento-de-problema
cliente: <nome, "interno" ou "n/a">
projeto: <nome do projeto, se houver>
data: <AAAA-MM-DD>
status: <rascunho | validado>
versao: <curta | completa>
modo: <dialogo | guia-de-descoberta>
altura: <cliente | categoria | cultura>
classificacao: <demanda | sintoma | hipotese | decisao | tensao | ansiedade>
proximo_passo: <nome da skill, ação ou "pausa">
---
```

## Corpo

### 1. Demanda original

Citação literal do que a pessoa trouxe, sem edição, em bloco de citação. Fixa o ponto de partida para comparar, depois, o que foi pedido com o que foi feito.

### 2. Classificação

Uma frase com a categoria e uma com o motivo. Separe o que é fato observado do que é opinião de quem trouxe a demanda.

> Classificação: **sintoma**. O cliente observou queda de 30% na retenção e não tem hipótese de causa.

### 3. Cadeia causal

```
1. Sintoma observado: [...]
2. Por quê? [...]
3. Por quê? [...]
4. Por quê? [...]
5. Por quê? [...]

**Ponto de parada:** [restrição estrutural | humana | cultural]
**Justificativa:** [uma frase]
```

Na versão curta, dois ou três níveis bastam.

### 4. Definição do problema

```
**Problema:** [uma frase].
```

Se passar de 25 palavras, está cobrindo coisa demais. Reescreva.

### 5. Como saberíamos que está errada

Uma ou duas frases. Critério específico, observável e testável.

### 6. Altura

Uma palavra (cliente, categoria ou cultura) e uma frase de justificativa. Se houver mais de uma altura, diga qual é foco e qual é contexto.

### 7. Causa ou sintoma

Uma frase com a resposta ao teste: "se a solução funcionar, o problema volta em doze meses?". Se a decisão foi tratar o sintoma de propósito, registre aqui a causa conhecida e o prazo de volta.

### 8. Cliente e estratégia

**O cliente quer:** [uma frase]

**A estratégia aponta:** [uma frase]

**Quem prevalece e por quê:**
- Prevalece: [cliente | estratégia]
- Motivo: [uma ou duas frases]
- Tipo de motivo: [evidência | mandato | risco | política | outro]

Se coincidem, registre: "objetivos coincidem".

### 9. Objetivo priorizado

```
**Primário:** [um objetivo]
**Secundários** (subordinados ao primário):
- [secundário 1]
- [secundário 2]

**Fica de fora:** [o que se deixa de lado de propósito]
```

### 10. Hipóteses

```
- Hipótese (confiança alta): [...]. Como validar: [...].
- Hipótese (confiança média): [...]. Como validar: [...].
- Hipótese (confiança baixa): [...]. Como validar: [...].
```

Sem hipóteses pendentes, registre: "a definição não depende de hipótese não validada".

### 11. O problema como motor

Cinco respostas de uma ou duas linhas:

```
**Problema humano:** [...]
**Quem sente, e quando:** [...]
**Drama:** [...]
**Empatia:** [...]
**Posse:** [...]
```

### 12. Próximo passo

```
**Próxima ação:** [skill, ação ou pausa]
**Justificativa:** [uma frase]
```

Ver `proximo-passo.md`.

### 13. Notas da sessão (versão completa, opcional)

Pontos de atrito na conversa, onde a pessoa resistiu e por quê, concessões políticas que merecem acompanhamento, dúvidas em aberto.

## No modo guia de descoberta

As seções 3 a 9 ficam como **preliminares** e o documento ganha, antes do próximo passo, a seção:

### Perguntas para o cliente

Agrupadas por tema. Para cada pergunta:

```
**Pergunta:** [...]
**Dado que apoia:** [dado e fonte, se houver]
**Por que importa:** [o que muda na definição conforme a resposta]
```

## Nome do arquivo

Padrão do pacote: `01-problema.md` na pasta do projeto. Fora de um projeto: `problema-<assunto>-<AAAA-MM-DD>.md`.
