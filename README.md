# LBGP03BF

Análise bioinformática de hidrolases de *Thermobifida fusca* YX (TaxID 269800).
Laboratórios de Bioinformática 2026/2027, Grupo 3.

Portfólio: [Padlet do grupo](https://padlet.com/manucunha2005/analise-bioinformatica-de-hidrolases-de-poliester-de-thermob-s026nwm3ug1z26uaiko1)

## Genes

| Locus tag | Nome usado no grupo |
|---|---|
| Tfu_0882 | TfCut1 |
| Tfu_0883 | TfCut2 |
| Tfu_2427 | TfCa |
| Tfu_2470 | esterase |

Os nomes TfCut1, TfCut2 e TfCa vêm da estirpe KW3. O notebook 01 compara as duas estirpes.

## Como executar

Requer Python 3.12 ou superior.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

O NCBI pede um email a quem usa a sua API. Pode ser definido antes de abrir o Jupyter,
sem o escrever no código: `export NCBI_EMAIL="..."` (Windows: `set NCBI_EMAIL=...`).

## Conteúdo

- `notebooks/01_obter_sequencias.ipynb`: obtém e verifica as sequências dos quatro genes.
- `dados/ncbi/` e `dados/uniprot/`: registos descarregados (cache).
- `dados/sequencias/`: FASTA dos genes e das proteínas, e tabela resumo.

O notebook lê a cache quando ela existe. Para descarregar tudo de novo, apague `dados/`.

## Uso de assistentes de IA

O notebook 01 e a estrutura inicial do repositório foram escritos com o Claude (Anthropic).
Este uso deve constar da secção de Créditos do portfólio.
