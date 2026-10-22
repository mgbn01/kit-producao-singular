# Trabalho neste repositório

Aplicar o Kit de Produção Singular descrito no README e em `docs/METODOLOGIA.md`.

- Este repositório contém documentação e modelos; manter o processo proporcional à mudança.
- Preservar o fluxo principal, a independência de fornecedor do revisor e as atribuições existentes.
- Usar português brasileiro e links relativos nos documentos compartilhados.
- Não incluir configurações pessoais, caminhos absolutos da máquina, credenciais ou backups no Git.
- Conferir links locais, referências dos modelos, licença e `git diff --check` antes de publicar alterações.
- Mudanças documentais simples são verificadas por inspeção; não criar testes automatizados que apenas repitam o texto.
- Não instalar ferramentas ou acionar modelos externos apenas para editar esta documentação.

## Comandos e procedimentos deste repositório

Executar na raiz. Fontes: este documento, `.gitignore` e os arquivos versionados; revalidar quando o conteúdo mudar.

| Finalidade | Comando ou procedimento | Efeito |
|---|---|---|
| Instalação / build / tipos | Não aplicável: documentação Markdown e modelos | Nenhum runtime a instalar |
| Revisar alterações | `git diff --stat` e `git diff` | Somente leitura; para conteúdo staged, usar `--cached` |
| Conferir whitespace | `git diff --check` e, após staging, `git diff --cached --check` | Somente leitura; não verifica conteúdo ou links |
| Conferir arquivos publicáveis | `git status --short --ignored` e `git ls-files` | Confirmar que backups e configurações locais estão ignorados |
| Validar documentação | Conferir links relativos, coerência das instruções e integridade das licenças contra as fontes | Inspeção; registrar o resultado da execução atual |

Esses procedimentos são referências de execução, não uma alegação permanente de aprovação. Aprendizados duráveis deste kit devem apontar para os guias existentes, evitando duplicar seu conteúdo em outra memória.
