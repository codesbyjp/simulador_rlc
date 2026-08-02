# Simulador Numérico de Circuito RLC Série

Simulador em Python para estudar a resposta temporal de um circuito RLC série.

O projeto transforma a equação diferencial do circuito em um sistema de
primeira ordem e utiliza o método de Runge–Kutta de quarta ordem, RK4, para
calcular numericamente a carga e a corrente ao longo do tempo.

## Modelo físico

Para um circuito RLC série alimentado por uma fonte constante:

\[
L\frac{di}{dt}+Ri+\frac{q}{C}=V
\]

Como \(i=dq/dt\), o modelo é escrito no espaço de estados:

\[
\frac{dq}{dt}=i
\]

\[
\frac{di}{dt}=\frac{V-Ri-q/C}{L}
\]

O vetor de estado utilizado pelo simulador é:

\[
\mathbf{y}(t)=[q(t),i(t)]
\]

## Destaques técnicos

- Método RK4 implementado sem utilizar um resolvedor pronto.
- Separação entre modelo físico, método numérico e interface.
- Validação das entradas fornecidas pelo usuário.
- Tipagem estática nas funções e classes.
- Pré-alocação dos vetores NumPy usados na solução.
- Visualização da carga e da corrente com Matplotlib.

## Estrutura

| Caminho | Responsabilidade |
|---|---|
| `app.py` | Entrada, execução da simulação e gráficos |
| `engines/ode_solver.py` | Implementação genérica do RK4 |
| `engines/rlc_model.py` | Equações de estado do circuito RLC |
| `engines/__init__.py` | Inicialização do pacote |
| `README.md` | Documentação do projeto |

## Como executar

Requer Python 3.10 ou superior.

Depois de clonar ou baixar o repositório:

```bash
cd simulador_rlc
python -m venv .venv
```

No Windows:

```powershell
.venv\Scripts\activate
pip install numpy matplotlib
python app.py
```

No Linux ou macOS:

```bash
source .venv/bin/activate
pip install numpy matplotlib
python app.py
```

O programa solicitará:

- resistência em ohms;
- indutância em henrys;
- capacitância em farads;
- tensão da fonte;
- carga inicial;
- corrente inicial.

Ao final, serão exibidos os gráficos de \(q(t)\) e \(i(t)\).

## Configuração numérica

A implementação atual utiliza:

| Parâmetro | Valor |
|---|---:|
| Tempo inicial | 0 s |
| Tempo final | 10 s |
| Passo do RK4 | 0,001 s |

Esses valores estão definidos em `app.py`.

## Arquitetura

`RLCSeriesCircuit` representa apenas o modelo físico. A classe
`RungeKutta4Solver` recebe qualquer sistema compatível de equações diferenciais,
sem depender especificamente do circuito RLC.

O `app.py` conecta as duas partes, coleta as entradas e apresenta os resultados.

## Limitações e próximos passos

- A fonte de tensão é constante.
- O intervalo de tempo e o passo ainda estão fixos no código.
- Não há comparação automática com uma solução analítica.
- O projeto ainda não possui testes.
- Próximas evoluções podem incluir diferentes fontes, análise dos regimes
  subamortecido, criticamente amortecido e superamortecido, testes e exportação
  dos resultados.

## Autor

**João Paulo Benati Motta** — estudante de Engenharia Física na UFRGS, com
interesse em simulação numérica, circuitos e computação científica.
