# 📌 Portal de Cursos de TI do IFRN

> Portal web que reúne, num lugar só, as informações dos cursos de TI do IFRN e mostra que tecnologia vai além de programar.

**Situação em 30/12/2026:** projeto em planejamento, ainda sem código. A publicação está prevista para 04/02/2027.

## 📑 Índice

- [📌 Portal de Cursos de TI do IFRN](#-portal-de-cursos-de-ti-do-ifrn)
  - [📑 Índice](#-índice)
  - [📖 Sobre o Projeto](#-sobre-o-projeto)
  - [✨ Funcionalidades](#-funcionalidades)
  - [🛠 Tecnologias Utilizadas](#-tecnologias-utilizadas)
  - [🚀 Instalação](#-instalação)
  - [📂 Estrutura do Projeto](#-estrutura-do-projeto)
  - [📚 Documentação](#-documentação)
  - [🧪 Testes](#-testes)
  - [🗺 Roadmap](#-roadmap)
  - [🤝 Como Contribuir](#-como-contribuir)
  - [📄 Licença](#-licença)
  - [👥 Autores](#-autores)
  - [📬 Contato](#-contato)

## 📖 Sobre o Projeto

Faltam informação e orientação sobre os cursos e sobre a área. Há cada vez menos interessados, e muita gente acha que tecnologia é só programar. O portal centraliza as informações dos cursos e mostra o que cada disciplina aborda.

Ele é feito para futuros alunos, alunos e egressos, e recebe vários cursos e campi. O primeiro curso cadastrado é Tecnologia em Sistemas para Internet (TSI), do campus Canguaretama. Os próximos ainda serão definidos.

É um projeto do Núcleo de Inovação em Computação (NIC) do IFRN Canguaretama. Alunos e pesquisadores do NIC farão a manutenção.

> O portal está em desenvolvimento e não substitui o [portal oficial do IFRN](https://portal.ifrn.edu.br/).

## ✨ Funcionalidades

Previstas para a primeira versão. Marque cada uma quando o requisito dela for aceito.

- [ ] Início, com a apresentação da área e os cursos cadastrados (R1)
- [ ] Uma página por curso e campus, com a ficha, a matriz por semestre e as disciplinas por área (R2)
- [ ] Disciplinas, com busca e uma página para cada uma (R3 e R4)
- [ ] Professores (R5)
- [ ] Horários (R6)
- [ ] Contatos (R7)
- [ ] Edição e aprovação do conteúdo (R8 e R9)
- [ ] Cadastro de outros cursos e campi, sem mudar o código (R11)

A descrição e o teste de cada requisito estão em [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md).

## 🛠 Tecnologias Utilizadas

| Camada         | Tecnologia            |
| -------------- | --------------------- |
| Front-end      | Next.js               |
| API            | Django REST Framework |
| Banco de dados | PostgreSQL            |
| Ambiente       | Docker                |
| Hospedagem     | Data center do IFRN   |

As versões ainda não foram definidas. Os motivos das escolhas estão em [docs/adr/README.md](docs/adr/README.md).

## 🚀 Instalação

**A definir:** ainda não há código para instalar. Quando houver, o passo a passo completo ficará em [docs/INSTALL.md](docs/INSTALL.md), e aqui ficará só o comando que sobe o projeto.

## 📂 Estrutura do Projeto

As pastas `frontend/` e `backend/` são uma **proposta** e ainda não existem.

```
portal-cursos-ti-ifrn/
├── frontend/           # Interface em Next.js (proposta)
├── backend/            # API em Django REST Framework (proposta)
├── docs/               # Documentação técnica
├── .github/            # Modelos de issue e de pull request
├── CHANGELOG.md
├── CLAUDE.md           # Contexto e regras para os agentes de IA
├── CONTRIBUTING.md
├── GLOSSARY.md
├── LICENSE
└── README.md
```

## 📚 Documentação

Cada assunto tem um único lugar. Os outros arquivos apontam para ele, em vez de repetir.

| Quero saber                                  | Onde está                                    |
| -------------------------------------------- | -------------------------------------------- |
| O que o portal precisa fazer                 | [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md) |
| Como o sistema é organizado                  | [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) |
| O que foi decidido na arquitetura, e por quê | [docs/adr/README.md](docs/adr/README.md)     |
| Como rodar no meu computador                 | [docs/INSTALL.md](docs/INSTALL.md)           |
| Como a API é documentada                     | [docs/API.md](docs/API.md)                   |
| Como publicar uma versão                     | [docs/DEPLOY.md](docs/DEPLOY.md)             |
| Como escrever e atualizar o conteúdo         | [docs/CONTENT.md](docs/CONTENT.md)           |
| Como contribuir                              | [CONTRIBUTING.md](CONTRIBUTING.md)           |
| O que mudou em cada versão                   | [CHANGELOG.md](CHANGELOG.md)                 |
| O que significa um termo                     | [GLOSSARY.md](GLOSSARY.md)                   |
| Quais regras os agentes de IA seguem         | `CLAUDE.md`, na raiz                         |

Três marcações aparecem nos documentos:

- **Decidido:** pode seguir.
- **Proposta:** ainda precisa do ok do responsável pelo projeto.
- **A definir:** pergunte antes de criar algo que dependa disso.

## 🧪 Testes

Todo pull request traz os testes do que muda e roda a suíte inteira. Ferramentas, comandos e cobertura mínima estão **a definir**. Cada requisito já tem um teste de aceite em [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md).

## 🗺 Roadmap

- [ ] Primeira versão, prevista para 04/02/2027
- [ ] Segunda versão, com o diagrama de cada curso e as trilhas
- [ ] Novos cursos e campi, em ordem a definir
- [ ] Outras ideias, em ordem a definir

As ideias que ficaram para depois estão em [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md#22-o-que-fica-para-depois).

## 🤝 Como Contribuir

Leia o [guia de contribuição](CONTRIBUTING.md) antes de abrir um pull request.

## 📄 Licença

O código é distribuído sob a licença MIT. Veja o arquivo [LICENSE](LICENSE).

A licença cobre o código e a documentação deste repositório. Ela não cobre documentos do IFRN, como o PPC, nem marcas e trabalhos de outras pessoas.

## 👥 Autores

- **Francisco Entony** — [@franciscoentony](https://github.com/franciscoentony), Engenharia de Software
- **Núcleo de Inovação em Computação (NIC)** — [nic.ifrn.edu.br](https://nic.ifrn.edu.br/), projeto e manutenção

## 📬 Contato

Para dúvidas, problemas e sugestões sobre o portal, abra uma [issue](https://github.com/franciscoentony/portal-cursos-ti-ifrn/issues). Não inclua dados pessoais, porque as issues são públicas.
