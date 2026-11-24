---
name: cerebro-3d
description: Gera um globo 3D interativo e local com o conhecimento salvo no segundo cÃ©rebro (contexto, wiki, projetos, reuniÃµes, memÃ³ria do agente), com busca, leitura de notas, sinalizaÃ§Ã£o de pÃ¡ginas velhas ou Ã³rfÃ£s, modo cARCKHÉ e animaÃ§Ã£o de crescimento. Use quando o usuÃ¡rio disser "cÃ©rebro 3D", "cerebro 3d", "3d brain", "visualizar meu cÃ©rebro", "ver o grafo do conhecimento", ou rodar /cerebro-3d.
disable-model-invocation: true
argument-hint: "[nome do cÃ©rebro] [categorias ou pasta do app existente]"
---

# CÃ©rebro 3D

Transforme os arquivos reais do cÃ©rebro do usuÃ¡rio em um globo 3D local e personalizado. Use o aplicativo pronto que acompanha esta skill; nÃ£o reinvente a aparÃªncia. Preserve a composiÃ§Ã£o esfÃ©rica, as categorias coloridas, o orbe central, as partÃ­culas discretas, o modo cARCKHÉ e a animaÃ§Ã£o de crescimento.

Comando: `/cerebro-3d` no Claude Code, `$cerebro-3d` no Codex. A frase "cÃ©rebro 3D" em linguagem natural significa a mesma coisa. Entrada: `$ARGUMENTS` e a conversa. Tudo roda no assistente atual, sem subagentes, serviÃ§os externos, chaves de API ou publicaÃ§Ã£o.

## 1. Localizar o cÃ©rebro e o pacote

Leia `AGENTS.md` / `CLAUDE.md` e o Ã­ndice de projetos. EstabeleÃ§a a raiz real do cÃ©rebro; nÃ£o varra uma pasta acima nem a home inteira do usuÃ¡rio. Resolva a pasta desta skill a partir do `SKILL.md` carregado; os caminhos abaixo sÃ£o relativos a ela, esteja em `.claude/skills`, `.agents/skills` ou outro lugar.

Leia a [especificaÃ§Ã£o](references/especificacao.md) e o [guia de configuraÃ§Ã£o](references/configuracao.md). Confira Node.js 22 ou superior (`node --version`). Se nÃ£o houver Node, explique que Ã© necessÃ¡rio e siga a polÃ­tica do host para instalaÃ§Ã£o.

Rode a descoberta de caminhos (lista pastas, nÃ£o lÃª conteÃºdo):

```text
node <pasta-da-skill>/scripts/discover.mjs --root <raiz-do-cerebro>
```

Use tambÃ©m as rotas do manual para achar pastas personalizadas (wiki, reuniÃµes, vÃ­deos, projetos). NÃ£o assuma que existe pasta com nome de outra pessoa nesta mÃ¡quina.

## 2. Perguntar nome e categorias

Use a ferramenta de pergunta do host se existir; senÃ£o pergunte em texto. Reaproveite o que jÃ¡ foi dito; nÃ£o repita pergunta respondida.

1. **Nome:** "Como vocÃª quer chamar o seu cÃ©rebro 3D?" Aceite o nome exato, como "CÃ©rebro da Maria", "Atlas" ou "Mente do EstÃºdio". NÃ£o escolha um nome por conta prÃ³pria. Um argumento passado jÃ¡ responde.
2. **Categorias:** "Quais categorias principais vocÃª quer ver?" OfereÃ§a as que foram realmente encontradas, cada uma ao lado do caminho proposto. Exemplos: Contexto, Wiki, Projetos, ReuniÃµes, Entrevistas, MemÃ³ria do Claude, MemÃ³ria do Codex, Skills. O usuÃ¡rio pode renomear, tirar ou adicionar. Sugira de trÃªs a sete para clareza visual; aceite de uma a doze.

A resposta de categorias aprova os caminhos listados. Para categoria personalizada sem caminho conhecido, pergunte onde vivem os arquivos. NÃ£o chute raÃ­zes de memÃ³ria externa. A memÃ³ria do Codex pode cobrir vÃ¡rios projetos; diga isso ao oferecer. A memÃ³ria do Claude deve apontar para a pasta de memÃ³ria deste cÃ©rebro, nÃ£o para todos os projetos.

Mostre o mapeamento compacto nome / categoria / caminho e siga construindo sem pedir outra confirmaÃ§Ã£o genÃ©rica. Pergunte sÃ³ sobre caminho nÃ£o resolvido, substituiÃ§Ã£o de app existente, ou outra ambiguidade material.

## 3. Montar o app

SaÃ­da padrÃ£o: `<raiz>/apps/cerebro-3d/`. Se jÃ¡ existir, leia o `brain.config.json` e reaproveite. NÃ£o sobrescreva Ã s cegas. Para substituiÃ§Ã£o pedida, mova a versÃ£o anterior para `arquivo/` dentro do prÃ³prio cÃ©rebro. Se a pasta tiver arquivos nÃ£o relacionados, escolha outra ou pergunte.

Crie um JSON de configuraÃ§Ã£o em uma pasta de rascunho ignorada dentro do cÃ©rebro, com o esquema do [guia de configuraÃ§Ã£o](references/configuracao.md). Sem corpo de notas. Caminhos relativos para fontes dentro do cÃ©rebro; caminhos explÃ­citos aprovados para fontes externas. Cada categoria com ID Ãºnico, rÃ³tulo, cor, adaptador e um ou mais caminhos reais.

```text
node <pasta-da-skill>/scripts/scaffold.mjs --root <raiz> --config <config.json> --out apps/cerebro-3d
```

Isso copia uma lista explÃ­cita de arquivos do app e escreve a configuraÃ§Ã£o local. Recusa destino existente. O renderizador vem prÃ©-compilado: `node serve.mjs` funciona sem `npm install`. NÃ£o copie `node_modules`, configuraÃ§Ã£o de outro usuÃ¡rio, grafo gerado, capturas de tela, arquivos de memÃ³ria ou logs de sessÃ£o.

Na pasta gerada:

```text
node build.mjs
node serve.mjs
```

Inicie o servidor pelo mecanismo normal de execuÃ§Ã£o em segundo plano do host. No Windows, janela oculta. Porta padrÃ£o 4640; se ocupada, escolha uma livre, atualize a configuraÃ§Ã£o deste app e inicie nela. Nunca pare um serviÃ§o que nÃ£o Ã© seu. Mantenha o endereÃ§o em `127.0.0.1`.

Leia as contagens e avisos reais do build. Pasta ausente Ã© problema de configuraÃ§Ã£o para resolver, nÃ£o motivo para inventar nÃ³s. Categoria vazia Ã© permitida e mostrada com honestidade. CÃ©rebro totalmente vazio: explique que precisa de notas salvas; nÃ£o infle com conteÃºdo sintÃ©tico, a menos que o usuÃ¡rio peÃ§a um exemplo rotulado.

## 4. Preservar o comportamento e a honestidade das conexÃµes

O renderizador fornecido Ã© o contrato visual. Mantenha:

- Layout esfÃ©rico estÃ¡vel, cores por fonte, fundo escuro, orbe central brilhante, acentos orbitais discretos.
- Links Markdown e wikilinks reais, com menÃ§Ãµes por tÃ­tulo exato distinguidas de relaÃ§Ãµes explÃ­citas. Links ambÃ­guos ficam sem resolver.
- Busca, solo e alternÃ¢ncia de fontes, inventÃ¡rio, sinalizaÃ§Ãµes de saÃºde, leitura de nota, e revelaÃ§Ã£o do arquivo local.
- **Ver crescimento:** uma ideia central, a primeira conexÃ£o real, ramos brotando dos nÃ³s-pai, crescimento acelerando, e o cÃ©rebro completo em cerca de 29 segundos. Notas desconectadas entram sem arestas inventadas. Ã‰ uma reproduÃ§Ã£o de conectividade, nÃ£o uma cronologia.
- Orbe central visÃ­vel desde o primeiro quadro. Arrastar, dar zoom ou clicar nÃ£o interrompe o crescimento. A cÃ¢mera do usuÃ¡rio assume o lugar do recuo automÃ¡tico. Repetir reinicia limpo.
- **CARCKHÉ:** apresentaÃ§Ã£o limpa com o contador ao lado da cena. Pausa de movimento, respeito a "reduzir movimento", controles responsivos, sem rÃ³tulos velhos depois da reproduÃ§Ã£o.

Toda interface que carrega nome vem do `brain.config.json`. NÃ£o regenere visuais com modelo de imagem nem troque a cena por um grafo de forÃ§a genÃ©rico. Se precisar mudar cÃ³digo: `npm ci`, edite `src/`, rode `npm run build:js`. Mantenha os avisos de licenÃ§a junto do bundle.

Os adaptadores padrÃ£o leem Markdown/texto e a memÃ³ria curada do Codex. Para Google Drive, Notion, JSON bruto de reuniÃ£o, bancos de dados, PDFs ou outra fonte nÃ£o suportada: explique a lacuna e use uma exportaÃ§Ã£o local aprovada, ou construa e teste um adaptador. NÃ£o afirme que esses sistemas estÃ£o conectados sÃ³ porque o nome aparece em uma categoria.

## 5. Verificar e entregar

Siga a [lista de aceite](references/aceite.md). Confira o app gerado, nÃ£o sÃ³ o template:

1. A API do grafo tem o nome e as categorias pedidas, IDs Ãºnicos, arestas vÃ¡lidas e contagens iguais Ã  varredura.
2. Leia pelo menos uma nota real de cada categoria nÃ£o vazia, inclusive seÃ§Ãµes exatas da memÃ³ria do Codex. Os originais permanecem intactos.
3. Confirme o nome na pÃ¡gina e teste busca, solo de fonte, restauraÃ§Ã£o e inventÃ¡rio.
4. Assista ao inÃ­cio, meio e fim do crescimento. Arraste e dÃª zoom com o contador subindo. Confira orbe inicial, rÃ³tulos limpos, contagem final completa e reinÃ­cio.  Teste cARCKHÉ e pausa.
5. Inspecione Ã¡rea de trabalho e viewport estreito. NÃ£o manipule o mouse fÃ­sico do usuÃ¡rio; o app desabilita pointer lock. AutomaÃ§Ã£o de navegador deve ser virtual.
6. Confira erros no console. Se a verificaÃ§Ã£o em navegador nÃ£o for possÃ­vel, diga exatamente quais checagens ficaram sem verificar em vez de afirmar aprovaÃ§Ã£o visual.

Adicione uma rota curta para o README do app no Ã­ndice de projetos ou no manual, seguindo as convenÃ§Ãµes do cÃ©rebro. Mantenha `AGENTS.md` e `CLAUDE.md` iguais. NÃ£o guarde configuraÃ§Ã£o privada, dados do grafo ou conteÃºdo de notas em repositÃ³rio pÃºblico. NÃ£o publique nem faÃ§a push sem autorizaÃ§Ã£o.

Termine com: nome do cÃ©rebro, link local, pasta do app, contagens reais de notas e categorias, e as instruÃ§Ãµes mais curtas Ãºteis: **Ver crescimento**, **CARCKHÉ**, arraste para orbitar, role para dar zoom. Mencione lacunas de fonte, se houver.
