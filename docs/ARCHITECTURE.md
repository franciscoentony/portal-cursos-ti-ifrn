# Arquitetura do Projeto

Ainda não há código. Este documento descreve o que foi decidido e o que está proposto. Atualize-o no mesmo pull request que mudar a arquitetura.

## 1. Visão Geral

O portal reúne vários cursos de TI, em vários campi. Cursos e campi são dados cadastrados, não código. O primeiro é o TSI de Canguaretama.

Há duas aplicações e um banco de dados. O Next.js mostra as páginas ao visitante. O Django guarda o conteúdo e o entrega ao Next.js pela API.

## 2. Diagrama de Arquitetura

O painel e a API só de leitura são **proposta**. O resto está decidido.

```mermaid
flowchart LR
    V[Visitante] --> F[Site em Next.js]
    F -->|consulta| A[API em Django REST Framework]
    E[Quem edita e quem aprova] --> P[Painel do Django]
    A --> B[(PostgreSQL)]
    P --> B
```

## 3. Componentes

| Componente     | Responsabilidade                     | Tecnologia                                 | Pasta (proposta) |
| -------------- | ------------------------------------ | ------------------------------------------ | ---------------- |
| Site           | Páginas públicas                     | Next.js, TailwindCSS                       | `frontend/`      |
| API            | Entregar só o conteúdo publicado     | Django REST Framework                      | `backend/`       |
| Painel         | Editar, revisar e aprovar o conteúdo | Painel administrativo do Django (proposta) | `backend/`       |
| Banco de dados | Guardar o conteúdo                   | PostgreSQL                                 |                  |

## 4. Fluxo de Dados

**Proposta.**

1. O visitante escolhe um curso e abre a página de uma disciplina.
2. O Next.js pede os dados à API e monta a página no servidor, para que o texto apareça mesmo sem JavaScript (R13).
3. A API consulta o banco e devolve só o que está publicado (R9).
4. A página mostra o conteúdo, a fonte e a data da atualização (R10).

## 5. Modelo de Dados

**Proposta.** Cada ligação vai de um para muitos: um curso tem vários PPCs.

```mermaid
erDiagram
    CURSO ||--o{ PPC : tem
    PPC ||--o{ MATRIZ : tem
    PPC ||--o{ DISCIPLINA : define
    MATRIZ ||--o{ ITEM_DA_MATRIZ : contem
    DISCIPLINA ||--o{ ITEM_DA_MATRIZ : aparece_em
    CURSO ||--o{ OFERTA : tem
    CAMPUS ||--o{ OFERTA : recebe
    OFERTA ||--o{ TURMA : tem
    MATRIZ ||--o{ TURMA : orienta
    TURMA ||--o{ AULA : tem
    PROFESSOR ||--o{ AULA : ministra
    DISCIPLINA ||--o{ AULA : ocorre_em
```

| Entidade       | O que guarda                                                      |
| -------------- | ----------------------------------------------------------------- |
| Curso          | Nome e dados gerais. O primeiro é o TSI                           |
| PPC            | Versão do projeto pedagógico, como 2019 ou 2026                   |
| Matriz         | Turno e duração                                                   |
| Item da matriz | Período, modalidade e requisitos de uma disciplina naquela matriz |
| Disciplina     | Texto e ementa                                                    |
| Campus         | Nome e dados do campus. O primeiro é Canguaretama                 |
| Oferta         | O curso num campus                                                |
| Turma          | Grupo de alunos que segue uma matriz                              |
| Professor      | Nome, e-mail institucional e Lattes                               |
| Aula           | Dia, hora e sala                                                  |

- A matriz é um dado da turma. Outro campus pode usar a noturna sem mudança no código.
- Período e requisitos ficam no item da matriz, porque a mesma disciplina muda de período conforme a matriz.
- Cada versão do PPC tem as próprias disciplinas, porque a ementa muda de uma para outra.

### Carga inicial

**Proposta.** Um comando importa o `disciplinas.json`, extraído do PPC do TSI de 2026, como rascunho. É a carga do primeiro curso: os próximos usam o mesmo formato ou são cadastrados pelo painel. Rodar de novo não apaga textos já escritos. O arquivo só entra neste repositório, que é público, com o ok do coordenador do curso.

## 6. Decisões de Arquitetura (ADRs)

As decisões, os motivos e a situação de cada uma estão em [adr/README.md](adr/README.md). Decisões novas são registradas lá.

## 7. Requisitos Não Funcionais

Estão em [REQUIREMENTS.md](REQUIREMENTS.md#4-requisitos-não-funcionais). Metas de desempenho e de disponibilidade estão **a definir**: dependem do que o data center oferece.

## 8. Integrações Externas

Nenhuma no MVP. O SUAP e o site do NIC ficam para depois.

## 9. A Definir

- Versões, ferramentas de teste e forma de publicação. Ver as [decisões que faltam](adr/README.md#decisões-que-faltam).
- Ferramentas de verificação de código.
- Endereço do site. Ver [DEPLOY.md](DEPLOY.md).
- Regras do `.gitignore` para Python. O atual cobre só Node.js e precisa ser completado quando o back-end for criado.
