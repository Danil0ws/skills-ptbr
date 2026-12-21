---
name: trading-backtest-verification
description: Use quando apresentar números de backtest de trading, para reproduzir cada número, evitar lookahead e não inflar amostra nem edge.
---

# Verifique números de backtest de trading antes de apresentar

Use quando apresentar números de backtest num guia, relatório ou tela de app, para cada número ser reproduzível e nenhuma afirmação passar do que a amostra sustenta.

## Reproduza cada número citado

- Recalcule cada número que você citar num guia, relatório ou tela de app com o motor atual no conjunto de dados declarado. Trate um número de um método antigo como um teste diferente e rotule com método e data.
- Rotule cada conjunto de resultados com praça, ativo, timeframe, contagem de candles, custo por lado, regra de saída e regra de divisão. Diga se a divisão é por candles, por tempo ou por entradas fechadas, porque o mesmo percentual significa amostras diferentes em cada regra.
- Exclua o candle ainda em formação de cada contagem, confirmação e estatística, ou rotule como excluído. Nunca deixe um candle em formação confirmar um padrão.
- Pare a coleta de dados num limite de taxa do provedor, como HTTP 429, e não tente de novo na mesma rodada. Rotule números de uma praça substituta como não comparáveis um a um com a praça original.

## Proteja contra lookahead e contagens infladas

- Confirme cada padrão ou nível só no candle em que ele se torna conhecível, ou depois. Congele a geometria dele nesse momento e cheque que nenhuma confirmação precede seu horário conhecido.
- Rode um teste de truncamento antes de chamar os resultados de limpos. Corte a série num candle anterior e verifique que o conjunto de eventos e os resultados até esse corte continuam idênticos, e que segmentos antigos continuam inalterados depois que candles posteriores chegam.
- Agrupe entradas sobrepostas que vêm do mesmo movimento e reporte a contagem independente ao lado da contagem bruta. Ofereça uma visão de uma posição por vez antes de apresentar totais, drawdown ou tamanho de amostra como evidência independente.
- Quando a pessoa exigir sem preço médio, imponha uma única posição aberta a qualquer instante. Nunca permita duas compras, duas vendas, ou uma compra e uma venda abertas ao mesmo tempo, porque isso é preço médio disfarçado.
- Só abra uma posição a favor da tendência predominante quando a pessoa pedir entradas só a favor da tendência. Determine essa tendência antes da confirmação, a partir de dados disponíveis naquele momento, da fonte de tendência declarada, como a inclinação do canal atual, sem lookahead. Quando a fonte de tendência mudar, substitua em todo lugar e recalcule, para nenhum critério superado sobreviver no gate, na legenda, nos rótulos ou nos relatórios. Não use inversão para fechar uma posição nem para abrir a oposta.
- Trate um sinal contra a tendência predominante como ignorado. Conte separadamente, rotule como contra a tendência, não dê marcador de entrada e mantenha fora de contagens, expectativa, score e replay.
- Trate tanto um sinal do mesmo lado quanto um sinal do lado oposto, enquanto uma posição estiver aberta, como ignorados. Conte e rotule cada um como ignorado, não dê marcador de entrada, mantenha fora da expectativa e do tamanho de amostra, e feche a posição aberta só pelo alvo, stop, saída por tempo ou regra de trailing dela.
- Verifique os invariantes de posição única e só a favor da tendência em séries reais antes da entrega. Confirme zero saídas por inversão, zero posições abertas contra a tendência predominante e nenhum instante com duas posições abertas. Aplique o mesmo gate a marcadores, listas, visões de hover e clique, filtros, exportações e replay, e recalcule cada contagem e expectativa citada sob a regra.
- Use um critério de tendência em todo lugar onde a tendência aparecer. Alinhe o gate de entrada, a legenda do gráfico, a visão de entradas e qualquer rótulo de feature ou regime à mesma definição, para uma visão de detalhe nunca contradizer o motivo de uma entrada ter sido aberta ou ignorada.
- Sinalize geometrias extremas em vez de incluí-las na média em silêncio. Dê às entradas extremas de risco excluídas um status próprio em listas e exportações.

## Meça cada sinal sozinho quando pedirem por indicador

- Meça um tipo de sinal por vez, com uma régua compartilhada dentro dessa comparação. Reporte contagem fora da amostra, taxa de acerto, expectativa, profit factor, drawdown e um intervalo de confiança para cada tipo, subtipo e direção.
- Rotule a régua onde quer que números de uma régua diferente aparecerem ao lado deles. Não apresente duas abas ou métodos como comparáveis quando as regras de entrada, alvo, invalidação ou custo diferirem.
- Nunca apresente a interseção de sinais medidos separadamente como um setup testado. Diga claramente que o bloco combinado não foi testado fora da amostra quando só as partes dele foram medidas.
- Separe taxa de acerto de expectativa em cada afirmação. Diga que ganhar mais vezes não é ganhar dinheiro quando um sinal ganha pouco e perde muito.
- Avise no lugar quando uma amostra for anedótica, quando um intervalo de confiança cruzar zero e quando muitos conjuntos de dados, regras ou custos tiverem sido comparados. Exija uma expectativa positiva com o intervalo excluindo zero, numa amostra adequada, antes de qualquer sugestão de tamanho de posição.
- Torne uma retração de Fibonacci uma entrada mensurável antes de contá-la, quando a pessoa perguntar se uma entrada de fibo paga. Defina a perna, os níveis de retração que qualificam, a confirmação e o gate de tendência, o alvo de projeção e o stop além do próximo nível, tudo conhecível na entrada. Reporte por ativo, com tamanho de amostra e expectativa, rotule se os números são dentro ou fora da amostra, e explique qualquer diferença de contagem entre a régua do indicador e a régua de entrada, em vez de deixar duas contagens diferentes para o mesmo nome sem explicação.
- Meça um padrão gráfico com e sem confirmação de candle como linhas separadas quando a pessoa perguntar se a confirmação ajuda. Quebre a linha confirmada por tipo de confirmação quando o tamanho de amostra permitir, mantenha a mesma régua de entrada, custo e gate, e inclua padrões sem amostra em vez de descartá-los.
- Meça rompimentos de níveis de pivô por nível, período e direção quando a pessoa pedir. Pegue níveis só do período anterior, defina um rompimento como um fechamento cruzando o nível por uma margem declarada, e reporte cada combinação com e sem confirmação na mesma régua.

## Use a unidade primária da pessoa e custos medidos

- Coloque pontos primeiro quando a pessoa declarar que a busca é por pontos, e não por dinheiro. Defina um ponto por ativo e praça antes de converter, confirme uma convenção de cotação ambígua que pode mudar cada número por um múltiplo, e aplique a definição a marcadores, cards, hover, relatórios, expectativa, drawdown e exportações, com R e percentual secundários.
- Confira na mão pelo menos uma conversão por ativo, da entrada à saída, incluindo custos em pontos. Rotule qualquer custo percentual assumido convertido em pontos como uma suposição, porque um custo percentual legado pode esmagar um spread real e inverter o sinal da expectativa.
- Rotule contexto de mercado medido com fonte, praça e horário, como spread, funding, open interest e volatilidade implícita. Mostre "sem fonte" claramente para um ativo que a fonte não cobre, e nunca aplique o spread de um ativo ou praça a outro ativo.
- Compare expectativa sob custo assumido e sob spread medido mais taxas e funding, lado a lado, quando os dois existirem. Declare qual componente de custo domina e não afirme que um filtro de contexto cria edge quando a expectativa dele continuar negativa ou o intervalo cruzar zero.
- Mantenha alavancagem fora da expectativa em pontos. Alavancagem muda margem por ponto e distância de liquidação em pontos, então reporte isso separadamente e cheque que o stop em pontos cabe dentro da distância de liquidação.
- Anexe o contexto de canal a cada entrada no momento da confirmação quando canais informarem entradas, como categoria, tipo, score, posição entre as bordas, distância em pontos até cada borda, tipo de evento e alinhamento. Meça expectativa por esse contexto separadamente, mantenha fora do score de entrada até ser testado, e exporte os canais ao lado das entradas para o contexto poder ser reproduzido.

## Congele hipóteses antes de julgá-las

- Trate as melhores fatias de uma varredura ampla como hipóteses post hoc, não como validação. Reporte quantas fatias foram comparadas ao lado de qualquer fatia vencedora, para o viés de seleção ficar visível na mesma visão do resultado.
- Congele um conjunto pequeno de hipóteses com data de início declarada, regras exatas de entrada, saída, custo e gate, e um gate de promoção definido antes, como amostra mínima, expectativa positiva na unidade primária, intervalo de confiança excluindo zero e consistência entre trimestres walk-forward. Histórico antes da data de congelamento é rotulado como histórico e nunca conta para o gate.
- Mantenha exploração separada de validação na interface e nas exportações. Uma visão de explorar pode ter cada indicador e cenário, rotulada dentro da amostra ou post hoc, enquanto as hipóteses congeladas e o gate ficam intocados por qualquer coisa encontrada lá.
- Nunca reotimize uma hipótese congelada no período que a julga. Uma mudança de regra começa uma hipótese nova, com uma nova data de congelamento, e a antiga mantém seu registro.
- Cheque se um score é monotônico antes de usá-lo como filtro. Reporte expectativa por faixa de score, por ativo e timeframe, e remova ou recalibre um score cujas faixas oscilam em vez de subir.
- Acumule funding e outros custos de manter posição sobre cada candle em que uma posição ficar aberta. Um snapshot de funding por entrada subestima o atrito em posições de vários candles.
- Nomeie um instrumento proxy como proxy onde quer que os números dele aparecerem, como um substituto tokenizado ou spot de um contrato futuro. Não apresente expectativa de proxy como expectativa do instrumento negociado.
- Reconcilie a unidade primária com R antes de apresentar qualquer um dos dois. Quando ponderar por volatilidade inverter o sinal contra pontos, diga claramente e lidere com a unidade primária que a pessoa escolheu.

## Apresente exportações e vereditos com honestidade

- Mostre um grupo sem amostra como sem amostra ou nulo em exportações e tabelas. Nunca formate um grupo vazio como retorno zero.
- Preencha o campo de entrada efetiva de cada entrada fechada nas exportações, incluindo visões de regra base e de uma posição.
- Atribua cada número do guia à fatia exata de onde veio, como todas as entradas ou o subconjunto filtrado. Reconcilie o guia com as tabelas ao vivo antes da entrega e corrija qualquer divergência na mesma resposta que apresentar o número corrigido.
- Lidere com o veredito honesto quando nenhuma configuração mostrar um edge robusto fora da amostra entre ativos e timeframes. Nomeie bolsões positivos pequenos como hipóteses, com o tamanho de amostra, não como edges descobertos, e mantenha recomendações de compra ou venda e promessas de lucro fora da apresentação.
- Mostre uma entrada ainda sem resultado como um plano, com o motivo de não ter saída, como aberta, não executada ou ainda em formação. Nunca invente uma saída para ela, e mantenha a saída real escondida no replay até o candle de fechamento.
- Dê a cada entrada um relatório próprio quando a pessoa pedir detalhe por entrada. Mostre um cabeçalho com ativo, timeframe, lado, padrão, horário, entrada, alvo, stop, score e tendência. Divida os critérios em colunas a favor e contra. Dê o valor medido e o limiar de cada critério nas duas colunas. Termine com o resultado ou o motivo de o sinal ter sido ignorado.
- Ofereça copiar e baixar esse relatório por entrada em Markdown. Mantenha como uma leitura dos critérios medidos. Não adicione recomendação de compra ou venda nem promessa de lucro.
- Inclua uma nota de definições numa exportação em massa entre ativos e timeframes, nomeando fontes, definições de ponto, suposições de custo, tetos de amostra e o aviso de dentro da amostra. Verifique que o arquivo abre e que as contagens de linhas por arquivo batem com a tela antes da entrega.
- Mostre esperado contra realizado lado a lado em cada relatório de entrada quando a pessoa pedir detalhe de backtest. Esperado é o plano conhecível na entrada, como entrada, alvo, stop, recompensa sobre risco e, para uma entrada de Fibonacci, o nível tocado e a perna de onde veio. Realizado é o motivo real da saída, o resultado na unidade primária da pessoa com R e percentual secundários, e a duração. Nunca preencha o lado esperado com valores só conhecidos depois da saída.

## Alternativas para resultados melhores

- Rode uma passagem de sensibilidade de custo a custo zero, padrão e dobro antes de comemorar qualquer edge, porque custo muitas vezes decide o sinal do resultado.
