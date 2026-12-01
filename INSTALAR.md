ï»¿# Instalar o cerebro-duplo

## Requisitos

- Um cêÂ©rebro criado pelo [astra-2cerebro](https://github.com/linnoff88-dev/astra-2cerebro) (uma pasta com `AGENTS.md`, `CLAUDE.md`, `.claude/skills/`, `.agents/skills/`).
- `bash` 4+, `diff`, `awk`, `cp` (Linux, macOS, Git Bash ou WSL).
- Pelo menos um dos agentes instalado: `claude` (Claude Code) e/ou `codex` (Codex CLI). O `duplo.sh verificar`, `sync` e `uso` funcionam sem nenhum dos dois.

## Caminho 1: instalador no terminal

```bash
git clone https://github.com/linnoff88-dev/arckhe-cerebro-duplo.git
cd cerebro-duplo
bash instalar.sh ~/meu-cerebro
```

O `instalar.sh`:

1. Copia `skills/qual-agente` e `skills/duplo-verificar` para `<cerebro>/.claude/skills/` **e** `<cerebro>/.agents/skills/` (cêÂ³pias idêÂªnticas, cada uma com seu `agents/openai.yaml`).
2. Copia `duplo.sh` para `<cerebro>/scripts/duplo.sh`, e `perfis/` e `modelos/` para `<cerebro>/scripts/perfis/` e `<cerebro>/scripts/modelos/` (o script procura essas pastas ao lado dele).
3. Roda `scripts/duplo.sh verificar` e mostra o resultado.

NêÂ£o apaga nada. Rodar de novo sobrescreve sêÂ³ os arquivos do cerebro-duplo.

## Caminho 2: êÂ  mêÂ£o (ou em Windows sem bash)

Copie:

- `skills/qual-agente/` ê¢â â `<cerebro>/.claude/skills/qual-agente/` e `<cerebro>/.agents/skills/qual-agente/`
- `skills/duplo-verificar/` ê¢â â `<cerebro>/.claude/skills/duplo-verificar/` e `<cerebro>/.agents/skills/duplo-verificar/`
- `duplo.sh` ê¢â â `<cerebro>/scripts/duplo.sh`
- `perfis/` ê¢â â `<cerebro>/scripts/perfis/`
- `modelos/` ê¢â â `<cerebro>/scripts/modelos/`

As skills funcionam sem o script (a `qual-agente` êÂ© sêÂ³ texto). O `duplo.sh` precisa de bash; no Windows puro, use Git Bash ou WSL.

## Depois de instalar

```bash
cd ~/meu-cerebro
bash scripts/duplo.sh verificar          # deve dar 0 problema(s)
bash scripts/duplo.sh perfis             # confira os modelos
```

- Edite `scripts/perfis/*.env` com os modelos do **seu** plano. Os nomes que vêÂªm no repo (`fable`, `sonnet`, `gpt-6-astra`) sêÂ£o os desta mêÂ¡quina.
- No Claude Code: `/qual-agente <pedido>` e `/duplo-verificar`.
- No Codex: `$qual-agente <pedido>` e `$duplo-verificar`.
- Se quiser que o manual do cêÂ©rebro mencione as skills novas, adicione duas linhas em `AGENTS.md` (seêÂ§êÂ£o "Suas skills") e rode `bash scripts/duplo.sh sync`:

```
- `/qual-agente`: decide agente (Claude Code ou Codex), modelo e esforêÂ§o para a tarefa e devolve o comando `duplo.sh`.
- `/duplo-verificar`: confere a paridade entre `AGENTS.md`/`CLAUDE.md` e `.claude/skills`/`.agents/skills` e propêÂµe consertos.
```

## Atualizar

```bash
cd cerebro-duplo && git pull
bash instalar.sh ~/meu-cerebro
```

Perfis editados por vocêÂª em `scripts/perfis/` **sêÂ£o sobrescritos** na atualizaêÂ§êÂ£o: guarde uma cêÂ³pia ou versione o cêÂ©rebro (repositêÂ³rio privado).

## InstruêÂ§êÂµes para o agente

Se vocêÂª êÂ© um agente (Claude Code, Codex ou outro que leia `AGENTS.md`) e o usuêÂ¡rio pediu "instala o cerebro-duplo no meu cêÂ©rebro", siga isto sem perguntar mais nada alêÂ©m do caminho do cêÂ©rebro, se ele nêÂ£o tiver dito:

1. **Descubra o cêÂ©rebro.** êâ° a pasta que tem `AGENTS.md` e `CLAUDE.md` e a pasta `.claude/skills/`. Se o usuêÂ¡rio nêÂ£o disse qual êÂ©, pergunte o caminho em uma linha. Se nêÂ£o existir cêÂ©rebro nenhum, pare e indique o astra-2cerebro (`https://github.com/linnoff88-dev/astra-2cerebro`).
2. **Obtenha o cerebro-duplo.** `git clone https://github.com/linnoff88-dev/arckhe-cerebro-duplo.git` numa pasta temporêÂ¡ria ou ao lado dos projetos do usuêÂ¡rio. Se nêÂ£o houver `git`, baixe o zip do repositêÂ³rio e descompacte.
3. **Instale.** `bash instalar.sh <cerebro>`. Se nêÂ£o houver bash, faêÂ§a as cêÂ³pias do "Caminho 2" acima com as ferramentas que tiver, mantendo os dois lados (`.claude/skills` e `.agents/skills`) byte a byte iguais.
4. **Verifique.** `bash <cerebro>/scripts/duplo.sh --dir <cerebro> verificar`. Se acusar PROBLEMA, mostre a saêÂ­da ao usuêÂ¡rio e proponha o conserto (o `sync` resolve manual e skills espelhadas; skill sêÂ³ no espelho êÂ© decisêÂ£o do usuêÂ¡rio). Rotas em AVISO nêÂ£o bloqueiam.
5. **Ajuste os perfis.** Abra `<cerebro>/scripts/perfis/*.env` e confirme com o usuêÂ¡rio os nomes de modelo do plano dele. NêÂ£o invente nomes de modelo: use `claude --help` (aliases e nêÂ­veis de `--effort`) e o `~/.codex/config.toml` dele (chaves `model` e `model_reasoning_effort`) como fonte.
6. **Registre.** Sugira anotar em `decisoes/registro.md` do cêÂ©rebro: "instalado cerebro-duplo v<versêÂ£o>; canêÂ´nico êÂ© AGENTS.md e .claude/skills; perfis em scripts/perfis". NêÂ£o faêÂ§a isso sem o usuêÂ¡rio concordar.
7. **NêÂ£o faêÂ§a** commit, push nem nada fora da pasta do cêÂ©rebro. NêÂ£o rode `claude` nem `codex` para testar: isso gasta a cota do usuêÂ¡rio. Use `duplo.sh claude padrao --so-mostrar` para mostrar o comando.

Ao terminar, responda em trêÂªs linhas: onde instalou, o resultado do `verificar`, e os dois comandos que o usuêÂ¡rio vai usar (`/qual-agente` ou `$qual-agente`; `bash scripts/duplo.sh ajuda`).
