# Origens e atribuições

O KPS compõe e adapta métodos existentes. As licenças de materiais incorporados são preservadas; não representam uma licença geral para todo o kit.

## Wize Development Kit

Os modelos de descoberta de produto e rastreabilidade foram adaptados de `wize-trigger-map` e `wize-tea-trace`, versão 0.17.0, Copyright (c) 2026 Qwize. [Licença preservada](../licenses/WIZE-MIT.txt). Esses dois modelos foram conferidos contra a versão 0.22.0 e não mudaram.

As adaptações da versão 1.4 do KPS foram baseadas na versão 0.22.0, commit `63ba99e21a243cdd1350d76a022744d6e21cd284`, sob a mesma licença.

| Adaptação no KPS | Material de origem |
|---|---|
| [Escada de reuso e piso de segurança](METODOLOGIA.md#executar) | Escada de código do `AGENTS.md` gerado e do `wize-dev-story` |
| [Perspectiva de subtração](REVISAO.md#perspectiva-de-subtração) | [wize-subtract](https://github.com/qwize-br/wize-development-kit/blob/63ba99e21a243cdd1350d76a022744d6e21cd284/src/core-skills/wize-subtract/skill.md) |
| [Atalhos deliberados](QUALIDADE.md#atalhos-deliberados) | [wize-debt](https://github.com/qwize-br/wize-development-kit/blob/63ba99e21a243cdd1350d76a022744d6e21cd284/src/core-skills/wize-debt/skill.md) |
| [Checklist de progresso](../templates/checklist-progresso.md) | [wize-check](https://github.com/qwize-br/wize-development-kit/blob/63ba99e21a243cdd1350d76a022744d6e21cd284/src/orchestrator-skills/wize-check/skill.md) |
| [Higiene de escrita](METODOLOGIA.md#verificar) | Referência a `wize-no-ai-slop`, adaptado pelo Wize de [no-ai-slop](https://github.com/petergyang/no-ai-slop), de Peter Yang (MIT). O KPS apenas remete à skill disponível no ambiente; não incorpora o texto. |

Conferido em 16/10/2026: o `main` do Wize não teve commits depois de `63ba99e`.

### Auditoria de entrada não confiável

A [revisão de entrada não confiável](REVISAO.md#entrada-não-confiável) foi inspirada no `wize-pr-audit` do ramo `feature/wize-pr-audit`, commit `dbcfc90948ddd1ee9fc33bd1fbe11043244654c7`, ainda não integrado ao `main` do Wize, e na fonte que ele cita, o `pr-audit` de [akitaonrails/my-skills](https://github.com/akitaonrails/my-skills/tree/master/pr-audit). Esse repositório não declara licença; por isso o KPS aproveita apenas as ideias (afirmações como evidência a conferir, leitura estática antes de executar, SHA fixado) em texto próprio, sem copiar trechos de nenhuma das duas fontes.

## Ponytail

A escada de reuso e a perspectiva de subtração do Wize 0.21.0 foram inspiradas no [Ponytail](https://github.com/DietrichGebert/ponytail), commit `e3ba2aa6f1e6f0bc4d69eb09c9f0d0a93af56156`, Copyright (c) 2026 DietrichGebert. [Licença MIT preservada](../licenses/PONYTAIL-MIT.txt).

## Vibe Coding Toolkit

As adaptações da versão 1.3 foram baseadas no commit `13add21194467dfd2fc5b408ddb3398d306a4c78`, Copyright (c) 2026 Matheus Gomes. [Licença MIT preservada](../licenses/VIBE-CODING-TOOLKIT-MIT.txt). Conferido em 25/09/2026: sem commits novos desde então.

As adaptações da versão 1.5 foram baseadas no commit `f13bb354363dafef8ce8d8f605856cc9e1cc52cc` (15/10/2026), sob a mesma licença, sem alteração no arquivo de licença.

| Adaptação no KPS | Material de origem |
|---|---|
| [Comandos oficiais](../templates/comandos-projeto.md) | [CLAUDE.md.template](https://github.com/soumatheusgomes/vibe-coding-toolkit/blob/13add21194467dfd2fc5b408ddb3398d306a4c78/templates/CLAUDE.md.template) |
| [Memória de aprendizados](MEMORIA.md) | [Memory bootstrap](https://github.com/soumatheusgomes/vibe-coding-toolkit/blob/13add21194467dfd2fc5b408ddb3398d306a4c78/docs/prompts/06-memory-bootstrap.md) |
| [Qualidade gradual](QUALIDADE.md) | [Quality gates](https://github.com/soumatheusgomes/vibe-coding-toolkit/blob/13add21194467dfd2fc5b408ddb3398d306a4c78/docs/tools/06-eslint-biome-quality-gates.md) e [warning burndown](https://github.com/soumatheusgomes/vibe-coding-toolkit/blob/13add21194467dfd2fc5b408ddb3398d306a4c78/docs/prompts/02-eslint-warning-burndown.md) |
| [Contrato e síntese de revisão](REVISAO.md) | [Code review multi-agente](https://github.com/soumatheusgomes/vibe-coding-toolkit/blob/13add21194467dfd2fc5b408ddb3398d306a4c78/docs/prompts/03-multi-agent-code-review.md) |
| [Delegação](METODOLOGIA.md#delegação) (1.5) | [Orquestração de subagentes](https://github.com/soumatheusgomes/vibe-coding-toolkit/blob/f13bb354363dafef8ce8d8f605856cc9e1cc52cc/docs/tools/02-subagent-orchestration.md) e §6 do [setup de projeto existente](https://github.com/soumatheusgomes/vibe-coding-toolkit/blob/f13bb354363dafef8ce8d8f605856cc9e1cc52cc/docs/prompts/12-existing-project-setup.md) |
| [Continuidade de execução](METODOLOGIA.md#continuidade-de-execução) (1.5) | Seção "Continuidade de execução" do [AGENTS.md.template](https://github.com/soumatheusgomes/vibe-coding-toolkit/blob/f13bb354363dafef8ce8d8f605856cc9e1cc52cc/templates/AGENTS.md.template) |
| [Adoção em projeto existente](COMO-USAR.md#5-adote-em-um-projeto-existente) (1.5) | §4 e §11 do [setup de projeto existente](https://github.com/soumatheusgomes/vibe-coding-toolkit/blob/f13bb354363dafef8ce8d8f605856cc9e1cc52cc/docs/prompts/12-existing-project-setup.md) |
| [Instruções como mapa](METODOLOGIA.md#entregar-e-registrar) e [focos de revisão](REVISAO.md#formato-dos-achados-e-síntese) (1.5) | §5 e §10 do [setup de projeto existente](https://github.com/soumatheusgomes/vibe-coding-toolkit/blob/f13bb354363dafef8ce8d8f605856cc9e1cc52cc/docs/prompts/12-existing-project-setup.md) |

As adaptações preservam o uso proporcional do KPS: não exigem painel de revisores, ciclos fixos de revisão após cada entrega, conjunto padrão de documentos por projeto, delegação de toda implementação, índice com limite fixo, instalação de linters ou regras universais de tamanho de arquivo. Nenhum código executável dessas fontes foi incorporado.
