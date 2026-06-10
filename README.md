# Validador Formal em Três Níveis

**Disciplina:** Modelagem Computacional  
**Professor:** Dr. José Jairo de S. e Silva — Universidade Positivo  
**Integrantes:** Alysson Souza, Matheus Urban e Vinícius Madeira  
**Tema:** Validador de cadastro, fórmulas e integridade (Tema 1)
Link vídeo Youtube: https://youtu.be/usxU2T0XtVQ
---

## Descrição

Sistema de validação formal com três reconhecedores, um para cada nível da Hierarquia de Chomsky:

| Nível | Linguagem | Modelo | Problema |
|-------|-----------|--------|----------|
|    LR | Regular   | DFA    | CPF no formato `ddd.ddd.ddd-dd` |
|   LLC | Livre de Contexto | PDA | Parênteses e colchetes balanceados |
| R     | Recursiva | MT | Cópia de cadeia `L = {w#w \| w ∈ {0,1}*}` |

Cada reconhecedor é uma implementação manual do autômato correspondente estados, alfabetos, estado inicial, estados finais e função de transição declarados explicitamente como dicionários e conjuntos Python. O módulo `re` não é utilizado como engine de aceitação.

---

## Estrutura

```
validador_formal/
├── README.md
├── requirements.txt
├── src/
│   ├── regular.py           # Reconhecedor LR (DFA — CPF)
│   ├── livre_contexto.py    # Reconhecedor LLC (PDA — balanceamento)
│   ├── recursiva.py         # Reconhecedor R (MT — w#w)
│   ├── testes.py            # Bateria integrada de testes
│   └── gerar_diagramas.py   # Gera diagramas .png/.dot via Graphviz
├── testes/
│   ├── testes_regular.txt
│   ├── testes_livre_contexto.txt
│   └── testes_recursiva.txt
├── diagramas/
│   ├── dfa_regular.png
│   ├── pda_livre_contexto.png
│   └── mt_recursiva.png
└── relatorio/
    └── relatorio.pdf
```

---

## Instalação

### Dependências do sistema

O Graphviz precisa estar instalado no sistema operacional para gerar os diagramas:

```bash
# macOS
brew install graphviz

# Ubuntu/Debian
sudo apt-get install graphviz

# Windows
winget install graphviz
```

### Com UV (melhor do que o PIP, caso não tenha o UV instalado, por favor acessar documentação do UV)

```bash
# 1. Clone o repositório
git clone https://github.com/SEU_USUARIO/validador_formal.git
cd validador_formal

# 2. Crie o ambiente virtual com UV
uv venv .venv

# 3. Ative o ambiente
source .venv/bin/activate        # macOS/Linux
# .venv\Scripts\activate         # Windows

# 4. Instale as dependências
uv add -r requirements.txt
```

### Com pip (alternativa)

```bash
git clone https://github.com/SEU_USUARIO/validador_formal.git
cd validador_formal
pip install -r requirements.txt
```

---

## Execução

### Bateria completa de testes, comando único

```bash
python src/testes.py
```

Saída esperada: **34/34 testes passando** (11 DFA + 12 PDA + 11 MT).

### Execução individual de cada reconhecedor

```bash
# DFA — valida CPF no formato ddd.ddd.ddd-dd
python src/regular.py "123.456.789-00"     # ACEITA
python src/regular.py "12.34.56-78"        # REJEITA

# PDA — verifica balanceamento de parênteses e colchetes
python src/livre_contexto.py "((x+y)*z)"  # ACEITA
python src/livre_contexto.py "([)]"        # REJEITA

# MT — decide se a cadeia pertence a L = {w#w | w ∈ {0,1}*}
python src/recursiva.py "101#101"          # ACEITA
python src/recursiva.py "101#100"          # REJEITA
```

### Gerar diagramas

```bash
python src/gerar_diagramas.py
# Saída: diagramas/dfa_regular.png, pda_livre_contexto.png, mt_recursiva.png
```

---

## Resultados dos Testes

| Nível | Modelo | Casos | Acertos | Passos Mín | Passos Máx | Média | Complexidade |
|-------|--------|-------|---------|------------|------------|-------|--------------|
| Regular (LR) | DFA | 11 | 11 (100%) | 0 | 15 | 11,0 | O(n) linear |
| Livre de Contexto (LLC) | PDA | 12 | 12 (100%) | 1 | 9 | 3,6 | O(k) por delimitadores |
| Recursiva (R) | MT | 11 | 11 (100%) | 3 | 44 | 17,5 | O(n²) quadrático |

---

## Exemplos de Saída

**DFA — CPF válido:**
```
DFA — CPF  |  Entrada: '123.456.789-00'
Passo  Estado Antes   Símbolo   Estado Depois
1      q0             '1'       q1
...
14     q13            '0'       q14
Passos totais : 14
Resultado     : ACEITA ✓
```

**MT — w#w:**
```
MT — w#w  |  Entrada: '101#101'
Passo   Estado     Lê    Descrição Instantânea (ID)
1       q0         '1'   q0[1]01#101
...
45      qACEIT     'B'   BYXY#YXYqACEIT[B]
Passos totais : 44
Resultado     : ACEITA ✓
```

---

## Hierarquia Confirmada

```
L(DFA) = L(NFA) = L(ER)  ⊊  L(PDA) = L(GLC)  ⊊  L(MT decisor)
```

- O **DFA** não possui memória — resolve CPF, não resolve aninhamentos arbitrários.  
- O **PDA** possui pilha LIFO — resolve balanceamento, não resolve igualdade entre partes separadas.  
- A **MT** possui fita bidirecional — resolve w#w, com complexidade O(n²).
