## Requisitos
Python 3.11 ou mais novo e Node 24.

## Instalar e rodar
```bash
git clone https://github.com/nilberthsouza/poker-arena
cd poker-arena
python -m venv .venv
.venv\Scripts\activate          # Linux e macOS: source .venv/bin/activate
pip install -e .
npm --prefix web install
npm --prefix web run build
python -m server
```
Abra http://localhost:8000. O servidor só atende a própria máquina.

| Variável | Efeito | Padrão |
|---|---|---|
| `PORT` | porta do servidor | 8000 |
| `BOT_DELAY` | segundos entre as ações dos bots | 0.7 |

## Como jogar
1. Escolha heads-up ou 6-max e a dificuldade.
2. Na sua vez, use Fold, Check, Call, Bet ou Raise, ou All-in. Para apostar, ajuste o valor no controle, no campo ou nos atalhos ½ pote, ¾ pote e Pote.
3. Ao fim da mão, clique em "Próxima mão". O painel lateral guarda as últimas 20.

## Desenvolvimento
```bash
pip install -e ".[dev]"
pytest
ruff check .
npm --prefix web run dev   # com python -m server rodando em outro terminal
```
A comparação com o PokerKit joga 20 mil mãos; a suíte completa leva alguns minutos.
