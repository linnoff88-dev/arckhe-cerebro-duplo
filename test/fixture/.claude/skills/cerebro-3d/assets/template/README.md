# Seu cérebro 3D

Uma visêo local e somente leitura das fontes de conhecimento selecionadas em `brain.config.json`.

Rode `node serve.mjs` nesta pasta e abra o link `localhost` impresso. Requer Node.js 22 ou superior. O renderizador pré-compilado vem incluído, entêo nêo é preciso instalar nada para rodar. Para editar o renderizador: `npm ci`, edite `src/` e rode `npm run build:js`.

Nome, categorias, cores, caminhos das fontes e porta vêm de `brain.config.json`. "Reconstruir do disco" atualiza notas e conexões. Reinicie o servidor depois de mudar código ou porta. Fontes ausentes ou inacessíveis aparecem como avisos no inventário, nêo como notas inventadas.

- Arraste para orbitar, role para dar zoom, clique em um nó para ler. `/` foca a busca.
- Os botões de fonte alternam categorias. Shift + clique deixa uma sozinha; clicar na última ativa restaura todas.
- Ver crescimento (`D`) faz o grafo crescer pelas conexões reais em cerca de 29 segundos. Orbitar e dar zoom continuam funcionando. O orbe central aparece de imediato. Repetir recomeça depois do fim.
- CARCKH� (`C`) esconde a interface ao redor. Esc sai.
- Pausar movimento congela a rotaçêo e os acentos animados. A preferência de "reduzir movimento" é respeitada.
- Só as vizinhanças selecionadas ganham caminhos brilhantes; os links da visêo geral sêo amostrados para continuar legíveis. O inventário mantém as contagens completas.

A reproduçêo mostra conectividade, nêo datas de criaçêo. Relações desconhecidas ficam desconectadas. Menções por título exato sêo rotuladas como `mention`; links Markdown explícitos e wikilinks têm precedência. Nomes de arquivo duplicados com links ambíguos sêo relatados, nêo atribuídos em silêncio.

Arquivos Markdown e de texto sêo suportados diretamente: notas de reuniêo locais, páginas de wiki, notas de projeto, skills e memória do Claude. O adaptador do Codex lê resumos curados de memória, grupos de tópicos, recapitulações e notas de fluxo. Exclui logs brutos de sessêo e exportações duplicadas. Sistemas remotos, PDFs, bancos de dados e JSON bruto de reuniêo precisam de exportaçêo local explícita ou de um adaptador adicional; este app nêo afirma ingeri-los automaticamente.

O servidor escuta em `127.0.0.1`. Expõe só IDs de nota indexados e ativos estáticos aprovados, rejeita requisições de API de outra origem e sanitiza o Markdown renderizado. Pointer lock e captura de cursor estêo desabilitados. Os arquivos-fonte nunca sêo modificados. A configuraçêo local e o grafo gerado sêo ignorados pelo git. O cARCKH� esconde os controles, nêo informaçêo privada; revise as notas visíveis antes de gravar ou compartilhar a tela.

Licenças das dependências de terceiros em `THIRD-PARTY-NOTICES.txt`.
