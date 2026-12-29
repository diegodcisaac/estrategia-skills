# Como contribuir

Correções e sugestões são bem-vindas, em português ou em inglês.

## Contribuições prioritárias

- **Erro de crédito ou de fonte.** Método atribuído à pessoa errada, link quebrado ou descrição que distorce o original. É a prioridade máxima.
- **Instrução mal interpretada pelo agente.** Informe o pedido, o que a skill fez e o resultado esperado.
- **Trecho confuso.** Jargão sem explicação ou frase que exige releitura.

Abra uma issue com a descrição do caso. Mudanças pequenas podem ir direto em um pull request.

## Regras para pull requests

1. **Dados fictícios.** Os exemplos usam marca e números fictícios, com aviso no topo. Não inclua nomes de clientes, projetos ou pessoas.
2. **Crédito e link para métodos de terceiros.** Descreva com as suas palavras, sem copiar textos de livros, artigos ou cursos. Atualize o [CREDITOS.md](CREDITOS.md).
3. **Uma skill, uma pasta.** `skills/<nome>/SKILL.md`, com `references/` para o detalhe e `exemplos/` para a saída de exemplo. O `name` do cabeçalho é igual ao nome da pasta.
4. **SKILL.md curto.** O limite é de 500 linhas. Os detalhes ficam em `references/`.
5. **Linguagem direta e precisa.** Use frases curtas, termos da área definidos na primeira ocorrência e siglas por extenso na primeira menção. Não use emojis.
6. **Validação antes do envio:**

```bash
bash scripts/validar.sh
```

## Novas skills

Este pacote cobre o percurso do problema ao insight. Propostas de novas skills são bem-vindas quando dão continuidade a esse percurso. Abra uma issue antes de escrever, para definir o escopo.

## Licença

Ao contribuir, você concorda em licenciar sua contribuição sob a [licença MIT](LICENSE) do projeto.
