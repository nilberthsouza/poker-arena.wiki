## Multimesas
- Até 6 mesas, cada uma com formato e dificuldade próprios.
- 20 s por ação mais um banco de 60 s por mesa, que repõe 1 s por decisão. Ao estourar: check, se possível; senão fold.
- Fechar uma mesa no meio da mão encerra a mão com check ou fold, e ela é registrada.

| Tecla | Ação |
|---|---|
| F / C / R | fold, check ou call, apostar ou aumentar |
| Q / W / E | ½ pote, ¾ pote, pote |
| N | próxima mão |
| 1 a 6 | escolher a mesa |
| Espaço | próxima mesa da fila |

## Estatísticas
As mãos ficam em um banco SQLite no próprio computador. A sessão vai do primeiro sentar até fechar todas as mesas.

VPIP, PFR, 3-bet, fold ao 3-bet, limp, roubo de blinds, flops vistos, c-bet no flop e no turn, fold à c-bet, donk bet, check-raise, agressividade, showdown e resultado por posição, com filtros por sessão, modalidade e dificuldade.

**Pontos de atenção** aparecem só com 30 ou mais oportunidades no mesmo formato. As faixas de referência são aproximadas; contra os bots, desviar delas pode dar lucro.

## API
- `GET /api/sessions`
- `GET /api/stats?session=&players=&level=`
