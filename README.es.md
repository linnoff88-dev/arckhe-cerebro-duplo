ï»¿# cerebro-duplo ê¢â¬â un cerebro, dos agentes

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

Playbook + herramientas para usar **el mismo segundo cerebro** (la carpeta de Markdown creada por el kit [astra-2cerebro](https://github.com/linnoff88-dev/astra-2cerebro)) con **Claude Code** (modelos Claude) y con **Codex CLI** (modelos de OpenAI), eligiendo el agente, el modelo y el nivel de esfuerzo adecuados para cada tarea, manteniendo los manuales y las skills sincronizados, y registrando el uso por sesiêÂ³n.

Bash puro. Sin dependencias. VersiêÂ³n 1.0.0.

## ê°Å¸ââ GuêÂ­a de uso

GuêÂ­a completa (landing + paso a paso): **https://linnoff88-dev.github.io/arckhe-cerebro-duplo/

## El problema

Tienes un segundo cerebro: contexto, decisiones, proyectos, wiki, rutinas. Dos agentes pueden leerlo, pero cada uno lo hace por una puerta diferente:

| | Claude Code | Codex CLI |
|---|---|---|
| Manual que lee el agente al abrir | `CLAUDE.md` | `AGENTS.md` |
| Carpeta de skills del proyecto | `.claude/skills/<nome>/SKILL.md` | `.agents/skills/<nome>/SKILL.md` (+ `agents/openai.yaml`) |
| CêÂ³mo invocar una skill | `/nome` | `$nome` |

Sin cuidado, esto se convierte en **dos cerebros**: una ruta editada solo en `AGENTS.md`, una skill corregida solo en `.claude/skills`, y cada agente empieza a vivir en una realidad distinta. Y, sin un criterio, terminas gastando el modelo mêÂ¡s caro en êÂ«encuentra ese correoêÂ» y el mêÂ¡s barato en una auditorêÂ­a.

cerebro-duplo resuelve las tres cosas:

1. **Paridad** ê¢â¬â `duplo.sh verificar` mide; `duplo.sh sync` corrige; la skill `duplo-verificar` informa y propone.
2. **Enrutamiento** ê¢â¬â la skill `qual-agente` decide el agente + modelo + esfuerzo y devuelve el comando. Los perfiles de ejecuciêÂ³n (`perfis/*.env`) guardan el modelo y el esfuerzo segêÂºn el tipo de tarea.
3. **Uso y cuota** ê¢â¬â `duplo.sh uso registrar` anota cada sesiêÂ³n; `uso resumo` muestra en quêÂ© se estêÂ¡ usando la cuota. Sin precios inventados: el registro se lleva en minutos y sesiones; el costo en dinero se consulta en la tabla del proveedor.

## CêÂ³mo funciona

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

El contenido canêÂ³nico estêÂ¡ en `AGENTS.md` (lo lee cualquier agente que siga el estêÂ¡ndar AGENTS.md) y `.claude/skills` (desde ahêÂ­ el kit astra-2cerebro sincroniza). El espejo se vuelve a generar; nunca se edita a mano.

## Comandos

Todos aceptan `--dir <cerebro>` (predeterminado: carpeta actual).

| Comando | QuêÂ© hace | Sale con 1 si... |
|---|---|---|
| `duplo.sh verificar` | êÂ¿`AGENTS.md` = `CLAUDE.md`? êÂ¿Cada skill estêÂ¡ espejada e idêÂ©ntica? êÂ¿Cada skill tiene `SKILL.md` y `agents/openai.yaml`? êÂ¿Existen las rutas del manual? | hay un PROBLEMA (una ruta rota solo es una ADVERTENCIA) |
| `duplo.sh sync [--fonte agents\|claude]` | Vuelve a escribir el manual del otro lado a partir de la fuente (predeterminado `agents`); copia `.claude/skills` ê¢â â `.agents/skills`. Nunca elimina una skill que solo existe en el espejo; lo advierte. | hay un error de ejecuciêÂ³n |
| `duplo.sh claude [perfil] [--so-mostrar]` | Abre Claude Code en el cerebro con `--model` y `--effort` del perfil. Imprime el comando antes. | el perfil no existe |
| `duplo.sh codex [perfil] [--so-mostrar]` | Abre Codex en el cerebro con `-C`, `-m` y `-c model_reasoning_effort` del perfil. Imprime el comando antes. | el perfil no existe |
| `duplo.sh uso registrar <agente> <perfil> <minutos> "<tarefa>"` | AêÂ±ade una lêÂ­nea en `<cerebro>/registro-uso.md` (lo crea a partir de la plantilla). | agente ê¢â°Â  claude/codex, los minutos no son numêÂ©ricos |
| `duplo.sh uso resumo` | Sesiones y minutos por agente y por agente+perfil. | no hay registro |
| `duplo.sh perfis` | Lista los perfiles y sus modelos. | |
| `duplo.sh ajuda` | Ayuda. | |

Comandos generados (salida real de `--so-mostrar` en esta mêÂ¡quina, Claude Code 2.1.263 y Codex 0.153.3):

```
$ duplo.sh --dir test/fixture claude raciocinio --so-mostrar
perfil: raciocinio (perfis/raciocinio.env)
comando: cd /ê¢â¬Â¦/test/fixture && claude --model claude-opus-5-5 --effort high --name duplo:raciocinio

$ duplo.sh --dir test/fixture codex rotina --so-mostrar
perfil: rotina (perfis/rotina.env)
comando: codex -C /ê¢â¬Â¦/test/fixture -m gpt-6-astra -c model_reasoning_effort=\"low\"
```

## Perfiles

| Perfil | Claude Code | Codex | Para quêÂ© |
|---|---|---|---|
| `raciocinio` | tope (`claude-opus-5-5`) / `high` | `gpt-6-astra` / `high` | `/auditar`, `/evoluir`, arquitectura, wiki grande |
| `padrao` | `sonnet` / `medium` | `gpt-6-astra` / `medium` | dêÂ­a a dêÂ­a |
| `rotina` | `sonnet` / `low` | `gpt-6-astra` / `low` | encontrar documentos, resumir reuniones, correo |
| `codigo` | tope (`claude-opus-5-5`) / `high` + `--permission-mode acceptEdits` | `gpt-6-astra` / `high` + `-s workspace-write` | cêÂ³digo extenso, refactorizaciêÂ³n |

Los nombres de los modelos corresponden al plan de esta mêÂ¡quina; edita `perfis/*.env` para usar los tuyos. Los alias de Claude Code (`fable`, `opus`, `sonnet`) y los niveles de esfuerzo (`low`ê¢â¬Â¦`max`) se consultaron en `claude --help`; en Codex, el esfuerzo se configura mediante la clave `model_reasoning_effort` (consulta [docs/comparativo-runtimes.md](docs/comparativo-runtimes.md)).

## Enrutamiento (resumen)

La tabla completa, con justificaciones, estêÂ¡ en [docs/roteamento.md](docs/roteamento.md). Lo esencial:

| Tarea | Agente | Perfil |
|---|---|---|
| Usa un MCP especêÂ­fico (calendario, correo, navegador) | el que **tiene el MCP** configurado | `padrao` |
| CêÂ³digo extenso, refactorizaciêÂ³n | el agente donde el **repo ya estêÂ¡ abierto** | `codigo` |
| AuditorêÂ­a, arquitectura, decisiêÂ³n difêÂ­cil, wiki grande | cualquiera | `raciocinio` |
| Encontrar documentos, resumir reuniones, redactar correos | cualquiera | `rotina` |
| Entrevista, conversaciêÂ³n de descubrimiento | el que prefieras para conversar | `padrao` |
| Rutina programada, sin supervisiêÂ³n | el que ya tiene la programaciêÂ³n | `rotina` |

Reglas de cuota: semana ajustada ê¢â â baja un nivel (`raciocinio` ê¢â â `padrao` ê¢â â `rotina`) o cambia de agente; las auditorêÂ­as nunca bajan de nivel (se posponen); registra siempre el uso al terminar.

## InstalaciêÂ³n en 1 minuto

```bash
git clone https://github.com/linnoff88-dev/arckhe-cerebro-duplo.git
cd cerebro-duplo
bash instalar.sh ~/meu-cerebro      # a pasta criada pelo astra-2cerebro
```

Esto copia las dos skills a `.claude/skills` y `.agents/skills` del cerebro, `duplo.sh` (con `perfis/` y `modelos/`) a `scripts/`, y ejecuta `verificar`. Detalles e êÂ«instrucciones para el agenteêÂ» en [INSTALAR.md](INSTALAR.md).

## Un dêÂ­a de uso

```bash
cd ~/meu-cerebro

# 08:30 ê¢â¬â resumir la reuniêÂ³n de ayer (fontes/reuniao-2026-09-06.md)
bash scripts/duplo.sh claude rotina           # abre Claude Code con sonnet/low
#   > /wiki  (ingiere solo la fuente nueva)
bash scripts/duplo.sh uso registrar claude rotina 8 "resumo reuniêÂ£o 06/09"

# 10:00 ê¢â¬â refactorizar el script de conexiêÂ³n del calendario; el repo ya estêÂ¡ abierto en Codex
bash scripts/duplo.sh codex codigo            # gpt-6-astra/high, sandbox workspace-write
bash scripts/duplo.sh uso registrar codex codigo 40 "refatorar scripts/calendario.sh"

# 15:00 ê¢â¬â "êÂ¿quêÂ© agente uso para la auditorêÂ­a?"  ê¢â â dentro de cualquier sesiêÂ³n: /qual-agente o $qual-agente
#   respuesta: raciocinio, en el agente con mêÂ¡s cuota disponible (consulta el resumen)
bash scripts/duplo.sh uso resumo
bash scripts/duplo.sh codex raciocinio        # $auditar
bash scripts/duplo.sh uso registrar codex raciocinio 25 "auditoria mensual"

# 18:00 ê¢â¬â editêÂ© una skill en Claude Code; Codex necesita ver la misma
bash scripts/duplo.sh verificar               # seêÂ±ala la diferencia
bash scripts/duplo.sh sync                    # crea el espejo
```

## Pruebas

`bash test/testes.sh` ejecuta `duplo.sh` contra `test/fixture` (un cerebro pequeêÂ±o de astra-2cerebro, sin `apps/`) y contra copias temporales alteradas a propêÂ³sito. Nunca modifica la fixture.

Resultado real de esta versiêÂ³n (Linux, bash 5.2):

```
== resultado: 38 passaram, 0 falharam
```

QuêÂ© cubren las pruebas:

- `verificar` pasa en la fixture êÂ­ntegra (0 problemas; las 6 rutas que crea `/iniciar` despuêÂ©s aparecen como ADVERTENCIA).
- Manual divergente ê¢â â cêÂ³digo 1 con el diff; `sync` lo corrige (en ambas direcciones, `--fonte agents` y `--fonte claude`) y `verificar` vuelve a pasar.
- Skill alterada en el espejo, `openai.yaml` eliminado, skill sin copia ê¢â â cêÂ³digo 1 con cada elemento identificado; `sync` lo corrige y `verificar` vuelve a pasar con êÂ«8 skills idêÂ©nticasêÂ».
- Skill solo en el espejo ê¢â â PROBLEMA en `verificar`, ADVERTENCIA en `sync`, y `sync` no la elimina.
- Si falta `openai.yaml` en el contenido canêÂ³nico, sigue habiendo un problema despuêÂ©s de `sync` (sync no inventa archivos).
- Ruta rota en el manual ê¢â â ADVERTENCIA, cêÂ³digo 0.
- `uso registrar` crea `registro-uso.md` a partir de la plantilla, copia el modelo y el esfuerzo del perfil, escapa `|` en la tarea, rechaza agentes desconocidos y minutos no numêÂ©ricos; `uso resumo` suma correctamente (2 sesiones/45 min, 1/10, total 3/55).
- `claude --so-mostrar` y `codex --so-mostrar` imprimen los comandos con los flags reales; el perfil `codigo` aêÂ±ade los flags extra; sin perfil usa `padrao`; si el perfil no existe, falla e indica los disponibles.
- `ajuda`, `perfis`, `versao` (coincide con `VERSION`), comando desconocido y `--dir` no vêÂ¡lido.
- `instalar.sh` instala en un cerebro copiado y `duplo.sh` funciona de forma independiente una vez instalado (10 skills idêÂ©nticas, encuentra los perfiles a su lado).

## DocumentaciêÂ³n

- [INSTALAR.md](INSTALAR.md) ê¢â¬â instalaciêÂ³n, actualizaciêÂ³n, instrucciones para el agente.
- [docs/comparativo-runtimes.md](docs/comparativo-runtimes.md) ê¢â¬â Claude Code êâ Codex: manual, skills, invocaciêÂ³n, MCP, memoria, programaciêÂ³n, flags reales, limitaciones.
- [docs/roteamento.md](docs/roteamento.md) ê¢â¬â la tabla completa de enrutamiento con justificaciones.
- [docs/paridade.md](docs/paridade.md) ê¢â¬â por quêÂ© los manuales deben ser idêÂ©nticos, quêÂ© falla, lista de verificaciêÂ³n.
- [docs/custo-e-cota.md](docs/custo-e-cota.md) ê¢â¬â registro de uso, cêÂ³mo leerlo, cêÂ³mo decidir niveles.
- [docs/migracao.md](docs/migracao.md) ê¢â¬â pasar un cerebro de un agente a otro, y a un tercero que lea `AGENTS.md`.
- [docs/faq.md](docs/faq.md) ê¢â¬â preguntas frecuentes.
- [CHANGELOG.md](CHANGELOG.md).

## CrêÂ©ditos y licencia

Construido sobre el kit [astra-2cerebro](https://github.com/linnoff88-dev/astra-2cerebro), que define la estructura del cerebro, las 8 skills y la convenciêÂ³n `AGENTS.md` = `CLAUDE.md` / `.claude/skills` = `.agents/skills`. `duplo.sh sync` hace lo mismo que `scripts/sincronizar-skills.sh` del kit, ademêÂ¡s del manual y la verificaciêÂ³n.

MIT ê¢â¬â Copyright (c) 2026 linnoff88-dev. Consulta [LICENSE](LICENSE).
