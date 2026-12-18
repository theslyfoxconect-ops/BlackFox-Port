# BlackFox Port — Matriz de Dispositivos

Base pública para testar **todos os projetos e atualizações** — GK1, GK2, CRACK, Drunken Goddess Reflux, Travellers Rest, Dressmaker, editor de saves e ports futuros — em aparelhos reais, por família de GPU, API gráfica, RAM, tela, preset, cena e entrada.

Somente matrizes e documentação, com fontes e atribuição. Sem arquivos de jogo, APKs, assets, saves ou segredos. Downloads oficiais somente no canal do Telegram.

## Fonte única da verdade

[`matriz-celulas.csv`](matriz-celulas.csv) é a fonte canônica das células. Os documentos Markdown explicam e resumem; em divergência de contagem/estado, vale o CSV. Não duplicar célula em texto solto: criar linha no CSV com ID estável e referenciar o ID.

**Painel (18/12/2026, otimização v1.1):** 62 células — P0 32, P1 26, P2 4. Estados: especificada 22, sem-prova 13, diagnosticada 8, relatada 7, corrigida-fonte 6, validada-aparelho 3, regressão-relatada 2, confirmada-relator 1. Especificação não é prova.

## Arquivos

- [`MATRIZ-BASE-BLACKFOX.md`](MATRIZ-BASE-BLACKFOX.md) — dimensões, IDs, estados, P0/P1/P2, pacotes por jogo e lacunas priorizadas.
- [`APARELHOS-COMUNIDADE.md`](APARELHOS-COMUNIDADE.md) — aparelhos deduplicados da mesa e da comunidade, com evidência honesta.
- [`DIAGNOSTICO-SCHEMA.md`](DIAGNOSTICO-SCHEMA.md) — campos mínimos do diagnóstico e nota de completude para fechar célula.
- [`GATE-LANCAMENTO.md`](GATE-LANCAMENTO.md) — checklist de lançamento por célula e declaração de lacuna.
- [`FONTES-MATRIZES-PUBLICAS.md`](FONTES-MATRIZES-PUBLICAS.md) — matrizes públicas coletadas, com links e lições.
- [`matriz-celulas.csv`](matriz-celulas.csv) — células canônicas.

## Regras que não mudam

1. Célula só fecha com medição em aparelho real, mesma cena/save/rota/preset/API; antes/depois em otimização.
2. Relatado ≠ reproduzido ≠ diagnosticado ≠ corrigida-fonte ≠ validada-aparelho ≠ confirmada-relator.
3. Família sem aparelho = **não provada**, com fallback seguro declarado. Nunca apresentar especificação como prova.
4. Otimização não muda mecânica, economia, progressão, conteúdo ou velocidade em silêncio. Render proporcional à tela real; FPS limitado aos Hz reais; vídeo sempre no arquivo original, redução só na exibição.
5. Fazenda na nuvem só para modelo/família que a comunidade não cobre; preço conferido na página oficial antes de orçar.

## Manutenção

- Atualizar CSV a cada lançamento, diagnóstico novo relevante ou confirmação de relator; depois ajustar o painel acima pela contagem do CSV.
- Aparelho novo entra deduplicado em `APARELHOS-COMUNIDADE.md` com `device_id` estável; evidências novas somam na mesma linha.
- Changelog da matriz: v1.0 base coletada/publicada 18/12/2026; v1.1 otimização 18/12/2026 — CSV expandido P0/P1/P2 e por jogo, estados controlados, diagnóstico com completude, gate de lançamento, lacunas priorizadas e aparelhos deduplicados com evidências do dia (Bug 65/66, fornalha, tablet Drunken parcial).
