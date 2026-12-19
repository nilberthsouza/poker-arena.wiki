## Produto
- **RN01** Somente fichas fictícias. Sem dinheiro real e sem integração com salas de poker.
- **RN02** Nome e visual próprios.

## Mão
- **RN10** De 2 a 10 jogadores no motor; nas telas, heads-up e 6-max.
- **RN11** Heads-up: o botão paga o small blind, age primeiro antes do flop e por último depois.
- **RN12** Três ou mais: small blind à esquerda do botão, big blind em seguida.
- **RN13** Ações: fold, check, call, bet, raise e all-in. Não se desiste quando o check é possível.
- **RN14** Aumento mínimo igual ao último aumento completo (no início, o big blind).
- **RN15** All-in menor que um aumento completo não reabre a ação para quem já agiu.
- **RN16** Só há aumento se algum adversário puder responder com mais fichas que a aposta atual.
- **RN17** Big blind all-in por menos que o blind: pagar ainda custa o big blind cheio.
- **RN18** Aposta não coberta volta para quem apostou.
- **RN19** Cada pote lateral é dividido à parte; fichas ímpares, uma a uma, a partir da esquerda do botão.
- **RN20** O total de fichas nunca muda dentro de uma mão.

## Mesa e bots
- **RN30** Um bot recebe somente o que um jogador veria no lugar dele.
- **RN31** O bot sempre devolve uma ação válida; em falha, check ou fold.
- **RN32** Cartas de adversários só vão para a tela no showdown, e só de quem não desistiu.
- **RN33** Blinds 50/100 e stack inicial de 10.000.
- **RN34** Quem começa uma mão com menos de 1 big blind recebe recompra até o stack inicial.
- **RN35** O botão avança um assento a cada mão.
- **RN36** Dificuldades disponíveis: fácil e médio.

## Planejadas
- **RN40** Cada mesa tem estado independente.
- **RN41** Ao estourar o tempo: check, se possível; senão fold.
- **RN42** Força de bot medida em bb/100 com intervalo de confiança.

## Diferenças em relação ao PokerKit
Em RN15, RN17 e RN19 o PokerKit se comporta de outra forma, e quando ninguém mais pode responder ele ainda pede um check. O teste de comparação trata esses casos.
