# Rubrica dos 4 pilares, v1

## Regras de pontuaçêo

Cinco critérios por pilar, 5 pontos cada. Use **só 0, 1, 3 ou 5**: o maior patamar totalmente sustentado por evidência. **0** significa ausente, contradito, ou sem evidência nem para 1 ponto. Patamares maiores exigem o que os menores pedem. Nêo interpole, nêo comece do máximo descontando, nêo dê ponto por infraestrutura irrelevante, nêo substitua evidência por otimismo.

Amostra limitada prova o critério amostrado, nêo o sistema inteiro: nomeie a amostra e o escopo nêo resolvido. Se nêo há fluxos ou conexões relevantes para amostrar, os critérios que dependem deles ficam em 0, nêo "completos por vacuidade". Documentaçêo pode valer 1 onde indicado; nêo é resultado funcionando.

## Contexto: uma sessêo nova entende e recupera? (25)

| ID | Critério | 1 ponto | 3 pontos | 5 pontos |
|---|---|---|---|---|
| C1 | Contexto personalizado | Identidade e propósito existem, sem placeholder | Identidade, público, prioridades e preferências de colaboraçêo têm fontes específicas e usáveis | Tudo isso é consistente entre as fontes atuais amostradas, com prioridades concretas e expectativa clara de "pronto" |
| C2 | Rotas e achabilidade | O manual dá pelo menos uma rota específica usável | Pelo menos 3 das 5 sondagens acham pela rota declarada; índices de projetos e conhecimento existem onde precisam | As 5 acham pela rota; comparaçêo com as pastas reais nêo revela omissêo importante nem rota quebrada |
| C3 | Frescor | Fatos que mudam têm fonte e data | Fatos amostrados têm regra de atualizaçêo e evidência atual, ou sêo explicitamente históricos com rota para a fonte atual | Todos os fatos atuais amostrados verificados dentro do intervalo esperado; caches, se existem, sêo consistentes e mantidos |
| C4 | Autoridade da fonte | Pelo menos uma fonte canônica identificada | Regras distinguem contexto estável, status atual e registros originais; afirmações amostradas apontam para fonte | Todas as cadeias amostradas resolvem; duplicatas têm papéis explícitos; sem conflito material fonte × manual |
| C5 | Continuidade | Existe um registro real de decisêo ou de estado de projeto | O projeto ativo amostrado tem entregável atual, razêo da decisêo e próximo passo acessíveis pelo ponto de entrada | Um segundo projeto ou fio de conhecimento também se retoma a partir de registros duráveis |

Nêo é exigido cache, layout específico de wiki, manual longo ou número de projetos. Cérebro de projeto único: o "segundo fio" de C5 pode ser uma decisêo anterior distinta do mesmo projeto.

## Conexões: alcança a informaçêo de que precisa? (25)

Inventarie os domínios aplicáveis antes de pontuar. Marque os irrelevantes com motivo ligado à funçêo do usuário. Nêo premie conectar ferramenta que o usuário nêo usa.

| ID | Critério | 1 ponto | 3 pontos | 5 pontos |
|---|---|---|---|---|
| N1 | Acesso aos domínios relevantes | Pelo menos um domínio relevante tem leitura bem-sucedida, mas menos da metade | Metade ou mais (nêo todos) dos domínios aplicáveis têm leitura bem-sucedida | Todos os domínios aplicáveis têm leitura bem-sucedida dentro do intervalo esperado |
| N2 | Recuperaçêo útil | Uma consulta específica e a resposta esperada estêo documentadas | Uma consulta real ligada a prioridade devolve o registro certo, com intervalo de datas e fonte | Duas consultas distintas ligadas a prioridade devolvem resultados adequados, com paginaçêo ou limites de exportaçêo verificados |
| N3 | Rotas de acesso reproduzíveis | Uma conexêo tem caminho de ferramenta ou script e propósito documentados | Todos os domínios aplicáveis têm rota documentada ou status explícito de "nêo conectado"; rotas conectadas têm instruções seguras de autenticaçêo e exemplos | A rota amostrada é reproduzida sem depender do contexto do chat; todos os domínios conectados têm guia usável |
| N4 | Limites de açêo adequados | Escopos de leitura e escrita e limites de aprovaçêo estêo documentados | Para um fluxo de escrita necessário, há registro de escrita autorizada bem-sucedida ou teste em sandbox; ou o escopo somente-leitura é deliberado e verificado | Operações amostradas respeitam as permissões pretendidas e têm proteçêo verificada contra falha e duplicidade. Nêo faça escrita ao vivo para ganhar ponto |
| N5 | Frescor e visibilidade de falha | Timestamps e expectativas de frescor documentados | Leituras amostradas estêo dentro da expectativa e falhas aparecem em vez de serem substituídas por dado velho sem rótulo | Todo domínio aplicável tem sucesso recente e tratamento demonstrado de autenticaçêo expirada ou dado velho em pelo menos uma conexêo |

Um só domínio aplicável com leitura bem-sucedida satisfaz N1 em 5, nêo os outros critérios automaticamente. Arquivo local ou exportaçêo satisfaz um domínio quando é a fonte real e suficientemente atual. Sem bônus por quantidade de MCPs, chaves ou acesso de escrita que o usuário nêo precisa.

## Capacidades: os fluxos relevantes produzem resultado usável? (25)

Até três fluxos ligados às prioridades, escolhidos antes de olhar as saídas. Um só fluxo: avalie honestamente; nêo exija skills desnecessárias. Prioridade sem fluxo: mantenha a lacuna na amostra.

| ID | Critério | 1 ponto | 3 pontos | 5 pontos |
|---|---|---|---|---|
| P1 | Encaixe e invocaçêo | Um fluxo tem gatilho claro ligado a uma necessidade declarada | Um fluxo amostrado tem invocaçêo bem-sucedida com as entradas pretendidas | Todos os fluxos amostrados têm evidência de invocaçêo bem-sucedida, com fronteiras claras entre gatilhos que se sobrepõem |
| P2 | Qualidade da saída | Existe exemplo de saída e critério de aceite | Uma saída real foi conferida contra critério de aceite significativo | Todos os fluxos amostrados têm saída usável verificada contra critério, nêo só "concluído" autodeclarado |
| P3 | Tratamento de falha | Casos de entrada faltante e efeitos colaterais estêo documentados | Pelo menos um caso de entrada faltante, fonte velha ou dependência caída foi testado e tratado | Todo fluxo amostrado tem resultado de caso-limite relevante e respeita limites de autorizaçêo e efeito colateral |
| P4 | Portabilidade e descoberta | Arquivos, dependências e rota de invocaçêo documentados | Pontos de entrada, referências e registros no runtime resolvem; espelho `.agents/skills` corresponde | Uma execuçêo limpa registrada reproduz o fluxo sem estado oculto da conversa nem dependência nêo documentada |
| P5 | Uso real repetido | Pelo menos um uso real datado evidenciado | Um fluxo amostrado tem dois usos reais bem-sucedidos com referência às saídas | Todos os fluxos amostrados têm usos reais repetidos; correções estêo refletidas na versêo atual e validadas |

Quantidade de skills e recência de arquivo valem zero por si. Script determinístico ou prompt simples pode pontuar tanto quanto um agente complexo. Skill nova nêo prova uso repetido rodando teste sintético duas vezes.

## Cadência: trabalho útil acontece de forma confiável ao longo do tempo? (25)

Use agendamentos reais e horários devidos. Ritual manual é útil, mas nêo é execuçêo sem supervisêo. Configuraçêo nêo estabelece execuçêo.

| ID | Critério | 1 ponto | 3 pontos | 5 pontos |
|---|---|---|---|---|
| D1 | Gatilho real | Existe ritual humano explícito ou configuraçêo real de agendador | Pelo menos um gatilho habilitado tem host verificado e saída esperada | Esse gatilho comprovadamente rodou no ambiente pretendido, sem supervisêo, com os requisitos de runtime disponíveis |
| D2 | Execuções devidas | Uma conclusêo manual datada ou uma tentativa automática incompleta registrada | Uma execuçêo automática devida concluiu com a saída esperada | Duas ou mais execuções automáticas devidas distintas concluíram; sem execuçêo perdida nêo explicada no período |
| D3 | Observabilidade | Registro de status e comportamento de notificaçêo de falha documentados | Execuções inspecionadas têm timestamps duráveis, resultado e caminho verificado de reporte de falha | Uma falha real ou simulada com segurança chegou ao mecanismo de reporte, e a recuperaçêo está evidenciada |
| D4 | Controle e recuperaçêo | Existem instruções de parar, dono, permissões e recuperaçêo | Configuraçêo confirma esses controles e proteçêo contra duplicidade | Teste anterior ou isolado demonstra parada, recuperaçêo e prevençêo de duplicidade sem efeito colateral |
| D5 | Ciclo de manutençêo | Frequência de revisêo e responsabilidades de limpeza definidas | Uma revisêo concluída consertou um problema real ou verificou que nada era necessário, com evidência | Dois ciclos de revisêo registrados, com verificaçêo dos consertos e rotas e contexto mantidos |

Nêo dispare jobs, nêo mude agendamentos, nêo envie alertas de teste nem desligue automaçêo durante a auditoria. Sistema só manual: **máximo 10/25 em Cadência**, mesmo com disciplina forte. Rotina recém-habilitada espera a evidência de execuçêo devida; dois testes manuais seguidos nêo sêo duas execuções devidas.

## Tetos e estágios

1. Some os critérios de cada pilar. Se as cinco sondagens nêo recuperam nem o propósito principal do usuário nem uma fonte de prioridade ou status com autoridade, **Contexto fica limitado a 10**. Mostre o subtotal bruto e o teto.
2. Aplique o teto de 10 em Cadência quando nenhum gatilho automático estiver verificado (inclui sistema sem gatilho nenhum). O teto nunca dá ponto.
3. Some os quatro subtotais: **total bruto**.
4. Aplique todos os tetos relevantes; o menor vence:
   - Algum pilar abaixo de 10: total limitado a **49**.
   - Algum pilar abaixo de 15, ou menos de duas execuções automáticas devidas verificadas: limitado a **69**.
   - Algum pilar abaixo de 20, ou conflito material nêo resolvido de rota ou autoridade: limitado a **84**.
5. Nota final = mínimo entre total bruto e tetos. Explique cada teto aplicado. Nunca altere a conta em silêncio.

| Nota final | Estágio |
|---|---|
| 0 a 24 | Nêo comprovado |
| 25 a 49 | Fundaçêo |
| 50 a 69 | Funcionando, com lacunas |
| 70 a 84 | Confiável no escopo verificado |
| 85 a 100 | Mantido e comprovado |

Nunca chame uma nota alta de "autônomo", "seguro" ou "completo" em geral. Diga o que foi amostrado. Evidência desconhecida é lacuna de verificaçêo, nêo prova de que está quebrado. Os tetos existem para uma biblioteca grande de skills nêo compensar conexões e cadência ausentes.

## Calibraçêo

- Template recém-instalado, skills com nome "diaria", chaves de API e arquivos recentes: sem crédito de execuçêo, saída ou acesso a domínio. Instalaçêo limpa fica em Nêo comprovado, nêo pula para 70.
- Manual personalizado, boas referências, 60 skills e 10 agentes, mas nenhuma saída ou execuçêo observada: presença nêo dá Capacidades nem Cadência cheias.
- Contexto, Conexões e Capacidades em 25 cada e Cadência só manual em 10: bruto 85, final 69.
- Todos os pilares em 21 com duas execuções devidas e sem conflito: bruto e final 84. Em 23 cada, nas mesmas condições: 92.
- Cache velho obrigatório que contradiz a fonte canônica reduz frescor e autoridade e impede nota acima de 84 até resolver. Ausência de cache nêo penaliza.
- Rotina mensal com duas execuções devidas evidenciadas ganha crédito de repetiçêo; job diário recém-configurado sem execuções, nêo.
