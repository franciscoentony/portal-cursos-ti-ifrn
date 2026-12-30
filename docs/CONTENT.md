# Guia de Conteúdo

Como escrever, aprovar e manter em dia o que aparece no portal. Vale para todos os cursos cadastrados; o primeiro é o TSI de Canguaretama. Não é preciso programar para seguir este guia.

**Situação em 30/12/2026:** o painel ainda não existe. A proposta é usar o painel administrativo do Django, em português (R8). As telas serão descritas aqui quando ele estiver pronto.

## 1. Do Rascunho à Publicação

| Etapa | Quem faz | O visitante vê? |
|---|---|---|
| Rascunho | Quem escreve | Não |
| Em revisão | Quem revisa | Não |
| Publicado | O coordenador daquele curso, ou quem ele autorizar | Sim |

O sistema registra quem aprovou e quando (R9).

**A definir:**

- Quem aprova o conteúdo geral, que não é de um curso só, como a página inicial. Proposta: o coordenador do TSI, enquanto houver só um curso.
- Se uma correção pequena num texto já publicado precisa passar por todas as etapas.

## 2. Quem Cuida de Quê

| Conteúdo | De onde vem | Quando revisar (proposta) | Quem atualiza |
|---|---|---|---|
| Conteúdo geral do portal | Equipe do portal | Todo semestre | A definir |
| Disciplinas e matriz | PPC de cada curso | Quando o PPC mudar | A definir |
| Texto da disciplina (depois, sem data) | Escrito a partir da ementa | Quando a ementa mudar | A definir |
| Professores | Coordenação de cada curso | Todo semestre | A definir |
| Horários | Coordenação de cada curso | Todo semestre, antes das aulas | A definir |
| Contatos | Fonte oficial do IFRN | Todo semestre | A definir |

Se ninguém assumir os horários, é melhor publicar só o link oficial do que uma grade errada.

## 3. Como Escrever o Texto de uma Disciplina

Estes textos ficaram para depois, sem data. Até lá, a página mostra a ementa e os conteúdos do PPC, e o campo do texto fica vazio (R4). As orientações abaixo são **proposta**.

Escreva para quem nunca programou. O texto está bom quando essa pessoa lê e explica, com as próprias palavras, do que se trata.

Responda, nesta ordem:

1. **O que é?** Uma ou duas frases, sem termo técnico.
2. **O que se aprende?** Os assuntos principais, com exemplos do dia a dia.
3. **Para que serve?** Onde isso aparece no trabalho ou na vida.
4. **O que ajuda saber antes?** Os pré-requisitos, com link.

Cuidados:

- Parta da ementa, mas não a copie. A ementa oficial aparece separada na página.
- Não prometa emprego, salário nem conteúdo que não está na ementa.
- Explique o termo técnico na primeira vez em que ele aparecer.
- Prefira frases curtas e fale com o leitor.
- Peça a alguém de fora da área para ler antes de enviar para a revisão.

No `disciplinas.json`, que traz os dados do TSI, algumas disciplinas têm o campo `alertas` preenchido. Ele aponta trechos do PPC que parecem errados ou incompletos. Tire a dúvida com a coordenação antes de escrever sobre elas.

## 4. Fonte e Data

**Proposta (R10).** Toda informação mostra de onde veio e quando foi atualizada. Se faltar a fonte, deixe como "ainda não publicado". Não complete com um palpite nem com dados de um PPC antigo ou de outro curso. No TSI, o PPC de 2019 não vale mais como referência.

## 5. Dados de Pessoas

- De professores, publique só nome, disciplinas, e-mail institucional e Lattes (R5).
- Nunca publique celular, matrícula, CPF ou e-mail particular.
- **Proposta:** publique perfil, foto ou trabalho de aluno ou ex-aluno só com autorização por escrito.
- Se alguém pedir a correção ou a retirada de um dado, avise o responsável pelo projeto.

## 6. Antes de Enviar para Aprovação

- [ ] O texto confere com a fonte.
- [ ] A fonte e a data estão preenchidas.
- [ ] Não há dado fictício nem dado pessoal indevido.
- [ ] Os links abrem.
- [ ] Outra pessoa leu.

## 7. A Cada Semestre

Em cada curso cadastrado:

- [ ] Conferir quem são os professores e o que cada um ensina.
- [ ] Trocar os horários e conferir a que semestre eles se referem.
- [ ] Conferir os contatos.
- [ ] Ver se o PPC mudou.
- [ ] Retirar o acesso ao painel de quem saiu da equipe.

## 8. Como Incluir um Curso Novo

**Proposta.** Nenhum passo exige mudar o código (R11).

1. Conseguir com a coordenação do curso o PPC vigente e o ato que o aprovou.
2. Combinar quem escreve, quem aprova e quem atualiza a cada semestre. Sem essas pessoas, é melhor esperar.
3. Cadastrar o campus, se for novo, o curso, o PPC e as matrizes.
4. Cadastrar as disciplinas, com ementa e conteúdos.
5. Cadastrar turmas, professores, horários e contatos.
6. Conferir tudo na homologação e pedir a aprovação do coordenador do curso.
7. Publicar.

Não copie dados de um curso para outro, mesmo que a disciplina tenha o mesmo nome. A ementa e a carga horária podem ser diferentes.
