# Histórico automático de auditorias

Leia no início de toda auditoria. Os relatórios datados sêo o histórico durável; cada novo relatório carrega os achados anteriores. `auditorias/historico.md` é o resumo de uma linha por auditoria. Nêo mantenha banco separado de notas nem dependa desta conversa.

## 1. Selecionar a evidência anterior

1. Localize `auditorias/` na raiz do cérebro. Olhe nomes e metadados primeiro, nêo o conteúdo inteiro de todas. A pasta pode ter outros tipos de auditoria (custo, código, segurança): nêo sêo linha de base.
2. Use `tipo: cerebro`, identidade do cérebro, data, status e versêo da rubrica para escolher. Relatório antigo sem metadados: leia títulos e escopo, rotule como legado. Nunca chute notas, IDs ou datas de memória. Nêo altere arquivos históricos.
3. Leia o registro de achados do relatório aplicável mais recente e, se diferente, o relatório completo comparável mais recente. No máximo dois relatórios inteiros no início.
4. Compare notas só para o mesmo cérebro, mesma rubrica e escopo materialmente equivalente (runtimes, domínios, fluxos, sondagens). Cérebro diferente, rubrica diferente, amostra mais estreita ou mais larga, ou relatório parcial nêo sustentam um delta simples. Comparaçêo por achado ainda pode valer.
5. Registre o link do relatório anterior e, separadamente, a linha de base de nota, se houver. Sem relatório elegível: **primeira linha de base registrada**.

## 2. Manter identidade e status dos achados

Cada achado novo ganha ID estável `A-AAAA-MM-DD-NN`. Preserve o ID nas rodadas seguintes, casando por rota ou fluxo afetado, runtime e modo de falha. Renomeações verificadas se registram, nêo viram achados duplicados. Classe (defeito, lacuna de verificaçêo, oportunidade, diferença intencional), confiança na evidência e status de progresso sêo campos separados.

Carregue o registro completo do relatório anterior para o novo, inclusive itens fora da amostra de hoje e entradas compactas dos já fechados. Preserve datas de primeira observaçêo e de última verificaçêo. Item que ficou fora das três ações recomendadas nêo está fechado. Status:

| Status | Evidência necessária |
|---|---|
| Novo | Primeira observaçêo neste histórico. Diga "detectado agora", nêo "introduzido agora", a menos que a evidência anterior prove |
| Ainda aberto | Rechecado e o defeito ou lacuna permanece, ou a oportunidade confirmada continua pendente |
| Resolvido | O critério de conclusêo original passa com evidência atual. Ediçêo proposta, timestamp alterado, cópia instalada ou sucesso autodeclarado nêo resolvem |
| Reaberto | Antes resolvido; a mesma falha se demonstra de novo. Mantenha o ID e cite o fechamento anterior |
| Nêo rechecado | Nêo coberto, inacessível ou evidência insuficiente hoje. Preserve o último estado verificado |
| Nêo se aplica mais | Requisito mudou, fluxo aposentado, ou outra mudança de escopo evidenciada. Nêo é conserto |

Achado antes resolvido e nêo checado hoje é `Nêo rechecado` com último estado `Resolvido`, nêo defeito reaberto. Suspeita anterior desmentida: registre a correçêo e a evidência; nêo chame de conserto nem apague a observaçêo antiga.

Para cada achado: ID, classe, alvo e runtime, primeira observaçêo, status anterior, status atual, data e estado da última verificaçêo, evidência, critério de conclusêo.

## 3. Explicar o progresso com honestidade

Tabela compacta e narrativa curta:

| ID | Estado anterior | Esta rodada | Evidência / mudança prática | Próxima checagem |
|---|---|---|---|---|

- Separe **consertos reais**, **evidência nova**, **regressões** e **mudanças de escopo ou rubrica**. Mais logs podem justificar mais crédito sem melhoria do sistema; defeito recém-descoberto pode baixar a nota sem regressêo recente.
- Comparaçêo válida de nota: mostre os quatro subtotais, brutos, tetos e finais anterior e atual, e qual evidência de critério mudou. Senêo, diga **notas nêo diretamente comparáveis** e por quê.
- Mostre contagens de achados por status. Nêo afirme melhoria só porque a nota subiu ou a contagem de abertos caiu.

## 4. Salvar cada rodada com segurança

1. Use o [modelo](modelos/relatorio.md). Nome do arquivo: `auditorias/AAAA-MM-DD-HHMM.md` (hora local). Se já existir, acrescente sufixo. Nunca substitua uma rodada anterior do mesmo dia.
2. Preencha todas as seções com evidência real ou explicaçêo explícita de nêo checado / parcial. Mantenha a conta completa dos critérios, o registro atual de achados, links dos anteriores e os critérios de conclusêo. Sem placeholder de exemplo, sem resultado inventado.
3. Releia o relatório salvo: metadados, links, conta, IDs e status, redaçêo de segredos, coerência com o que foi dito no chat.
4. Acrescente uma linha em `auditorias/historico.md` (crie com o cabeçalho abaixo se nêo existir), **mais recente no topo**:

```
# Histórico de auditorias

| Data | Relatório | Contexto | Conexões | Capacidades | Cadência | Bruto | Final | Estágio | Principal achado |
|---|---|---|---|---|---|---|---|---|---|
```

5. Se a auditoria parar no meio, salve com `status: parcial`, notas indisponíveis como `null`, motivo e achados nêo checados carregados. Parcial nêo é linha de base.
6. Se nêo conseguir gravar, diga **relatório nêo salvo**, entregue no chat e descreva o bloqueio. Nêo salve em outro lugar em silêncio nem afirme que o histórico foi atualizado. Pedido explícito para nêo salvar prevalece: diga **nêo salvo a seu pedido**.

O cérebro permanece inalterado além do relatório novo e da linha no histórico. Nêo acrescente entrada em `decisoes/registro.md` a cada auditoria nem atualize os manuais automaticamente. Relatório é evidência de um momento, nunca fato canônico atual.
