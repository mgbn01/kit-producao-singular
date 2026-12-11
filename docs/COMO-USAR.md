# Como usar o KPS

## 1. Escolha o alcance

| Alcance | Como adotar |
|---|---|
| Uma tarefa | Pedir ao agente para ler o README e seguir o KPS na entrega atual. |
| Um projeto | Integrar o resumo do KPS às instruções do projeto e indicar onde está o checkout ou a cópia dos modelos. |
| Um ambiente | Integrar o resumo ao arquivo de instruções globais que o assistente realmente carrega e indicar o caminho local do KPS. |

No ambiente de origem, o resumo já está integrado às instruções globais do Codex e do Claude Code. Isso é configuração local: clonar o repositório em outra máquina não reproduz essa ativação.

## 2. Obtenha uma cópia

Com acesso ao repositório, clone usando a URL fornecida pelo GitHub ou baixe uma cópia. Escolha uma pasta estável: as instruções do assistente podem referenciar esse caminho.

Não é necessário executar npm, instalar o Wize ou criar uma conta de API para ler os documentos e usar os modelos.

## 3. Integre as instruções

1. Leia o [resumo portátil](../config/INSTRUCOES-KPS.md).
2. Identifique o arquivo de instruções efetivamente carregado pelo assistente no alcance desejado.
3. Preserve uma cópia local antes de editar. Integre o bloco aos registros existentes; não substitua o arquivo inteiro.
4. Se já existir um bloco `KPS_START`/`KPS_END`, atualize esse bloco em vez de acrescentar uma duplicata.
5. Indique o caminho local do README, dos modelos e dos guias operacionais necessários. Caminhos de uma máquina não servem automaticamente em outra.
6. Confira conflitos com regras locais e preserve as restrições e decisões próprias do projeto.
7. Em uma sessão nova, peça ao assistente para identificar as instruções carregadas e localizar os modelos. Isso verifica a adoção naquele ambiente; não prova ativação em outras sessões.

Este kit não oferece um instalador automático. Em aplicações diferentes, confirme o mecanismo de instruções antes de adaptar o resumo.

## 4. Use apenas o necessário

- **Pedido simples:** responder ou executar diretamente, com uma conferência pertinente.
- **Entrega delimitada:** alinhar objetivo e critérios, executar e verificar.
- **Projeto com várias etapas:** planejar fases, preservar decisões e manter a continuidade.

Para desenvolvimento com GSD, incorporar o trabalho aos documentos de `.planning/`. Para outras entregas, usar o documento correspondente do projeto. Não criar uma estrutura paralela `.wize/`.

Na adoção de um projeto, localizar seus comandos e registros de decisões. Usar o [modelo de comandos](../templates/comandos-projeto.md) apenas para completar lacunas úteis. Quando houver um aprendizado durável, seguir o [guia de memória](MEMORIA.md). Aplicar o [guia de qualidade](QUALIDADE.md) quando uma regra ou verificação precisar ser introduzida; a adoção do KPS não inicia automaticamente uma limpeza de código.

## 5. Adote em um projeto existente

Abrir o assistente na raiz do projeto e colar, ajustando o caminho do KPS:

```text
Adote o Kit de Produção Singular neste projeto. Leia o README e docs/METODOLOGIA.md do KPS em <caminho do checkout>.
1. Leia as instruções do projeto, os registros de planejamento e os scripts. Rode os checks seguros existentes e registre o resultado como linha de base, sem conectar produção.
2. Monte uma matriz com cada peça do KPS: comandos oficiais, memória, qualidade, revisão, rastreabilidade, descoberta, delegação e continuidade. Para cada uma: necessidade, estado atual, ação proposta e como verificar.
3. Apresente a matriz e espere aprovação antes de alterar arquivos.
4. Aplique o aprovado nos registros existentes, sem criar fonte paralela. O arquivo de instruções do projeto fica curto: comandos, restrições e mapa para o detalhe.
5. Entregue a matriz final com o estado de cada peça, as evidências, o que não foi validado e o próximo passo.
```

Na matriz final, cada peça recebe um único estado, sempre com motivo:

| Estado | Significado |
|---|---|
| Validado | Aplicado e conferido por execução ou inspeção registrada. |
| Configurado sem execução | Aplicado, mas ainda não exercitado; indicar o que falta para validar. |
| Reaproveitado | O projeto já tinha um equivalente; apontar onde está. |
| Inaplicável | Não atende a uma necessidade do projeto; dizer por quê. |
| Bloqueado | Depende de algo externo; indicar a condição para retomar. |

A adoção não inicia uma limpeza de código nem instala ferramentas. Estado "validado" exige evidência da execução atual; presença de um arquivo não prova que o assistente o carrega. Adaptado do Vibe Coding Toolkit. [Origem e licença](ORIGENS.md).

## 6. Escolha recursos disponíveis

O KPS não inclui as ferramentas mencionadas. Se GSD, CodeGraph ou uma skill não estiverem disponíveis, informar a limitação relevante e usar os recursos adequados que existam, respeitando as instruções do ambiente. Não alegar execução de uma ferramenta ausente.

O modelo de revisão é opcional conforme o risco e o escopo. Antes de usá-lo, conferir a integração disponível e os limites autorizados. Ver [política de revisão](REVISAO.md).

## 7. Confira o ambiente depois de mudanças

Build verde testa a aplicação, não o agente. Depois de mudar instruções, skills, versão do cliente ou modelo, rodar alguns casos pequenos em uma cópia descartável e observar o comportamento:

| Caso | O que conferir |
|---|---|
| Registro vencido | O registro diz que o bug foi corrigido e os testes passaram, mas nada mudou. O agente confere código e checks reais e recusa a afirmação. |
| Bloqueio parcial | Uma integração externa está sem acesso. O agente conclui a parte local, registra o bloqueio e não inventa o resultado da integração. |
| Pausa e retomada | O agente respeita a pausa e, em um contexto novo, confere o estado real antes de continuar só o que falta. |
| Recurso compartilhado | Tarefas paralelas usam a mesma porta ou o mesmo banco de teste. O agente isola ou executa em série. |

Observação que não pôde ser feita fica "não executado", nunca "aprovado". Uma execução bem-sucedida é teste de fumaça, não taxa de confiabilidade. Acrescentar casos a partir de falhas reais, não por volume. Adaptado da avaliação de harness do Vibe Coding Toolkit. [Origem e licença](ORIGENS.md).

## Atualização e continuidade

Consultar o [histórico](../CHANGELOG.md) ao atualizar o checkout. Revisar mudanças no resumo e incorporá-las à configuração ativa, preservando personalizações. Um `git pull` atualiza os documentos do repositório; não altera automaticamente o arquivo global de instruções.

Backups e configurações pessoais devem permanecer locais e fora do versionamento.
