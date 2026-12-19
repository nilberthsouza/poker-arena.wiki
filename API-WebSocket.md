Endereço: `ws://localhost:8000/ws`. Uma conexão corresponde a uma mesa. Conexões vindas de páginas de outros sites são recusadas.

## Do cliente
| Mensagem | Exemplo |
|---|---|
| Criar mesa | `{"type":"create","players":6,"level":"facil"}` |
| Sentar | `{"type":"sit"}` |
| Agir | `{"type":"action","action":"raise","amount":350,"hand":3}` |
| Próxima mão | `{"type":"next_hand"}` |

`players`: 2 ou 6. `level`: `facil` ou `medio`. `action`: `fold`, `check`, `call`, `bet`, `raise`, `all_in`. Em `bet` e `raise`, `amount` é o total apostado na rodada. `hand` é o número da mão atual.

## Do servidor
| Mensagem | Conteúdo |
|---|---|
| `created` | `tableId` |
| `state` | `hand`, `street`, `over`, `button`, `actor`, `board`, `pot`, `seats`, `legal`, `results`, `history` |
| `error` | `message` |

O jogador é sempre o assento 0. `legal` só vem preenchido na vez dele: `types`, `toCall`, `minRaiseTo`, `maxRaiseTo`, `currentBet`.
