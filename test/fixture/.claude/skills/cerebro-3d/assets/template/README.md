# Seu cÃ©rebro 3D

Uma visÃ£o local e somente leitura das fontes de conhecimento selecionadas em `brain.config.json`.

Rode `node serve.mjs` nesta pasta e abra o link `localhost` impresso. Requer Node.js 22 ou superior. O renderizador prÃ©-compilado vem incluÃ­do, entÃ£o nÃ£o Ã© preciso instalar nada para rodar. Para editar o renderizador: `npm ci`, edite `src/` e rode `npm run build:js`.

Nome, categorias, cores, caminhos das fontes e porta vÃªm de `brain.config.json`. "Reconstruir do disco" atualiza notas e conexÃµes. Reinicie o servidor depois de mudar cÃ³digo ou porta. Fontes ausentes ou inacessÃ­veis aparecem como avisos no inventÃ¡rio, nÃ£o como notas inventadas.

- Arraste para orbitar, role para dar zoom, clique em um nÃ³ para ler. `/` foca a busca.
- Os botÃµes de fonte alternam categorias. Shift + clique deixa uma sozinha; clicar na Ãºltima ativa restaura todas.
- Ver crescimento (`D`) faz o grafo crescer pelas conexÃµes reais em cerca de 29 segundos. Orbitar e dar zoom continuam funcionando. O orbe central aparece de imediato. Repetir recomeÃ§a depois do fim.
- CARCKHÉ (`C`) esconde a interface ao redor. Esc sai.
- Pausar movimento congela a rotaÃ§Ã£o e os acentos animados. A preferÃªncia de "reduzir movimento" Ã© respeitada.
- SÃ³ as vizinhanÃ§as selecionadas ganham caminhos brilhantes; os links da visÃ£o geral sÃ£o amostrados para continuar legÃ­veis. O inventÃ¡rio mantÃ©m as contagens completas.

A reproduÃ§Ã£o mostra conectividade, nÃ£o datas de criaÃ§Ã£o. RelaÃ§Ãµes desconhecidas ficam desconectadas. MenÃ§Ãµes por tÃ­tulo exato sÃ£o rotuladas como `mention`; links Markdown explÃ­citos e wikilinks tÃªm precedÃªncia. Nomes de arquivo duplicados com links ambÃ­guos sÃ£o relatados, nÃ£o atribuÃ­dos em silÃªncio.

Arquivos Markdown e de texto sÃ£o suportados diretamente: notas de reuniÃ£o locais, pÃ¡ginas de wiki, notas de projeto, skills e memÃ³ria do Claude. O adaptador do Codex lÃª resumos curados de memÃ³ria, grupos de tÃ³picos, recapitulaÃ§Ãµes e notas de fluxo. Exclui logs brutos de sessÃ£o e exportaÃ§Ãµes duplicadas. Sistemas remotos, PDFs, bancos de dados e JSON bruto de reuniÃ£o precisam de exportaÃ§Ã£o local explÃ­cita ou de um adaptador adicional; este app nÃ£o afirma ingeri-los automaticamente.

O servidor escuta em `127.0.0.1`. ExpÃµe sÃ³ IDs de nota indexados e ativos estÃ¡ticos aprovados, rejeita requisiÃ§Ãµes de API de outra origem e sanitiza o Markdown renderizado. Pointer lock e captura de cursor estÃ£o desabilitados. Os arquivos-fonte nunca sÃ£o modificados. A configuraÃ§Ã£o local e o grafo gerado sÃ£o ignorados pelo git. O cARCKHÉ esconde os controles, nÃ£o informaÃ§Ã£o privada; revise as notas visÃ­veis antes de gravar ou compartilhar a tela.

LicenÃ§as das dependÃªncias de terceiros em `THIRD-PARTY-NOTICES.txt`.
