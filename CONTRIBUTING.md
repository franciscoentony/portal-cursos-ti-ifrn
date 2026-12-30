# Guia de Contribuição

Este guia vale para pessoas e para agentes de IA. Os agentes também seguem o `CLAUDE.md`, na raiz.

## 📋 Antes de Começar

- Leia o [README](README.md) e os [requisitos](docs/REQUIREMENTS.md).
- Veja se já existe uma [issue](https://github.com/franciscoentony/portal-cursos-ti-ifrn/issues) sobre o assunto.
- Para mudanças grandes, ou que dependam de algo marcado como **A definir**, abra uma issue e espere a resposta antes de implementar.

## 🔧 Configurando o Ambiente

Siga o [guia de instalação](docs/INSTALL.md). Quem não tem permissão de escrita no repositório trabalha num fork.

## 🌿 Fluxo de Branches

**Proposta**, à espera do ok do responsável pelo projeto.

| Branch | Finalidade |
|---|---|
| `main` | Código revisado, pronto para a homologação |
| `feature/nome` | Nova funcionalidade |
| `fix/nome` | Correção de bug |
| `docs/nome` | Mudança só na documentação |
| `hotfix/nome` | Correção urgente do que já está em produção |

- Cada tarefa tem uma branch própria, criada a partir da `main`.
- Não há branch `develop`. Com uma equipe pequena, ela seria mais uma branch para manter em dia, e a homologação já separa o que está pronto do que foi publicado.
- Quando vários agentes trabalham ao mesmo tempo, cada um usa a própria pasta de trabalho.
- Só o responsável pelo projeto faz o merge na `main`.

## 📝 Padrão de Commits

Use [Conventional Commits](https://www.conventionalcommits.org/pt-br/), com a descrição em português:

```
<tipo>(<escopo opcional>): <descrição curta>
```

| Tipo | Quando usar |
|---|---|
| `feat` | Nova funcionalidade |
| `fix` | Correção de bug |
| `docs` | Documentação |
| `style` | Formatação, sem mudar a lógica |
| `refactor` | Reorganização do código, sem mudar o comportamento |
| `test` | Testes |
| `chore` | Manutenção |

Exemplo:

```
feat(disciplinas): adiciona filtro por semestre
```

A autoria é sempre da pessoa que está usando os agentes. Commits, pull requests e comentários não dão crédito a agentes de IA. A regra completa está no `CLAUDE.md`.

## 🔀 Processo de Pull Request

1. Envie a sua branch e abra um pull request para a `main`.
2. Preencha o modelo e diga qual requisito a mudança atende, como `R4`.
3. Inclua os testes do que mudou. A suíte inteira precisa passar. Não pule, apague nem afrouxe um teste para ele passar.
4. Atualize a documentação no mesmo pull request que muda o código.
5. Espere a revisão de um agente que não escreveu o código. Ele compara a mudança com o requisito, sem editar nada.
6. Depois, o responsável pelo projeto lê a mudança e faz o merge.

Os testes e a revisão estão **decididos**. As ferramentas de teste estão **a definir**.

Uma tarefa só termina quando o teste de aceite do requisito passa.

## 🔒 O que Nunca Vai para o Repositório

O repositório é público, e apagar um arquivo depois não o remove do histórico.

- Senhas, chaves e arquivos `.env`.
- Dados pessoais, como celular, matrícula ou e-mail particular.
- Dados reais de professores, horários e contatos sem a liberação da coordenação.
- O PDF do PPC, enquanto a aprovação dele não estiver confirmada.
- Dados inventados que pareçam reais. Dados de exemplo são identificados como fictícios.

Se uma senha vazar, avise o responsável na hora, porque ela precisa ser trocada. Um `.env.example`, só com valores fictícios, pode ir para o repositório.

## 📦 Pacotes Novos

Antes de instalar, confira no registro oficial se o pacote existe, se o nome está certo e se ele é mantido. No pull request, diga por que ele é necessário.

## 🐛 Reportando Bugs

Use o [modelo de bug](.github/ISSUE_TEMPLATE/bug_report.md). Se a falha expuser dados ou permitir acesso indevido, não publique os detalhes numa issue: avise o responsável pelo projeto.

## 💡 Sugerindo Funcionalidades

Use o [modelo de funcionalidade](.github/ISSUE_TEMPLATE/feature_request.md) e veja antes o que [já ficou para depois](docs/REQUIREMENTS.md#22-o-que-fica-para-depois).

## 🎨 Padrões de Código

**A definir:** linter, formatador e convenções de nomes. Já vale o seguinte:

- Escreva para quem chega sem conhecer o histórico do projeto.
- Use nomes descritivos e funções pequenas, com uma responsabilidade só.
- Comente apenas o que o código não deixa claro.
- Não deixe nada de um curso ou campus fixo no código, como "TSI" ou "Canguaretama" (R11).

## 📜 Licença

Ao contribuir, você concorda que a sua contribuição será distribuída sob a [licença MIT](LICENSE) do projeto.
