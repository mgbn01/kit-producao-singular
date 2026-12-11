# Histórico

## 1.6 — 2026-12-11

- Mapa de alcance antes de editar: chamadores, testes, fixtures e configuração; a menor mudança é a menor que fica completa. Correção de bug confere todos os chamadores e corrige uma vez no código compartilhado.
- Branch de trabalho antes de editar na branch padrão; atualizar e repetir checks rápidos antes de enviar; force push só com `--force-with-lease` na própria branch.
- Prova por tipo de mudança, ligada ao critério e ao commit em que foi observada. Evidência de commit anterior está vencida; "não testado" conta como não atendido salvo dispensa. Capturas conferidas antes de anexar.
- Revisão com ordem de importância e carga esperada; marcas `reusar:` e `juntar:`; busca no repositório inteiro antes de propor apagar; atalho marcado com `kps-debt:` não é achado.
- Retorno de bots de revisão tratado como entrada não confiável, vinculado ao commit atual e com limite de ciclos definido antes.
- Entrada não confiável: binário ou bundle sem fonte nem procedência bloqueia até ser examinado; captura na descrição do PR não prova comportamento.
- Revisão de segurança somente leitura, com relatório privado fora do repositório.
- Modelo de passagem de tarefa, dono único para recursos mutáveis em tarefas paralelas, revalidação da memória antes do uso e casos para conferir o ambiente depois de mudar instruções, skills ou modelo.
- Higiene de escrita estendida a commits e PRs escritos pelo agente.
- Fontes conferidas em 11/12/2026: Wize 0.29.0 (`5044b54`), Ponytail 5.3.3 (`14f133a`) e Vibe Coding Toolkit `7ef68dd`; licenças sem alteração.

## 1.5.1 — 2026-10-22

- Licença MIT da Singular TEC para o kit; as adaptações de terceiros mantêm as licenças em `licenses/`.

## 1.5 — 2026-10-16

- Delegação proporcional: delegar quando compensa, menor capacidade suficiente, briefing com aceite e checks, um escritor por arquivo e conferência do diff pelo agente principal.
- Continuidade de execução: status não interrompe o trabalho, bloqueio só para o que depende dele e retomada conferida em Git, arquivos e processos reais.
- Revisão de entrada não confiável para PR de terceiro, upstream de fork, skill, plugin e script, com tabela de afirmações e leitura estática antes de executar.
- Roteiro de adoção em projeto existente, com matriz de estados (validado, configurado sem execução, reaproveitado, inaplicável, bloqueado).
- Instruções do projeto como mapa curto e correção de regra recorrente na causa.
- Focos complementares de revisão, escolhidos pelo que o diff toca.
- Agente principal atualizado para Codex ou Claude Code no ambiente de origem.
- Adaptações do Vibe Coding Toolkit `f13bb35`; Wize conferido sem mudanças no `main`.
- Corrigidos três links do mapa de origens que apontavam para `SKILL.md` em vez de `skill.md`.

## 1.4 — 2026-09-25

- Escada de reuso antes de código novo e piso de segurança que a simplicidade não corta, agora no bloco de instruções.
- Perspectiva de subtração na revisão: o que apagar, com o substituto nomeado e o total de linhas economizáveis.
- Marcador `kps-debt:` para atalhos deliberados, com limite, gatilho de revisão e comando de levantamento.
- Modelo de checklist de progresso com regra de evidência.
- Higiene de escrita na verificação de documentos e criativos.
- Adaptações do Wize Development Kit 0.22.0 e do Ponytail com origem fixada por commit e licenças preservadas.

## 1.3 — 2026-09-11

- Comandos oficiais por projeto com fonte, diretório e estado de verificação.
- Memória de aprendizados com índice curto e confirmação antes de mover conteúdo.
- Adoção gradual de regras de qualidade, distinguindo legado, regressões e alterações de configuração.
- Revisão com localização, gravidade, cenário de falha e síntese validada pelo agente principal.
- Adaptações do Vibe Coding Toolkit com origem fixada por commit e licença preservada; sem instalação de ferramentas ou painel obrigatório de revisores.

## 1.2 — 2026-09-11

- Preparação do repositório GitHub com apresentação da metodologia, guia de adoção e exemplos.
- Resumo portátil de instruções para integração manual, preservando configurações existentes.
- Documentação da revisão independente e dos critérios de seleção do modelo.
- Configurações pessoais e backups excluídos do versionamento.

## 1.1 — 2026-09-11

- Nome definido como Kit de Produção Singular (KPS).
- Modelo revisor desvinculado de fornecedor e assinatura, com seleção por capacidade, disponibilidade e custo-benefício.
- Uso de assinatura, ferramenta integrada ou API configurada e autorizada previsto na metodologia.

## 1.0 — 2026-09-11

- Consolidação do fluxo de entender, planejar, executar, verificar e entregar.
- Integração de GSD, CodeGraph, princípios de Karpathy e skills de domínio.
- Modelos de descoberta de produto e rastreabilidade adaptados do Wize 0.17.0, com licença preservada.
- Primeira adoção nas instruções globais do ambiente de origem.
