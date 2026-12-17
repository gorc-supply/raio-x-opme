# PROGRESS — Raio-X OPME

Última atualização: 2026-11-18 06:00 (BRT) — **projeto concluído (Fases 0–10)**

Legenda: `[ ]` a fazer · `[~]` em andamento · `[x]` concluído · `[!] pendente` (ver PENDENCIAS.md)

## Fase 0 — Fundação
- [x] Ambiente verificado (uv 0.13.9, git 2.56, Python 3.12.16 via uv)
- [x] `uv init` (src layout), dependências da seção 3, grupo dev
- [x] Estrutura de pastas, `.gitignore`, LICENSE MIT, PROGRESS/PENDENCIAS/DECISOES, CLAUDE.md
- [x] CLI `raiox --help`
- [x] Aceite: uv sync, raiox --help, ruff, pytest (2 testes)

## Fase 1 — Reconhecimento das fontes
- [x] Compras.gov.br (preços, detalhe, CATMAT) — grafia com hífen; `tipo`+`codigo`
- [!] pendente Módulo de itens PNCP 14.133: existe, mas deu 504/timeout
- [x] ComexStat (general + auxiliares; 10 NCMs validados; só marca-passo em unidades)
- [x] BCB SGS (IPCA 433; câmbio 3698 verificado contra a série 1)
- [x] IBGE (UFs, GeoJSON 98 KB)
- [x] docs/FONTES.md, fixtures em data/fixtures/recon, divergências em DECISOES.md, `raiox recon`
- [x] http.py: retry, rate limit, cache, paginação, TLS certifi→truststore→ICP-Brasil (testado)

## Fase 2 — Catálogo curado
- [x] `raiox catalog build` (descoberta por NCM + termos em 4.754 PDMs; contagem por PDM em 24 meses)
- [x] config/itens_opme.yaml: 25 itens, 10 famílias (7 macro), nomes curtos curados; candidatos em data/reference/catalogo_candidatos.csv
- [x] Válvulas e stent convencional fora por volume (registrado em DECISOES.md)

## Fase 3 — Ingestão
- [x] Clientes raw + bronze (compras, comex, bcb, ibge) + complementares (ANVISA)
- [x] `raiox ingest all`: 25 itens / 4.131 registros; comex 41.283 + 22.109 linhas; IPCA/câmbio 142 meses
- [x] 2ª execução no mesmo dia: rede=0 (cache); retomada testada (10 páginas apagadas → 10 chamadas)

## Fase 4 — Transformação e qualidade
- [x] Silver validada (pandera): 4.054 preços válidos, 77 descartes (73 sem unidade), 103 outliers marcados
- [x] Testes: unidades, deflação, outliers, CPF, dedup, HTTP, pipeline offline (cobertura 93%)
- [x] `raiox quality` → data/gold/qualidade.parquet + docs/QUALIDADE.md
- [x] Fixtures (3,2 MB) e `--offline` de ponta a ponta

## Fase 5 — Análises
- [x] 5.1 preco_item_uf · 5.2 dispersao_item (bootstrap por compra) · 5.3 serie_item_mes · 5.4 fornecedores_item
- [x] 5.5 importacao_ncm_ano + importacao_origem + ponte (comparável só p/ marca-passo)
- [x] 5.6 ANVISA ligada; [!] pendente BPS (sem itens) e itens PNCP (timeout); SIGTAP não feito
- [x] 5.7 achados (82; trava de homogeneidade) + docs/ACHADOS.md + compras_detalhe + DICIONARIO_DADOS.md

## Fase 6 — Painel Streamlit
- [x] Home + 5 páginas (navegação própria com rótulos acentuados; filtros globais persistentes)
- [x] Mapa coroplético com GeoJSON local (anéis reorientados p/ plotly), boxplot, tabela + CSV
- [x] Tema `.streamlit/config.toml` + paleta única (viz/theme.py); números em pt-BR
- [x] AppTest: todas as páginas, todos os itens, persistência de filtros, nenhuma chamada de rede
- [x] Servidor real sobe sem erro/aviso; screenshots em docs/img (Playwright + Chrome local)

## Fase 7 — Kit de LinkedIn
- [x] `raiox charts`: 6 PNGs 1080×1350 (ranking UF, mesmo item 2 UFs, dependência, importação × público, evolução real, heterogeneidade) com selo de robustez
- [x] Carrossel PDF de 10 páginas (PdfPages)
- [x] 5 posts (≤ 1.300 caracteres, testados) + calendário; só achados fortes como afirmação

## Fase 8 — Testes, CI e atualização automática
- [x] Cobertura 93% em transform + analytics (CI exige ≥ 70%); 58 testes
- [x] ci.yml: uv sync --frozen, ruff check/format, requirements.txt sincronizado, pytest offline
- [x] refresh.yml: dia 6, 04:17 UTC + manual; preserva a gold se alguma fonte falhar; commit só se mudou
- [x] YAMLs validados (PyYAML + actionlint) e passos do CI executados localmente

## Fase 9 — Documentação e publicação
- [x] README na ordem pedida (badges, screenshots reais, 3 perguntas, 3 achados fortes, Mermaid, 4 comandos, fontes, limitações, roadmap, autor, resumo em inglês)
- [x] docs/METODOLOGIA.md completo (renderizado no painel)
- [x] Instruções de deploy no Streamlit Community Cloud + requirements.txt
- [x] Descrição curta e topics do GitHub (no README, bloco recolhível)
- [x] Links internos e externos conferidos (curl)

## Fase 10 — Auditoria final
- [x] Clone limpo: uv sync + raiox all (exit 0, ~4 min) → revelou paginação instável da API → corrigido (coleta por janelas) e re-auditado
- [x] 5 números do ACHADOS.md conferidos contra o raw com script independente + amostra de 3 compras (docs/ACHADOS.md)
- [x] Varredura com git grep: sem segredos, sem CPF completo (só valores sintéticos de teste), sem caminhos absolutos, sem e-mail pessoal
- [x] LGPD reforçada: CPF mascarado também na bronze versionada e nas fixtures
- [x] Gold idempotente byte a byte (floats estáveis)
- [x] Relatório final em PENDENCIAS.md

## Pós-entrega — rodada 2 (2026-11-18)
- [x] Parte B: percentuais nunca arredondam para "0%"/"100%" quando o valor não é esse (`fmt.pct`); títulos dos achados revisados; testes em `tests/test_fmt.py` e no pipeline offline
- [x] Parte A — SIGTAP: ingestão por FTP (13 competências, 2015–2026), parser de largura fixa por layout, silver com IPCA, mapa SIGTAP × CATMAT (24 pares, a validar), gold `ponte_sigtap_preco` e `sigtap_serie`, achados (só confiança alta), página do painel, gráfico 7 e post 6, fixtures e testes
- [x] Parte C — identidade visual: paleta única (claro e escuro) com contraste AA e categórica segura para daltonismo (testes), tema do Streamlit com `[theme.light]`/`[theme.dark]`, CSS global em `app/ui/style.py` (hero, cards de KPI e achados com selo, seções, rodapé), assets SVG originais (`app/assets/`, créditos), template Plotly "raiox" em todos os gráficos, mapa com legenda de amostra insuficiente, gráficos do LinkedIn regerados, screenshots 1440/390 px em `docs/img/`
- [x] Parte D — testes (143, sem avisos; cobertura 93,8%), ruff, docs e commits por parte
- [x] Auditoria LGPD do histórico Git (todas as versões, inclusive bronze, gold e fixtures): nenhum CPF sem máscara; `data/bronze/` saiu do versionamento (`git rm --cached`) e o `refresh.yml` não faz mais commit dela
- [x] Merge da atualização mensal do workflow (bronze fora do versionamento; gold e `linkedin/` locais) e gold regerada sem diferença
- [x] Mapa SIGTAP × CATMAT validado pelo Gabriel (planilha `docs/validacao_sigtap.xlsx`, todas as decisões MANTER): `validado_por_gabriel: true`, `nota_validacao` por par, 6 achados de razão preço ÷ tabela forte; post 6 conferido; teste novo da trava de validação

## Manutenção — 2026-12-14
- [x] Links do usuário antigo `gorcxpg-opme` trocados por `gorc-supply` (`config/settings.yaml`, `README.md`, `README.pt-BR.md`); decisão em `docs/DECISOES.md`
- [x] `PENDENCIAS.md`: pendências 1, 2 e 3 marcadas como resolvidas (repositório público, painel no ar, CI e refresh mensal verdes)
- [x] `uv run pytest`, `ruff check` e `ruff format --check` passando

## Agentes — 2026-12-17
- [x] `AGENTS.md` criado (Codex e outros agentes seguem o `CLAUDE.md`)
- [x] Regra de push ajustada por decisão do Gabriel: só a branch do agente, com PR; `main` e `--force` continuam proibidos (ver `docs/DECISOES.md`)
