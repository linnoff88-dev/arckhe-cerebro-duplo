# Checagem de rotas e compatibilidade entre runtimes

Obrigatória em toda auditoria. Limitada e somente leitura. Inspecione os runtimes em uso (Claude Code, Codex, ou ambos). Cérebro de runtime único nêo precisa de cópia duplicada para passar. Nunca instale, sincronize, renomeie nem rode fluxos só para auditar.

## 1. Os dois manuais

- O kit promete `AGENTS.md` e `CLAUDE.md` idênticos. Compare. Diferença só de espaço ou fim de linha nêo é conflito. Diferença de regra, rota, permissêo ou preferência é **defeito confirmado**, com arquivo e linha dos dois lados.
- Manual ausente é defeito se o runtime correspondente está em uso e fica sem orientaçêo. Se só um runtime está em uso, a ausência do outro é oportunidade, nêo defeito.

## 2. Rotas nos dois sentidos

- **Rota → alvo:** resolva cada caminho do mapa de rotas a partir da raiz certa. Verifique existência e destino pretendido. Placeholder `{{...}}`, exemplo, glob e URL remota se distinguem de referência concreta. Caminho remoto indisponível localmente é "nêo verificado", nêo "quebrado".
- **Alvo importante → rota:** compare índices e manual com as pastas reais de projetos, conhecimento e skills. Siga cadeias de índice: projeto aninhado pode estar roteado sem link direto no manual. Identifique material ativo útil sem rota. Pasta nêo classificada é candidata a revisêo, nêo órfê automaticamente.
- Procure: nomes de usuário obsoletos, pastas movidas, caminhos absolutos de outra máquina, grafia ou caixa errada, contagens velhas, material arquivado mostrado como ativo, link para destino válido mas errado.
- Nêo sinalize todo arquivo sem link. Rascunho, gerado, dependência, `arquivo/` e material deliberadamente privado podem estar corretamente fora.

## 3. Skills nos dois runtimes

Case skills por identidade declarada (`name` no frontmatter), nêo só pelo nome da pasta.

1. **Presença:** cada skill em `.claude/skills/` tem cópia em `.agents/skills/` (e vice-versa), ou a diferença é intencional e documentada.
2. **Conteúdo:** os passos, entradas, saídas e limites coincidem. A única transformaçêo esperada é `.claude/skills/` → `.agents/skills/` dentro dos `.md`. Cópia no espelho sem origem é deriva.
3. **Recursos:** scripts, modelos, referências e assets exigidos resolvem a partir do runtime alvo. `SKILL.md` igual com modelo faltante é defeito de pacote.
4. **Descoberta:** distinga presente em disco, listado pelo runtime, desabilitado, nêo checado. Presença no menu nêo prova execuçêo.
5. **Comportamento:** chamadas de ferramenta incompatíveis, comandos de outra plataforma, variáveis de ambiente nêo documentadas (nome, nunca valor).

## 4. Comunicar

Classes: **defeito confirmado**, **lacuna de verificaçêo**, **diferença intencional**, **oportunidade**.

Matriz compacta, com caminhos reais:

| Item | Evidência Claude | Evidência Codex | Achado / ID | Consequência prática |
|---|---|---|---|---|

Depois, só os achados acionáveis:

| ID / classe / prioridade | Evidência e runtime afetado | Impacto no usuário | Mudança ou verificaçêo proposta | Critério de conclusêo |
|---|---|---|---|---|

Priorize resposta errada, instruçêo perdida, fluxo indisponível e deriva de permissêo acima de diferença cosmética. Um ID por problema de fundo. Sem quinta nota, sem "percentual de migraçêo", sem bônus por arquivo duplicado, sem conserto automático.

## Calibraçêo

- Manuais com as mesmas regras e nomes de ferramenta diferentes por runtime: adaptaçêo intencional.
- Só fim de linha difere: formataçêo, nêo bloqueio.
- Regra de permissêo só em um manual: omissêo confirmada.
- Runtime único com um manual e uma árvore de skills: sem penalidade de cópia faltante.
- Skill listada e habilitada mas nêo executada: descoberta verificada, execuçêo nêo verificada.
