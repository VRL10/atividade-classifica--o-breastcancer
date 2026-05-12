# Classificação Dry Beans (KNN do zero)

Este projeto usa o dataset **Dry Beans** do Kaggle, exporta para CSV, divide em treino/validação/teste e executa um KNN implementado “na mão” no notebook.

## Requisitos

- Python 3
- VS Code com suporte a Jupyter

## 1) Criar e ativar ambiente virtual

Na pasta do projeto:

```bash
python3 -m venv venv
source venv/bin/activate
```

Atualize o `pip` (recomendado):

```bash
python -m pip install --upgrade pip
```

## 2) Instalar dependências

Com a `venv` ativada:

```bash
pip install -r requirements.txt
```

> Observação: para gerar os gráficos das matrizes de confusão, o notebook instala `matplotlib` (ou você pode instalar manualmente com `pip install matplotlib`).

## 3) Usar o kernel do Jupyter no VS Code

### Opção A — Abrindo o notebook e escolhendo o kernel

1. Abra o arquivo `jupyter.ipynb` no VS Code.
2. No canto superior direito do notebook, clique em **Select Kernel** (Selecionar Kernel).
3. Selecione o Python da sua `venv` (normalmente algo como `venv (Python 3.x)` ou o caminho `./venv/bin/python`).
4. Execute as células na ordem.

### Opção B — Se o kernel da `venv` não aparecer

Instale o kernel do IPython dentro da `venv`:

```bash
source venv/bin/activate
pip install ipykernel
python -m ipykernel install --user --name breastcancer-venv --display-name "breastcancer-venv"
```

Depois volte ao `jupyter.ipynb` e selecione o kernel **breastcancer-venv**.

## 4) Arquivos gerados

Ao executar o notebook, serão gerados:

- `dry_beans_full.csv` (base completa)
- `dry_beans_train_60.csv` (treino)
- `dry_beans_val_10.csv` (validação)
- `dry_beans_test_30.csv` (teste)
- `confusion_val.png` e `confusion_test.png` (imagens das matrizes de confusão)

Se o dataset ainda não estiver na pasta do projeto, o notebook tenta localizar arquivos como `dry_beans.csv`/`Dry_Bean_Dataset.xlsx` ou baixar automaticamente via `kagglehub`.
