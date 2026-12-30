# Guia de Publicação

Como uma versão do sistema chega ao ar. Para mudar textos e dados, use o [guia de conteúdo](CONTENT.md).

**Situação em 30/12/2026:** os comandos dependem da resposta do data center do IFRN. O que já está decidido é a ordem: homologação primeiro, produção depois.

## 1. Ambientes

| Ambiente | Para quê | Dados | Endereço |
|---|---|---|---|
| Desenvolvimento | Programar, na máquina de cada um | Fictícios ou do PPC, identificados | Local |
| Homologação | Testar e aprovar antes de publicar | Os que serão publicados, com os pendentes identificados | A definir |
| Produção | Público | Só conteúdo aprovado | A definir |

A homologação mostra dados ainda não confirmados. **Proposta:** restringir o acesso a ela e impedir que apareça no Google.

## 2. O que Falta Saber do Data Center

- [ ] Se aceita Docker. A pergunta já foi feita.
- [ ] Qual será o endereço do site, e quem cuida do certificado HTTPS.
- [ ] Quem publica: a equipe do portal ou a do data center.
- [ ] Como se acessa o servidor.
- [ ] Onde ficam o banco e as cópias de segurança.
- [ ] Onde fica a homologação.

Se a resposta sobre o Docker for não, a aplicação roda sem ele, com as mesmas variáveis de ambiente. Os passos precisarão ser escritos aqui.

## 3. Condições para a Primeira Publicação

- [ ] O ato que aprovou o PPC do TSI de 2026 foi confirmado.
- [ ] O coordenador do TSI aprovou o conteúdo do curso.
- [ ] O conteúdo geral do portal foi aprovado. Quem aprova está **a definir**; a proposta é o coordenador do TSI, enquanto houver só um curso.
- [ ] O curso fictício de teste (R11) não foi para a produção.
- [ ] Os testes de aceite dos [requisitos](REQUIREMENTS.md) passaram na homologação.
- [ ] Uma cópia de segurança do banco foi restaurada com sucesso (R15).
- [ ] Não há dado fictício, inventado ou sem fonte (R10).
- [ ] Professores, horários e contatos são reais ou aparecem como "ainda não publicado".
- [ ] O NIC confirmou se o IFRN tem regra sobre a autoria e a licença do código.

## 4. Passo a Passo de uma Versão

**Proposta.** Os comandos estão **a definir**.

1. Atualizar o [CHANGELOG](../CHANGELOG.md) com o número e a data da versão.
2. Publicar na homologação.
3. Rodar os testes de aceite e pedir a aprovação do coordenador de cada curso cujo conteúdo mudou.
4. Fazer uma cópia do banco de produção.
5. Criar a tag da versão, como `v1.0.0`.
6. Publicar em produção a mesma versão que foi testada.
7. Atualizar o banco, se a versão pedir.
8. Conferir a produção com a lista abaixo.

### Conferência depois de publicar

- [ ] Início, lista de disciplinas e uma página de disciplina abrem no celular.
- [ ] O painel abre, e quem edita consegue entrar.
- [ ] Um rascunho não aparece no site nem na API.
- [ ] O endereço usa HTTPS.
- [ ] Mensagens internas de erro não aparecem para o visitante.

### Quando entrar um curso novo

Cadastrar um curso não exige uma versão nova do sistema. O passo a passo está no [guia de conteúdo](CONTENT.md#8-como-incluir-um-curso-novo).

## 5. Se Algo Der Errado

1. Volte para a versão anterior. Não tente corrigir direto no servidor.
2. Se o banco foi alterado, avalie com cuidado antes de restaurar a cópia: o que foi editado depois dela se perde.
3. Abra uma issue com o que aconteceu, sem senhas nem dados pessoais.
4. Corrija numa branch `hotfix/` e passe de novo pela homologação.

Os comandos para voltar a versão e restaurar o banco estão **a definir** e devem ser testados antes da primeira publicação.

## 6. Cópia de Segurança

**Proposta (R15):** cópia diária do banco. Estão **a definir** o local, por quanto tempo guardar e quem confere. Uma cópia que nunca foi restaurada não conta como garantia, então teste a restauração de tempos em tempos.

## 7. Senhas e Chaves

Ficam nas variáveis de ambiente do servidor, nunca no Git. Homologação e produção usam senhas diferentes. Quem guarda o acesso está **a definir**. Mais de uma pessoa precisa ter acesso, para o portal não depender de alguém que saia do NIC.
