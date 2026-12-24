# Regras do repositório

## Idioma dos títulos e textos descritivos

- **Escopo:** obrigatório nos repositórios próprios de `fabioKoruja00` que **não sejam forks**, públicos ou privados. `phpIPAM-grnet` está incluído porque não é fork. **Nenhum fork** recebe esta regra; deve seguir a governança do upstream.
- **Português brasileiro (pt-BR)** nos títulos e textos descritivos escritos por nós: `Issues`, `Pull Requests`, `Releases`, `Discussions`, `Wiki`, `Projects`, mensagens de `Commit` (assunto e corpo), cabeçalhos narrativos e `CHANGELOG`.
- **Termos técnicos permanecem em inglês:** `Issue`, `Pull Request`, `PR`, `Branch`, `Commit`, `Merge`, `Squash`, `Rebase`, `Review`, `Draft`, `Checks`, `Workflow`, `GitHub Actions` e nomes de bibliotecas, tecnologias, protocolos, APIs, comandos, flags, caminhos, identificadores e código.
- **Convenções do GitHub não são traduzidas:** preservar os nomes de seções dos modelos de `Pull Request` (`Summary`, `Related Issues`, `Target Branch`, `Validation`) e mensagens geradas pelo GitHub, como `Merge pull request #N from ...`. O conteúdo descritivo de cada seção deve estar em português.
- **Conventional Commits:** preservar prefixos técnicos como `feat`, `fix`, `docs`, `test`, `chore`, `ci` e `refactor`, mas escrever a descrição após `:` em português. Exemplo: `docs(governanca): padronizar títulos em português`.
- **Pendências:** títulos das `Issues` em português, mantendo níveis de severidade e nomes técnicos; quando adotado no repositório, usar `O que fazer` e `Pronto quando` na descrição.
- **Histórico:** não reescrever `Commits` nem mensagens automáticas de `Merge` já publicados apenas para traduzir texto. Corrigir títulos descritivos editáveis ainda abertos e seguir a regra nas próximas contribuições.

## Dependência, componente ou ferramenta nova

Antes de instalar qualquer dependência, componente ou ferramenta, mandar mensagem à sessão **Sistema de Monitoramento (VM)** com nome, versão, tipo, para que serve e licença, e esperar a resposta. Ela avalia se dá para compartilhar: o que servir a outros sites e sistemas entra no runner (`/opt/ci-tools`) para todos; o resto fica no manifesto e no lock deste repositório. Nenhuma dependência volta de versão; alerta sem correção na versão atual espera o Dependabot. Ferramenta que ninguém mais usa sai sozinha pela limpeza do runner.

## Merge de PR

Toda PR entra na branch padrão em **squash** com mensagem limpa (`gh pr merge N --squash --delete-branch --subject "<título> (#N)" --body "<nota e Closes>"`): um commit só por PR, sem merge commit e sem a lista de commits da branch.

**O corpo da PR acompanha o trabalho**: a cada push, o corpo da PR é atualizado (`gh pr edit N --body-file`) com o que já foi feito e o que está em andamento. O texto da abertura não fica parado até o merge.

**Mesma branch e mesmo assunto, mesma PR**: com uma PR aberta sobre o assunto, o conserto novo entra nela como commit, com a issue no `Closes` e o corpo atualizado. PR nova só para outro assunto ou outra branch de destino.

**Uma PR, um acompanhamento**: cada PR tem a própria tarefa de espera de revisão e CI, com o número no nome e presa ao último commit, e o próprio relato. Push novo encerra a tarefa e abre outra. Nunca juntar PRs numa tarefa, num laço ou numa mensagem de estado: o resultado de uma não espera o da outra.

## Branch permanente

- **Branch permanente além da main** (ex.: `runner`, `revisor`): o `.claude/skill-dominios.json` dela leva `"herda_branch": "origin/main"` e só os domínios próprios; skill fica no mapa e nas pastas da main, sem instalar na branch. O mapa da main lista a branch em `outras_branches`.
