# Projeto-2
# Evaporador de Filme Descendente – Projeto 2

Este repositório reúne o código e as figuras do **Projeto 2**, sobre um **evaporador de filme descendente vertical com mudança de fase nos lados interno e externo**, baseado no artigo de **Fang, Li e Diao (2019)**.

Todo o desenvolvimento foi feito em **Google Colab** em Python.

---

## Organização

- `projeto2_falling_film.ipynb`  
  Notebook com todo o código usado no projeto (modelagem + gráficos).
- `figuras/` *(opcional)*  
  Pasta sugerida para salvar as imagens geradas para o relatório
  (itens 4A, 4B, 4C e 4D).

Se os nomes forem diferentes no seu repositório, ajuste aqui.

---

## Como usar (recomendado: Google Colab)

1. Abra o arquivo `.ipynb` no GitHub.
2. Copie o **código** das células (ou baixe o `.ipynb`).
3. No **Google Colab**:
   - Crie um novo notebook;
   - Cole o código nas células (ou faça upload do `.ipynb`);
   - Execute as células de cima para baixo.
4. As figuras são salvas com `plt.savefig(...)` e podem ser baixadas para colocar no relatório.

Dependências principais (já vêm instaladas no Colab):

```python
import numpy as np
import matplotlib.pyplot as plt
