# ADR-001: Usar Django REST Framework na API

- **Situação:** Decidido
- **Data:** 30/12/2026
- **Quem decidiu:** Entony, responsável pelo projeto
- **Requisitos ligados:** R8, R11 e R14

## Contexto

- Alunos e pesquisadores do NIC vão manter o portal, e a equipe muda com frequência.
- Django é o que geralmente se ensina no campus Canguaretama.
- O portal começa pelo TSI de Canguaretama e deve receber outros cursos e campi.
- O portal é basicamente dados: cursos, disciplinas, matrizes, professores e horários.
- A primeira versão tem publicação prevista para 04/02/2027.

## Opções

| Opção | A favor | Contra |
|---|---|---|
| Django REST Framework | A equipe futura já conhece Django. O Python tem muitas bibliotecas para dados. O Django traz um painel administrativo pronto | Com o site em Next.js, são duas aplicações para manter |
| **A completar por Entony** | | |

<!-- Que outras opções você considerou de verdade? Se não considerou nenhuma, escreva isso. Não invente depois. -->

## Decisão

Vamos usar Django REST Framework porque a manutenção será feita por quem aprende Django no campus Canguaretama. Uma ferramenta que a equipe já conhece vale mais, aqui, do que uma mais nova.

## Consequências

- **Ganhamos:** quem chega ao NIC já conhece a base, e o painel pode atender quem edita o conteúdo.
- **Pagamos:** a equipe precisa saber Python e JavaScript, publicar duas aplicações e manter os dois lados de acordo (ADR-011).

## Quando rever

Se o campus deixar de ensinar Django, se a manutenção passar para um campus que não o ensina, ou se manter duas aplicações se mostrar pesado demais para a equipe do NIC.
