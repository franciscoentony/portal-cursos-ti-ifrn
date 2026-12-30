# Glossário

Termos usados na documentação do portal. Acrescente os que fizerem falta.

## 🎓 Curso e IFRN

| Termo | Significado |
|---|---|
| **TSI** | Tecnologia em Sistemas para Internet, curso superior e o primeiro cadastrado no portal, no campus Canguaretama. Aqui, sempre o presencial. |
| **TADS** | Tecnologia em Análise e Desenvolvimento de Sistemas. Não é o mesmo curso que o TSI. |
| **EaD** | Educação a distância. Um curso presencial pode ter parte da carga horária em EaD. O TSI a distância e o presencial são cursos diferentes. |
| **PPC** | Projeto Pedagógico do Curso. Cada curso tem o seu, que define disciplinas, matrizes e regras. |
| **Matriz** | Distribuição das disciplinas pelos semestres. Um PPC pode ter várias: o do TSI de 2026 traz três, e Canguaretama usa a diurna de 5 semestres. |
| **Período** | Semestre do curso em que uma disciplina aparece. |
| **Ementa** | Resumo oficial do conteúdo de uma disciplina. |
| **Pré-requisito** | Disciplina que precisa ser concluída antes de outra. |
| **Correquisito** | Disciplina que precisa ser cursada junto com outra. |
| **Optativa** | Disciplina que o aluno escolhe entre as ofertadas. |
| **Hora e hora-aula** | Medidas diferentes. No PPC do TSI de 2026, 60 horas equivalem a 80 horas-aula. No `disciplinas.json`, são os campos `carga_horaria_h` e `carga_horaria_ha`. |
| **Projeto integrador** | Trabalho prático que reúne o conteúdo de várias disciplinas. |
| **TCC** | Trabalho de Conclusão de Curso. Varia por curso: o PPC do TSI de 2026 não prevê. |
| **Oferta** | Um curso num campus, como o TSI em Canguaretama. |
| **Turma** | Grupo de alunos que segue uma matriz. |
| **Egresso** | Quem já concluiu o curso. |
| **NIC** | Núcleo de Inovação em Computação, do IFRN Canguaretama. Responsável pelo portal. |
| **DIATINF** | Diretoria do IFRN cujo site serve de referência de estrutura. O TSI não é um curso dela. |
| **SUAP** | Sistema do IFRN para a administração e a vida acadêmica. |

## 📋 Requisitos

| Termo | Significado |
|---|---|
| **Requisito funcional** | O que o sistema faz. Ex.: mostrar a grade de uma turma. |
| **Requisito não funcional** | Como o sistema se comporta. Ex.: funcionar bem no celular. |
| **Critério de aceite** | Teste que diz se um requisito está pronto. É a coluna "Pronto quando" dos requisitos. |
| **MVP** | Primeira versão, só com o essencial. |
| **LGPD** | Lei Geral de Proteção de Dados Pessoais. |
| **WCAG** | Diretrizes internacionais de acessibilidade na web. O nível AA é o proposto para o portal. |

## 🏗 Arquitetura e API

| Termo | Significado |
|---|---|
| **Front-end** | A parte que o visitante vê, feita em Next.js. |
| **Back-end** | A parte que guarda e entrega os dados, feita em Django. |
| **API** | Forma de um sistema pedir dados a outro. O site pede as disciplinas à API. |
| **Endpoint** | Endereço da API que entrega um tipo de dado. |
| **OpenAPI** | Padrão para descrever uma API num arquivo que pessoas e programas conseguem ler. |
| **Django REST Framework** | Biblioteca do Django para criar APIs. |
| **Painel administrativo** | Área do Django em que se edita o conteúdo sem programar. |
| **ADR** | Registro de uma decisão técnica e do motivo dela. |
| **Docker** | Ferramenta que roda a aplicação e as dependências num ambiente isolado, igual em qualquer máquina. |
| **Variável de ambiente** | Configuração que fica fora do código, como a senha do banco. |
| **LTS** | Versão com suporte prolongado, que recebe correções por mais tempo. |

## 🔧 Git e Publicação

| Termo | Significado |
|---|---|
| **Branch** | Linha paralela de desenvolvimento, que não afeta o código principal. |
| **Fork** | Cópia do repositório na sua conta. |
| **Pull request** | Pedido para revisar uma mudança e juntá-la ao projeto. |
| **Merge** | Juntar as mudanças de uma branch a outra. |
| **Conventional Commits** | Padrão para mensagens de commit, como `feat:` e `fix:`. |
| **Versionamento Semântico** | Números de versão como `2.1.0`: mudança incompatível, novidade e correção, nessa ordem. |
| **Homologação** | Ambiente de teste em que a versão é aprovada antes de ir ao ar. |
| **Produção** | O portal que o público acessa. |
| **Hotfix** | Correção urgente do que já está em produção. |
| **Linter** | Ferramenta que aponta erros e problemas de estilo no código. |

## ✅ Testes

| Termo | Significado |
|---|---|
| **Teste unitário** | Testa uma parte pequena do código, sozinha. |
| **Teste de integração** | Testa partes funcionando juntas, como a API e o banco. |
| **Teste de ponta a ponta (E2E)** | Testa um caminho completo, como o visitante faria. |
| **Cobertura de testes** | Percentual do código que os testes executam. Não garante qualidade. |
