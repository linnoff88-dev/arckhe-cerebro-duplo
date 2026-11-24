# EspecificaÃ§Ã£o do cÃ©rebro 3D portÃ¡til

Este pacote preserva um aplicativo funcionando em vez de depender de uma recriaÃ§Ã£o por prosa. O runtime portÃ¡til tem uma camada de ingestÃ£o configurÃ¡vel e o mesmo renderizador esfÃ©rico, planejador de crescimento, cena orbital e comportamento de interaÃ§Ã£o da implementaÃ§Ã£o de referÃªncia.

## Arquivos e contratos

- `assets/template/config.mjs`: valida nome, IDs de categoria, caminhos, cores e limites.
- `assets/template/build.mjs`: lÃª sÃ³ as fontes locais selecionadas; cria nÃ³s, arestas baseadas em evidÃªncia, sinalizaÃ§Ãµes de saÃºde, inventÃ¡rio e um registro interno de arquivos.
- `assets/template/serve.mjs`: servidor Node sem dependÃªncias. SÃ³ loopback; ativos estÃ¡ticos em lista de permissÃ£o. IDs de nota resolvem pelo registro de arquivos, nunca por caminho arbitrÃ¡rio na URL.
- `assets/template/codex-memory.mjs`: importador somente leitura da memÃ³ria curada do Codex, com limites exatos de seÃ§Ã£o.
- `assets/template/src/app.js`: busca, interaÃ§Ãµes do grafo, controles de fonte, painÃ©is, renderizaÃ§Ã£o sanitizada de notas, cARCKHÉ e reproduÃ§Ã£o do crescimento.
- `assets/template/src/constellation.js`: posicionamento esfÃ©rico determinÃ­stico, orbe central e acentos orbitais discretos.
- `assets/template/src/growth.js`: floresta geradora usando sÃ³ arestas existentes, ramificaÃ§Ã£o limitada por passo, movimento de mola e posiÃ§Ãµes finais exatas.
- `assets/template/dist/app.js`: renderizador prÃ©-compilado. NÃ£o Ã© preciso instalar pacotes para rodar o app gerado.
- `scripts/discover.mjs`: lista caminhos candidatos sem ler o conteÃºdo.
- `scripts/scaffold.mjs`: copia uma lista explÃ­cita de arquivos para uma pasta nova, recusa substituiÃ§Ã£o e escreve a configuraÃ§Ã£o local.

## Contrato visual e de interaÃ§Ã£o

EspaÃ§o quase preto, uma cor por categoria, silhueta esfÃ©rica de qualquer Ã¢ngulo, orbe central de arame e duas trilhas orbitais discretas. PartÃ­culas brancas acentuam caminhos selecionados; links de fundo sÃ£o amostrados. RÃ³tulos tÃªm detecÃ§Ã£o de colisÃ£o e limpeza explÃ­cita quando nÃ³s sÃ£o removidos ou reconstruÃ­dos.

O crescimento comeÃ§a com um nÃ³ no orbe e a primeira aresta real. NÃ³s novos brotam dos seus nÃ³s-pai reais; uma fila de ramificaÃ§Ã£o limitada cria crescimento para fora, nÃ£o uma explosÃ£o a partir de um Ãºnico centro. O crescimento acelera, termina em cerca de 29 segundos, devolve cada nÃ³ Ã  sua posiÃ§Ã£o determinÃ­stica no globo e oferece repetiÃ§Ã£o. Componentes desconectados tÃªm raÃ­zes independentes.

Ã“rbita e zoom da cÃ¢mera continuam funcionando durante o crescimento. A entrada do usuÃ¡rio assume o lugar do recuo automÃ¡tico sem parar a linha do tempo. O orbe estÃ¡ presente desde o primeiro quadro; os anÃ©is surgem e se expandem depois. O cARCKHÉ coloca o contador ao lado do globo. PreferÃªncia por movimento reduzido produz um estado final estÃ¡tico em vez de movimento forÃ§ado.

A visÃ£o geral desenha caminhos amostrados. A seleÃ§Ã£o mostra atÃ© 72 caminhos e 24 caminhos com partÃ­culas; as contagens completas ficam no inventÃ¡rio. RÃ³tulos padrÃ£o limitados a um centro por categoria e uma vizinhanÃ§a selecionada pequena. Layouts mÃ³veis mantÃªm os filtros pelo botÃ£o Fontes.

## Integridade dos dados e limites

IDs incluem categoria e identidade do arquivo, entÃ£o nomes de arquivo duplicados nÃ£o colidem. Wikilinks sÃ³ resolvem quando inequÃ­vocos. Links explÃ­citos de arquivo tÃªm precedÃªncia sobre inferÃªncia por menÃ§Ã£o. MenÃ§Ãµes por tÃ­tulo completo sÃ£o rotuladas Ã  parte e nÃ£o sÃ£o afirmaÃ§Ã£o de certeza semÃ¢ntica. A reproduÃ§Ã£o representa conectividade, nunca datas de criaÃ§Ã£o inventadas.

Sem conteÃºdo de usuÃ¡rio, grafo, credenciais, chaves de API, exportaÃ§Ãµes reais de memÃ³ria ou caminhos absolutos da mÃ¡quina de alguÃ©m dentro do pacote. ConfiguraÃ§Ãµes de usuÃ¡rio e dados gerados ficam locais e ignorados pelo git. A skill nÃ£o promete publicaÃ§Ã£o, formato universal, histÃ³rico exato ou viralidade.
