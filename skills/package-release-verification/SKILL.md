---
name: package-release-verification
description: Use quando publicar uma nova versão de um pacote ou ferramenta, para bump, tag, workflow de release e versão no registro concordarem antes de chamar de publicado.
---

# Verifique um release de pacote de ponta a ponta

Use quando publicar uma nova versão de um pacote ou ferramenta, para o bump, a tag, o workflow de release e a versão no registro concordarem antes de chamar de publicado.

## Leia o gatilho do release antes do bump

- Descubra o que realmente publica o pacote antes de mudar qualquer versão, como uma tag de versão, uma branch de release, um workflow manual ou um comando de registro. Um bump mergeado na branch principal não publica nada quando o workflow só dispara numa tag.
- Liste cada canal que o release alimenta, como o registro principal, um tap de gerenciador de pacotes, um manifesto de instalador e pacotes de sistema. Note quais canais são primários para a pessoa e quais são secundários, para uma falha secundária ser reportada em proporção.
- Cheque a versão publicada atual no registro e a última tag antes de escolher a próxima versão. Nunca reutilize uma versão ou tag que já saiu.

## Faça bump sem corromper outras versões

- Use o script de bump do projeto quando existir e leia o diff dele antes de commitar. Confirme que ele muda a versão do pacote em todo lugar que deve, e nada mais.
- Proteja contra campos parecidos. Uma versão de schema de manifesto, uma versão de formato, uma versão de protocolo ou uma versão de dependência não é a versão do pacote e precisa sobreviver ao bump intocada. Adicione uma checagem ao script quando ele já tiver reescrito um campo desses.
- Confirme que scripts mantêm o bit executável no controle de versão depois de editar ou mover. Um script que roda local e falha na integração contínua com erro de permissão geralmente perdeu esse bit.
- Rode os testes e o modo de checagem do script de bump antes do push, e leia o resultado da integração contínua do commit exato, em vez de supor que uma rodada local verde viaja junto.

## Publique e leia o registro de volta

- Faça push do commit e do gatilho do release juntos, como a tag de versão, na mesma atualização que a pessoa pediu. Não deixe uma branch principal com bump esperando uma tag que ninguém fez push.
- Acompanhe o workflow de release até o fim. Separe o job do registro primário dos jobs secundários de empacotamento e reporte cada estado claramente, em vez de um sucesso ou falha misturado.
- Leia a versão publicada de volta do registro, ou com o comando real de instalação, antes de chamar o release de pronto. Declare a versão, a tag, o resultado do workflow e a versão no registro no relatório.
- Diga quando um índice ou cache pode atrasar e dê o comando exato que a pessoa pode rodar para confirmar, em vez de apresentar uma instalação atrasada como release falhado ou uma tag com push como pacote publicado.
- Registre a regra de release onde o projeto a guarda, como bump mais tag em cada atualização, para a próxima atualização não depender de a pessoa lembrar de pedir.

## Alternativas para resultados melhores

- Automatize a tag a partir do commit de bump quando o projeto permitir, para versão e gatilho não poderem se desencontrar.
- Adicione uma etapa de ler o registro de volta ao próprio workflow de release, para um workflow que não publica nada falhar alto, em vez de ficar verde.
