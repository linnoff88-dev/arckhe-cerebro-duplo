# Changelog

Formato: semver `vX.XX.YY`. Mais recente no topo.

## 1.1.0 â€” 2026-09-23

- Perfis `raciocinio` e `codigo` usam `${ARCKHÉ_CLAUDE_TOPO:-opus}` no lugar de `fable`. Nesta mÃ¡quina,
  `duplo.sh` lÃª o modelo do arquivo central `~/.config/ARCKHÉ/modelos.env` (hoje `claude-opus-5-5`);
  sem o arquivo, cai no alias `opus`.

## 1.0.0 â€” 2026-09-07

Primeira versÃ£o.

- `duplo.sh` com `verificar`, `sync` (`--fonte agents|claude`), `claude`/`codex [perfil] [--so-mostrar]`, `uso registrar`, `uso resumo`, `perfis`, `versao`, `ajuda`.
- Perfis `padrao`, `rotina`, `raciocinio`, `codigo` (modelo + esforÃ§o por agente).
- Skills `qual-agente` (roteamento) e `duplo-verificar` (relatÃ³rio de paridade), com `agents/openai.yaml` para o Codex.
- `instalar.sh` que copia skills, script, perfis e template para dentro do cÃ©rebro.
- Template `modelos/registro-uso.md`.
- Testes em `test/testes.sh` contra `test/fixture` (38 asserÃ§Ãµes).
- DocumentaÃ§Ã£o: README, INSTALAR, comparativo de runtimes, roteamento, paridade, custo e cota, migraÃ§Ã£o, FAQ.
