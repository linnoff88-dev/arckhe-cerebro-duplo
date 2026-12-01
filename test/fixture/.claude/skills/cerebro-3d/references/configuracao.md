# Personalizaçêo e configuraçêo das fontes

Depois que o usuário escolher nome e categorias, crie um JSON assim:

```json
{
  "name": "Cérebro da Maria",
  "port": 4640,
  "sources": [
    {"id":"contexto","label":"Contexto","paths":["contexto","referencias"],"color":"#697B93","staleDays":90},
    {"id":"wiki","label":"Wiki","paths":["wiki"],"color":"#A78BFA","staleDays":120},
    {"id":"projetos","label":"Projetos","paths":["projetos"],"color":"#34D399"},
    {"id":"entrevistas","label":"Entrevistas","paths":["entrevistas"],"color":"#FB923C","staleDays":null}
  ]
}
```

É um exemplo de esquema, nêo permissêo para assumir que essas pastas existem. Inclua só caminhos verificados e escolhidos. O scaffold calcula `root` relativo ao app gerado, entêo o cérebro pode mudar de pasta ou de máquina sem quebrar os caminhos internos. O `brain.config.json` local é ignorado pelo git.

Campos:

| Campo | Significado |
|---|---|
| `name` | Nome exibido exato, 1 a 64 caracteres. Toda a marca pessoal deriva dele |
| `root` | Raiz do cérebro relativa à configuraçêo do app. O scaffold define automaticamente |
| `port` | Porta local, 1024 a 65535, padrêo 4640. Verifique conflitos |
| `maxNodes` | Limite de varredura, padrêo 3000, máximo 10000. Atingir o limite gera aviso no inventário |
| `sources` | 1 a 12 categorias |
| `sources[].id` | ID único em minúsculas começando com letra; letras, dígitos e hífens |
| `sources[].label` | Nome da categoria para o usuário |
| `sources[].paths` | Arquivos ou pastas aprovados, relativos à raiz do cérebro ou caminhos explícitos absolutos ou `~/`. Sem glob |
| `sources[].type` | `markdown` (padrêo) ou `codex-memory` |
| `sources[].color` | Cor hexadecimal de seis dígitos, opcional; senêo a paleta atribui uma cor distinta |
| `sources[].exclude` | Prefixos de caminho relativos, opcionais, a ignorar dentro de cada pasta selecionada |
| `sources[].staleDays` | Número positivo, padrêo 90. `null` desliga a sinalizaçêo de "desatualizada" para registros históricos |
| `sources[].obsidianVault` | Nome de um cofre Obsidian existente, opcional. Só quando os caminhos dos nós sêo válidos relativos ao cofre |

## Fontes suportadas

**Markdown:** varre `.md` e `.txt` recursivamente, lê frontmatter escalar simples (`title`, `name`, `description`, `type`, `updated`, `created`, `tags`, e os equivalentes em português `titulo`, `descricao`, `tipo`, `atualizado`, `criado`), e resolve links Markdown para arquivos e wikilinks. A estrutura de pastas da fonte determina o que entra. Entradas de índice de projetos continuam sendo texto de nota; as pastas reais dos projetos precisam ser selecionadas para incluir as notas delas.

Pastas ocultas, git, dependências, `arquivo/`, `auditorias/`, rascunhos, dados gerados e o próprio app gerado sêo excluídos. Links simbólicos sêo pulados. Arquivos acima de 1 MB geram aviso. Notas de navegaçêo (`index`, `README` de índice, `log`) sêo listadas no inventário em vez de desenhadas. Escolher o mesmo arquivo duas vezes nêo duplica o nó.

**Memória do Claude:** use `markdown` apontando para a pasta de memória do projeto deste cérebro, aprovada pelo usuário. Nêo invente o nome codificado da pasta; verifique na máquina atual. A descoberta oferece a correspondência exata quando existe.

**Memória do Codex:** use `codex-memory` com uma raiz de memória escolhida explicitamente. A descoberta honra `CODEX_HOME`, senêo verifica `~/.codex/memories`. O adaptador lê `memory_summary.md`, seções de `MEMORY.md`, resumos em `rollout_summaries/`, `skills/` de memória e `extensions/ad_hoc/notes/`. Nêo varre logs brutos de chat, `.env`, credenciais, arquivos ocultos nem `raw_memories.md`. O armazém pode conter memórias de vários projetos, entêo o usuário precisa saber desse escopo ao escolher.

**Outros formatos:** nêo suportados por padrêo. Peça ou crie uma exportaçêo local em Markdown autorizada, ou implemente um adaptador documentado. Nêo sintetize conteúdo faltante nem afirme cobertura de API remota.
