# Schema de diagnóstico — completude para fechar célula

Diagnóstico incompleto vira relato, não prova. Cada célula do CSV carrega `diagnostico_completude` (0–100) calculado pelos pesos abaixo.

## Campos e pesos

| Grupo | Campos obrigatórios | Peso |
| --- | --- | --- |
| Identidade | aparelho/modelo, SoC, GPU + driver, Android/API, RAM | 25 |
| Build | jogo, versão exata do port (RC/versão interna), preset, API gráfica efetiva | 20 |
| Tela/render | resolução física, Hz atuais/suportados, densidade/DPI, resolução interna RT, escala aplicada | 20 |
| Medição | FPS p50/p95, cpuMain/cpuRender/gpu ms, limite FPS solicitado × efetivo, duração da sessão | 20 |
| Saúde | PSS/swap, temperatura/throttling, exceções/log, motivo de saída (exit reason) quando houver crash | 15 |

**Regras:** completude ≥80 fecha célula como `diagnosticada`/`validada-aparelho`; afirmação comparada (regressão ou correção antes/depois) exige 100 nos dois lados, mesma cena/save/rota/preset/API. Campo ausente vale 0 no grupo; estimativa não substitui campo.

## Modelo mínimo (JSON)

```json
{
  "device_id": "com-exemplo",
  "aparelho": "", "soc": "", "gpu": "", "driver": "",
  "android_api": null, "ram_gb": null,
  "jogo": "", "versao_port": "", "preset": "", "api_grafica": "",
  "tela_px": "", "hz_atual": null, "hz_suportados": [],
  "densidade_dpi": null, "rt_interna_px": "", "escala_aplicada": null,
  "fps_p50": null, "fps_p95": null,
  "cpu_main_ms": null, "cpu_render_ms": null, "gpu_ms": null,
  "fps_solicitado": null, "fps_limite_efetivo": null,
  "sessao_min": null, "pss_mb": null, "swap_mb": null,
  "temperatura_c": null, "throttling": "", "excecoes": [], "exit_reason": "",
  "cena": "", "save": "", "rota": "", "entrada": "touch"
}
```

Nome de arquivo sugerido: `diag-<jogo>-<versao>-<device_id>-<AAAAMMDD-HHMM>.json`. Sem dado pessoal, sem save, sem segredo no diagnóstico público.
