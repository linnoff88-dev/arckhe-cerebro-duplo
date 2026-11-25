# Changelog

Formato: semver `vX.XX.YY`. Mais recente no topo.

## 1.1.0 ê¢â¬â 2026-09-23

- Perfis `raciocinio` e `codigo` usam `${ARCKHê_CLAUDE_TOPO:-opus}` no lugar de `fable`. Nesta mêÂ¡quina,
  `duplo.sh` lêÂª o modelo do arquivo central `~/.config/ARCKHê/modelos.env` (hoje `claude-opus-5-5`);
  sem o arquivo, cai no alias `opus`.

## 1.0.0 ê¢â¬â 2026-09-07

Primeira versêÂ£o.

- `duplo.sh` com `verificar`, `sync` (`--fonte agents|claude`), `claude`/`codex [perfil] [--so-mostrar]`, `uso registrar`, `uso resumo`, `perfis`, `versao`, `ajuda`.
- Perfis `padrao`, `rotina`, `raciocinio`, `codigo` (modelo + esforêÂ§o por agente).
- Skills `qual-agente` (roteamento) e `duplo-verificar` (relatêÂ³rio de paridade), com `agents/openai.yaml` para o Codex.
- `instalar.sh` que copia skills, script, perfis e template para dentro do cêÂ©rebro.
- Template `modelos/registro-uso.md`.
- Testes em `test/testes.sh` contra `test/fixture` (38 asserêÂ§êÂµes).
- DocumentaêÂ§êÂ£o: README, INSTALAR, comparativo de runtimes, roteamento, paridade, custo e cota, migraêÂ§êÂ£o, FAQ.
