# BlackFox Port — Device Test Matrix / Matriz de Dispositivos

> Base de trabalho pública do BlackFox Port para testar **todos os projetos e atualizações** (GK1, GK2, CRACK, Drunken Goddess Reflux, Travellers Rest, Dressmaker, editor de saves e ports futuros) em aparelhos reais, por família de GPU, API gráfica, RAM, tela e preset.
>
> Esta pasta contém **somente matrizes e documentação**, com fontes e atribuição. Não contém arquivos de jogo, APKs, assets, saves nem segredos. Downloads oficiais continuam somente no canal do Telegram.

## Como usar

1. **Célula** = uma combinação provada ou a provar: família de GPU × API (Vulkan / OpenGL ES 3) × cena × preset × proporção de tela, com medição (FPS, tempo de quadro CPU/GPU, resolução interna, memória/swap, temperatura, erro visual).
2. Especificação pronta **não é prova**. Célula só fecha com medição em aparelho real, mesma cena/save/rota, antes/depois quando houver otimização.
3. Otimização nunca muda mecânica, economia, progressão, conteúdo ou velocidade em silêncio. Render proporcional à tela real; FPS limitado aos Hz reais do painel; vídeo sempre no arquivo original, redução só na exibição conforme a tela.
4. Relator da comunidade com diagnóstico = célula provada. Registre aparelho, GPU, Android/API, preset, API gráfica, tela, versão do port e resultado.
5. Fazenda de aparelhos na nuvem só quando um bug morar num modelo que ninguém da comunidade tem.

## Arquivos

- [`FONTES-MATRIZES-PUBLICAS.md`](FONTES-MATRIZES-PUBLICAS.md) — todas as matrizes públicas coletadas na internet/GitHub, com links e o que cada uma ensina.
- [`MATRIZ-BASE-BLACKFOX.md`](MATRIZ-BASE-BLACKFOX.md) — matriz base própria: famílias, faixas, células P0/P1/P2, lacunas e uso por jogo.
- [`APARELHOS-COMUNIDADE.md`](APARELHOS-COMUNIDADE.md) — aparelhos já provados pela comunidade e pela mesa de testes, com resultado honesto.
- [`matriz-celulas.csv`](matriz-celulas.csv) — células em formato de planilha para acompanhar prova por jogo/versão.

## Regras de manutenção

- Atualizar a cada lançamento e a cada diagnóstico novo relevante.
- Nunca marcar corrigido sem validação no Android e, havendo relator, confirmação dele.
- Preço e catálogo de fazenda mudam: conferir na página oficial antes de orçar.
- Matriz externa é referência com atribuição; a matriz BlackFox é própria e cresce com a comunidade.
