```mermaid
flowchart LR
  web["web (React)"] <-->|WebSocket| server["server (FastAPI)"]
  server --> bots
  server --> engine
  bots --> engine
  eval["eval (arena)"] --> bots
  eval --> engine
```

| Pasta | Responsabilidade | Principais arquivos |
|---|---|---|
| `engine/` | regras do jogo, sem rede nem interface | `cards.py`, `evaluator.py`, `hand.py` |
| `bots/` | visão do jogador e níveis | `base.py`, `easy.py`, `medium.py` |
| `eval/` | partidas entre bots | `arena.py` |
| `server/` | estado da mesa e API | `session.py`, `app.py` |
| `web/` | interface | `App.tsx`, `Table.tsx`, `ActionBar.tsx`, `History.tsx` |

## Decisões
- Um motor só para o jogo e o treino.
- `Hand` representa uma mão; `TableSession` cuida da sequência de mãos.
- Cartas são inteiros de 0 a 51 (`valor * 4 + naipe`).
- O servidor é quem esconde as cartas; a interface nunca as recebe antes da hora.
- TypeScript fixado na série 5.

## Planejado
`training/` para CFR e Deep CFR e `models/` (fora do Git) para os modelos.
