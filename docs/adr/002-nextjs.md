# ADR-002: Usar NextJS no Frontend (Client)

- **Situação:** Decidido
- **Data:** 30/12/2026
- **Quem decidiu:** Entony
- **Requisitos ligados:** R13

## Contexto

- NextJS é um dos frameworks mais utilizados para desenvolvimento Frontend
- Possui renderização hibrida: suporta SSR (renderização no servidor) e SSG (geração de páginas estáticas)
- Permite criar componentes no servidor para reduzir o Javascirpt enviado ao navegador
- Otimizações nativas
- Complementa com o React Native ensinado na disciplina de Desenvolvimento para Dispositivos Móveis

## Opções

| Opção                              | A favor                                                                                                                                                                       | Contra                                                                                                                             |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| NextJS                             | Fará com que os pesquisadores posteriores aprendam mais sobre o desenvolvimento Javascript/Typescript e facilita a manutenção e componentização para a reutilização de código |
| Django Templates (arquitetura MVT) | Já é algo utilizado no desenvolvimento do dia a dia dos pesquisadores                                                                                                         | A utilização de Django Templates torna a sintaxe o código mais confuso e utilizar o Django puramente centraliza bastante o sistema |

## Decisão

Vamos utilizar NextJS por sua imensa quantidade de bibliotecas de componentes do ambiente Javascript e manutenibilidade.

## Consequências

- **Ganhamos:** Suporte e facilidade de aplicar diferentes conceitos e ferramentas
- **Pagamos:** A equipe precisa saber Javascript/Typescript

## Quando rever

Quando nenhum dos futuros pesquisadores conseguir dar manutenção por não estar, e nem conseguir, familiarizado com a tecnologia.
