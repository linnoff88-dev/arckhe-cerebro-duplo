# Skill cerebro-3d

ConstrÃ³i um globo 3D interativo e nomeado a partir do conhecimento salvo no segundo cÃ©rebro. A skill pergunta o nome do cÃ©rebro e as categorias principais, mapeia cada uma para pastas locais escolhidas, e cria o app pronto em `apps/cerebro-3d/`.

- Claude Code: `/cerebro-3d`
- Codex: selecione **CÃ©rebro 3D** ou digite `$cerebro-3d`
- Linguagem natural: "monta um cÃ©rebro 3D com o meu cÃ©rebro"

Requer Node.js 22 ou superior. O renderizador vem incluÃ­do, entÃ£o o app gerado roda com `node serve.mjs` sem `npm install`. Para modificar o renderizador: `npm ci` e `npm run build:js` na pasta gerada.

O app tem layout esfÃ©rico, orbe central, categorias coloridas, busca, leitor de notas, filtros por fonte, inventÃ¡rio, modo cARCKHÉ e animaÃ§Ã£o de crescimento interativa. Arrastar e dar zoom continuam funcionando durante o crescimento. As conexÃµes vÃªm das notas selecionadas; a animaÃ§Ã£o ilustra conectividade, nÃ£o datas de criaÃ§Ã£o.

Markdown/texto e a memÃ³ria curada do Codex sÃ£o suportados diretamente. A memÃ³ria do Claude usa a pasta Markdown selecionada. ReuniÃµes e vÃ­deos podem vir de exportaÃ§Ãµes Markdown salvas. Outros formatos e serviÃ§os online precisam de exportaÃ§Ã£o ou de um adaptador testado.

Para instalar separadamente, copie esta pasta inteira (`assets`, `scripts`, `references`, `agents`) para `.claude/skills/cerebro-3d/` do cÃ©rebro de destino, e rode `bash scripts/sincronizar-skills.sh cerebro-3d` para gerar a cÃ³pia do Codex. NÃ£o copie sÃ³ o `SKILL.md` nem inclua a configuraÃ§Ã£o ou os dados de um usuÃ¡rio.

ValidaÃ§Ã£o do pacote: `node scripts/test-package.mjs`. Para um conjunto fictÃ­cio maior: `--keep --demo --out <pasta-de-rascunho>`.

Veja [SKILL.md](SKILL.md) para o fluxo, [a especificaÃ§Ã£o](references/especificacao.md) para o contrato de implementaÃ§Ã£o e [o guia de configuraÃ§Ã£o](references/configuracao.md) para adaptadores e limites.
