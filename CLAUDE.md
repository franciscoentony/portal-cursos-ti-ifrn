# Portal de Cursos de TI do IFRN

<!-- Rascunho de 30/12/2026. Comentários como este não entram no contexto dos agentes. -->

Portal web que reúne, num lugar só, as informações dos cursos de TI do IFRN, em vários campi. O primeiro curso cadastrado é o de Tecnologia em Sistemas para Internet (TSI), do campus Canguaretama. É um projeto do Núcleo de Inovação em Computação (NIC), que vai mantê-lo depois da entrega.

Escreva em português do Brasil: respostas, textos da interface e documentação.

Este arquivo tem três tipos de conteúdo:

- **Decidido**: siga.
- **A definir**: não escolha por conta própria. Pergunte ao responsável pelo projeto antes de criar código que dependa disso.
- **Sugestões**: ainda não aprovadas. Não trate como requisito.

## Documentação

Leia o documento da sua tarefa antes de começar e atualize-o na mesma entrega que muda o código.

- `docs/REQUIREMENTS.md`: requisitos R1 a R15 e testes de aceite. É a fonte única dos requisitos.
- `docs/ARCHITECTURE.md`: arquitetura e modelo de dados.
- `docs/adr/README.md`: decisões técnicas, os motivos e as que ainda faltam. É o único lugar das decisões de arquitetura.
- `docs/CONTENT.md`: como escrever, revisar e aprovar o conteúdo.
- `docs/DEPLOY.md`: homologação e publicação.
- `CONTRIBUTING.md`: branches, commits, pull requests e o que nunca vai para o repositório.

Nesses documentos, o que está marcado como **proposta** ainda não foi aprovado: trate como "A definir".

Quem toma as decisões de arquitetura é uma pessoa. Você pode apontar que falta uma decisão, criticar o texto e buscar fatos, mas não escolha nem escreva o motivo no lugar dela.

## Decidido

### Problema e público

- O problema central é a falta de informação e de orientação sobre os cursos e a área. Há cada vez menos interessados, e muita gente acha que tecnologia é só programar.
- O portal centraliza as informações de cada curso, mostra os caminhos possíveis na área e incentiva as pessoas a seguir nela.
- Público: futuros alunos, alunos e egressos.

### Manutenção

- Alunos e pesquisadores do NIC vão assumir o sistema. Escreva código e documentação para quem chega sem conhecer o histórico do projeto.

### Escopo

- O portal é para vários cursos de TI e vários campi. O TSI de Canguaretama é só o primeiro curso, não o tema do portal.
- Cadastrar outro curso ou campus deve ser questão de incluir dados, sem mudar o código. Isso vale desde a primeira versão.
- Não deixe "TSI", "Canguaretama", número de semestres nem regras de um curso fixos no código, nas rotas ou nos textos gerais da interface. Nome, logotipo e página inicial falam dos cursos de TI. O que é próprio de um curso fica nos dados dele.
- O site da DIATINF (https://diatinf.ifrn.edu.br/) é referência de estrutura: servidores, disciplinas e horários reunidos. Não copie dados de lá.

### Primeira versão (MVP)

- Publicação prevista para 04/02/2027, com um curso cadastrado: o TSI de Canguaretama. A estrutura já aceita outros.
- Professores, disciplinas, horários e contatos, com a estrutura do site da DIATINF como base.
- Em cada disciplina, o que ela aborda. É o que diferencia o portal de um site institucional comum. Por enquanto, mostre a ementa e os conteúdos do PPC, e deixe na página o espaço para um texto próprio, que será escrito depois, sem data.
- Comece pelo que vem do PPC: disciplinas, matriz e o que cada uma aborda.
- Deixe a estrutura de professores, horários e contatos pronta para receber os dados reais, que virão da coordenação. Até lá, use só dados fictícios, claramente identificados. A falta deles não bloqueia o desenvolvimento.
- Visitantes não têm login: todo o conteúdo publicado é aberto.
- O diagrama e as trilhas ficam para a segunda versão. As outras ideias da lista também ficam para depois. Não as construa agora, mas não crie nada que as impeça.

### Tecnologia

- Front-end: Next.js, TailwindCSS.
- API: Django REST Framework. Django foi escolhido porque é o que se ensina no campus Canguaretama, de onde virão as pessoas que farão a manutenção.
- Banco de dados: PostgreSQL.
- Tudo roda em contêineres Docker desde o início, para ninguém precisar instalar dependências na máquina.
- Hospedagem: data center do IFRN. O suporte a Docker lá está em confirmação, então mantenha a configuração em variáveis de ambiente e não prenda a aplicação ao Docker.

### Identidade visual

- O portal tem identidade visual própria, criada pelo designer. Não use a do IFRN nem a do NIC.

### Homologação e aprovação do conteúdo

- Toda versão passa por um ambiente de homologação antes de ir para produção.
- O coordenador de cada curso dá a aprovação final do conteúdo dele antes da publicação.

### Ideias para o portal

A numeração não indica prioridade.

1. Servidores, disciplinas, horários e outras funcionalidades num lugar só.
2. Diagrama completo de cada curso.
3. Trilhas: a pessoa escolhe uma, como inteligência artificial, e o diagrama destaca as disciplinas mais importantes para ela, por nível de prioridade.
4. Eventos e notícias.
5. Editais de bolsa e de trabalho.
6. Orientações para trancamento de disciplina, aproveitamento, envio de declarações, certificação de conhecimentos e outras necessidades comuns.
7. Chatbot para tirar dúvidas de quem visita o portal.
8. Ao clicar numa disciplina do diagrama, o que ela aborda e uma lista dos principais conteúdos gratuitos sobre ela, em português e em inglês.
9. Levantamento de disciplinas optativas que poderiam entrar na grade de cada curso.
10. Integração com o site do NIC (https://nic.ifrn.edu.br/) e com o SUAP.
11. Alunos e ex-alunos que se destacaram na vida profissional.
12. Incentivo à participação em comunidades de tecnologia.
13. Possibilidades de pós-graduação, filtradas por trilha.
14. TCCs e projetos integradores de alunos e ex-alunos. O que aparece varia por curso: o PPC de 2026 do TSI não prevê TCC, mas turmas anteriores e outros cursos podem ter. No TSI, entram os TCCs das turmas anteriores e os projetos integradores das novas.

### Equipe de agentes

O desenvolvimento usa vários agentes Claude Code, orquestrados no Maestri:

- **Maestro**: divide o trabalho e delega aos outros agentes.
- **Designer**: cria a identidade visual e o design da interface.
- **Front-end**: desenvolve a interface em Next.js.
- **Back-end**: desenvolve a API em Django REST Framework e o banco de dados.
- **QA**: revisa simulando o usuário final.

### Qualidade e segurança

Estas regras valem desde o primeiro código:

- **Testes automáticos:** todo pull request traz os testes do que muda e roda a suíte inteira. Só entra na `main` código que passou. Não pule, apague nem afrouxe um teste para ele passar.
- **Contrato da API:** o back-end gera o formato da API a partir do código, e o front-end usa tipos criados a partir desse formato. Uma verificação automática no pull request falha quando os dois lados não batem.
- **Revisão:** antes do merge, um agente que não escreveu o código compara a mudança com o requisito. Ele só lê, não edita, e aponta apenas falhas reais. Depois, o responsável pelo projeto lê a mudança.
- **Senhas e chaves:** nunca as coloque no Git nem no código, e não leia arquivos `.env`. Use um `.env.example` com valores fictícios. Se uma senha vazar, avise na hora, porque ela precisa ser trocada.
- **Pacotes novos:** antes de instalar, confira no registro oficial se o pacote existe, se o nome está certo e se é mantido. Diga no pull request por que ele é necessário.

### Commits, pushes e pull requests

- O trabalho é organizado em issues e milestones do GitHub.
- Tudo é feito na conta do GitHub da pessoa que está usando os agentes (hoje, `franciscoentony`). Ela é a autora e a committer de cada commit.
- Use o nome e o e-mail já configurados no Git desta máquina. Não altere `user.name` nem `user.email`. Se estiverem vazios ou forem de um agente, pare e avise a pessoa.
- Não dê crédito ao Claude nem a outro agente: nada de `Co-Authored-By`, `Claude-Session`, "Generated with Claude Code" ou links de sessão em commits, pull requests ou comentários.

## Fatos do primeiro curso: TSI

Estes fatos valem só para o TSI. São dados do curso, não regras do portal.

Fontes oficiais, consultadas em 30/12/2026:

- Página do curso: https://portal.ifrn.edu.br/cursos/superiores/graduacao/tecnologia-em-sistemas-para-internet/
- Projeto pedagógico (PPC) de 2019, **desatualizado**: https://portal.ifrn.edu.br/media/documents/PPC__Tecnologia_em_Sistemas_para_Internet_2019.pdf

O que a página do curso diz:

- Curso superior de tecnologia, presencial, em Canguaretama, Currais Novos e Parnamirim.
- 3 anos e 2.410 horas. São os números antigos; o PPC de 2026 traz outros.

O que diz o PPC de 2026 (PDF emitido no SUAP em 02/02/2026, ainda fora do portal do IFRN):

- 2.350 horas: 1.980 de disciplinas e 370 de prática profissional. Não prevê TCC.
- Três matrizes: diurno em 5 semestres, noturno em 6 e noturno em 5. Canguaretama usa a **diurna em 5 semestres** (`diurno-5-semestres` no `disciplinas.json`), segundo o responsável pelo projeto; o PPC não traz essa informação.
- A mesma disciplina pode mudar de período ou de modalidade conforme a matriz.
- Não traz professores, horários nem contatos.

Cuidados:

- Não confunda com o TSI a distância (EaD) nem com o TADS (Análise e Desenvolvimento de Sistemas), que são outros cursos.
- A aprovação do PPC de 2026 não está confirmada: na página 2 faltam os atos de adequação e aprovação. Use os dados dele no desenvolvimento e na homologação, marcados como não confirmados. Confirmar a aprovação com a coordenação é condição para publicar em produção.
- Não use a matriz, os pré-requisitos nem as regras do PPC de 2019 como vigentes. Já há turmas no PPC novo.
- As disciplinas do PPC de 2026 foram extraídas para um arquivo `disciplinas.json`. Se você não o encontrar, peça ao responsável pelo projeto em vez de recriar os dados. O repositório é público: enquanto o coordenador do curso não autorizar, não inclua esse arquivo nem o PDF do PPC em commits.
- Nunca invente dados do curso, como nomes de servidores, horários, prazos ou regras. Se faltar a fonte, marque o dado como pendente. Dados de exemplo devem estar claramente identificados como fictícios.

## Lembrete para o maestro

Ao começar a feature de textos das disciplinas, e antes de implementá-la, lembre o responsável pelo projeto desta ideia: um agente que recebe a ementa e escreve o resumo da disciplina do jeito que um aluno escreveria, para empolgar quem lê. É só um lembrete, não um requisito. Espere a resposta antes de construir algo assim.

## A definir

- Versões do Next.js, do Django e do PostgreSQL. Há proposta para o Django em `docs/adr/README.md`.
- Se o data center do IFRN aceita Docker (pergunta já feita, aguardando resposta), como é feita a publicação lá e onde fica a homologação. Não bloqueia o desenvolvimento.
- Ferramentas de teste e de verificação de código.
- Estrutura de pastas e convenções de código. Há proposta de pastas em `docs/adr/README.md`.
- Comandos para instalar, rodar, testar e publicar.
- Em que ordem as outras ideias entram, depois do diagrama e das trilhas.
- Quais são as trilhas e quais disciplinas pertencem a cada uma.
- Quem vai atualizar o conteúdo no dia a dia (a manutenção do sistema é do NIC) e por qual painel.
- Com que tipo de conta entra quem edita o conteúdo.
- Que acesso o IFRN oferece ao SUAP e ao NIC.
- Fluxo de Git: branches, revisão e quem faz o merge. Há proposta em `CONTRIBUTING.md`.

Quando algo for decidido, passe o item para "Decidido". Se for uma decisão de arquitetura, registre-a também em `docs/adr/`, com o motivo dado por quem decidiu.

## Sugestões (aguardando aprovação)

- **Modelagem dos cursos:** modelar curso, campus e a oferta de um curso num campus como entidades separadas. Um curso tem várias versões de PPC, e cada PPC pode ter várias matrizes. Período, modalidade e requisitos ficam na ligação entre disciplina e matriz, não na disciplina; horários e servidores pertencem à oferta.
- **Prioridade:** usar as respostas do formulário de pesquisa com alunos para escolher o que vem depois do diagrama e das trilhas.
- **Edição do conteúdo:** usar o painel administrativo do Django, para atualizar professores, horários e textos sem mexer no código.
- **Texto das disciplinas:** explicar o que cada uma aborda em linguagem de aluno, em vez de copiar a ementa do PPC.
- **Conteúdo atualizado:** mostrar em cada informação a fonte e a data da última atualização.
- **Chatbot:** responder só com base no conteúdo do portal, citar a fonte e dizer quando não souber.
- **Privacidade (LGPD):** publicar perfis e TCCs só com autorização da pessoa e coletar o mínimo de dados.
- **Acesso:** projetar primeiro para celular e seguir as WCAG 2.2, nível AA.
- **Entrega entre agentes:** o maestro passa cada tarefa com objetivo e critério de aceite. O QA testa como aluno, candidato e egresso, e devolve os problemas com os passos para reproduzir.
