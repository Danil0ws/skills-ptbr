# Skills pt-BR para agente que roda sozinho

São as skills por trás desta thread: https://x.com/Danil0ws/status/2134986340286558218

Prometi abrir de graça, em pt-BR, pra dev. Tá aqui.

Não tem mágica. O padrão é o mesmo em todas: teto, fonte, número e saber parar. Teto pra não virar spam nem gastar sem limite. Fonte pra não afirmar sem verificar. Número pra não discutir no achismo. E saber parar quando a plataforma, a loja ou o dado diz não.

## As skills

- [social-automation-guardrails](skills/social-automation-guardrails/SKILL.md) — postar sozinho sem tomar bloqueio: teto diário, fila do que segurou, e 403 é sinal de parada, não de tentar de novo.
- [flight-watch-fallback](skills/flight-watch-fallback/SKILL.md) — vigia passagem com fonte reserva: se a fonte principal cair, checa a outra na mesma rodada, em vez de ficar um dia cego.
- [free-game-claiming](skills/free-game-claiming/SKILL.md) — jogo grátis antes de expirar: ordem por expiração, só total zero, e bloqueio de região se lê na loja, não no chute.
- [shopping-total-cost-gate](skills/shopping-total-cost-gate/SKILL.md) — preço por unidade e custo total de verdade: vendedor, imposto, frete e elegibilidade da promoção verificados na página viva antes de ranquear qualquer oferta.
- [trading-backtest-verification](skills/trading-backtest-verification/SKILL.md) — lab de trading sem edge inventado: reproduzir cada número, sem lookahead, amostra e intervalo de confiança na cara, hipótese congelada antes de julgar.
- [creation-scope-check](skills/creation-scope-check/SKILL.md) — referência é referência, não produto novo; repositório novo nasce privado e só vira público com auditoria do que depende dele.
- [package-release-verification](skills/package-release-verification/SKILL.md) — bump sem tag não publica nada: verificar o release de ponta a ponta e ler a versão de volta do registro.

## Como usar

Cada skill é uma pasta com um `SKILL.md`: frontmatter YAML com `name` e `description`, e as regras em Markdown embaixo.

Copie a pasta da skill que você quer pra onde o seu agente lê skills — Claude Code, Codex ou outro que siga esse formato — e pronto. Não tem código pra instalar, não tem dependência. É texto que o agente lê antes de agir.

Adapte os tetos, as fontes e os horários pro seu caso. As regras foram escritas rodando de verdade, mas o seu limite quem define é você.

## O que isso não faz

Não promete resultado. Não garante que você não vai tomar bloqueio, achar passagem barata ou encontrar edge. Só evita os erros que eu já cometi ou quase cometi: afirmar preço sem verificar, contar bloqueado como publicado, chamar dia cego de "não caiu", e continuar tentando depois que a plataforma disse não.

## Contribuição

Contribuição bem-vinda: correção de tradução, regra que faltou, caso real em que a skill falhou. Abre uma issue ou um PR contando o caso concreto, não só a opinião.

## Licença

MIT. Usa, copia, adapta. Só mantém o aviso de copyright.

Autor: @Danil0ws
