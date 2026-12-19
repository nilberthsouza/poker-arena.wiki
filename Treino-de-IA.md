Ainda não implementado. Este é o plano.

## Por que CFR
O poker é um jogo de informação imperfeita. O aprendizado por reforço comum tende a produzir estratégias exploráveis. O CFR (*Counterfactual Regret Minimization*) aprende por auto-jogo, acumulando o arrependimento de cada decisão. Em jogos de dois jogadores e soma zero, a estratégia média converge para o equilíbrio de Nash. Com mais jogadores não há essa garantia, por isso o treino começa em heads-up.

## Etapas
1. CFR em Kuhn e Leduc Poker, para validar o algoritmo pela explorabilidade.
2. Abstração de cartas (por equity) e de tamanhos de aposta.
3. MCCFR em heads-up, com checkpoints: o bot difícil.
4. Deep CFR em PyTorch, validado em Leduc contra o CFR tabular: o bot expert.

## Avaliação
bb/100 com intervalo de confiança, mãos duplicadas e, para explorabilidade, cálculo exato em jogos pequenos e Local Best Response em heads-up.

## Referências
- Zinkevich et al. (2007), *Regret Minimization in Games with Incomplete Information*
- Lanctot et al. (2009), *Monte Carlo Sampling for Regret Minimization in Extensive Games*
- Brown et al. (2019), *Deep Counterfactual Regret Minimization*
- Brown e Sandholm (2019), *Superhuman AI for multiplayer poker*
- [PokerKit](https://github.com/uoftcprg/pokerkit), [OpenSpiel](https://github.com/google-deepmind/open_spiel), [RLCard](https://github.com/datamllab/rlcard)
