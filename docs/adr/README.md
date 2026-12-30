# Decisões de Arquitetura (ADRs)

Um ADR registra uma decisão técnica, o motivo e o preço dela. Serve para quem chegar depois entender por que o sistema é assim, sem precisar perguntar.

O portal é de cursos de TI do IFRN, em vários campi. O TSI de Canguaretama é só o primeiro curso cadastrado. Toda decisão precisa continuar valendo quando entrar o segundo curso ou o segundo campus.

**Este é o único lugar das decisões.** Os outros documentos apontam para cá.

## Quando escrever um

Escreva se a resposta for sim para pelo menos uma pergunta:

1. Mudar de ideia depois custaria mais de um dia de trabalho?
2. A escolha afeta mais de uma parte do sistema, a segurança ou quem vai manter?
3. Alguém do NIC perguntaria "por que fizeram assim?"

Se todas forem não, decida e siga. Nome de variável e cor de botão não são ADR.

## Como escrever

1. Copie o [modelo](000-modelo.md) para `NNN-titulo-da-decisao.md`, com o próximo número livre.
2. Escreva o contexto e as opções **antes** de escolher.
3. Decida, preencha o resto e atualize a tabela abaixo no mesmo pull request.
4. Se a decisão mudar, não apague o arquivo: marque como "Substituída por ADR-NNN" e escreva outro.

Quem decide é uma pessoa. Um agente de IA pode apontar que falta uma decisão, criticar o texto e buscar fatos, mas não escolhe nem escreve o motivo.

## Decisões registradas

| ID | Decisão | Motivo | Situação |
|---|---|---|---|
| [ADR-001](001-django-rest-framework.md) | API em Django REST Framework | Django é o que se ensina no campus Canguaretama, de onde virá quem fará a manutenção | Decidido |
| ADR-002 | Site em Next.js | **Falta registrar** | Decidido |
| ADR-003 | PostgreSQL | **Falta registrar** | Decidido |
| ADR-004 | Docker desde o início | Ninguém precisa instalar as dependências na própria máquina | Decidido |
| ADR-005 | Hospedagem no data center do IFRN | É onde o NIC já hospeda os sites dele | Decidido |
| ADR-006 | Configuração em variáveis de ambiente, sem prender a aplicação ao Docker | O data center ainda não confirmou se aceita Docker | Decidido |
| ADR-007 | Curso, campus e oferta como entidades separadas | Receber outros cursos e campi sem mudar o código (R11) | Proposta |
| ADR-008 | API só de leitura, com a edição toda no painel | Menos código, testes e risco de segurança | Proposta |
| ADR-009 | Um repositório, com `frontend/`, `backend/` e `docs/` | Um único comando sobe tudo | Proposta |
| ADR-010 | Django 5.2 LTS | Correções de segurança [até abril de 2028](https://www.djangoproject.com/download/), com menos trocas de versão para quem mantém | Proposta |
| ADR-011 | Formato da API gerado pelo código e conferido com os tipos do front-end | O documento e o front-end não ficam diferentes da API. Ver [API.md](../API.md) | Decidido |
| ADR-012 | drf-spectacular para gerar o formato da API | Gera o padrão OpenAPI a partir do Django REST Framework | Proposta |

As propostas ainda não têm o ok do responsável pelo projeto. Antes de aceitar uma, escreva pelo menos uma alternativa e uma desvantagem. Se não encontrar nenhuma, ainda não dá para aceitar.

Nem toda linha precisa de um arquivo. Crie um quando o motivo não couber numa frase ou quando houve alternativa séria.

## Decisões que faltam

As perguntas ajudam a decidir. As respostas são de quem decide. Ao registrar uma, tire a linha daqui e acrescente à tabela de cima.

### Antes de programar a parte afetada

| Decisão | Perguntas para responder |
|---|---|
| **Autenticação de quem edita** | Que conta a pessoa usa? Quem cria e quem remove o acesso? O que acontece quando alguém sai do NIC ou esquece a senha? De onde o painel pode ser aberto? |
| **Autorização: quem pode o quê** | Quais perfis existem? O que cada um não pode fazer? Quem edita um curso pode mexer em outro? Quem aprova o conteúdo de cada curso e campus? Como impedir que quem escreve publique sem aprovação (R9)? |
| **Etapas de aprovação do conteúdo** | Onde fica guardado o estado de cada texto? O que acontece com a versão no ar enquanto a correção espera a aprovação? |
| **Endereço das páginas e escolha do curso** | Como o visitante chega ao curso e ao campus que procura? O endereço de uma disciplina continua o mesmo quando entrar outro curso com uma disciplina de nome igual? |
| **O que varia de um curso para outro** | Que seções nem todo curso tem, como TCC? Como a página se comporta quando a seção não existe? |
| **Como o site busca os dados** | Depois de publicar, em quanto tempo a mudança precisa aparecer? O que o visitante vê se a API cair? |
| **Ferramentas de teste** | O que seria pior quebrar sem ninguém notar? Que tipo de teste pegaria isso? |
| **Versões do Next.js e do PostgreSQL** | Até quando cada versão recebe correções? O data center impõe alguma? |

### Antes da homologação

| Decisão | Perguntas para responder |
|---|---|
| **Forma de publicar** | Quem executa? Quantos passos manuais existem? Como voltar à versão anterior? |
| **Acesso à homologação** | Quem pode ver dados ainda não confirmados? |
| **Cópia de segurança** | Quanto trabalho de edição se aceita perder? Onde fica a cópia se o servidor falhar? |
| **Como saber que o site caiu** | Quem descobre primeiro, a equipe ou o visitante? O que precisa ficar registrado para achar a causa? |

O que não está em nenhuma das listas pode ser uma decisão que ninguém percebeu. Acrescente quando notar.
