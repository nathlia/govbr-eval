# govbr-eval

Este repositório reúne os procedimentos da avaliação experimental do Trabalho de Conclusão de Curso
"Um Framework de Validação de Interfaces Baseado em Agentes de IA e Protocolo MCP", de Nathalia
Feltrin Fernandes (Curso de Sistemas para Internet, UFSM, 2026). O servidor MCP avaliado está em
[govbr-ds-validator](https://github.com/nathlia/govbr-ds-validator). As execuções, os julgamentos e as
tabelas de resultado estão em [govbr-resultados](https://github.com/nathlia/govbr-resultados). As
listas de defeitos conhecidos ficam aqui, longe das páginas auditadas e do servidor, para que nem o
agente nem uma ferramenta consigam ler as respostas esperadas.

## O que o TCC cita daqui

O Apêndice A do TCC cita este repositório no commit `262022195f50e7f81d559f5931a3b9fb837dd64c`.

| Material | Caminho |
|---|---|
| Página → lista de referência | [`telas.json`](telas.json), campo `reference` de cada página |
| Lista da página original: 13 itens, dos quais 9 entram na comparação principal (os outros 4 foram excluídos antes da coleta) | [`ground-truth-processos-1.1.0.json`](ground-truth-processos-1.1.0.json) |
| Lista do formulário: 8 itens, dos quais os 6 do *design system* entram na comparação principal | [`ground-truth-cadastro-pais.json`](ground-truth-cadastro-pais.json) |
| Lista da cópia: 25 itens, dos quais os 12 inseridos entram na comparação principal | [`ground-truth-processos-f3.json`](ground-truth-processos-f3.json) |
| Pastas das três avaliações | [`campanhas/nat78-tela-d-01`](campanhas/nat78-tela-d-01) · [`campanhas/nat78-tela-e-01`](campanhas/nat78-tela-e-01) · [`campanhas/nat78-tela-f3-01`](campanhas/nat78-tela-f3-01) |
| Plano de análise, fixado antes da coleta | `analise-preregistrada.json` em cada pasta: medida principal, comparações, versão da política do juiz, testes e comandos |
| Desenho da avaliação | `campaign.json`: página, três configurações, modelo, esforço, nove rodadas, versão 3.7.12 do servidor, limite de 30 minutos |
| Ordem de execução | `agenda.json`: as 27 execuções, com a ordem das configurações em quadrado latino gerada de uma semente |
| Linha de base | `linha-de-base.json`: aponta, com sha256, para a medição dos verificadores automáticos guardada no repositório de evidências |
| Marcos no histórico | tags `nat78-tela-d-01-agenda`, `nat78-tela-e-01-agenda`, `nat78-tela-f3-01-agenda` (commit que congelou a ordem de execução) e `nat78-tela-d-01-coleta`, `nat78-tela-e-01-coleta`, `nat78-tela-f3-01-coleta` (commit que registrou a linha de base, sozinho, antes da primeira execução) |

As tabelas finais de cada avaliação estão no repositório de evidências, em
`analises/<campanha>/recalculo-*/tabela.md`.

## Nomes usados aqui e no TCC

Os arquivos deste repositório usam os nomes de trabalho da pesquisa. A tabela traduz.

| No TCC | Neste repositório |
|---|---|
| página original | tela D, `processos` · lista `ground-truth-processos-1.1.0.json` · campanha `nat78-tela-d-01` · preparação em `tela-d/` |
| página construída (formulário) | tela E, `cadastro-pais` · lista `ground-truth-cadastro-pais.json` · campanha `nat78-tela-e-01` · preparação em `tela-e2/` |
| cópia com defeitos inseridos | tela F3, `processos-f3` · lista `ground-truth-processos-f3.json` · campanha `nat78-tela-f3-01` · preparação em `tela-f3/` |
| agente com acesso apenas ao navegador ("Navegador") | braço `sem` |
| agente com ferramentas de medição | braço `ferramentas` (servidor no perfil `knowledge-free`) |
| agente com o MCP completo | braço `com` (servidor no perfil `evaluation`) |
| configuração | braço |
| avaliação de uma página | campanha |
| rodada | trio, par (`pairId`), `p01` a `p09` |
| execução | slot, por exemplo `p03-com` |
| achado | cartão |
| lista de defeitos conhecidos | referência, gabarito, `ground-truth-*.json` |
| defeito da lista | spec (um item de `violations` no arquivo da lista) |
| servidor MCP | oráculo, validator |

## Como uma avaliação é feita

Cada página passou pelos mesmos passos, da cópia congelada à tabela final. Os scripts de
preparação, análise e recálculo não chamam modelo. O modelo entra só na execução do agente e no
julgamento.

| Passo | O que acontece | Onde | Documento |
|---|---|---|---|
| 1. Página congelada | Uma cópia estática da página é montada com a soma sha256 de cada arquivo. A cópia fica em repositório privado. | `scripts/export-telas.ts` | [exportacao-telas.md](docs/exportacao-telas.md) |
| 2. Lista de referência | A lista é fixada antes da coleta. `npm run conferir:referencia -- --tela <nome>` confere estados, contagens e predicados da lista contra a página congelada. | `tela-d/`, `tela-e2/`, `tela-f3/`, `scripts/check-reference.ts` | [semantic-scoring.md](docs/semantic-scoring.md) |
| 3. Plano e ordem | `analise-preregistrada.json` e `campaign.json` são commitados antes da coleta. `npm run campanha:agenda` gera a ordem de execução. | `scripts/agenda-campanha.ts` | [pipeline-isolado.md](docs/pipeline-isolado.md), seção da agenda |
| 4. Linha de base | Um disparo sem agente mede a página com o axe-core e com a varredura do servidor. `npm run campanha:linha-de-base` grava o registro, commitado antes da primeira execução. | `scripts/run-baselines-flow.ts`, `scripts/linha-de-base-campanha.ts` | [pipeline-isolado.md](docs/pipeline-isolado.md), [contratos-benchmark.md](docs/contratos-benchmark.md) |
| 5. Execuções isoladas | Cada disparo do workflow manual roda uma execução: uma página, uma configuração. O agente roda em contêineres novos. Ele alcança só o provedor do modelo e as ferramentas MCP da sua configuração. O navegador alcança só a página congelada e o coletor do relatório. O texto da tarefa é o mesmo nas três configurações. | [`execucao-isolada.yml`](.github/workflows/execucao-isolada.yml), `runner/run-once.ts`, `skills/avaliar-tela/` | [runner-isolado.md](docs/runner-isolado.md), [skill-avaliar-tela.md](docs/skill-avaliar-tela.md) |
| 6. Arquivamento | O pacote da execução, o índice e a linha de base vão para o repositório de evidências. O anexo completo vai para uma Release. Nada é sobrescrito. | `scripts/arquivar-execucao.ts` | [pipeline-isolado.md](docs/pipeline-isolado.md) |
| 7. Análise da rodada | `npm run coleta:trio` escolhe a primeira tentativa válida de cada execução, confere as somas sha256 e monta os achados e as capturas das cenas. | `scripts/coleta-trio.ts`, `scripts/analisar-execucao.ts` | [analise-execucao.md](docs/analise-execucao.md) |
| 8. Julgamento cego | Os achados das três configurações são misturados, sem a configuração. Juízes de IA em contexto novo respondem. Seguem consistência, confiabilidade, adjudicação, origem medida e conferência pela pesquisadora. | `scripts/reanalise-nat74/` (`e14-campanha.ts`, `npm run revisao:*`) | [analise-execucao.md](docs/analise-execucao.md), seção da revisão de campanha nova |
| 9. Recálculo | `npm run revisao:recalculo` aplica o plano pré-registrado. Grava `tabela.md` e `recalculo.json` com as diferenças por rodada, o teste exato de permutação e o intervalo *bootstrap*. | `scripts/reanalise-nat74/recalculo-campanha.ts`, `scripts/estatistica-pareada.ts` | [analise-execucao.md](docs/analise-execucao.md) |

O painel local (`npm run painel:resultados`) abre um clone do repositório de evidências para
acompanhar disparos e revisar cartões ([painel-resultados.md](docs/painel-resultados.md)). O índice dos
documentos de método está em [docs/README.md](docs/README.md).

## Estrutura do repositório

- `campanhas/` — uma pasta por campanha. As três do TCC são `nat78-tela-{d,e,f3}-01`. As `dev-*`
  são rodadas de ajuste do servidor em páginas de desenvolvimento, fora dos números do TCC. As
  `ensaio-*`, `portao-*`, `prova-*` e `piloto-01` são ensaios e controles fora da amostra. As `t7*`
  são campanhas anteriores, com duas configurações. `nat78-tela-f-01` e `nat78-tela-f2-01` guardam o
  desenho de duas versões anteriores da cópia, sem agenda.
- `telas.json` — as páginas declaradas: endereço de entrada, lista de referência, pastas de execução.
- `ground-truth-*.json` — as listas de referência. Além das três do TCC, há listas de páginas de
  desenvolvimento e de versões descartadas.
- `tela-*/` — a preparação de cada lista: inventário, sorteio ou escolha dos defeitos, auditoria,
  conferências e registro do congelamento. `tela-d/`, `tela-e2/` e `tela-f3/` são as do TCC.
  `tela-a/`, `tela-a2/` e `tela-b/` são páginas de desenvolvimento. `tela-c/` é uma candidata
  substituída pela página original. `tela-f/` e `tela-f2/` são as versões anteriores da cópia.
- `contracts/` — esquemas JSON da campanha, da execução, dos achados, do isolamento, da linha de base e
  dos manifestos, com exemplos em `contracts/examples/`.
- `runner/` — execução isolada de um agente: imagens fixadas (`images.lock.json`), contêineres, perfis
  de ferramentas do servidor, cliente Claude Code.
- `scripts/` — preparação, conferência, análise, julgamento e recálculo. `scripts/painel/` é o painel
  local.
- `.github/workflows/` — o workflow manual das execuções isoladas.
- `skills/` — `avaliar-tela/` é o texto da tarefa entregue ao agente. `evaluate-all/`,
  `evaluate-screen/` e `_shared/` pertencem ao primeiro instrumento.
- `docs/` — os documentos de método.
- `comparadores/` — comparadores sem modelo: Stylelint com configuração normativa e regressão visual
  sobre páginas de controle ([comparadores.md](docs/comparadores.md)).
- `controles/` — páginas de controle geradas de um catálogo de casos, com as expectativas e as
  medições feitas sem o servidor. As páginas são publicadas em repositório privado.
- `portao-nat86/` — matriz congelada de resultados esperados para os detectores do servidor, derivada
  das expectativas dos controles.
- `retrieval/` — consultas e julgamentos de relevância para medir a busca de regras do servidor, com
  linhas de base por versão.
- `instrument.json`, `types.ts`, `checker-aliases.json`, `kb-aliases.json`, `kb-aliases-v2.json` —
  contrato de coleta e pontuação, modelo de dados e correspondência de identificadores de regra.
- Primeiro instrumento (casos injetados, ala orgânica, tela de fluxo): `ground-truth.json`,
  `organic-ground-truth.json`, `ground-truth-fluxo.json`, `adjudications.json` e `dashboard/`. A
  bateria local que precedeu o workflow isolado e as saídas dela estão em `pipeline/`, `results/` e
  `reports/`. Descrição em [docs/suites-iniciais.md](docs/suites-iniciais.md).
- [`NOTA-HISTORICO-REESCRITO.md`](NOTA-HISTORICO-REESCRITO.md) e
  [`mapa-de-commits-2026-12-13.txt`](mapa-de-commits-2026-12-13.txt) — a reescrita do histórico e a
  tradução dos identificadores de commit antigos.

## Executar

O `package.json` pede Node 18 ou mais novo. Os testes abaixo foram conferidos com Node 25.2.1, num
clone sem nenhum outro repositório ao lado. `npm install` instala também o Chromium do Playwright.

```bash
npm install
npm run test:estatistica    # testes estatísticos pareados, com valores calculados à mão
npm run test:contracts      # esquemas de contracts/ e seus exemplos
npm run test:semantic       # pontuação dos cartões
npm run test:fila           # fila de revisão e renderização cega
npm run test:states         # medição de estados da página, com navegador sem interface
npm run test:contract       # contrato do achado
npm run test:coleta-trio    # escolha de tentativas e linha de base de uma rodada
npm run test:analisar       # análise de uma execução (uma parte pede o repositório privado das páginas)
npm run test:flow
npm run test:kb-aliases
npm run lint:protocol       # o texto da tarefa não pode carregar conhecimento do design system
npm run lint:skills
```

No Windows, clone com `git clone -c core.autocrlf=false <url>`. As somas sha256 registradas nas
campanhas valem para os bytes com quebra de linha LF.

Outros comandos dependem de material fora deste repositório. `test:manifest` e `test:identidade`
pedem uma cópia compilada do servidor em `../govbr-ds-validator`. Para `test:identidade`, a
compilação precisa ser a travada em `runner/images.lock.json`. `conferir:referencia` e as linhas de
base pedem a página congelada servida. O workflow pede credenciais do provedor e leitura do
repositório privado das páginas.

## Limites de reprodução

- **Execuções do agente.** Cada execução chamou o Claude Opus 5.5 pelo workflow. Refazer uma rodada
  exige credencial do provedor e tem custo. O julgamento também foi feito por modelos. Os
  julgamentos congelados estão no repositório de evidências.
- **Páginas.** A página original e a cópia são builds de uma aplicação de terceiros. Elas não são
  distribuídas. As pastas dessa aplicação foram retiradas de todo o histórico em 13/12/2026. A cópia
  congelada do formulário está no repositório de evidências. As páginas servidas às execuções vêm de
  um repositório privado.
- **Identificadores de commit.** A reescrita trocou todos os identificadores. Os que aparecem dentro
  dos arquivos de campanha, nos manifestos e nas mensagens de commit são os antigos.
  [`mapa-de-commits-2026-12-13.txt`](mapa-de-commits-2026-12-13.txt) dá o novo de cada um. Por isso
  `npm run campanha:agenda -- conferir --campanha <id>` recusa as agendas: o commit-semente citado
  não está no histórico atual. Pelo mesmo motivo `test:agenda` e `test:revisao-recalculo` falham
  num clone do histórico atual. Detalhes em [`NOTA-HISTORICO-REESCRITO.md`](NOTA-HISTORICO-REESCRITO.md).
