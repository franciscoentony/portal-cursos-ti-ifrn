# Guia de Instalação e Configuração

**Situação em 30/12/2026:** ainda não há código, então só os passos 1 e 2 funcionam. Quem criar o projeto preenche os outros na mesma entrega.

O guia está pronto quando alguém do NIC, sem ajuda, roda o projeto do zero a partir do README (R14).

## 1. Pré-requisitos

| Ferramenta | Para quê |
|---|---|
| [Git](https://git-scm.com/) | Baixar o código |
| [Docker](https://docs.docker.com/get-started/get-docker/) | Rodar o site, a API e o banco |

Não é preciso instalar Node.js, Python nem PostgreSQL. As versões mínimas do Git e do Docker estão **a definir**.

## 2. Clonando o Repositório

```bash
git clone https://github.com/franciscoentony/portal-cursos-ti-ifrn.git
cd portal-cursos-ti-ifrn
```

## 3. Configurando Variáveis de Ambiente

**A definir:** nomes, exemplos e o arquivo `.env.example`. O arquivo `.env` nunca vai para o Git.

| O que precisa ser configurado | Variável |
|---|---|
| Conexão com o banco de dados | A definir |
| Chave secreta do Django | A definir |
| Endereços aceitos pelo Django | A definir |
| Endereço da API usado pelo Next.js | A definir |
| Ambiente atual (desenvolvimento, homologação ou produção) | A definir |

## 4. Subindo o Projeto

**A definir.** A proposta é que um único comando do Docker suba tudo.

## 5. Preparando o Banco de Dados

**A definir:** os comandos para criar as tabelas, criar o primeiro usuário do painel e importar as disciplinas.

A importação do primeiro curso, o TSI, depende do `disciplinas.json`. Se ele não estiver no repositório, peça ao responsável pelo projeto.

## 6. Conferindo se Funcionou

**A definir:** os endereços locais do site, da API e do painel, e o que deve aparecer em cada um.

## 7. Executando os Testes

**A definir.**

## 8. Solução de Problemas

Registre aqui cada problema que alguém encontrar ao instalar, com a solução que funcionou.

| Problema | Causa | Solução |
|---|---|---|
| | | |

## 9. Próximos Passos

Leia a [arquitetura](ARCHITECTURE.md) para entender o sistema e o [guia de contribuição](../CONTRIBUTING.md) antes de mudar o código.
