# Documentação da API

## Como a API é Documentada

**Decidido.** O próprio Django gera a lista de endpoints, com parâmetros, respostas e exemplos, a partir do código. Este arquivo explica só o que é geral e **não lista endpoints**, para não ficar diferente do que a API faz.

**Proposta:** a ferramenta é o [drf-spectacular](https://drf-spectacular.readthedocs.io/). Ele gera um arquivo no padrão OpenAPI e uma página em que dá para ler e testar a API.

| O que | Onde |
|---|---|
| Página da documentação | A definir |
| Arquivo OpenAPI | A definir |

Ao criar ou mudar um endpoint, escreva a descrição e um exemplo no código. A página se atualiza a partir deles.

## Contrato Primeiro

**Decidido:**

- O back-end gera o formato da API a partir do código.
- O front-end usa tipos criados a partir desse formato.
- Uma verificação automática no pull request falha quando os dois lados não batem.

**Proposta:** o back-end publica o formato antes de programar as regras, e o front-end trabalha com dados fictícios até a API ficar pronta.

## Regras Gerais

| Regra | Situação |
|---|---|
| Visitantes consultam a API sem login | Decidido |
| Rascunhos e conteúdo em revisão nunca aparecem nas respostas (R9) | Decidido |
| As respostas atendem qualquer curso e campus cadastrado, sem regra fixa para um deles (R11) | Decidido |
| Dados pessoais, como celular e matrícula, nunca aparecem (R5) | Decidido |
| A API é só de leitura, e toda edição passa pelo painel | Proposta |
| As respostas trazem a fonte e a data da atualização (R10) | Proposta |
| Endereço base, versões, paginação e limite de requisições | A definir |

## Códigos de Status

Os que se aplicam a uma API só de leitura:

| Código | Significado |
|---|---|
| 200 | Sucesso |
| 400 | Parâmetro inválido |
| 404 | Não existe ou ainda não foi publicado |
| 405 | Método não permitido, como tentar gravar |
| 500 | Erro interno do servidor |

Um conteúdo não publicado responde 404, e não 403, para não revelar que existe um rascunho.
