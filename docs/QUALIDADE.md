# Adoção gradual de regras de qualidade

Adaptação do padrão de migração de avisos para erros do Vibe Coding Toolkit. [Origem e licença](ORIGENS.md).

## Quando usar

Quando um projeto precisa adotar uma verificação nova ou reduzir problemas existentes sem misturar isso com mudanças de comportamento não solicitadas. Escolher verificações de acordo com a tecnologia e o risco, aproveitando as ferramentas já instaladas. O KPS não exige ESLint, Biome ou um teto universal de linhas.

## Processo

1. **Medir:** executar a verificação pertinente e registrar comando, revisão, data e contagem por regra e área. Se a saída estiver incompleta, obter o relatório integral antes de afirmar números. Se o comando não puder rodar, registrar a pendência.
2. **Separar legado e regressão:** identificar violações conhecidas e o comportamento esperado para novas ocorrências. Uma regra nova pode começar como aviso no legado; registrar exceções de modo explícito. Se houver bloqueio de novas ocorrências, conferir que ele identifica a regra e os arquivos afetados, e não só o total geral.
3. **Corrigir dentro do escopo:** dividir o trabalho em mudanças pequenas e validar os comportamentos afetados. Não iniciar uma limpeza geral como efeito colateral de outra tarefa.
4. **Promover:** depois de corrigir as ocorrências abrangidas e validar a adequação da regra, torná-la bloqueante no comando ou CI apropriado. Exceções legítimas continuam documentadas. Um aviso crítico de segurança pode exigir bloqueio imediato, conforme o risco, sem esperar uma migração gradual.
5. **Conferir o bloqueio:** verificar, em um caso controlado e reversível, que a infração é detectada e que o comando falha. Retirar o caso de verificação antes da entrega. Documentação dizendo “bloqueante” não prova que a integração funciona.

## Registro no projeto

Incorporar ao registro de validação, dívida técnica ou issue existente:

| Regra / verificação | Escopo | Medição e evidência | Legado conhecido | Novas ocorrências | Próxima ação / responsável | Condição de promoção |
|---|---|---|---|---|---|---|
| A definir | Arquivos ou área | Data, revisão, comando e resultado | Ocorrências ou referência | Aviso / bloqueio / não verificado | A definir | Critério verificável |

Reduzir a severidade, ampliar exclusões ou desativar uma regra é alteração de configuração, não correção das violações. Explicar a decisão e seu efeito. Não ocultar problemas para conseguir uma execução verde.

## Atalhos deliberados

Adaptado de `wize-debt` do Wize Development Kit 0.22.0. [Origem e licença](ORIGENS.md).

Um atalho aceito de propósito, com limite conhecido, é marcado no código com o limite e o gatilho de revisão:

```js
// kps-debt: processamento em uma única fila — trocar por fila distribuída quando entrar o segundo worker
```

```python
# kps-debt: busca O(n²) — indexar se a lista passar de ~10 mil linhas
```

- **Limite:** o que se aceitou conscientemente (lock global, busca quadrática, heurística simples, só em memória, chamada sem nova tentativa).
- **Gatilho:** preferir evento ou limiar ("quando entrar o segundo worker", "acima de 10 mil linhas") a datas, que envelhecem sem aviso.

TODO vago ("melhorar depois") não é marcador e não entra no levantamento. O risco real é o atalho sem marcador, que ninguém lembra.

Para levantar os marcadores, sem alterar código:

```bash
grep -rnE '(#|//|<!--|/\*|--) ?kps-debt:' . \
  --exclude-dir=node_modules --exclude-dir=.git --exclude-dir=dist --exclude-dir=build
```

Cada ocorrência vira uma linha `arquivo:L<linha> — limite — gatilho`. Marcador sem gatilho recebe a etiqueta `sem-gatilho`, porque é o que apodrece em silêncio. Fechar com `<N> marcadores, <M> sem gatilho.` Rodar antes de retrospectivas e releases, ou quando perguntarem o que ficou adiado. Registrar o levantamento no documento de dívida existente somente quando pedido; revisitar um limite é uma mudança separada.

## Custo das verificações

Separar verificações rápidas das completas quando a diferença de custo justificar. Documentar ambas nos comandos oficiais e executar a verificação completa antes da conclusão quando ela for exigida pela mudança. Uma checagem rápida não substitui testes ou validações relevantes pendentes.

Em documentos, cálculos ou criativos, adaptar o mesmo raciocínio a critérios verificáveis da entrega. Não instalar um linter de software para impor esse processo a outra área.
