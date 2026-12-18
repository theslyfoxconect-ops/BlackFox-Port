# Fontes — matrizes públicas de dispositivos (internet/GitHub)

Coletado em 18/12/2026 por ordem de Blackfox: juntar todas as matrizes disponíveis como base de trabalho, enriquecer o projeto e desenvolver matrizes próprias depois. Cada fonte abaixo é referência externa com atribuição; nenhum conteúdo de terceiros foi copiado além de fatos, faixas e links.

## 1. Matrizes de compatibilidade de ports no GitHub (comunidade testando)

| Fonte | O que é | O que ensina ao BlackFox Port |
| --- | --- | --- |
| [Genma Onimusha Android — Device Compatibility Matrix](https://github.com/EkoSaputro14/genma-recomp-android) | Port Android com matriz por família: MediaTek Mali/Immortalis, Samsung Exynos, Google Tensor, Qualcomm Adreno; modelo, SoC/GPU, Android, status, observação; chamada pública de testadores | Modelo direto: tabela por família + relator da comunidade = célula provada (ex.: Mali-G52 e Adreno 618 jogáveis a 60 FPS) |
| [Generals Zero Hour Android Port](https://github.com/MYSOREZ/GeneralsZH-Android-Port) | Port com dois renderizadores: OpenGL ES padrão em todo aparelho testado e Vulkan selecionável; Vulkan 1.3 em Adreno 7xx/8xx, fallback Vulkan 1.1 em Mali-G76/G57, inutilizável em alguns PowerVR/Xclipse | Nunca assumir Vulkan: manter GLES3 como caminho seguro e Vulkan como ganho provado por família; mensagem clara quando não há driver utilizável |
| [NFSMW Android](https://github.com/codepdbh/nfsmw-android) | Testado em Adreno 830 e Xclipse 530, relatos Mali G57/G615/G68/G720; driver sem descriptor indexing não usa Vulkan nativo, alternativa OpenGL ES | Registrar capacidade do driver (descriptor indexing etc.), não só nome da GPU; ZIP de diagnóstico do testador |
| [PotatoRecomp B2HWii-Android — Tested phones](https://github.com/PotatoRecomp/B2HWii-Android) | Tabela de aparelhos testados Adreno/Mali/PowerVR com FPS por versão, a partir de logs de testadores | FPS mediano por aparelho/versão como célula; PowerVR menos testado = lacuna explícita |
| [Rumble Racing Android — Tested phones](https://github.com/Lazaer-YZY/ds2-sotfs-recomp) e [DS2 Android — Phones and GPUs](https://github.com/Lazaer-YZY/ds2-sotfs-recomp) | Tabelas por GPU com FPS, resolução e observação; Adreno melhor, Mali mais lento, PowerVR/Xclipse pouco testados | Expectativa honesta por GPU e pedido de log onde falta prova |
| [Horizon Android — GPU guide](https://horizonrust.wiki/android-apk/) | Guia por família Adreno/Mali/Xclipse/PowerVR com build e ajuste recomendado por GPU | Ajuste por família documentado, não chute por modelo |

## 2. Matriz brasileira de aparelhos fracos (GitHub)

| Fonte | O que é | O que ensina |
| --- | --- | --- |
| [LOW-END-ANDROID-SUPPORT — Brazil device matrix](https://github.com/zombieliu/mir2/blob/HEAD/mir2-web3/docs/LOW-END-ANDROID-SUPPORT.md) | Separa piso de engenharia de piso público prometido; tabela brasileira com aparelho, RAM/armazenamento, SoC/GPU e preço: Galaxy A06/Moto G05 Mali-G52 como piso, Redmi Note 14 Mali-G57 como mínimo provisório | Não prometer mínimo público antes da matriz física passar; aparelho barato brasileiro como piso real de teste |

## 3. Matriz mínima de QA gráfico (empresa de teste)

| Fonte | Matriz mínima | Lições |
| --- | --- | --- |
| [TRUETECH — Graphics Performance Testing](https://truetech.dev/games-development/services/testing/graphics-performance-testing-on-various-devices.html) | Fraco: Snapdragon 460/Adreno 610, Mali-G52, 3 GB RAM. Médio: Snapdragon 700/Adreno 618-619, Mali-G76, 4–6 GB. Topo: Snapdragon 8 Gen 2, 8+ GB. Total 5–6 aparelhos cobrindo ~90% do público | Mali é tile-based: overdraw e shader de precisão alta derrubam; aparelho médio reduz clock 20–40% após 3–5 min de calor; emulador não reproduz throttling nem arquitetura Mali/PowerVR |

## 4. Fazenda de aparelhos: 176 combinações em hardware real

| Fonte | Resultado | Lições |
| --- | --- | --- |
| [Esenthel Android Vulkan — device matrix](https://www.esenthel.com/forum/showthread.php?tid=11836&pid=60847) | 176 combinações aparelho/sistema em hardware real; falhas e limites por GPU publicados, incluindo Mali-G52 sem descriptor indexing e Mali/PowerVR/Xclipse sem textura BC expandindo para RGBA na memória | Textura sem compressão suportada vira custo de memória/banda silencioso; publicar falha por GPU é parte da matriz, não vergonha |

## 5. Participação de GPU e risco por família

| Fonte | Fato | Uso |
| --- | --- | --- |
| [Soft9 — Mali, PowerVR, Adreno share](https://www.soft9.us/blog/mali-powervr-adreno-android-gpu-share) | Em 28.077 aparelhos catalogados: Mali 52,5%, PowerVR 20,2%, Adreno 19,0%, Xclipse 0,07% | Testar no mínimo um Mali, um PowerVR e um Adreno; bug que passa no Adreno falha no Mali/PowerVR |
| [GameNative — Will it run?](https://gamenative.app/will-it-run/) | 1.348 aparelhos; combinações jogáveis por família: Adreno 82%, Mali 65%, Xclipse 69%, PowerVR 68% | Mali é a família de maior risco e maior público: prioridade de prova e otimização |
| [Gamedev QA Verifier — device matrix](https://skillmd.com/skills/bindaksu/gamedev-qa-verifier) | Cobrir aparelhos até 70–80% das instalações no P0, preencher por família GPU/RAM/OS/tela; P0 8–12 aparelhos por lançamento, P1 20–30, P2 varredura em nuvem 100+ | Estrutura P0/P1/P2 adotada na matriz base BlackFox |

## 6. Fazendas de aparelhos na nuvem (alugar, não comprar)

Preços públicos conferidos em comparativos de dezembro/2026; conferir na página oficial antes de orçar. Nenhuma conta foi criada e nenhum serviço foi contratado.

| Serviço | Modelo | Preço público de referência | Uso no BlackFox Port |
| --- | --- | --- | --- |
| [Firebase Test Lab](https://firebase.google.com/docs/test-lab) | Aparelhos reais no data center do Google; matriz por modelo/Android/idioma/orientação; teste Game Loop para jogo | Cota gratuita diária; físico ~US$5/hora após cota. Atenção: encerramento anunciado para 30/09/2027 com migração para Developer Device Platform | Primeiro lugar para modelo específico que a comunidade não tem, usando cota gratuita |
| AWS Device Farm | Aparelhos reais, teste automatizado e acesso remoto manual | US$0,17/minuto, 1.000 minutos gratuitos uma vez, ou US$250/mês por slot | Alternativa por minuto para varredura pontual |
| BrowserStack App Live / Automate | Catálogo enorme, manual ou automatizado | Manual a partir de US$39/mês; automação a partir de ~US$175–199/mês por paralelo | Só se precisar de catálogo/manual amplo; caro para o estágio atual |
| Samsung Remote Test Lab | Aparelhos Samsung remotos | Gratuito para desenvolvedor Samsung | Útil para família Galaxy/Mali/Xclipse sem custo |
| Comparativos consultados | [Hangar](https://hangarmobile.com/en/best-android-real-device-testing-services), [Emerson Barros](https://emersonbarros.com.br/en/blog/phones-in-the-cloud/), [DeviceFarm](https://www.devicefarm.co/cloud-phone-for-app-testing) | Preços lidos nas páginas dos fornecedores em dez/2026 | Fonte dos valores acima; reconferir antes de pagar |

## 7. Aparelhos populares no Brasil (piso real)

| Aparelho | GPU | Papel na matriz |
| --- | --- | --- |
| Samsung Galaxy A06 | Mali-G52 MC2, tela 1600×720 | Piso Mali fraco brasileiro |
| Samsung Galaxy A06 5G | Mali-G57 MC2, tela 720×1600 90 Hz | Piso Mali atual com tela 90 Hz |
| Xiaomi Redmi Note 13 4G | Adreno 610, tela 1080×2400 | Piso Adreno brasileiro |
| Xiaomi Redmi Note 15 5G | Adreno 710 | Médio Adreno atual |

Fontes: comparativos Oficina da Net e Kimovil consultados em 18/12/2026.
