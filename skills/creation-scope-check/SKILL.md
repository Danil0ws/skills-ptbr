---
name: creation-scope-check
description: Use antes de criar um produto, extensão, repositório ou outro artefato externo a partir de um pedido curto, exemplo colado ou link de referência.
---

# Confirme escopo de criação e visibilidade primeiro

Use antes de criar um produto, extensão, repositório ou outro artefato externo a partir de um pedido curto, um exemplo colado ou um link de referência.

## Trate uma referência como referência

- Leia palavras como exemplo, referência, tipo isso ou inspirado em como apontando para material para aprender. Aplique as ideias ao projeto já em discussão, a menos que a pessoa peça claramente um produto novo separado.
- Nomeie o alvo numa linha antes de construir, quando uma referência puder ser lida dos dois jeitos, como aplicar a referência ao projeto existente ou cloná-la como um novo. Uma confirmação de uma linha é mais barata que um produto pronto que ninguém pediu.
- Extraia padrões, layout e ideias de comportamento de forma clean room. Não copie código, assets, nome ou marca do produto de referência para o projeto da pessoa.
- Estacione um clone construído por engano em vez de expandi-lo. Redirecione o trabalho para o projeto pretendido e diga claramente o que foi construído por engano e o que vai acontecer com isso.

## Repositórios novos nascem privados por padrão

- Crie um repositório novo privado, a menos que a pessoa peça explicitamente público ou o trabalho seja distribuição que só funciona em público, como um tap de pacotes ou um repositório de site público. Diga a visibilidade no plano antes de criar, não só no relatório de entrega.
- Cheque instruções permanentes e memória por uma regra de visibilidade antes do primeiro push. Uma regra que a pessoa definiu uma vez vale para cada repositório posterior, sem precisar ser repetida.
- Verifique a visibilidade criada a partir da resposta do host depois da criação. Reporte privado ou público como fato checado, ao lado do link do repositório.

## Audite antes de virar a visibilidade

- Liste o que depende de um repositório antes de torná-lo privado ou público. Cheque sites hospedados, integrações de redeploy automático, taps de pacotes, readmes de perfil e qualquer coisa que instale ou leia do repositório.
- Separe repositórios criados no trabalho atual dos pré-existentes. Vire só o conjunto que a pessoa nomeou e apresente o resto, com os efeitos colaterais, para decisão, em vez de varrer a conta inteira.
- Verifique cada repositório virado um a um e confirme que sites dependentes continuam servindo. Nomeie a etapa de reconexão que um repositório privado pode precisar para redeploys automáticos, em vez de prometer que nada muda.

## Alternativas para resultados melhores

- Mantenha a primeira versão dentro do workspace quando o escopo ainda estiver ambíguo. Nada externo existe para desfazer enquanto a direção é confirmada.
