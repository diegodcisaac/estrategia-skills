# Modelo do documento

Use quando o resultado for guardado ou enviado a alguém. A versão curta tem as partes 1 a 6. As partes 7 a 9 entram quando houver conteúdo para elas. Não preencha uma parte só para ela existir.

## Cabeçalho

```yaml
---
tipo: enquadramento-de-problema
cliente: <nome, "próprio negócio" ou "interno">
projeto: <nome do projeto, se houver>
data: <AAAA-MM-DD>
status: <provisorio | confirmado>
foco: <negocio | mercado | cultura>
proximo_passo: <ação, nome da skill ou "pausa">
---
```

`confirmado` indica que a causa tem evidência. A concordância da pessoa não basta.

## Partes

### 1. O pedido

O que a pessoa trouxe, com as palavras dela, em bloco de citação.

### 2. O que é fato e o que é opinião

Duas listas curtas. Todo número vem com a origem e o período.

### 3. Por que isso acontece

A sequência de porquês, com cada passo marcado:

```
1. O que se vê: [...] (fato)
2. Por quê? [...] (fato)
3. Por quê? [...] (suposição)

Paramos aqui porque: [dá para mexer nisto | não dá para mudar, e é preciso levar em conta]
Outra explicação possível: [...]
```

### 4. O problema

```
**Problema:** [uma frase, com quem, o que acontece e por quê]
**O que mostraria que está errado:** [um fato que dá para conferir]
**Foco:** [negócio, mercado ou cultura], com [contexto, se houver]
```

### 5. O que muda primeiro

```
**Objetivo principal:** [um]
**Fica para depois:** [o que saiu, e por quê]
```

Meta com número só entra se a pessoa der. Diga quem a definiu.

### 6. Primeiro passo

Uma ação e o motivo, em uma frase. Ver `proximo-passo.md`.

### 7. O que falta conferir

```
- Suposição: [...]. Como conferir: [...].
```

Comece pela que mais mudaria a frase do problema.

### 8. A pessoa por trás

```
**Quem vive isso, e quando:** [...]
**O que está em jogo para ela:** [...]
**O que a marca pode dizer sobre isso:** [...]
```

Marque o que é suposição.

### 9. O pedido e o que o problema mostra

Só quando houver diferença entre os dois:

```
**Foi pedido:** [...]
**O problema mostra:** [...]
**Quem decide, e o que decidiu:** [... ou "ainda não conversado"]
```

## Quando a resposta está com outra pessoa

As partes 3 a 5 ficam provisórias. Antes do primeiro passo, entra a lista de perguntas, com sete no máximo:

```
**Pergunta:** [...]
**Por que importa:** [o que muda conforme a resposta]
**O que já sabemos:** [dado e fonte, se houver]
```

## Quando não há um problema a descobrir

Se a decisão já foi tomada, ou se o pedido não tem um fato por trás, registre em poucas linhas o que foi pedido e o que há a fazer. Isso evita repetir a conversa.

## Nome do arquivo

`01-problema.md` na pasta do projeto. Sem pasta: `problema-<assunto>-<AAAA-MM-DD>.md`.
