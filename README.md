# Análise de Estratégias Vencedoras no Jogo da Convexidade $P_3$ em Grafos *Caterpillar*

Ferramenta computacional em Python desenvolvida para o Trabalho de Conclusão de Curso (Ciência da Computação — UFC, *Campus* Russas, 2026) de **Rafael Freitas Dantas**.

O projeto implementa e analisa o *Closed Hull Game* (CHG) na convexidade $P_3$ sobre grafos *caterpillar* sob convenção normal: dois jogadores (**Alice** e **Bob**) alternam escolhendo vértices livres; qualquer vértice externo com 2 ou mais vizinhos infectados é incorporado automaticamente pelo fechamento convexo $P_3$, e vence quem realizar a última jogada válida.

---

## Funcionalidades

- **Grafos *caterpillar* (`src/p3game/grafos.py`):** gera qualquer topologia a partir da assinatura $L = (l_1, \dots, l_k)$, incluindo a família regular $C(m, 2)$ com $L = (0, 2, \dots, 2, 0)$.
- **Fecho convexo $P_3$ linear (`src/p3game/convexidade.py`):** calcula propagações em cascata em tempo $O(n)$ via Busca em Largura (BFS) sobre máscaras de bits (*bitmask*).
- **Motor do jogo e Minimax (`src/p3game/jogo.py`, `src/p3game/minimax.py`):** resolve exatamente partidas via **Minimax** com **poda alfa-beta**, **tabela de transposição (memoização)** e reconstrução da variação principal (sequência ótima de lances).
- **Interface gráfica (`src/p3game/jogar_matplotlib.py`):** janela interativa em **Matplotlib** para jogar como **Alice** (vermelho) contra a IA **Bob** (azul), destacando nós livres (cinza) e propagados por fecho $P_3$ (dourado).
- **Linha de comando (`src/main.py`):** executa partidas interativas, analisa assinaturas específicas e roda experimentos em lote expandindo a espinha $m$.

---

## Requisitos

- **Python 3.9+** (testado em Python 3.14; no Windows use `py` caso `python` não esteja no `PATH`).
- **Git** para clonar o repositório.
- **Dependência Python:** `matplotlib>=3.5.0` (listada em [`requisitos.txt`](requisitos.txt), necessária para o modo gráfico `--jogar`; requer suporte gráfico/Tkinter no sistema para abrir a janela).

---

## Download e Instalação

```bash
# 1. Clonar o repositório e acessar a pasta
git clone https://github.com/faeldantas/TCC-minimax-jogo-convexidade-p3.git
cd TCC-minimax-jogo-convexidade-p3

# 2. (Opcional, recomendado) Criar e ativar ambiente virtual
python -m venv .venv
# Windows (PowerShell): .\.venv\Scripts\Activate.ps1
# Linux / macOS:        source .venv/bin/activate

# 3. Instalar dependências
pip install -r requisitos.txt
```

> **Nota (Windows):** caso `python` ou `pip` não sejam reconhecidos, utilize `py` e `py -m pip` nos comandos acima e abaixo.

---

## Como Usar

### Jogar contra a IA (Matplotlib)

Clique nos vértices livres (cinzas) para jogar como Alice contra a IA Minimax (Bob):

```bash
# Caterpillar padrão C(2, 2) -> L = (0, 2, 2, 0)
python src/main.py --jogar

# Grafo de referência do TCC (10 vértices) -> L = (0, 2, 0, 1, 1, 0)
python src/main.py --jogar -a "0,2,0,1,1,0"
```

### Experimentos e Análise Ótima (Terminal)

```bash
# Avaliar um grafo específico exibindo a sequência ótima de lances
python src/main.py -a "0,2,0,1,1,0" --trilha

# Expandir caterpillars regulares C(m, 2) de m = 1 até m = 8
python src/main.py --m-max 8 --trilha

# Alterar quantidade de pernas (-p) e intervalo de espinha
python src/main.py -p 2 --m-min 1 --m-max 6

# Ver todas as opções disponíveis
python src/main.py --help
```

*(Durante experimentos longos, pressione `Ctrl + C` para interromper a qualquer momento.)*

---

## Como Testar

Execute a suíte de testes unitários (`unittest`) para validar a construção dos grafos, a propagação $P_3$, o algoritmo Minimax e o layout gráfico:

```bash
python -m unittest discover -s tests -v
```

Ou execute os módulos de teste separadamente:

```bash
python tests/test_core.py
python tests/test_jogar_matplotlib.py
```
