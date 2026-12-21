# ExplAIn

Strumenti per capire come decide un'intelligenza artificiale: dalla scatola nera alla scatola di vetro.
Pagina del progetto: https://dopehubs.com/progetti/explain/

## Notebook

Notebook interattivi e semplici che spiegano le parti teoriche del progetto. Usano solo dati sintetici generati nel notebook: non scaricano nulla e girano su un portatile.

| # | notebook | di cosa parla |
|---|---|---|
| 0 | [Scatola nera e scatola di vetro](notebooks/00_scatola_nera_e_di_vetro.ipynb) | un modello giusto per il motivo sbagliato |
| 1 | [LIME e il lupo sulla neve](notebooks/01_lime_lupo_e_neve.ipynb) | LIME scritto da zero sul caso di Ribeiro et al. (2016) |
| 2 | [Integrated Gradients](notebooks/02_integrated_gradients.ipynb) | la formula, il numero di passi e i quattro assiomi |
| 3 | [Il malware e i byte che non contano](notebooks/03_malware_e_byte.ipynb) | rilevanza per zona del file, come in Perasso et al. (Ital-IA 2025) |
| 4 | [La traduzione dal turco](notebooks/04_traduzione_dal_turco.ipynb) | il genere aggiunto dal modello e da dove viene |
| 5 | [AI Act e articolo 86](notebooks/05_ai_act_e_art_86.ipynb) | livelli di rischio, scadenze e diritto a una spiegazione |

## Come avviarli

```bash
python3 -m venv .venv
source .venv/bin/activate        # su Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

Poi apri la cartella `notebooks/` ed esegui le celle in ordine. Gli slider e i menu funzionano in JupyterLab, in Jupyter Notebook e in VS Code.

## Fonti

- Ribeiro, Singh e Guestrin, «Why Should I Trust You?», KDD 2016.
- Sundararajan, Taly e Yan, Axiomatic Attribution for Deep Networks, ICML 2017.
- Perasso, Lozza, Ponte, Demetrio, Oneto e Roli, Empirical Quantification of Spurious Correlations in Malware Detection, Ital-IA 2025, CEUR Workshop Proceedings 4121.
- Caliskan, Bryson e Narayanan, Science, 2017; Google, Reducing gender bias in Google Translate, 2018.
- Regolamento (UE) 2024/1689 e regolamento (UE) 2026/1744.
