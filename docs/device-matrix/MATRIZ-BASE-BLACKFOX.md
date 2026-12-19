# Matriz base BlackFox Port (otimizada v1.1)

Estrutura única para GK1, GK2, CRACK, Drunken, Travellers Rest, Dressmaker, editor e futuros. Células canônicas em [`matriz-celulas.csv`](matriz-celulas.csv); este documento não duplica a planilha, explica como usá-la.

## Dimensões de cada célula

| Dimensão | Valores |
| --- | --- |
| Família de GPU | Mali Bifrost (G52/G57), Mali Valhall (G68/G77/G78), Mali 5ª geração (G610/G615/G720/Immortalis), Adreno fraco (504/610/618), Adreno médio (650/710/730), Adreno forte (740/825+), PowerVR (GE8320/BXM), Xclipse (530/540/920+) |
| API gráfica | Vulkan (ganho provado por família) × OpenGL ES 3 (caminho seguro) |
| RAM | 3 GB piso, 4 GB, 6–8 GB, 12 GB+; registrar PSS/swap |
| Tela | 720p, 1080p, 1220p+, tablet 1340×800, 4:3, 16:9, 20:9/21:9, retrato, dobrável; Hz reais 60/90/120 |
| Preset | Light / Balanced / Quality / Ultra ou equivalente; Ultra é vitrine jogável, não promessa para fraco |
| Cena | Abertura, menu, gameplay leve/pesado, vídeo, pós-processamento, save/continuar, tela desligada/retorno |
| Entrada | Touch contextual, Xbox, PlayStation, genérico Android, TalkBack (editor) |
| Medição | FPS p50/p95, cpuMain/cpuRender/gpu ms, resolução interna RT, PSS/swap, temperatura/throttling, exceções, erro visual, versão exata |

## IDs e estados (vocabulário controlado)

- IDs estáveis: `P0-##` base, `GK2-##`, `GK1-##`, `CRACK-##`, `DRU-##`, `TRV-##`, `DRE-##`, `EDI-##`, `FUT-##`, `P1-##`, `P2-##`. ID nunca é reutilizado para outra célula.
- Estados, nesta ordem de prova: `especificada` → `relatada`/`regressao-relatada` → `diagnosticada` → `corrigida-fonte` → `validada-aparelho` → `confirmada-relator`. `sem-prova` marca família/célula sem nenhum aparelho.
- Célula fecha para lançamento em `validada-aparelho` (ou `confirmada-relator` quando há relator). `corrigida-fonte` nunca é anunciada como corrigida para todos.

## Prioridades

- **P0 (33 células):** base de 12 famílias/APIs + pacotes críticos por jogo. Toda versão para a comunidade passa pelo P0 do seu jogo e declara lacuna do restante (ver [`GATE-LANCAMENTO.md`](GATE-LANCAMENTO.md)).
- **P1 (26 células):** antes de lançamento maior — famílias vizinhas, telas extremas, controles físicos, sessão longa, tela desligada, save avançado/do relator, piso brasileiro atual.
- **P2 (4 células):** varredura em fazenda na nuvem, só quando a comunidade não cobre o modelo/família do bug.

## Pacotes por jogo (detalhe no CSV)

| Jogo | Células | Foco |
| --- | --- | --- |
| GK2 | GK2-01…06 | Bug 65 Mali-G610 noite, Bug 66 memória 4 GB, fornalha 46 receitas, cap por Hz, bandeira tutorial, igreja/lago |
| GK1 | GK1-01…04 | Bug 63 Mali-G52/taverna, botões tablet 72dp, névoa/tab/textos, compartilhar save |
| CRACK | CRACK-01…04 | Gameplay C85, painel 4:3, LAN/teclado, controle físico |
| Drunken | DRU-01…09 | Splash/menu, duelo, exploração, Adreno, vídeo original, config/pause originais, save, controle e Edge Adreno 620 1080×2340@90 (DRU-09, prova pendente). Tablet RC1 parcial e **não aprovada** |
| Travellers / Dressmaker | TRV-01…02, DRE-01…02 | Nenhum anúncio sem célula Mali jogável |
| Editor | EDI-01…03 | Acessibilidade extrema, fluxo importar→editar→jogar→continuar, Bug 57 |
| Futuros | FUT-01 | Punch Club 2 e próximos: P0 completo antes de anunciar |

## Lacunas priorizadas (mais barato primeiro)

1. **Comunidade já presente:** teste isolado GLES3 do Clark (P0-06), diagnóstico pós-crash do Anananimov (GK2-02), confirmação da fornalha pelo StormBanee (GK2-03), confirmações restantes da bandeira (GK2-05). Custo zero, fecha regressão real.
2. **Mesa:** mesma rota GLES3 no C85 (P0-04), tela desligada/retorno (P1-13), cap por Hz (GK2-04/P1-06), reteste Drunken tela a tela no tablet (DRU-01/02/06).
3. **Relator novo dirigido:** PowerVR (P0-11), Galaxy A06 Mali-G52 (P1-15), A06 5G 90 Hz (P1-16) — pedir diagnóstico no formato do schema.
4. **Fazenda gratuita primeiro:** Xclipse via Samsung Remote Test Lab (P0-12), PowerVR/Firebase cota gratuita (P2-01). Nenhuma conta criada/contratada até aqui.
5. **Só então pago:** varredura ampla P2 quando um bug morar num modelo sem comunidade.

## Regras de prova

Mesma cena/save/rota/preset/API na comparação; sessão longa o bastante para throttling (médio reduz clock após 3–5 min); diagnóstico conforme [`DIAGNOSTICO-SCHEMA.md`](DIAGNOSTICO-SCHEMA.md) com completude ≥80 para fechar célula e 100 para afirmar regressão/correção comparada.
