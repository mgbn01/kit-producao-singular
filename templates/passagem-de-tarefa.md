# Modelo — passagem de tarefa

Adaptado do modelo de handoff do Vibe Coding Toolkit. [Origem e licença](../docs/ORIGENS.md).

Usar só para trabalho inacabado que vai continuar em outra sessão, outro agente ou outra máquina. Preencher dentro do registro de progresso já usado pelo projeto, sem criar fonte paralela. Decisões duráveis vão para a documentação do projeto.

```markdown
## Passagem — {demanda em uma linha}

- **Objetivo e aceite:** {resultado pedido e como se observa que terminou}
- **Estado conferido:** {data, branch e commit, alterações locais; nunca supor árvore limpa}
- **Feito:** {mudanças e onde estão}
- **Evidência:** {comandos, resultados e quando rodaram; separar falha de check não executado}
- **Falta:** {menor próximo passo, dependências e riscos conhecidos}
- **Bloqueios:** {causa, o que depende dele e condição para retomar}
- **Recursos em uso:** {processos, portas, pastas de build, bancos descartáveis; limpeza pendente}
- **Revisitar:** {fontes ou hipóteses que podem ter mudado}
```

Antes de retomar, conferir arquivos, Git, checks e recursos vivos. A passagem é contexto, não prova de que um check ainda passa. Não incluir segredos, dados privados ou logs inteiros.
