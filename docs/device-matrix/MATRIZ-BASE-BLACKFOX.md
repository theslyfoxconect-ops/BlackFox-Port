# Matriz base BlackFox Port

Matriz própria, construída sobre as fontes públicas em [`FONTES-MATRIZES-PUBLICAS.md`](FONTES-MATRIZES-PUBLICAS.md) e sobre os aparelhos reais da comunidade. Vale para GK1, GK2, CRACK, Drunken Goddess Reflux, Travellers Rest, Dressmaker, editor de saves e ports futuros. Cada jogo/versão preenche as células; a estrutura é a mesma.

## Dimensões de cada célula

| Dimensão | Valores |
| --- | --- |
| Família de GPU | Mali Bifrost (G52/G57), Mali Valhall (G68/G77/G78), Mali 5ª geração (G610/G615/G720/Immortalis), Adreno fraco (504/610/618), Adreno médio (650/710/730), Adreno forte (740/825+), PowerVR (GE8320/BXM), Xclipse (530/540/920+) |
| API gráfica | Vulkan (preferida quando provada) × OpenGL ES 3 (caminho seguro) |
| RAM | 3 GB (piso), 4 GB, 6–8 GB, 12 GB+; registrar swap/PSS no diagnóstico |
| Tela | 720p, 1080p, 1220p+, tablet 1340×800, 4:3, 16:9, 20:9/21:9, retrato, dobrável; Hz reais do painel (60/90/120) |
| Preset | Light / Balanced / Quality / Ultra (ou equivalente do jogo); Ultra é vitrine jogável, não promessa para fraco |
| Cena | Menu, gameplay leve, gameplay pesado (batalha/cidade/mapa), vídeo, pós-processamento, save/continuar |
| Entrada | Touch contextual, controle Xbox, PlayStation, genérico Android |
| Medição | FPS p50/p95, cpuMain/cpuRender/gpu ms, resolução interna RT, PSS/swap, temperatura/throttling, exceções, erro visual, versão exata do port |

## Faixas P0 / P1 / P2

### P0 — toda versão que vai para a comunidade (8–12 células)

| # | Célula | Por que |
| --- | --- | --- |
| P0-1 | Mali-G57 tablet, GLES3, Balanced, 1340×800 | Mesa de teste real; tablet e Mali fraco juntos |
| P0-2 | Mali-G57 tablet, Vulkan, Light | Separar API no mesmo aparelho |
| P0-3 | Adreno 610, Vulkan, Balanced/Ultra, 720p | Mesa de teste real; piso Adreno brasileiro |
| P0-4 | Adreno 610, GLES3, Balanced | Caminho seguro no mesmo aparelho |
| P0-5 | Mali-G610, Vulkan, Ultra, 1220p, cena pesada noturna | Bug 65: regressão provada nessa célula |
| P0-6 | Mali-G610, GLES3, Ultra, mesma cena | Isolar Vulkan × custo gráfico |
| P0-7 | Mali-G52, GLES3, Light/Balanced, 720p | Piso Mali brasileiro (Galaxy A06) |
| P0-8 | Mali-G68, GLES3/Vulkan, Quality | Valhall médio da comunidade |
| P0-9 | Adreno 710/730, Vulkan, Quality/Ultra | Médio Adreno comum |
| P0-10 | Adreno 825+, Vulkan, Ultra, tela alta | Teto: fidelidade máxima sem pixel invisível |
| P0-11 | PowerVR GE8320/BXM, GLES3, Light/Balanced | Família sem prova ainda; 20% dos aparelhos catalogados |
| P0-12 | Xclipse, Vulkan/GLES3, Balanced | Família Samsung sem prova ainda |

### P1 — antes de lançamento maior (20–30 células)

- Mali-G615/G720 Vulkan Ultra; Mali-G77/G78; Adreno 504/618/650; tablet Adreno tela grande; aparelho 3 GB RAM; tela 90/120 Hz com cap pelos Hz; 4:3 e 21:9; controle físico dos três tipos; sessão longa 35+ min com throttling; tela desligada e retorno; save avançado e save do relator.

### P2 — varredura

- Fazenda na nuvem (Firebase Test Lab cota gratuita primeiro, Samsung Remote Test Lab, AWS Device Farm por minuto) para crash na abertura e renderização em 100+ modelos, só quando a comunidade não cobre o modelo do bug.

## Regras de prova

1. Mesma cena, mesmo save, mesma rota, mesmo preset/API ao comparar antes/depois.
2. Aquecer e medir sessão suficiente para throttling aparecer (médio reduz clock após 3–5 min).
3. Diagnóstico completo: aparelho, SoC/GPU/driver, Android/API, RAM, tela/Hz/densidade, resolução interna, preset, FPS solicitado e limite efetivo, memória/swap, temperatura, exceções.
4. Sem aparelho da família = família **não provada**, com fallback seguro declarado. Nunca apresentar especificação como prova.
5. Correção só é chamada corrigida após validação no Android e confirmação do relator quando houver.

## Uso por jogo

| Jogo | Células críticas | Observação |
| --- | --- | --- |
| GK2 | Batalha, cidade à noite, igreja, lago; Ultra Mali × Adreno; Vulkan × GLES3 | Bug 65 mora em Mali-G610/Vulkan/Ultra/noite; render proporcional e cap por Hz entram na mesma medição |
| GK1 | Névoa/chuva, taverna, tablet botões grandes | Bug 63: Redmi 9 Mali-G52, pressão de memória; piso Mali é crítico |
| CRACK | 4:3, painel de edição, LAN/teclado, controle | Proporção e entrada pesam mais que GPU |
| Drunken | Mapa 1,2M triângulos, 18 luzes, duelo UI, vídeo original, pós de embriaguez | Matriz 40 células especificada, prova em aparelho começando; vídeo nunca comprimido |
| Travellers Rest | Menu real, cena jogável, Mali × Adreno | Não repetir erro de lançar sem prova Mali |
| Dressmaker | Costura touch precisa, tablet Mali, shader URP | Precisão de toque + Mali |
| Editor de saves | Tamanhos de tela, fonte 1,3×, teclado, TalkBack, paisagem | Acessibilidade extrema: fechar/voltar sempre visível |
| Futuros (Punch Club 2 etc.) | P0 completo antes de anunciar | Pequeno entre grandes também passa pela matriz |

## Lacunas honestas (18/12/2026)

- PowerVR e Xclipse: nenhuma célula provada ainda.
- Mali-G52 com diagnóstico completo atual: parcial (Bug 63 aguardando retorno do relator).
- Cap de FPS pelos Hz e trava da fornalha GK2: corrigidos no fonte, sem APK de teste/validação.
- Drunken: 0/40 células provadas em aparelho.
- Diagnóstico GK2 ainda sem densidade/DPI/RT/Hz completos em todos os campos.
