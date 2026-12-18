# Gate de lançamento por célula

Nenhuma versão vai para a comunidade com célula P0 do seu jogo em silêncio: ou está provada, ou a lacuna é declarada no relatório interno e, quando afeta o jogador, no changelog como pendente/conhecido.

## Checklist (por jogo/versão)

- [ ] Pacote P0 do jogo revisado no CSV: cada célula em `validada-aparelho`/`confirmada-relator` **ou** lacuna declarada com próxima ação e responsável.
- [ ] Base P0-01…P0-12: famílias sem prova (hoje PowerVR/Xclipse) declaradas como não provadas, com fallback seguro (GLES3/preset conservador) — nunca como suportadas.
- [ ] Regressões abertas do jogo (ex.: GK2-01 Bug 65, GK2-02 Bug 66) com APK de teste validado e confirmação do relator antes de chamar corrigido.
- [ ] Correções `corrigida-fonte` listadas separadas das validadas; changelog pede teste/confirmação da comunidade nos itens tecnicamente corrigidos.
- [ ] Diagnósticos das células fechadas com completude ≥80 (comparações = 100 × 100), conforme [`DIAGNOSTICO-SCHEMA.md`](DIAGNOSTICO-SCHEMA.md).
- [ ] Proporções provadas: celular, tablet, 4:3/21:9 quando aplicável; fechar/voltar sempre visível; sem stretch/corte.
- [ ] Entrada provada: touch contextual sem indicativo de teclado/mão; controle físico quando anunciado.
- [ ] Save: avançado e do relator preservados na atualização; continuar após reabrir.
- [ ] Versão dentro do jogo = versão anunciada; assinatura e hash conferidos (registro interno, fora desta pasta pública).
- [ ] CSV e painel do README atualizados na mesma rodada; aparelhos novos deduplicados.

## Declaração de lacuna (modelo)

`Célula <ID> (<família/API/cena>) não provada nesta versão. Fallback: <GLES3/preset/aviso>. Próxima ação: <relator/fazenda/mesa>. Responsável: <quem>.`
