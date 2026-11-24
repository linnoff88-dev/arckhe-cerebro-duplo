# cerebro-duplo â€” um cÃ©rebro, dois agentes

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

Playbook + ferramental para usar **o mesmo segundo cÃ©rebro** (a pasta de Markdown criada pelo kit [astra-2cerebro](https://github.com/linnoff88-dev/astra-2cerebro)) com o **Claude Code** (modelos Claude) e com o **Codex CLI** (modelos da OpenAI), escolhendo o agente, o modelo e o esforÃ§o certos para cada tarefa, mantendo manuais e skills em paridade, e registrando uso por sessÃ£o.

Bash puro. Sem dependÃªncias. VersÃ£o 1.0.0.

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/

## O problema

VocÃª tem um segundo cÃ©rebro: contexto, decisÃµes, projetos, wiki, rotinas. Dois agentes conseguem lÃª-lo, mas cada um por uma porta diferente:

| | Claude Code | Codex CLI |
|---|---|---|
| Manual que o agente lÃª ao abrir | `CLAUDE.md` | `AGENTS.md` |
| Pasta de skills do projeto | `.claude/skills/<nome>/SKILL.md` | `.agents/skills/<nome>/SKILL.md` (+ `agents/openai.yaml`) |
| Como invocar uma skill | `/nome` | `$nome` |

Sem cuidado, isso vira **dois cÃ©rebros**: uma rota editada sÃ³ no `AGENTS.md`, uma skill corrigida sÃ³ em `.claude/skills`, e cada agente passa a viver em uma realidade. E, sem um critÃ©rio, vocÃª acaba gastando o modelo mais caro em "acha aquele e-mail" e o mais barato em auditoria.

O cerebro-duplo resolve as trÃªs coisas:

1. **Paridade** â€” `duplo.sh verificar` mede; `duplo.sh sync` conserta; a skill `duplo-verificar` relata e propÃµe.
2. **Roteamento** â€” a skill `qual-agente` decide agente + modelo + esforÃ§o e devolve o comando. Perfis de execuÃ§Ã£o (`perfis/*.env`) guardam modelo e esforÃ§o por tipo de tarefa.
3. **Uso e cota** â€” `duplo.sh uso registrar` anota cada sessÃ£o; `uso resumo` mostra onde a cota estÃ¡ indo. Nada de preÃ§o inventado: o registro Ã© em minutos e sessÃµes, o custo em dinheiro vem da tabela do provedor.

## Como funciona

```
meu-cerebro/
â”œâ”€â”€ AGENTS.md  â•â• idÃªnticos â•â•  CLAUDE.md          â† duplo.sh verificar / sync
â”œâ”€â”€ .claude/skills/  â•â• idÃªnticas â•â•  .agents/skills/
â”‚     â”œâ”€â”€ qual-agente/        â† decide agente, modelo, esforÃ§o
â”‚     â”œâ”€â”€ duplo-verificar/    â† relatÃ³rio de paridade
â”‚     â””â”€â”€ (as 8 skills do astra-2cerebro)
â”œâ”€â”€ scripts/duplo.sh          â† CLI
â”œâ”€â”€ scripts/perfis/*.env      â† modelo + esforÃ§o por perfil (padrao, rotina, raciocinio, codigo)
â””â”€â”€ registro-uso.md           â† uma linha por sessÃ£o
```

O canÃ´nico Ã© `AGENTS.md` (qualquer agente que siga o padrÃ£o AGENTS.md o lÃª) e `.claude/skills` (Ã© de onde o kit astra-2cerebro sincroniza). O espelho Ã© regenerado, nunca editado Ã  mÃ£o.

## Comandos

Todos aceitam `--dir <cerebro>` (padrÃ£o: pasta atual).

| Comando | O que faz | Sai com 1 se... |
|---|---|---|
| `duplo.sh verificar` | `AGENTS.md` = `CLAUDE.md`? Cada skill espelhada e idÃªntica? Cada skill tem `SKILL.md` e `agents/openai.yaml`? Rotas do manual existem? | houver PROBLEMA (rota quebrada Ã© sÃ³ AVISO) |
| `duplo.sh sync [--fonte agents\|claude]` | Regrava o manual do outro lado a partir da fonte (padrÃ£o `agents`); copia `.claude/skills` â†’ `.agents/skills`. Nunca apaga skill que sÃ³ existe no espelho; avisa. | erro de execuÃ§Ã£o |
| `duplo.sh claude [perfil] [--so-mostrar]` | Abre o Claude Code no cÃ©rebro com `--model` e `--effort` do perfil. Imprime o comando antes. | perfil inexistente |
| `duplo.sh codex [perfil] [--so-mostrar]` | Abre o Codex no cÃ©rebro com `-C`, `-m` e `-c model_reasoning_effort` do perfil. Imprime o comando antes. | perfil inexistente |
| `duplo.sh uso registrar <agente> <perfil> <minutos> "<tarefa>"` | Acrescenta uma linha em `<cerebro>/registro-uso.md` (cria do template). | agente â‰  claude/codex, minutos nÃ£o numÃ©ricos |
| `duplo.sh uso resumo` | SessÃµes e minutos por agente e por agente+perfil. | nÃ£o hÃ¡ registro |
| `duplo.sh perfis` | Lista os perfis e seus modelos. | |
| `duplo.sh ajuda` | Ajuda. | |

Comandos gerados (saÃ­da real de `--so-mostrar` nesta mÃ¡quina, Claude Code 2.1.263 e Codex 0.153.3):

```
$ duplo.sh --dir test/fixture claude raciocinio --so-mostrar
perfil: raciocinio (perfis/raciocinio.env)
comando: cd /â€¦/test/fixture && claude --model claude-opus-5-5 --effort high --name duplo:raciocinio

$ duplo.sh --dir test/fixture codex rotina --so-mostrar
perfil: rotina (perfis/rotina.env)
comando: codex -C /â€¦/test/fixture -m gpt-6-astra -c model_reasoning_effort=\"low\"
```

## Perfis

| Perfil | Claude Code | Codex | Para quÃª |
|---|---|---|---|
| `raciocinio` | topo (`claude-opus-5-5`) / `high` | `gpt-6-astra` / `high` | `/auditar`, `/evoluir`, arquitetura, wiki grande |
| `padrao` | `sonnet` / `medium` | `gpt-6-astra` / `medium` | dia a dia |
| `rotina` | `sonnet` / `low` | `gpt-6-astra` / `low` | achar documento, resumir reuniÃ£o, e-mail |
| `codigo` | topo (`claude-opus-5-5`) / `high` + `--permission-mode acceptEdits` | `gpt-6-astra` / `high` + `-s workspace-write` | cÃ³digo longo, refatoraÃ§Ã£o |

Os nomes de modelo sÃ£o os do plano desta mÃ¡quina; edite `perfis/*.env` para o seu. Aliases do Claude Code (`fable`, `opus`, `sonnet`) e nÃ­veis de esforÃ§o (`low`â€¦`max`) foram lidos do `claude --help`; no Codex, o esforÃ§o vai pela chave de configuraÃ§Ã£o `model_reasoning_effort` (ver [docs/comparativo-runtimes.md](docs/comparativo-runtimes.md)).

## Roteamento (resumo)

A tabela completa, com justificativas, estÃ¡ em [docs/roteamento.md](docs/roteamento.md). O essencial:

| Tarefa | Agente | Perfil |
|---|---|---|
| Usa um MCP especÃ­fico (calendÃ¡rio, e-mail, navegador) | o que **tem o MCP** configurado | `padrao` |
| CÃ³digo longo, refatoraÃ§Ã£o | o agente onde o **repo jÃ¡ estÃ¡ aberto** | `codigo` |
| Auditoria, arquitetura, decisÃ£o difÃ­cil, wiki grande | qualquer um | `raciocinio` |
| Achar documento, resumir reuniÃ£o, redigir e-mail | qualquer um | `rotina` |
| Entrevista, conversa de descoberta | o que vocÃª prefere conversar | `padrao` |
| Rotina agendada, sem supervisÃ£o | o que jÃ¡ tem o agendamento | `rotina` |

Regras de cota: semana apertada â†’ cai um degrau (`raciocinio` â†’ `padrao` â†’ `rotina`) ou troca de agente; auditoria nunca cai degrau (adia); sempre registrar uso ao terminar.

## InstalaÃ§Ã£o em 1 minuto

```bash
git clone https://github.com/linnoff88-dev/cerebro-duplo.git
cd cerebro-duplo
bash instalar.sh ~/meu-cerebro      # a pasta criada pelo astra-2cerebro
```

Isso copia as duas skills para `.claude/skills` e `.agents/skills` do cÃ©rebro, o `duplo.sh` (com `perfis/` e `modelos/`) para `scripts/`, e roda `verificar`. Detalhes e "instruÃ§Ãµes para o agente" em [INSTALAR.md](INSTALAR.md).

## Um dia de uso

```bash
cd ~/meu-cerebro

# 08:30 â€” resumir a reuniÃ£o de ontem (fontes/reuniao-2026-09-06.md)
bash scripts/duplo.sh claude rotina           # abre o Claude Code com sonnet/low
#   > /wiki  (ingere sÃ³ a fonte nova)
bash scripts/duplo.sh uso registrar claude rotina 8 "resumo reuniÃ£o 06/09"

# 10:00 â€” refatorar o script de conexÃ£o do calendÃ¡rio; o repo jÃ¡ estÃ¡ aberto no Codex
bash scripts/duplo.sh codex codigo            # gpt-6-astra/high, sandbox workspace-write
bash scripts/duplo.sh uso registrar codex codigo 40 "refatorar scripts/calendario.sh"

# 15:00 â€” "qual agente eu uso para a auditoria?"  â†’ dentro de qualquer sessÃ£o: /qual-agente ou $qual-agente
#   resposta: raciocinio, no agente com mais cota sobrando (veja o resumo)
bash scripts/duplo.sh uso resumo
bash scripts/duplo.sh codex raciocinio        # $auditar
bash scripts/duplo.sh uso registrar codex raciocinio 25 "auditoria mensal"

# 18:00 â€” editei uma skill no Claude Code; o Codex precisa ver o mesmo
bash scripts/duplo.sh verificar               # acusa a diferenÃ§a
bash scripts/duplo.sh sync                    # espelha
```

## Testes

`bash test/testes.sh` roda o `duplo.sh` contra `test/fixture` (um cÃ©rebro pequeno do astra-2cerebro, sem `apps/`) e contra cÃ³pias temporÃ¡rias quebradas de propÃ³sito. Nunca toca na fixture.

Resultado real desta versÃ£o (Linux, bash 5.2):

```
== resultado: 38 passaram, 0 falharam
```

O que os testes cobrem:

- `verificar` passa na fixture Ã­ntegra (0 problemas; as 6 rotas que o `/iniciar` cria depois aparecem como AVISO).
- Manual divergente â†’ cÃ³digo 1 com o diff; `sync` conserta (nos dois sentidos, `--fonte agents` e `--fonte claude`) e `verificar` volta a passar.
- Skill alterada no espelho, `openai.yaml` removido, skill sem cÃ³pia â†’ cÃ³digo 1 com cada item nomeado; `sync` conserta e `verificar` volta a passar com "8 skills idÃªnticas".
- Skill sÃ³ no espelho â†’ PROBLEMA no `verificar`, AVISO no `sync`, e o `sync` nÃ£o apaga.
- `openai.yaml` faltando no canÃ´nico continua sendo problema depois do `sync` (o sync nÃ£o inventa arquivo).
- Rota quebrada no manual â†’ AVISO, cÃ³digo 0.
- `uso registrar` cria `registro-uso.md` do template, copia modelo/esforÃ§o do perfil, escapa `|` na tarefa, recusa agente desconhecido e minutos nÃ£o numÃ©ricos; `uso resumo` soma certo (2 sessÃµes/45 min, 1/10, total 3/55).
- `claude --so-mostrar` e `codex --so-mostrar` imprimem os comandos com as flags reais; perfil `codigo` acrescenta as flags extras; sem perfil usa `padrao`; perfil inexistente falha listando os disponÃ­veis.
- `ajuda`, `perfis`, `versao` (bate com `VERSION`), comando desconhecido e `--dir` invÃ¡lido.
- `instalar.sh` instala num cÃ©rebro copiado e o `duplo.sh` instalado funciona sozinho (10 skills idÃªnticas, acha os perfis ao lado dele).

## DocumentaÃ§Ã£o

- [INSTALAR.md](INSTALAR.md) â€” instalaÃ§Ã£o, atualizaÃ§Ã£o, instruÃ§Ãµes para o agente.
- [docs/comparativo-runtimes.md](docs/comparativo-runtimes.md) â€” Claude Code Ã— Codex: manual, skills, invocaÃ§Ã£o, MCP, memÃ³ria, agendamento, flags reais, limitaÃ§Ãµes.
- [docs/roteamento.md](docs/roteamento.md) â€” a tabela completa de roteamento com justificativas.
- [docs/paridade.md](docs/paridade.md) â€” por que os manuais precisam ser idÃªnticos, o que quebra, checklist.
- [docs/custo-e-cota.md](docs/custo-e-cota.md) â€” registro de uso, como ler, como decidir degraus.
- [docs/migracao.md](docs/migracao.md) â€” levar um cÃ©rebro de um agente para o outro, e para um terceiro que leia `AGENTS.md`.
- [docs/faq.md](docs/faq.md) â€” perguntas frequentes.
- [CHANGELOG.md](CHANGELOG.md).

## CrÃ©ditos e licenÃ§a

ConstruÃ­do sobre o kit [astra-2cerebro](https://github.com/linnoff88-dev/astra-2cerebro), que define a estrutura do cÃ©rebro, as 8 skills e a convenÃ§Ã£o `AGENTS.md` = `CLAUDE.md` / `.claude/skills` = `.agents/skills`. O `duplo.sh sync` faz o que o `scripts/sincronizar-skills.sh` do kit faz, mais o manual e a verificaÃ§Ã£o.

MIT â€” Copyright (c) 2026 linnoff88-dev. Veja [LICENSE](LICENSE).

---

Projeto adaptado da comunidade ARCKHÉ TDS - Marca Arckhe