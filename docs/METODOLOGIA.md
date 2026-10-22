# Metodologia

## Entender

Identificar o resultado esperado, quem usará a entrega, o contexto e as restrições. Separar fatos, hipóteses e dúvidas. Consultar registros existentes antes de pedir ao usuário informações já conhecidas.

Em descoberta de produto ou decisões relevantes de UX, usar o [modelo de descoberta](../templates/descoberta-produto.md). Metas numéricas precisam de fundamento; uma hipótese não se torna requisito apenas por entrar em uma tabela.

## Planejar

Escolher a menor solução que atende ao objetivo. Definir critérios de aceite e como verificar cada resultado relevante antes de executar. Preservar uma fonte de planejamento por projeto.

Consultar os [comandos oficiais do projeto](../templates/comandos-projeto.md). Registrar os comandos e procedimentos úteis à continuidade no documento existente, com fonte e estado de verificação; não confundir um comando encontrado com uma execução bem-sucedida.

Para desenvolvimento com várias etapas, usar GSD quando disponível. Para pesquisa, engenharia, documentos e criação, usar as skills e os registros adequados à entrega. A metodologia se aplica a todas essas áreas; seus artefatos variam.

## Executar

Manter mudanças pontuais, preservar o trabalho existente e evitar funcionalidades fora do pedido. O agente principal toma as decisões e responde pela implementação. A segunda avaliação tem função de revisão e não substitui essa responsabilidade.

Antes de escrever código novo, descer a escada de reuso e parar no primeiro degrau que resolve:

1. Precisa existir?
2. Já existe no projeto?
3. A biblioteca padrão faz?
4. A plataforma ou o framework fazem?
5. Uma dependência já instalada faz?
6. Cabe em uma linha?
7. Só então, o mínimo código novo.

Sem abstrações, configurações ou dependências que ninguém pediu. Apagar é preferível a acrescentar, o simples ao engenhoso e poucos arquivos a muitos. Correção de bug trata a causa, não o sintoma. O piso de segurança nunca entra na conta da simplicidade: validação onde entram dados externos, tratamento de perda de dados, segurança, acessibilidade e testes em lógica não trivial. Atalhos deliberados levam o [marcador de dívida](QUALIDADE.md#atalhos-deliberados).

A escada foi adaptada do Wize Development Kit 0.22.0, inspirado no Ponytail. [Origem e licença](ORIGENS.md).

Usar CodeGraph para perguntas estruturais quando disponível; consultas literais e leitura de arquivos continuam pertinentes para outras necessidades. A existência de uma referência ao CodeGraph não prova que o índice esteja pronto.

### Delegação

Antes de despachar um subagente ou outro modelo, perguntar se executar diretamente ou usar uma ferramenta determinística é mais simples. Delegar quando houver contexto que mereça isolamento, especialização útil ou trabalho independente que compense a coordenação. Não manter um elenco fixo de agentes por padrão; documentar apenas papéis recorrentes que já se provaram úteis.

- **Capacidade:** escolher o modelo mais leve que cumpre o aceite com confiança. Inventário, busca e mudanças mecânicas pequenas aceitam capacidade leve com saída verificável; segurança, autorização, dados sensíveis, migrações, concorrência, arquitetura e diagnóstico ambíguo recebem capacidade maior desde o início. Se uma tentativa revelar compreensão insuficiente, aumentar capacidade ou contexto em vez de repetir a tentativa barata.
- **Briefing:** objetivo, contexto mínimo, arquivos que podem ser alterados, dependências, critério de aceite, checks a executar e formato de retorno. Pedir um resumo com arquivos afetados, evidências, dúvidas e limitações, sem despejar logs.
- **Paralelismo:** somente tarefas independentes, com arquivos de escrita disjuntos. Cada arquivo tem um único escritor; lockfiles, configurações compartilhadas e operações Git ficam com o agente principal. Revisores trabalham em leitura; correções voltam ao escritor responsável.
- **Integração:** o agente principal confere o diff e executa os checks depois do sucesso declarado. Limites de tempo e tentativas são finitos; ao atingi-los, parar e relatar com evidência.

Respeitar o provedor, a autenticação e os limites já autorizados. Delegar não justifica configurar chave de API, proxy, cobrança nova ou troca de provedor.

### Continuidade de execução

- Pergunta de status durante trabalho autorizado recebe resposta, e o trabalho continua. Parar quando o usuário pedir pausa, cancelar ou mudar o objetivo.
- Um bloqueio impede apenas as tarefas que dependem dele. Concluir as independentes que forem seguras e autorizadas; antes de encerrar, conferir se resta ação executável no escopo.
- Se um agente falhar ou ficar em estado incerto, confirmar que parou antes de assumir seus arquivos. Inspecionar as alterações parciais e retomar do ponto verificado, sem escritores concorrentes.
- Não repetir uma tentativa idêntica sem evidência nova.
- Ao retomar por handoff ou resumo, conferir Git, arquivos, checks e processos reais antes de confiar no registro.
- Afirmar execução em segundo plano somente quando houver processo, agente ou automação ativos e verificáveis.

Delegação e continuidade foram adaptadas do Vibe Coding Toolkit. [Origem e licença](ORIGENS.md).

## Verificar

Relacionar os critérios aos riscos e às evidências, usando o [modelo de rastreabilidade](../templates/rastreabilidade.md) quando o registro ajudar.

| Tipo de entrega | Evidência possível |
|---|---|
| Código | Testes que detectem regressões, build ou execução do fluxo pertinente. |
| Pesquisa | Fontes verificadas, distinção entre evidência e inferência, limites da cobertura. |
| Engenharia e cálculos | Conferência de dados, unidades, premissas e reprodução dos cálculos. |
| Documentos | Revisão do conteúdo, links, consistência e apresentação; higiene de escrita no texto para leitor externo. |
| Criativos | Inspeção visual, revisão de texto com higiene de escrita e conferência do formato de saída. |

Higiene de escrita: em texto para quem está fora da equipe (README, guias, notas de versão, microtexto de interface, anúncios), remover padrões típicos de texto gerado por IA sem achatar a voz de quem escreveu. Usar a skill disponível no ambiente para isso, como `humanizer` ou `no-ai-slop`; sem skill, aplicar a mesma checagem na revisão. Não inventar dados, exemplos ou fontes durante a edição. Documentos internos de planejamento seguem suas próprias convenções.

Cobertura e execução são informações diferentes. Um teste existente pode não ter sido executado; um teste aprovado pode cobrir apenas parte de um critério. Informar lacunas reais. Ajustes documentais simples não precisam de testes automatizados.

Ao introduzir verificações novas, seguir a [adoção gradual de qualidade](QUALIDADE.md): medir, identificar legado, corrigir e validar o bloqueio de regressões. Quando houver revisão adicional, usar o [formato de achados e síntese](REVISAO.md).

Material de origem externa cuja intenção não se pode garantir (PR de terceiro, upstream de um fork, skill, plugin, script ou trabalho de outro agente) segue a [revisão de entrada não confiável](REVISAO.md#entrada-não-confiável): a descrição é uma afirmação a conferir, e nada é executado antes da leitura estática.

## Entregar e registrar

Explicar o resultado, como foi conferido e o que permanece pendente. Para trabalhos continuados, atualizar o registro já usado pelo projeto com decisões e próximo passo. Evitar duplicar históricos e documentos.

Aplicar a [memória de aprendizados](MEMORIA.md) somente a conhecimento durável que evite redescobertas. Progresso temporário continua no registro de progresso. Reaproveitar fontes existentes e confirmar o destino antes de mover conteúdo.

O arquivo de instruções do projeto (`AGENTS.md`, `CLAUDE.md` ou equivalente) funciona como mapa: comandos, restrições e onde está cada informação. O detalhe fica no documento responsável, consultado sob demanda. Quando o projeto mantém instruções para mais de um assistente, um arquivo importa o outro e guarda só as particularidades de cada um. Mudanças em comportamento, comandos, esquema ou configuração atualizam o documento responsável na mesma entrega.

Quando uma regra recorrente falhar, corrigir a causa no teste, na ferramenta ou no documento responsável. Preferir uma verificação automática a mais uma recomendação; não repetir a mesma instrução em vários arquivos.

## Dimensionar o processo

O método deve reduzir retrabalho. Uma pergunta curta não precisa de um projeto GSD; uma entrega sensível pode precisar de verificações mais profundas. Segurança, revisão e documentação acompanham os riscos concretos e o escopo autorizado.
