# Kit de Produção Singular

**Entender bem. Produzir com foco. Verificar com evidências.**

O **KPS** é a metodologia de produção da Singular para trabalhar com IA em desenvolvimento, pesquisa, engenharia, documentos e criação. Reúne práticas existentes em um fluxo proporcional à tarefa, com revisão independente quando ela agrega valor.

**Versão 1.6** · Documentação e modelos · Português brasileiro · Licença MIT · Feito pela [Singular TEC](https://singularhub.com.br) ([@singular_tec](https://www.instagram.com/singular_tec/))

[Começar a usar](docs/COMO-USAR.md) · [Metodologia](docs/METODOLOGIA.md) · [Revisão independente](docs/REVISAO.md) · [Histórico](CHANGELOG.md)

## O que resolve

Uma boa entrega precisa de objetivo claro, execução dentro do escopo e alguma forma de comprovar o resultado. O KPS organiza essas etapas e mantém decisões e próximos passos recuperáveis entre sessões.

O esforço acompanha a tarefa: uma pergunta simples recebe resposta direta; um projeto com várias etapas recebe planejamento, critérios de aceite e verificações proporcionais aos riscos.

## Como funciona

```mermaid
flowchart LR
    A[Entender] --> B[Planejar]
    B --> C[Executar]
    C --> D[Verificar]
    D -->|Critérios atendidos| E[Entregar e registrar]
    D -->|Lacunas encontradas| C
```

| Etapa | Resultado esperado |
|---|---|
| Entender | Objetivo, contexto, público, restrições e hipóteses explícitos. |
| Planejar | Menor solução útil, critérios de aceite e forma de verificação. |
| Executar | Entrega no escopo, preservando o trabalho existente. |
| Verificar | Evidências adequadas: testes, cálculos, fontes, inspeção ou revisão visual. |
| Entregar e registrar | Resultado, limitações e próximo passo documentados quando necessário. |

## Nossa estrutura

| Componente | Papel |
|---|---|
| **Princípios de Karpathy** | Hipóteses explícitas, simplicidade, alterações pontuais e resultados verificáveis. |
| **GSD** | Descoberta, requisitos, fases, execução e verificação em projetos de desenvolvimento. |
| **CodeGraph** | Consultas estruturais ao código quando ferramenta e índice estiverem disponíveis. |
| **Skills de domínio** | Conhecimento e ferramentas adequados à entrega: engenharia, pesquisa, design e documentos. |
| **Modelo revisor intercambiável** | Segunda avaliação escolhida por capacidade, disponibilidade e custo-benefício. |
| **Descoberta de produto** | Relação entre necessidades do usuário, ações, dificuldades e resultados esperados. |
| **Rastreabilidade** | Ligação entre critérios de aceite, riscos, verificações e evidências. |
| **Comandos oficiais por projeto** | Procedimentos reais, fontes e estado de verificação recuperáveis entre sessões. |
| **Memória de aprendizados** | Índice curto de conhecimento durável, com detalhes consultados sob demanda. |
| **Qualidade gradual** | Medição do legado, correções no escopo e bloqueio verificado de regressões. |
| **Escada de reuso** | Reaproveitar o que existe antes de escrever código, sem abrir mão do piso de segurança. |
| **Delegação e continuidade** | Delegar quando compensa, com briefing, um escritor por arquivo e retomada conferida no estado real. |
| **Entrada não confiável** | Auditar PR de terceiro, comentário de bot, upstream, skill ou script como afirmação a conferir, sem executar antes da leitura estática. |
| **Evidência com endereço** | Cada prova ligada ao critério e ao commit em que foi observada; prova de commit antigo está vencida. |
| **Revisão de segurança** | Leitura com escopo fixado, caminho da entrada à operação sensível e relatório privado; nenhum achado não quer dizer seguro. |

O agente principal — Codex ou Claude Code no ambiente de origem — conduz o trabalho, valida os achados do revisor e mantém a responsabilidade pela entrega. O revisor pode usar assinatura, ferramenta integrada ou API configurada e autorizada. Nenhum fornecedor é obrigatório.

## Comece por aqui

1. Leia o [guia de uso](docs/COMO-USAR.md) e escolha o alcance: uma tarefa, um projeto ou seu ambiente. Para um projeto que já existe, use o [roteiro de adoção](docs/COMO-USAR.md#5-adote-em-um-projeto-existente).
2. Use o [bloco de instruções](config/INSTRUCOES-KPS.md) como referência, preservando as regras existentes.
3. Consulte os modelos quando a tarefa justificar e incorpore os resultados aos registros do projeto.
4. Confira o resultado com evidências e registre pendências reais.

Este repositório contém **metodologia, instruções e modelos**. Não instala GSD, CodeGraph, skills, provedores ou APIs. Cada ferramenta precisa estar disponível no ambiente para ser usada; a metodologia também prevê execução com os recursos disponíveis.

## Modelos disponíveis

- [Descoberta de produto](templates/descoberta-produto.md): entender quem usa, por quê e o que demonstra sucesso.
- [Rastreabilidade de requisitos e verificações](templates/rastreabilidade.md): conferir critérios, riscos, cobertura e resultados.
- [Comandos oficiais do projeto](templates/comandos-projeto.md): documentar comandos e procedimentos sem adivinhações.
- [Checklist de progresso](templates/checklist-progresso.md): mostrar o estado de um trabalho longo, com evidência para cada item feito.
- [Passagem de tarefa](templates/passagem-de-tarefa.md): deixar trabalho inacabado pronto para outra sessão ou máquina, conferido antes de retomar.
- [Memória de aprendizados](docs/MEMORIA.md): guardar o que evita repetir erros, reaproveitando fontes existentes.
- [Qualidade gradual](docs/QUALIDADE.md): introduzir verificações sem misturar dívida antiga com regressões.
- [Exemplos de aplicação](docs/EXEMPLOS.md): pesquisa, funcionalidade de software e produção criativa.

## Organização

```text
kit-producao-singular/
├── LICENSE
├── README.md
├── AGENTS.md
├── CHANGELOG.md
├── config/
│   └── INSTRUCOES-KPS.md
├── docs/
│   ├── COMO-USAR.md
│   ├── METODOLOGIA.md
│   ├── REVISAO.md
│   ├── MEMORIA.md
│   ├── QUALIDADE.md
│   ├── ORIGENS.md
│   └── EXEMPLOS.md
├── templates/
│   ├── descoberta-produto.md
│   ├── comandos-projeto.md
│   ├── checklist-progresso.md
│   ├── passagem-de-tarefa.md
│   └── rastreabilidade.md
└── licenses/
    ├── WIZE-MIT.txt
    ├── PONYTAIL-MIT.txt
    └── VIBE-CODING-TOOLKIT-MIT.txt
```

## Origem e atribuição

O KPS é uma composição própria de práticas e ferramentas existentes. Não reivindica autoria de GSD, CodeGraph, princípios de Karpathy ou Wize.

Os modelos de descoberta e rastreabilidade foram adaptados de `wize-trigger-map` e `wize-tea-trace` do Wize Development Kit 0.17.0, Copyright (c) 2026 Qwize. A escada de reuso, a perspectiva de subtração, o marcador de dívida e o checklist de progresso vêm do Wize 0.22.0, que credita o [Ponytail](licenses/PONYTAIL-MIT.txt) como inspiração. A versão 1.6 acrescenta a evidência fixada por commit, a branch de trabalho antes de editar e o retorno de bots de revisão, do Wize 0.29.0, e o mapa de alcance e as regras de revisão do Ponytail 5.3.3. A [licença original](licenses/WIZE-MIT.txt) acompanha as adaptações; ela não representa uma licença geral para todo o KPS.

Os padrões de comandos, memória, qualidade gradual, síntese de revisão, delegação, continuidade, adoção em projeto existente, passagem de tarefa, revisão de segurança e conferência do ambiente foram adaptados do Vibe Coding Toolkit, Copyright (c) 2026 Matheus Gomes. A [licença MIT](licenses/VIBE-CODING-TOOLKIT-MIT.txt) foi preservada. Consulte o [mapa de origens](docs/ORIGENS.md) para as referências exatas. As adaptações não incluem código executável nem instalação de ferramentas.

## Licença

MIT, Copyright (c) 2026 Singular TEC. Veja [`LICENSE`](LICENSE). Os trechos adaptados de terceiros mantêm as licenças em [`licenses/`](licenses/).

Colocar o kit no GitHub não ativa automaticamente a metodologia em outras aplicações, máquinas ou sessões.
