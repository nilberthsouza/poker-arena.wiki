## M1 · Motor
| ID | Cenário | Regra | Verificação |
|---|---|---|---|
| TA01 | Ordem de ação em heads-up | RN11 | `test_heads_up_order` |
| TA02 | Ordem de ação em 6-max | RN12 | `test_six_max_order` |
| TA03 | Aumento abaixo do mínimo é recusado | RN14 | `test_minimum_raise` |
| TA04 | All-in curto não reabre a ação | RN15 | `test_short_all_in_does_not_reopen_action` |
| TA05 | Ninguém pode responder: só fold ou call | RN16 | `test_no_raise_when_nobody_can_respond` |
| TA06 | Big blind curto: call custa o blind cheio | RN17 | `test_short_big_blind_still_costs_a_full_big_blind_to_call` |
| TA07 | Todos desistem: sobra devolvida | RN18 | `test_fold_gives_pot_and_returns_uncalled_bet` |
| TA08 | Potes laterais | RN19 | `test_side_pots` |
| TA09 | Ficha ímpar à esquerda do botão | RN19 | `test_split_pot_odd_chip_goes_left_of_button` |
| TA10 | 20 mil mãos conferem com o PokerKit | RN20 | `test_random_hands_match_pokerkit` |

## M2 · Mesa jogável
| ID | Cenário | Issue | Verificação |
|---|---|---|---|
| TA20 | A visão do bot não tem cartas alheias | 6 | `tests/test_bots.py` |
| TA21 | Decisão inválida vira check ou fold | 6 | `tests/test_bots.py` |
| TA22 | Bot fácil joga centenas de mãos sem erro | 7 | `tests/test_bots.py` |
| TA23 | Médio vence o fácil com margem | 8 | `tests/test_bots.py` |
| TA24 | Criar mesa, sentar e agir por WebSocket | 9 | `tests/test_server.py` |
| TA25 | Nenhuma carta adversária antes do showdown | 9 | `tests/test_server.py` |
| TA26 | Jogar uma mão no navegador, com controle de aposta | 10 | manual |
| TA27 | Escolher dificuldade e jogadores | 10 | manual (heads-up médio e 6-max fácil) |
| TA28 | Histórico lista as mãos com as ações | 11 | manual |

A interface não tem testes automatizados; a CI apenas a compila.
