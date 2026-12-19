# Aparelhos deduplicados — mesa e comunidade

Um aparelho = uma linha (`device_id` estável). Evidência nova soma na mesma linha, sem duplicar. Relatado ≠ reproduzido ≠ diagnosticado ≠ validado ≠ confirmado. GPU desconhecida fica `—`, nunca chutada.

## Mesa de testes

| device_id | Aparelho | GPU | Tela | Evidência acumulada | Células |
| --- | --- | --- | --- | --- | --- |
| mesa-c85 | realme C85 (RMX5566) | Adreno 610 | 1570×720 | GK2 RC97–RC101 render proporcional; CRACK RC22 instalou; editor | P0-03, CRACK-01 |
| mesa-edge-blackfox | motorola edge (Edge do Blackfox) | Adreno 620 | 1080×2340@90 | Android 16, RAM ~6 GB, conectado 19/12/2026; prova DGR pendente. Não confundir com Edge 60 Fusion Mali-G615 da comunidade | DRU-09 |
| mesa-smx133 | Samsung SM-X133 (tablet) | Mali-G57 MC2 | 1340×800@90 | GK2 Balanced+GLES3 confortável, Ultra limite, swap alto; Drunken RC1 parcial com divergências, **não aprovada** | P0-01/02, DRU-01/02/06 |

## Comunidade

| device_id | Aparelho / relator | GPU | Evidência acumulada | Estado | Células |
| --- | --- | --- | --- | --- | --- |
| com-clark | Redmi Note 13 Pro Plus (Clark) | Mali-G610 | GK2 RC101 Ultra/Vulkan ~19 FPS, gargalo GPU, pior à noite, regressão RC99→RC101 | Bug 65; correção no fonte, aguardando APK + confirmação | P0-05/06, GK2-01 |
| com-anananimov | Huawei MatePad SE (@Anananimov) | Adreno 610 | Android 12, 4 GB; bandeira resolvida RC101; crashes low memory + freezes novos | Bug 66 relatado+diagnóstico | GK2-02, GK2-05 |
| com-stormbanee | OnePlus 15R (StormBanee) | — | Android 17, Ultra, OpenGL, GK2 RC101; comida/fornalha desaparecia | Correção no fonte, aguardando confirmação | GK2-03 |
| com-iskandaryan | Poco X8 Pro (@iskandaryan_v) | — | Android 17; bandeira do tutorial apareceu RC101; pixel personagem relatado sem print | Confirmação bandeira | GK2-05 |
| com-sakir | Galaxy M34 5G (Şakir) | — | Android 16, OpenGL baixo; bandeira resolvida e jogo acelerou | Confirmação, versão a fechar | GK2-05 |
| com-ahmed | Redmi 9 (AhmedTVY345) | Mali-G52 | Android 12, OpenGL Low, GK1 0.3.39 congela no taverneiro | Bug 63; hipótese memória, sem causa provada | P0-07, GK1-01 |
| com-nokia32 | Nokia 3.2 | Adreno 504 | GK2 RC85, 3 GB RAM | Abaixo do mínimo confortável | P1-03/05 |
| com-honor710 | HONOR BRP-NX1 | Adreno 710 | GK2 diagnósticos Balanced/GLES3 | Medido | P0-09 |
| com-xiaomi-g68 | Xiaomi 22101316UG | Mali-G68 MC4 | GK2 RC93 Quality/GLES3, gargalo GPU | Medido | P0-08 |
| com-xiaomi-825 | Xiaomi 25053PC47I | Adreno 825 | GK2 Ultra/Vulkan vários diagnósticos | Medido, teto Adreno | P0-10 |
| com-moto-g615 | Motorola Edge 60 Fusion | Mali-G615 MC2 | GK2 Quality/Ultra Vulkan, sessões longas, swap alto | Medido | P1-01 |
| com-samsung-650 | Samsung SM-G780G | Adreno 650 | GK2 Balanced/GLES3, gargalo GPU | Medido | P1-03 |
| com-samsung-730 | Samsung SM-X906B (tablet) | Adreno 730 | GK2 Light/GLES3, tela 2960×1848 | Medido | P0-09, P1-04 |
| com-a34 | Galaxy A34 | Mali-G68 (classe) | GK1 aquecimento + queda FPS, diagnóstico | Relatado | P0-08 |
| com-realme8i | realme 8i | Mali-G57 | GK1 vários bugs relatados | Relatado | P0-01 |
| com-honorx9c | HONOR X9c | — | GK2 congelamento 1º Astrólogo RC85, vídeo/diagnóstico | Histórico | — |

## Famílias sem prova

PowerVR (GE8320/BXM) e Xclipse: nenhuma célula. Mali-G720/Immortalis, Adreno 740+, Mali-G77/G78: lacunas P1. Rota mais barata em [`MATRIZ-BASE-BLACKFOX.md`](MATRIZ-BASE-BLACKFOX.md#lacunas-priorizadas-mais-barato-primeiro).
