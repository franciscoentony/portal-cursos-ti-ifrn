# Documento de Requisitos

## 1. Introdução

### 1.1 Propósito

Dizer o que a primeira versão (MVP) do Portal de Cursos de TI do IFRN precisa fazer e como saber se cada parte está pronta.

O portal é para vários cursos de TI e vários campi. **O TSI do campus Canguaretama é o primeiro curso cadastrado**, e o único previsto para a primeira versão. O que é próprio dele, como PPC, matriz e carga horária, é dado do curso, não regra do portal.

**Este arquivo é a fonte única dos requisitos.** Ele parte do documento de requisitos de 30/12/2026 e mantém os mesmos códigos, de R1 a R15. Mudanças de requisito são feitas aqui, por pull request. Tarefas e prazos não ficam aqui: serão registrados como issues.

### 1.2 Origem de cada requisito

- **Decidido:** o responsável pelo projeto aceitou o requisito e o teste de aceite dele.
- **Proposta:** ainda precisa do ok do responsável. Hoje nada neste documento está assim.

### 1.3 Referências

Do portal:

- [Site da DIATINF](https://diatinf.ifrn.edu.br/), referência de estrutura. O TSI não é um curso da DIATINF, então os dados de lá não servem para ele
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/), diretrizes de acessibilidade

Do primeiro curso, o TSI:

- [Página oficial do curso](https://portal.ifrn.edu.br/cursos/superiores/graduacao/tecnologia-em-sistemas-para-internet/)
- Projeto pedagógico (PPC) de 2026, ainda fora do portal do IFRN e com a aprovação não confirmada

Os termos usados aqui estão no [glossário](../GLOSSARY.md).

## 2. Descrição Geral

### 2.1 O que entra na primeira versão

| Página      | O que mostra                                                                                          |
| ----------- | ----------------------------------------------------------------------------------------------------- |
| Início      | Mostra que tecnologia vai além de programar e leva a cada curso cadastrado                            |
| Curso       | Uma página por curso e campus, com ficha, matriz por semestre, disciplinas por área e link para o PPC |
| Disciplinas | Lista de cada curso, com filtro, e uma página para cada disciplina                                    |
| Professores | Quem são, o que ensinam e como falar com eles                                                         |
| Horários    | A grade de cada turma no semestre                                                                     |
| Contatos    | Coordenação de cada curso e campus                                                                    |

Há também um painel, só para quem edita o conteúdo.

O trabalho começa pelo conteúdo do PPC do TSI: disciplinas, matriz e o que cada uma aborda. Professores, horários e contatos ganham a estrutura completa agora e recebem os dados reais depois, pela coordenação.

### 2.2 O que fica para depois

O diagrama e as trilhas estão decididos para a segunda versão. As outras ideias não têm ordem definida. Nenhuma deve ser construída agora, mas o MVP não pode impedi-las.

| Ideia                                                | Por que espera                                                                                     |
| ---------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| Dados de outros cursos e campi                       | A estrutura já nasce pronta (R11). Falta definir quais entram, com a coordenação de cada um        |
| Texto próprio das disciplinas, em linguagem de aluno | Ficou sem data. Até lá, a página mostra a ementa e os conteúdos do PPC                             |
| Diagrama de cada curso e trilhas                     | O diagrama pede um desenho próprio para celular, e as trilhas precisam da validação de professores |
| Materiais gratuitos por disciplina                   | Exige a curadoria de dezenas de listas, em dois idiomas                                            |
| TCCs e projetos integradores                         | A seção está decidida, mas depende de reunir os trabalhos e a autorização dos autores              |
| Ex-alunos de destaque                                | Exige a autorização de cada pessoa (LGPD)                                                          |
| Eventos, notícias e editais                          | Exigem alguém publicando toda semana                                                               |
| Orientações sobre trancamento e outros procedimentos | As regras precisam ser conferidas com a secretaria acadêmica                                       |
| Pós-graduações por trilha                            | Dependem das trilhas                                                                               |
| Chatbot                                              | Depende de haver conteúdo aprovado para consultar                                                  |
| Levantamento de optativas                            | O formulário de pesquisa com alunos já pergunta isso                                               |
| Integração com o SUAP e com o site do NIC            | O acesso que o IFRN oferece ainda não é conhecido                                                  |
| Comunidades de tecnologia                            | Simples de fazer, mas não resolve o problema central                                               |

### 2.3 Usuários

| Perfil                    | O que procura                                                  | Entra com conta? |
| ------------------------- | -------------------------------------------------------------- | ---------------- |
| Futuro aluno              | Entender os cursos e a área antes de escolher                  | Não              |
| Aluno                     | Disciplinas, professores, horários e contatos                  | Não              |
| Egresso                   | Informações dos cursos e, nas próximas versões, pós-graduações | Não              |
| Quem edita o conteúdo     | Corrigir textos e atualizar dados                              | Sim, no painel   |
| Coordenador de cada curso | Aprovar o conteúdo do seu curso antes da publicação            | Sim, no painel   |

O tipo de conta de quem edita ainda está **a definir**.

### 2.4 Restrições

- Publicação prevista para 04/02/2027.
- Next.js, Django REST Framework, PostgreSQL e Docker, no data center do IFRN.
- Homologação antes de toda publicação.
- Identidade visual própria, sem usar a do IFRN nem a do NIC.
- Manutenção por alunos e pesquisadores do NIC.
- Repositório público.

### 2.5 Dependências

| Pergunta em aberto                                                                          | O que trava                          | Enquanto não há resposta                                                               |
| ------------------------------------------------------------------------------------------- | ------------------------------------ | -------------------------------------------------------------------------------------- |
| O PPC do TSI de 2026 foi aprovado, e por qual ato?                                          | Publicar matriz e disciplinas do TSI | Desenvolver e homologar com os dados marcados como não confirmados                     |
| Quem aprova o conteúdo geral do portal, que não é de um curso só?                           | Publicar a página inicial            | Decidido: o coordenador do TSI aprova enquanto houver só um curso. Falta a confirmação |
| Quais cursos e campi entram depois do TSI de Canguaretama?                                  | Nada na primeira versão              | Testar com um segundo curso fictício                                                   |
| Ainda há turmas do TSI no PPC de 2019?                                                      | Horários completos                   | Decidido: mostrar a grade dessas turmas só com o nome da disciplina                    |
| O data center aceita Docker? Qual será o endereço, e quem publica?                          | Publicação                           | Desenvolver com Docker, sem prender a aplicação a ele                                  |
| Quais são os dados de professores, horários e contatos, e quem os atualiza a cada semestre? | Professores, horários e contatos     | Estrutura pronta, com dados fictícios identificados                                    |
| Como medir se deu certo?                                                                    | Avaliar o MVP                        | Usar as medidas da seção 7                                                             |

## 3. Requisitos Funcionais

| ID  | Requisito                                                                                                                                                                                 | Pronto quando                                                                                                                                                                            | Origem   |
| --- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| R1  | **Início:** apresenta a área de TI e os cursos cadastrados, com entrada para cada um                                                                                                      | Do início, o visitante chega a uma disciplina em até dois cliques                                                                                                                        | Decidido |
| R2  | **Curso:** uma página por curso e campus, com turno, duração, carga horária, forma de ingresso, matriz por semestre, disciplinas por área (como programação, dados, redes e gestão) e PPC | A matriz de cada curso soma a mesma carga horária do PPC dele                                                                                                                            | Decidido |
| R3  | **Lista de disciplinas:** de cada curso, com filtro por nome, semestre e área                                                                                                             | Buscar "logica", sem acento, encontra Introdução à Lógica e Programação                                                                                                                  | Decidido |
| R4  | **Página da disciplina:** o que aborda, para que serve, pré-requisitos com link, carga horária, professor e ementa oficial                                                                | A página mostra a ementa e os conteúdos do PPC e tem um campo pronto para o texto em linguagem de aluno                                                                                  | Decidido |
| R5  | **Professores:** nome, disciplinas do semestre, e-mail institucional e Lattes                                                                                                             | Nenhum dado pessoal, como celular ou matrícula, aparece no site ou na API                                                                                                                | Decidido |
| R6  | **Horários:** grade por turma, com dia, hora, disciplina, professor e sala                                                                                                                | A grade é legível num celular de 360 px e mostra a que semestre se refere                                                                                                                | Decidido |
| R7  | **Contatos:** coordenação de cada curso e campus, com e-mail, telefone, endereço e horário de atendimento                                                                                 | Os dados conferem com a fonte oficial na data da publicação                                                                                                                              | Decidido |
| R8  | **Painel de edição:** o painel administrativo do Django, em português                                                                                                                     | Alguém do NIC que não programa corrige um texto e troca um professor sem ajuda                                                                                                           | Decidido |
| R9  | **Aprovação:** o conteúdo passa por rascunho, em revisão e publicado. Só o coordenador do curso, ou quem ele autorizar, publica o conteúdo daquele curso                                  | Um rascunho não aparece no site nem na API, e fica registrado quem aprovou e quando                                                                                                      | Decidido |
| R10 | **Fonte e data:** toda página mostra de onde veio o dado e quando foi atualizado. O que falta aparece como "ainda não publicado"                                                          | Nenhuma página tem dado sem fonte, inventado ou de exemplo                                                                                                                               | Decidido |
| R11 | **Vários cursos e campi:** cadastrados pelo painel; o TSI de Canguaretama é o primeiro                                                                                                    | Um segundo curso fictício, em outro campus, aparece no início e tem páginas próprias no ambiente de teste, sem mudar o código, e nenhuma página traz TSI ou Canguaretama fixos no código | Decidido |

O teste do R10 vale para a produção. Nos outros ambientes, dados fictícios são permitidos, desde que identificados.

## 4. Requisitos Não Funcionais

| ID  | Requisito                                                                                    | Pronto quando                                                                       | Origem   |
| --- | -------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | -------- |
| R12 | **Celular e acessibilidade:** telas pensadas primeiro para celular, no nível AA das WCAG 2.2 | Dá para usar tudo só com o teclado, e a verificação automática não acusa erro grave | Decidido |
| R13 | **Busca no Google:** páginas prontas no servidor, com título, descrição e mapa do site       | O texto da disciplina aparece com o JavaScript desligado                            | Decidido |
| R14 | **Continuidade:** README, Docker e registro das decisões em `docs/`                          | Alguém do NIC roda o projeto do zero seguindo só o README                           | Decidido |
| R15 | **Cópia de segurança:** diária, do banco de dados                                            | Uma cópia foi restaurada com sucesso antes da publicação                            | Decidido |

## 5. Histórias de Usuário

Exemplos para orientar os testes. Eles não criam requisitos novos: o critério de aceite é o da tabela.

- **Futuro aluno (R1, R4):** como alguém que nunca programou, quero entender o que se aprende em cada disciplina, para decidir qual curso combina comigo.
- **Aluno (R6):** como aluno, quero ver a grade da minha turma no celular, para saber a próxima aula e a sala.
- **Quem edita (R8):** como integrante do NIC, quero corrigir um texto sem mexer no código, para manter o portal em dia.
- **Coordenador (R9):** como coordenador do curso, quero aprovar o conteúdo antes que ele apareça, para que o portal não publique informação errada.

## 6. Regras de Negócio

### De todo o portal

| Regra                                                                      | Origem   |
| -------------------------------------------------------------------------- | -------- |
| Nada vai para produção sem passar pela homologação                         | Decidido |
| O coordenador de cada curso dá a aprovação final do conteúdo daquele curso | Decidido |
| TCCs e projetos integradores variam por curso                              | Decidido |
| Nenhum dado de um curso é inventado. O que não tem fonte fica pendente     | Decidido |
| Perfis e TCCs só são publicados com a autorização da pessoa                | Decidido |

### Do TSI de Canguaretama, o primeiro curso

| Regra                                                              | Origem   |
| ------------------------------------------------------------------ | -------- |
| O PPC de 2026 só é publicado depois de confirmada a aprovação dele | Decidido |
| O PPC de 2019 não é tratado como vigente                           | Decidido |
| A matriz é a diurna de 5 semestres                                 | Decidido |
| O PPC de 2026 não prevê TCC                                        | Decidido |

## 7. Como Medir

**Decidido.** O MVP não consegue provar, em poucas semanas, que aumentou o interesse pelos cursos. Três medidas cabem no prazo:

1. **As pessoas encontram o que procuram:** quatro de cinco candidatos ou calouros completam, em até dois minutos cada, tarefas como "descubra o que se aprende em Banco de Dados".
2. **O conteúdo está completo:** todas as disciplinas obrigatórias com conteúdo no PPC estão publicadas com o conteúdo aprovado.
3. **O portal muda a percepção:** antes e depois de usar, a pessoa responde se trabalhar com tecnologia é só programar.

## 8. Aprovações

| O que foi aprovado                                                                    | Papel                    | Data       |
| ------------------------------------------------------------------------------------- | ------------------------ | ---------- |
| Diagrama e trilhas na segunda versão, visitantes sem login e publicação em 04/02/2027 | Responsável pelo projeto | 30/12/2026 |
| Textos em linguagem de aluno depois, sem data                                         | Responsável pelo projeto | 30/12/2026 |
| Testes automáticos, conferência da API, revisão por outro agente e proteção de senhas | Responsável pelo projeto | 30/12/2026 |
| Portal para vários cursos de TI, começando pelo TSI de Canguaretama                   | Responsável pelo projeto | 30/12/2026 |
| Requisitos R1, R2, R8, R10, R12, R13 e R15, que eram proposta                         | Responsável pelo projeto | 31/12/2026 |
| Testes de aceite de R1 a R15                                                          | Responsável pelo projeto | 31/12/2026 |
| Publicar perfis e TCCs só com a autorização da pessoa                                 | Responsável pelo projeto | 31/12/2026 |
| Medidas de sucesso da seção 7                                                         | Responsável pelo projeto | 31/12/2026 |
| Turmas do PPC de 2019 só com o nome da disciplina nos horários                        | Responsável pelo projeto | 31/12/2026 |
| Coordenador do TSI aprova o conteúdo geral enquanto houver só um curso                | Responsável pelo projeto | 31/12/2026 |
| Confirmação do item anterior                                                          | Coordenador do TSI       | Pendente   |
