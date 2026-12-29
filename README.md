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
- `notebooks/02_blast_Tfu_2470.ipynb`: testa por BLAST se Tfu_2470 é uma esterase.
- `dados/ncbi/` e `dados/uniprot/`: registos descarregados (cache).
- `dados/sequencias/`: FASTA dos genes e das proteínas, e tabela resumo.
- `dados/blast/`: resultados do BLAST (cache) e versões usadas.

Os notebooks leem a cache quando ela existe. Para descarregar tudo de novo, apague `dados/`
e execute os notebooks por ordem.

Só para repetir o BLAST é preciso instalar o
[BLAST+](https://blast.ncbi.nlm.nih.gov/doc/blast-help/downloadblastdata.html)
(`sudo apt install ncbi-blast+` ou `conda install -c bioconda blast`) e ter cerca de 2 GB livres.

## Uso de assistentes de IA

Os notebooks 01 e 02 e a estrutura inicial do repositório foram escritos com o Claude (Anthropic).
Este uso deve constar da secção de Créditos do portfólio.
