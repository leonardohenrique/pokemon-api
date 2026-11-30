# Padrões de Codificação

Este documento define os padrões e boas práticas de codificação adotadas no projeto Pokémon API para garantir qualidade e consistência no código.

## Linguagem e Estilo

- O projeto é escrito em Go (Golang).
- Utilize `gofmt` para formatar o código antes de commitar.
- Nomeie funções, variáveis e pacotes de forma clara e idiomática.

## Estrutura do Código

- Separe a lógica em pacotes como `handlers`, `store`, `models` e `middleware`.
- Utilize interfaces para abstrair implementações sempre que possível.

## Boas Práticas

- Valide todos os inputs para evitar dados inválidos.
- Use contextos para requisições HTTP quando aplicável.
- Documente funções públicas com comentários breves explicando seu propósito.

## Testes

- Escreva testes unitários para funções críticas.
- Siga o padrão de nomenclatura `_test.go` para arquivos de teste.

## Commits

- Utilize mensagens claras, no tempo presente e em inglês.

## Revisão

- Código deve ser revisado por pelo menos um mantenedor antes de merge.

Este padrão será atualizado conforme o projeto evoluir.