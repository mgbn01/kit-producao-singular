# Modelo — comandos oficiais do projeto

Adaptado do padrão de comandos canônicos do Vibe Coding Toolkit. [Origem e licença](../docs/ORIGENS.md).

Incorporar esta seção ao documento de instruções ou desenvolvimento já usado pelo projeto. Não manter uma segunda tabela se a informação já existe. Preencher a partir de scripts, manifests, CI e documentação conferidos; não adivinhar comandos ou instalar ferramentas para preencher a tabela.

| Finalidade | Comando exato ou procedimento | Diretório relativo de execução | Pré-requisitos e efeitos | Fonte | Última verificação |
|---|---|---|---|---|---|
| Instalação | A confirmar ou não aplicável | A confirmar | Dependências/rede/arquivos alterados | Script ou documento | Não executado |
| Validação rápida | A confirmar ou não aplicável | A confirmar | Informar efeitos | Script ou documento | Não executado |
| Tipos | A confirmar ou não aplicável | A confirmar | Informar efeitos | Script ou documento | Não executado |
| Testes | A confirmar ou não aplicável | A confirmar | Serviços e dados necessários | Script ou documento | Não executado |
| Build / geração | A confirmar ou não aplicável | A confirmar | Saídas geradas | Script ou documento | Não executado |
| Execução local | A confirmar ou não aplicável | A confirmar | Portas/serviços necessários | Script ou documento | Não executado |

- Distinguir comando encontrado de comando executado com sucesso. Registrar data, revisão do código e resultado quando verificado.
- Revalidar a referência quando scripts ou ambiente mudarem, ou quando o comando falhar. Uma verificação anterior não comprova o estado atual.
- Nunca registrar valores de segredos. Informar somente os nomes dos pré-requisitos necessários, com referências seguras.
- Documentar um comando não autoriza executá-lo: respeitar o escopo atual, especialmente para instalação, migração e publicação.
- Em entregas sem código, registrar apenas os procedimentos relevantes de geração e conferência. Remover linhas não pertinentes.
