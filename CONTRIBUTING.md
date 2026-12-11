# Como contribuir

Correções e sugestões são bem-vindas, em português ou em inglês.

## O que ajuda mais

- **Erro de crédito ou de fonte.** Método atribuído à pessoa errada, link quebrado, descrição que distorce o original. Tem prioridade sobre todo o resto.
- **Instrução que o agente entende mal.** Conte o que você pediu, o que a skill fez e o que você esperava.
- **Trecho confuso.** Jargão sem explicação, frase que precisa ser lida duas vezes.

Abra uma issue descrevendo o caso. Para mudança pequena, um pull request direto resolve.

## Regras para pull requests

1. **Nada de dado real.** Exemplos usam marca fictícia e números inventados, com aviso no topo. Nenhum nome de cliente, de projeto ou de pessoa.
2. **Método de terceiro leva crédito e link.** Descreva com suas palavras. Não copie texto de livro, artigo ou curso. Atualize o [CREDITOS.md](CREDITOS.md).
3. **Uma skill, uma pasta.** `skills/<nome>/SKILL.md`, com `references/` para o detalhe e `exemplos/` para a saída de exemplo. O `name` do cabeçalho é igual ao nome da pasta.
4. **SKILL.md curto.** Menos de 500 linhas. O que for detalhe vai para `references/`.
5. **Linguagem simples.** Frases diretas, sem emoji, sigla com o nome completo na primeira vez.
6. **Rode a validação antes de enviar:**

```bash
bash scripts/validar.sh
```

## Novas skills

Este pacote cobre o caminho do problema ao insight. Proposta de skill nova é bem-vinda quando continua esse caminho. Abra uma issue antes de escrever, para combinar o recorte.

## Licença

Ao contribuir, você concorda em licenciar sua contribuição sob a [licença MIT](LICENSE) do projeto.
