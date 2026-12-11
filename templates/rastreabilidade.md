# Modelo — rastreabilidade de requisitos e verificações

Referência adaptada do Test Architect / TEA Traceability do Wize Dev Kit 0.17.0; evidência fixada por commit, de `wize-tea-review` e `wize-tea-gate` 0.29.0. Licença: `../licenses/WIZE-MIT.txt`.

Incorporar ao documento de validação ou verificação da fase GSD quando necessário. Reutilizar os IDs e a redação dos requisitos existentes; este modelo não cria requisitos do projeto.

| Requisito / critério de aceite | Risco se falhar | Verificação adequada | Referência exata do teste ou procedimento | Cobertura | Resultado e evidência @ commit | Lacuna / próxima ação |
|---|---|---|---|---|---|---|
| ID do GSD | A avaliar | A definir pelo risco | Arquivo + nome do teste, ou procedimento manual reproduzível | Ausente | Não executado | A definir |

## Como avaliar

- **Coberta:** a verificação aborda todas as condições do critério.
- **Parcial:** somente parte das condições foi verificada; registrar o que falta.
- **Ausente:** não existe verificação que sustente o critério.
- Registrar separadamente se a execução passou, falhou ou não ocorreu, incluindo comando/procedimento, referência da evidência e o commit em que foi observada. Evidência de commit anterior ao atual está vencida: observar de novo.
- Critério "não testado" exige motivo e conta como não atendido, salvo dispensa explícita com razão.
- Para comportamento de código, priorizar testes que possam detectar regressões reais. Para mudanças simples de documentação, uma inspeção pertinente pode ser suficiente.
- Escolher casos de erro e limites conforme o risco; não exigir a mesma bateria para toda alteração.
- Não afirmar conclusão de um critério obrigatório com falha, cobertura parcial ou verificação pendente. Registrar bloqueio ou alteração explícita de escopo.
- Atualizar as referências quando testes ou critérios mudarem. Quantidade de testes e CI verde, isoladamente, não comprovam cobertura dos requisitos.
