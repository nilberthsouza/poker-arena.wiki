Todo bot implementa `decide(observation) -> Action`. A observação tem apenas o que um jogador veria. `safe_decide` troca uma decisão inválida ou com erro por check ou fold.

## Fácil
Olha só a força aparente da própria mão: aposta com mão forte, paga barato com mão fraca. Em 20% das decisões (`error_rate`) erra de propósito.

## Médio
1. Estima a equity por Monte Carlo (300 simulações) contra mãos aleatórias.
2. Aposta ou aumenta quando a equity está bem acima da divisão igual, com um limiar menor nas posições melhores.
3. Paga quando a equity supera as *pot odds* com uma margem, maior contra apostas grandes.

**Limitação:** supõe que o adversário tem uma mão qualquer, então não lê o que as apostas dele indicam.

## Arena
```bash
python -m eval.arena
```
Cada baralho é jogado duas vezes com os bots trocando de lugar, para reduzir a sorte. Medição registrada: médio x fácil, +282 ± 107 bb/100 em 2.000 mãos.

## Planejados
Difícil com MCCFR e expert com Deep CFR: veja [[Treino de IA]].
