# cerebro-duplo â€” un cerebro, dos agentes

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

Playbook + herramientas para usar **el mismo segundo cerebro** (la carpeta de Markdown creada por el kit [astra-2cerebro](https://github.com/linnoff88-dev/astra-2cerebro)) con **Claude Code** (modelos Claude) y con **Codex CLI** (modelos de OpenAI), eligiendo el agente, el modelo y el nivel de esfuerzo adecuados para cada tarea, manteniendo los manuales y las skills sincronizados, y registrando el uso por sesiÃ³n.

Bash puro. Sin dependencias. VersiÃ³n 1.0.0.

## ðŸ“– GuÃ­a de uso

GuÃ­a completa (landing + paso a paso): **https://linnoff88-dev.github.io/

## El problema

Tienes un segundo cerebro: contexto, decisiones, proyectos, wiki, rutinas. Dos agentes pueden leerlo, pero cada uno lo hace por una puerta diferente:

| | Claude Code | Codex CLI |
|---|---|---|
| Manual que lee el agente al abrir | `CLAUDE.md` | `AGENTS.md` |
| Carpeta de skills del proyecto | `.claude/skills/<nome>/SKILL.md` | `.agents/skills/<nome>/SKILL.md` (+ `agents/openai.yaml`) |
| CÃ³mo invocar una skill | `/nome` | `$nome` |

Sin cuidado, esto se convierte en **dos cerebros**: una ruta editada solo en `AGENTS.md`, una skill corregida solo en `.claude/skills`, y cada agente empieza a vivir en una realidad distinta. Y, sin un criterio, terminas gastando el modelo mÃ¡s caro en Â«encuentra ese correoÂ» y el mÃ¡s barato en una auditorÃ­a.

cerebro-duplo resuelve las tres cosas:

1. **Paridad** â€” `duplo.sh verificar` mide; `duplo.sh sync` corrige; la skill `duplo-verificar` informa y propone.
2. **Enrutamiento** â€” la skill `qual-agente` decide el agente + modelo + esfuerzo y devuelve el comando. Los perfiles de ejecuciÃ³n (`perfis/*.env`) guardan el modelo y el esfuerzo segÃºn el tipo de tarea.
3. **Uso y cuota** â€” `duplo.sh uso registrar` anota cada sesiÃ³n; `uso resumo` muestra en quÃ© se estÃ¡ usando la cuota. Sin precios inventados: el registro se lleva en minutos y sesiones; el costo en dinero se consulta en la tabla del proveedor.

## CÃ³mo funciona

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

El contenido canÃ³nico estÃ¡ en `AGENTS.md` (lo lee cualquier agente que siga el estÃ¡ndar AGENTS.md) y `.claude/skills` (desde ahÃ­ el kit astra-2cerebro sincroniza). El espejo se vuelve a generar; nunca se edita a mano.

## Comandos

Todos aceptan `--dir <cerebro>` (predeterminado: carpeta actual).

| Comando | QuÃ© hace | Sale con 1 si... |
|---|---|---|
| `duplo.sh verificar` | Â¿`AGENTS.md` = `CLAUDE.md`? Â¿Cada skill estÃ¡ espejada e idÃ©ntica? Â¿Cada skill tiene `SKILL.md` y `agents/openai.yaml`? Â¿Existen las rutas del manual? | hay un PROBLEMA (una ruta rota solo es una ADVERTENCIA) |
| `duplo.sh sync [--fonte agents\|claude]` | Vuelve a escribir el manual del otro lado a partir de la fuente (predeterminado `agents`); copia `.claude/skills` â†’ `.agents/skills`. Nunca elimina una skill que solo existe en el espejo; lo advierte. | hay un error de ejecuciÃ³n |
| `duplo.sh claude [perfil] [--so-mostrar]` | Abre Claude Code en el cerebro con `--model` y `--effort` del perfil. Imprime el comando antes. | el perfil no existe |
| `duplo.sh codex [perfil] [--so-mostrar]` | Abre Codex en el cerebro con `-C`, `-m` y `-c model_reasoning_effort` del perfil. Imprime el comando antes. | el perfil no existe |
| `duplo.sh uso registrar <agente> <perfil> <minutos> "<tarefa>"` | AÃ±ade una lÃ­nea en `<cerebro>/registro-uso.md` (lo crea a partir de la plantilla). | agente â‰  claude/codex, los minutos no son numÃ©ricos |
| `duplo.sh uso resumo` | Sesiones y minutos por agente y por agente+perfil. | no hay registro |
| `duplo.sh perfis` | Lista los perfiles y sus modelos. | |
| `duplo.sh ajuda` | Ayuda. | |

Comandos generados (salida real de `--so-mostrar` en esta mÃ¡quina, Claude Code 2.1.263 y Codex 0.153.3):

```
$ duplo.sh --dir test/fixture claude raciocinio --so-mostrar
perfil: raciocinio (perfis/raciocinio.env)
comando: cd /â€¦/test/fixture && claude --model claude-opus-5-5 --effort high --name duplo:raciocinio

$ duplo.sh --dir test/fixture codex rotina --so-mostrar
perfil: rotina (perfis/rotina.env)
comando: codex -C /â€¦/test/fixture -m gpt-6-astra -c model_reasoning_effort=\"low\"
```

## Perfiles

| Perfil | Claude Code | Codex | Para quÃ© |
|---|---|---|---|
| `raciocinio` | tope (`claude-opus-5-5`) / `high` | `gpt-6-astra` / `high` | `/auditar`, `/evoluir`, arquitectura, wiki grande |
| `padrao` | `sonnet` / `medium` | `gpt-6-astra` / `medium` | dÃ­a a dÃ­a |
| `rotina` | `sonnet` / `low` | `gpt-6-astra` / `low` | encontrar documentos, resumir reuniones, correo |
| `codigo` | tope (`claude-opus-5-5`) / `high` + `--permission-mode acceptEdits` | `gpt-6-astra` / `high` + `-s workspace-write` | cÃ³digo extenso, refactorizaciÃ³n |

Los nombres de los modelos corresponden al plan de esta mÃ¡quina; edita `perfis/*.env` para usar los tuyos. Los alias de Claude Code (`fable`, `opus`, `sonnet`) y los niveles de esfuerzo (`low`â€¦`max`) se consultaron en `claude --help`; en Codex, el esfuerzo se configura mediante la clave `model_reasoning_effort` (consulta [docs/comparativo-runtimes.md](docs/comparativo-runtimes.md)).

## Enrutamiento (resumen)

La tabla completa, con justificaciones, estÃ¡ en [docs/roteamento.md](docs/roteamento.md). Lo esencial:

| Tarea | Agente | Perfil |
|---|---|---|
| Usa un MCP especÃ­fico (calendario, correo, navegador) | el que **tiene el MCP** configurado | `padrao` |
| CÃ³digo extenso, refactorizaciÃ³n | el agente donde el **repo ya estÃ¡ abierto** | `codigo` |
| AuditorÃ­a, arquitectura, decisiÃ³n difÃ­cil, wiki grande | cualquiera | `raciocinio` |
| Encontrar documentos, resumir reuniones, redactar correos | cualquiera | `rotina` |
| Entrevista, conversaciÃ³n de descubrimiento | el que prefieras para conversar | `padrao` |
| Rutina programada, sin supervisiÃ³n | el que ya tiene la programaciÃ³n | `rotina` |

Reglas de cuota: semana ajustada â†’ baja un nivel (`raciocinio` â†’ `padrao` â†’ `rotina`) o cambia de agente; las auditorÃ­as nunca bajan de nivel (se posponen); registra siempre el uso al terminar.

## InstalaciÃ³n en 1 minuto

```bash
git clone https://github.com/linnoff88-dev/cerebro-duplo.git
cd cerebro-duplo
bash instalar.sh ~/meu-cerebro      # a pasta criada pelo astra-2cerebro
```

Esto copia las dos skills a `.claude/skills` y `.agents/skills` del cerebro, `duplo.sh` (con `perfis/` y `modelos/`) a `scripts/`, y ejecuta `verificar`. Detalles e Â«instrucciones para el agenteÂ» en [INSTALAR.md](INSTALAR.md).

## Un dÃ­a de uso

```bash
cd ~/meu-cerebro

# 08:30 â€” resumir la reuniÃ³n de ayer (fontes/reuniao-2026-09-06.md)
bash scripts/duplo.sh claude rotina           # abre Claude Code con sonnet/low
#   > /wiki  (ingiere solo la fuente nueva)
bash scripts/duplo.sh uso registrar claude rotina 8 "resumo reuniÃ£o 06/09"

# 10:00 â€” refactorizar el script de conexiÃ³n del calendario; el repo ya estÃ¡ abierto en Codex
bash scripts/duplo.sh codex codigo            # gpt-6-astra/high, sandbox workspace-write
bash scripts/duplo.sh uso registrar codex codigo 40 "refatorar scripts/calendario.sh"

# 15:00 â€” "Â¿quÃ© agente uso para la auditorÃ­a?"  â†’ dentro de cualquier sesiÃ³n: /qual-agente o $qual-agente
#   respuesta: raciocinio, en el agente con mÃ¡s cuota disponible (consulta el resumen)
bash scripts/duplo.sh uso resumo
bash scripts/duplo.sh codex raciocinio        # $auditar
bash scripts/duplo.sh uso registrar codex raciocinio 25 "auditoria mensual"

# 18:00 â€” editÃ© una skill en Claude Code; Codex necesita ver la misma
bash scripts/duplo.sh verificar               # seÃ±ala la diferencia
bash scripts/duplo.sh sync                    # crea el espejo
```

## Pruebas

`bash test/testes.sh` ejecuta `duplo.sh` contra `test/fixture` (un cerebro pequeÃ±o de astra-2cerebro, sin `apps/`) y contra copias temporales alteradas a propÃ³sito. Nunca modifica la fixture.

Resultado real de esta versiÃ³n (Linux, bash 5.2):

```
== resultado: 38 passaram, 0 falharam
```

QuÃ© cubren las pruebas:

- `verificar` pasa en la fixture Ã­ntegra (0 problemas; las 6 rutas que crea `/iniciar` despuÃ©s aparecen como ADVERTENCIA).
- Manual divergente â†’ cÃ³digo 1 con el diff; `sync` lo corrige (en ambas direcciones, `--fonte agents` y `--fonte claude`) y `verificar` vuelve a pasar.
- Skill alterada en el espejo, `openai.yaml` eliminado, skill sin copia â†’ cÃ³digo 1 con cada elemento identificado; `sync` lo corrige y `verificar` vuelve a pasar con Â«8 skills idÃ©nticasÂ».
- Skill solo en el espejo â†’ PROBLEMA en `verificar`, ADVERTENCIA en `sync`, y `sync` no la elimina.
- Si falta `openai.yaml` en el contenido canÃ³nico, sigue habiendo un problema despuÃ©s de `sync` (sync no inventa archivos).
- Ruta rota en el manual â†’ ADVERTENCIA, cÃ³digo 0.
- `uso registrar` crea `registro-uso.md` a partir de la plantilla, copia el modelo y el esfuerzo del perfil, escapa `|` en la tarea, rechaza agentes desconocidos y minutos no numÃ©ricos; `uso resumo` suma correctamente (2 sesiones/45 min, 1/10, total 3/55).
- `claude --so-mostrar` y `codex --so-mostrar` imprimen los comandos con los flags reales; el perfil `codigo` aÃ±ade los flags extra; sin perfil usa `padrao`; si el perfil no existe, falla e indica los disponibles.
- `ajuda`, `perfis`, `versao` (coincide con `VERSION`), comando desconocido y `--dir` no vÃ¡lido.
- `instalar.sh` instala en un cerebro copiado y `duplo.sh` funciona de forma independiente una vez instalado (10 skills idÃ©nticas, encuentra los perfiles a su lado).

## DocumentaciÃ³n

- [INSTALAR.md](INSTALAR.md) â€” instalaciÃ³n, actualizaciÃ³n, instrucciones para el agente.
- [docs/comparativo-runtimes.md](docs/comparativo-runtimes.md) â€” Claude Code Ã— Codex: manual, skills, invocaciÃ³n, MCP, memoria, programaciÃ³n, flags reales, limitaciones.
- [docs/roteamento.md](docs/roteamento.md) â€” la tabla completa de enrutamiento con justificaciones.
- [docs/paridade.md](docs/paridade.md) â€” por quÃ© los manuales deben ser idÃ©nticos, quÃ© falla, lista de verificaciÃ³n.
- [docs/custo-e-cota.md](docs/custo-e-cota.md) â€” registro de uso, cÃ³mo leerlo, cÃ³mo decidir niveles.
- [docs/migracao.md](docs/migracao.md) â€” pasar un cerebro de un agente a otro, y a un tercero que lea `AGENTS.md`.
- [docs/faq.md](docs/faq.md) â€” preguntas frecuentes.
- [CHANGELOG.md](CHANGELOG.md).

## CrÃ©ditos y licencia

Construido sobre el kit [astra-2cerebro](https://github.com/linnoff88-dev/astra-2cerebro), que define la estructura del cerebro, las 8 skills y la convenciÃ³n `AGENTS.md` = `CLAUDE.md` / `.claude/skills` = `.agents/skills`. `duplo.sh sync` hace lo mismo que `scripts/sincronizar-skills.sh` del kit, ademÃ¡s del manual y la verificaciÃ³n.

MIT â€” Copyright (c) 2026 linnoff88-dev. Consulta [LICENSE](LICENSE).
