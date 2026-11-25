# cerebro-duplo ê¢â¬â um cêÂ©rebro, dois agentes

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

Playbook + ferramental para usar **o mesmo segundo cêÂ©rebro** (a pasta de Markdown criada pelo kit [astra-2cerebro](https://github.com/linnoff88-dev/astra-2cerebro)) com o **Claude Code** (modelos Claude) e com o **Codex CLI** (modelos da OpenAI), escolhendo o agente, o modelo e o esforêÂ§o certos para cada tarefa, mantendo manuais e skills em paridade, e registrando uso por sessêÂ£o.

Bash puro. Sem dependêÂªncias. VersêÂ£o 1.0.0.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/

## O problema

VocêÂª tem um segundo cêÂ©rebro: contexto, decisêÂµes, projetos, wiki, rotinas. Dois agentes conseguem lêÂª-lo, mas cada um por uma porta diferente:

| | Claude Code | Codex CLI |
|---|---|---|
| Manual que o agente lêÂª ao abrir | `CLAUDE.md` | `AGENTS.md` |
| Pasta de skills do projeto | `.claude/skills/<nome>/SKILL.md` | `.agents/skills/<nome>/SKILL.md` (+ `agents/openai.yaml`) |
| Como invocar uma skill | `/nome` | `$nome` |

Sem cuidado, isso vira **dois cêÂ©rebros**: uma rota editada sêÂ³ no `AGENTS.md`, uma skill corrigida sêÂ³ em `.claude/skills`, e cada agente passa a viver em uma realidade. E, sem um critêÂ©rio, vocêÂª acaba gastando o modelo mais caro em "acha aquele e-mail" e o mais barato em auditoria.

O cerebro-duplo resolve as trêÂªs coisas:

1. **Paridade** ê¢â¬â `duplo.sh verificar` mede; `duplo.sh sync` conserta; a skill `duplo-verificar` relata e propêÂµe.
2. **Roteamento** ê¢â¬â a skill `qual-agente` decide agente + modelo + esforêÂ§o e devolve o comando. Perfis de execuêÂ§êÂ£o (`perfis/*.env`) guardam modelo e esforêÂ§o por tipo de tarefa.
3. **Uso e cota** ê¢â¬â `duplo.sh uso registrar` anota cada sessêÂ£o; `uso resumo` mostra onde a cota estêÂ¡ indo. Nada de preêÂ§o inventado: o registro êÂ© em minutos e sessêÂµes, o custo em dinheiro vem da tabela do provedor.

## Como funciona

```
meu-cerebro/
ê¢âÅê¢ââ¬ê¢ââ¬ AGENTS.md  ê¢â¢Âê¢â¢Â idêÂªnticos ê¢â¢Âê¢â¢Â  CLAUDE.md          ê¢â Â duplo.sh verificar / sync
ê¢âÅê¢ââ¬ê¢ââ¬ .claude/skills/  ê¢â¢Âê¢â¢Â idêÂªnticas ê¢â¢Âê¢â¢Â  .agents/skills/
ê¢ââ     ê¢âÅê¢ââ¬ê¢ââ¬ qual-agente/        ê¢â Â decide agente, modelo, esforêÂ§o
ê¢ââ     ê¢âÅê¢ââ¬ê¢ââ¬ duplo-verificar/    ê¢â Â relatêÂ³rio de paridade
ê¢ââ     ê¢ââê¢ââ¬ê¢ââ¬ (as 8 skills do astra-2cerebro)
ê¢âÅê¢ââ¬ê¢ââ¬ scripts/duplo.sh          ê¢â Â CLI
ê¢âÅê¢ââ¬ê¢ââ¬ scripts/perfis/*.env      ê¢â Â modelo + esforêÂ§o por perfil (padrao, rotina, raciocinio, codigo)
ê¢ââê¢ââ¬ê¢ââ¬ registro-uso.md           ê¢â Â uma linha por sessêÂ£o
```

O canêÂ´nico êÂ© `AGENTS.md` (qualquer agente que siga o padrêÂ£o AGENTS.md o lêÂª) e `.claude/skills` (êÂ© de onde o kit astra-2cerebro sincroniza). O espelho êÂ© regenerado, nunca editado êÂ  mêÂ£o.

## Comandos

Todos aceitam `--dir <cerebro>` (padrêÂ£o: pasta atual).

| Comando | O que faz | Sai com 1 se... |
|---|---|---|
| `duplo.sh verificar` | `AGENTS.md` = `CLAUDE.md`? Cada skill espelhada e idêÂªntica? Cada skill tem `SKILL.md` e `agents/openai.yaml`? Rotas do manual existem? | houver PROBLEMA (rota quebrada êÂ© sêÂ³ AVISO) |
| `duplo.sh sync [--fonte agents\|claude]` | Regrava o manual do outro lado a partir da fonte (padrêÂ£o `agents`); copia `.claude/skills` ê¢â â `.agents/skills`. Nunca apaga skill que sêÂ³ existe no espelho; avisa. | erro de execuêÂ§êÂ£o |
| `duplo.sh claude [perfil] [--so-mostrar]` | Abre o Claude Code no cêÂ©rebro com `--model` e `--effort` do perfil. Imprime o comando antes. | perfil inexistente |
| `duplo.sh codex [perfil] [--so-mostrar]` | Abre o Codex no cêÂ©rebro com `-C`, `-m` e `-c model_reasoning_effort` do perfil. Imprime o comando antes. | perfil inexistente |
| `duplo.sh uso registrar <agente> <perfil> <minutos> "<tarefa>"` | Acrescenta uma linha em `<cerebro>/registro-uso.md` (cria do template). | agente ê¢â°Â  claude/codex, minutos nêÂ£o numêÂ©ricos |
| `duplo.sh uso resumo` | SessêÂµes e minutos por agente e por agente+perfil. | nêÂ£o hêÂ¡ registro |
| `duplo.sh perfis` | Lista os perfis e seus modelos. | |
| `duplo.sh ajuda` | Ajuda. | |

Comandos gerados (saêÂ­da real de `--so-mostrar` nesta mêÂ¡quina, Claude Code 2.1.263 e Codex 0.153.3):

```
$ duplo.sh --dir test/fixture claude raciocinio --so-mostrar
perfil: raciocinio (perfis/raciocinio.env)
comando: cd /ê¢â¬Â¦/test/fixture && claude --model claude-opus-5-5 --effort high --name duplo:raciocinio

$ duplo.sh --dir test/fixture codex rotina --so-mostrar
perfil: rotina (perfis/rotina.env)
comando: codex -C /ê¢â¬Â¦/test/fixture -m gpt-6-astra -c model_reasoning_effort=\"low\"
```

## Perfis

| Perfil | Claude Code | Codex | Para quêÂª |
|---|---|---|---|
| `raciocinio` | topo (`claude-opus-5-5`) / `high` | `gpt-6-astra` / `high` | `/auditar`, `/evoluir`, arquitetura, wiki grande |
| `padrao` | `sonnet` / `medium` | `gpt-6-astra` / `medium` | dia a dia |
| `rotina` | `sonnet` / `low` | `gpt-6-astra` / `low` | achar documento, resumir reuniêÂ£o, e-mail |
| `codigo` | topo (`claude-opus-5-5`) / `high` + `--permission-mode acceptEdits` | `gpt-6-astra` / `high` + `-s workspace-write` | cêÂ³digo longo, refatoraêÂ§êÂ£o |

Os nomes de modelo sêÂ£o os do plano desta mêÂ¡quina; edite `perfis/*.env` para o seu. Aliases do Claude Code (`fable`, `opus`, `sonnet`) e nêÂ­veis de esforêÂ§o (`low`ê¢â¬Â¦`max`) foram lidos do `claude --help`; no Codex, o esforêÂ§o vai pela chave de configuraêÂ§êÂ£o `model_reasoning_effort` (ver [docs/comparativo-runtimes.md](docs/comparativo-runtimes.md)).

## Roteamento (resumo)

A tabela completa, com justificativas, estêÂ¡ em [docs/roteamento.md](docs/roteamento.md). O essencial:

| Tarefa | Agente | Perfil |
|---|---|---|
| Usa um MCP especêÂ­fico (calendêÂ¡rio, e-mail, navegador) | o que **tem o MCP** configurado | `padrao` |
| CêÂ³digo longo, refatoraêÂ§êÂ£o | o agente onde o **repo jêÂ¡ estêÂ¡ aberto** | `codigo` |
| Auditoria, arquitetura, decisêÂ£o difêÂ­cil, wiki grande | qualquer um | `raciocinio` |
| Achar documento, resumir reuniêÂ£o, redigir e-mail | qualquer um | `rotina` |
| Entrevista, conversa de descoberta | o que vocêÂª prefere conversar | `padrao` |
| Rotina agendada, sem supervisêÂ£o | o que jêÂ¡ tem o agendamento | `rotina` |

Regras de cota: semana apertada ê¢â â cai um degrau (`raciocinio` ê¢â â `padrao` ê¢â â `rotina`) ou troca de agente; auditoria nunca cai degrau (adia); sempre registrar uso ao terminar.

## InstalaêÂ§êÂ£o em 1 minuto

```bash
git clone https://github.com/linnoff88-dev/cerebro-duplo.git
cd cerebro-duplo
bash instalar.sh ~/meu-cerebro      # a pasta criada pelo astra-2cerebro
```

Isso copia as duas skills para `.claude/skills` e `.agents/skills` do cêÂ©rebro, o `duplo.sh` (com `perfis/` e `modelos/`) para `scripts/`, e roda `verificar`. Detalhes e "instruêÂ§êÂµes para o agente" em [INSTALAR.md](INSTALAR.md).

## Um dia de uso

```bash
cd ~/meu-cerebro

# 08:30 ê¢â¬â resumir a reuniêÂ£o de ontem (fontes/reuniao-2026-09-06.md)
bash scripts/duplo.sh claude rotina           # abre o Claude Code com sonnet/low
#   > /wiki  (ingere sêÂ³ a fonte nova)
bash scripts/duplo.sh uso registrar claude rotina 8 "resumo reuniêÂ£o 06/09"

# 10:00 ê¢â¬â refatorar o script de conexêÂ£o do calendêÂ¡rio; o repo jêÂ¡ estêÂ¡ aberto no Codex
bash scripts/duplo.sh codex codigo            # gpt-6-astra/high, sandbox workspace-write
bash scripts/duplo.sh uso registrar codex codigo 40 "refatorar scripts/calendario.sh"

# 15:00 ê¢â¬â "qual agente eu uso para a auditoria?"  ê¢â â dentro de qualquer sessêÂ£o: /qual-agente ou $qual-agente
#   resposta: raciocinio, no agente com mais cota sobrando (veja o resumo)
bash scripts/duplo.sh uso resumo
bash scripts/duplo.sh codex raciocinio        # $auditar
bash scripts/duplo.sh uso registrar codex raciocinio 25 "auditoria mensal"

# 18:00 ê¢â¬â editei uma skill no Claude Code; o Codex precisa ver o mesmo
bash scripts/duplo.sh verificar               # acusa a diferenêÂ§a
bash scripts/duplo.sh sync                    # espelha
```

## Testes

`bash test/testes.sh` roda o `duplo.sh` contra `test/fixture` (um cêÂ©rebro pequeno do astra-2cerebro, sem `apps/`) e contra cêÂ³pias temporêÂ¡rias quebradas de propêÂ³sito. Nunca toca na fixture.

Resultado real desta versêÂ£o (Linux, bash 5.2):

```
== resultado: 38 passaram, 0 falharam
```

O que os testes cobrem:

- `verificar` passa na fixture êÂ­ntegra (0 problemas; as 6 rotas que o `/iniciar` cria depois aparecem como AVISO).
- Manual divergente ê¢â â cêÂ³digo 1 com o diff; `sync` conserta (nos dois sentidos, `--fonte agents` e `--fonte claude`) e `verificar` volta a passar.
- Skill alterada no espelho, `openai.yaml` removido, skill sem cêÂ³pia ê¢â â cêÂ³digo 1 com cada item nomeado; `sync` conserta e `verificar` volta a passar com "8 skills idêÂªnticas".
- Skill sêÂ³ no espelho ê¢â â PROBLEMA no `verificar`, AVISO no `sync`, e o `sync` nêÂ£o apaga.
- `openai.yaml` faltando no canêÂ´nico continua sendo problema depois do `sync` (o sync nêÂ£o inventa arquivo).
- Rota quebrada no manual ê¢â â AVISO, cêÂ³digo 0.
- `uso registrar` cria `registro-uso.md` do template, copia modelo/esforêÂ§o do perfil, escapa `|` na tarefa, recusa agente desconhecido e minutos nêÂ£o numêÂ©ricos; `uso resumo` soma certo (2 sessêÂµes/45 min, 1/10, total 3/55).
- `claude --so-mostrar` e `codex --so-mostrar` imprimem os comandos com as flags reais; perfil `codigo` acrescenta as flags extras; sem perfil usa `padrao`; perfil inexistente falha listando os disponêÂ­veis.
- `ajuda`, `perfis`, `versao` (bate com `VERSION`), comando desconhecido e `--dir` invêÂ¡lido.
- `instalar.sh` instala num cêÂ©rebro copiado e o `duplo.sh` instalado funciona sozinho (10 skills idêÂªnticas, acha os perfis ao lado dele).

## DocumentaêÂ§êÂ£o

- [INSTALAR.md](INSTALAR.md) ê¢â¬â instalaêÂ§êÂ£o, atualizaêÂ§êÂ£o, instruêÂ§êÂµes para o agente.
- [docs/comparativo-runtimes.md](docs/comparativo-runtimes.md) ê¢â¬â Claude Code êâ Codex: manual, skills, invocaêÂ§êÂ£o, MCP, memêÂ³ria, agendamento, flags reais, limitaêÂ§êÂµes.
- [docs/roteamento.md](docs/roteamento.md) ê¢â¬â a tabela completa de roteamento com justificativas.
- [docs/paridade.md](docs/paridade.md) ê¢â¬â por que os manuais precisam ser idêÂªnticos, o que quebra, checklist.
- [docs/custo-e-cota.md](docs/custo-e-cota.md) ê¢â¬â registro de uso, como ler, como decidir degraus.
- [docs/migracao.md](docs/migracao.md) ê¢â¬â levar um cêÂ©rebro de um agente para o outro, e para um terceiro que leia `AGENTS.md`.
- [docs/faq.md](docs/faq.md) ê¢â¬â perguntas frequentes.
- [CHANGELOG.md](CHANGELOG.md).

## CrêÂ©ditos e licenêÂ§a

ConstruêÂ­do sobre o kit [astra-2cerebro](https://github.com/linnoff88-dev/astra-2cerebro), que define a estrutura do cêÂ©rebro, as 8 skills e a convenêÂ§êÂ£o `AGENTS.md` = `CLAUDE.md` / `.claude/skills` = `.agents/skills`. O `duplo.sh sync` faz o que o `scripts/sincronizar-skills.sh` do kit faz, mais o manual e a verificaêÂ§êÂ£o.

MIT ê¢â¬â Copyright (c) 2026 linnoff88-dev. Veja [LICENSE](LICENSE).

---

Projeto adaptado da comunidade ARCKHê TDS - ARCKHÉe