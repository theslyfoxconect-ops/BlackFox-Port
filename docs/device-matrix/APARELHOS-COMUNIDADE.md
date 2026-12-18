# Aparelhos já provados — mesa e comunidade

Registro honesto do que já foi medido ou relatado com diagnóstico. Relatado ≠ reproduzido ≠ diagnosticado ≠ validado. Atualizar a cada diagnóstico novo.

## Mesa de testes Blackfox

| Aparelho | GPU | Tela | Uso provado |
| --- | --- | --- | --- |
| realme C85 (RMX5566) | Adreno 610 | 1570×720 | GK2 RC97–RC101, CRACK RC22, editor; render proporcional medido |
| Samsung SM-X133 (tablet) | Mali-G57 MC2 | 1340×800 | GK2 Balanced+GLES3 confortável; Ultra só como limite; swap alto medido |

## Comunidade com diagnóstico ou confirmação

| Aparelho | GPU | Evidência | Estado |
| --- | --- | --- | --- |
| Redmi Note 13 Pro Plus (Clark) | Mali-G610 | GK2 RC101 Ultra/Vulkan ~19 FPS, gargalo GPU, pior à noite, regressão RC99→RC101 | Bug 65 relatado+diagnóstico; correção no fonte, aguardando teste isolado GLES3 e confirmação |
| Poco X8 Pro (@iskandaryan_v) | — | GK2 RC101 bandeira do tutorial apareceu, Android 17 | Confirmação de relator |
| Galaxy M34 5G (Şakir) | — | Bandeira sumiu o problema e jogo acelerou, Android 16, OpenGL baixo | Confirmação de relator, versão a fechar |
| Redmi 9 (AhmedTVY345) | Mali-G52 | GK1 0.3.39 congela ao falar com taverneiro, Android 12, OpenGL Low | Bug 63 confirmado na versão atual; hipótese pressão de memória, sem causa provada |
| Nokia 3.2 | Adreno 504 | GK2 RC85 diagnóstico, 3 GB RAM | Abaixo do mínimo confortável, registrado |
| HONOR BRP-NX1 | Adreno 710 | GK2 RC85 diagnósticos Balanced/GLES3 | Medido |
| Xiaomi 22101316UG | Mali-G68 MC4 | GK2 RC93 Quality/GLES3, gargalo GPU | Medido |
| Xiaomi 25053PC47I | Adreno 825 | GK2 Ultra/Vulkan vários diagnósticos | Medido, teto Adreno |
| Motorola Edge 60 Fusion | Mali-G615 MC2 | GK2 Quality/Ultra Vulkan, sessões longas, swap alto | Medido |
| Samsung SM-G780G | Adreno 650 | GK2 Balanced/GLES3, gargalo GPU | Medido |
| Samsung SM-X906B (tablet) | Adreno 730 | GK2 Light/GLES3 tela 2960×1848 | Medido |
| Huawei MatePad SE | — | GK2 sem bandeira primeira batalha RC94, saídas constantes | Relatado, aguardando RC101 |
| Galaxy A34 | Mali-G68 (classe) | GK1 aquecimento e queda de FPS, diagnóstico | Relatado |
| realme 8i | Mali-G57 | GK1 vários bugs relatados | Relatado |
| HONOR X9c | — | GK2 congelamento primeiro Astrólogo RC85 com vídeo/diagnóstico | Relatado histórico |

## Famílias sem prova ainda

- PowerVR (GE8320/BXM): nenhuma célula.
- Xclipse (Samsung Exynos): nenhuma célula.
- Mali-G52 com medição completa atual, Mali-G720/Immortalis, Adreno 740+: lacunas P1.
