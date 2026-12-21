---
name: flight-watch-fallback
description: Use quando uma vigia recorrente de passagens checa as mesmas rotas em agendamento e só alerta abaixo de um teto, para nunca ficar um dia cego por falha de fonte.
---

# Dê uma fonte reserva às vigias recorrentes de passagens

Use quando uma vigia recorrente de passagens checa as mesmas rotas em agendamento e só alerta abaixo de um teto, em vez de reservar uma viagem agora.

## Configure as duas fontes desde o início

- Nomeie uma fonte primária e uma fonte reserva independente quando a vigia for criada, cobrindo as mesmas rotas, datas, cabine, viajantes e tetos de alerta.
- Escreva o gatilho da reserva na própria definição da vigia, para uma rodada agendada não precisar de aprovação nova para usá-la. Erro, timeout ou conjunto vazio de preços da fonte primária depois de uma nova tentativa é o gatilho.
- Mantenha a reserva dentro do escopo aprovado. Checar preços numa segunda fonte nunca autoriza comprar, reservar ou começar checkout.

## Rode a reserva na mesma checagem

- Rode a reserva na mesma checagem agendada quando a fonte primária falhar, em vez de reportar um dia cego e esperar a próxima rodada.
- Aplique os mesmos tetos aos preços da reserva e rotule cada preço com sua fonte e o horário da checagem. Confirme um preço flexível ou "a partir de" com uma busca de data exata antes de alertar, qualquer que seja a fonte que o encontrou.
- Preserve a regra de silêncio da vigia. Uma checagem reserva que não encontra nada abaixo do teto fica em silêncio, exatamente como uma checagem primária que não encontra nada.

## Reporte a falha com honestidade

- Só reporte uma checagem falhada quando as duas fontes falharem na mesma rodada. Diga claramente que nenhum preço foi verificado, o que não é evidência de que as passagens não caíram.
- Dê os últimos preços válidos, com data e fonte, ao reportar uma falha dupla, rotulados como últimos válidos, e não como atuais.
- Proponha adicionar uma reserva na primeira falha repetida da fonte primária quando uma vigia antiga não tiver uma, em vez de deixar dias cegos acumularem até a pessoa pedir.

## Fontes

- [Google Flights](https://www.google.com/travel/flights) para uma leitura independente de passagens quando uma fonte conectada falhar. Leve as rotas, datas, cabine e número de viajantes exatos e verifique o total de ida e volta antes de comparar com o teto.

## Alternativas para resultados melhores

- Alterne a fonte primária numa cadência mais lenta quando as duas fontes funcionarem, para uma lacuna silenciosa de cobertura numa fonte aparecer contra a outra.
