# Modelo — checklist de progresso

Adaptado de `wize-check` do Wize Development Kit 0.22.0, com a regra de evidência vencida da 0.29.0. [Origem e licença](../docs/ORIGENS.md).

Usar quando, no meio de um trabalho longo, for pedido o estado: onde estamos, o que já foi feito, o que falta e o que trava. É uma interrupção de leitura: não edita, não avança a tarefa e não replaneja. Depois de responder, retomar o trabalho do ponto em que parou.

| Pedido | Resposta |
|---|---|
| Estado completo | Checklist inteiro. |
| "Agora" | Duas linhas: o que está sendo feito e o próximo passo. |
| Um tema | Checklist restrito a uma entrega, PR, bug ou documento. |
| Salvar | Checklist incorporado ao registro de progresso já usado pelo projeto. |

## Reconstruir o estado, nesta ordem

1. A própria sessão: pedido original, decisões tomadas, arquivos alterados, comandos executados e seus resultados.
2. Trabalho em andamento: comandos em segundo plano, revisões pendentes, CI rodando. Vai para "em andamento", nunca para "feito".
3. Registros do projeto, como `.planning/` do GSD ou a spec em uso.
4. Git, quando houver: branch, `git status`, commits desde a base, PR aberto.
5. Memória do projeto, apenas para lembrar o objetivo declarado, nunca como prova de execução.

## Regra de evidência

Um item só entra em **Feito** com prova verificável: arquivo e linha, commit, comando executado com sucesso, verificação registrada, PR integrado. Sem prova, o item fica em **Em andamento** ou **Não verificado**, dito explicitamente. Intenção, plano ou "já implementei" não são evidência. A evidência indica o commit em que foi observada; resultado de um commit anterior ao atual está vencido e o item volta para **Em andamento**. Exagerar o progresso é a falha grave deste modelo.

## Condição de pronto

Antes da lista, escrever em uma linha onde a demanda termina: o resultado observável que a encerra. Se estiver explícita na sessão ou nos registros, citá-la. Se não estiver, declarar o critério assumido e pedir confirmação em uma linha.

## Formato

```markdown
## Checklist — {demanda em uma linha}

**Objetivo:** {condição de pronto}
**Onde estamos:** {fase} · passo {X} de {Y}

### Feito
- [x] {item} — {evidência: arquivo:linha / comando que passou @ commit}

### Em andamento
- [~] {item} — {o que falta para fechar}

### Falta
- [ ] {item} — {quem executa}

### Bloqueado / aguardando você
- {decisão, credencial, aprovação — ou "nada"}

**Progresso:** {n}/{total} · **Próximo passo:** {uma ação, uma linha}
```

- No máximo cerca de 12 itens; agrupar em vez de listar micropassos.
- Ordenar "Falta" por dependência, não por importância.
- Um único próximo passo.
- Seção vazia recebe "—"; nunca inventar item para preencher.
- Item que regrediu (quebrou, foi revertido, verificação passou a falhar) volta para "Em andamento" com a causa.
- Se o checklist mostrar que o plano está errado, dizer em uma linha e retomar o planejamento no registro do projeto; não replanejar dentro do checklist.
