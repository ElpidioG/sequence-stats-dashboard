# Sequence Stats Dashboard

Interactive charts that show how a sequence's composition changes along its length.

**Status:** in progress · Level 2 · Libraries and web apps · Project 5 of my [bioinformatics portfolio](https://github.com/ElpidioG?tab=repositories)

**Live demo:** coming soon

## Features

- [ ] Sliding-window GC content with an adjustable window size
- [ ] Nucleotide or amino acid composition bar chart
- [ ] ORFs marked on the sequence plot
- [ ] Side-by-side comparison of two sequences

## Tech stack

- Python 3
- Streamlit
- Biopython
- Plotly
- pandas
- pytest

**Concepts:** Sliding windows, interactive visualization, Plotly

## Run locally

```bash
git clone https://github.com/ElpidioG/sequence-stats-dashboard.git
cd sequence-stats-dashboard
pip install -r requirements.txt
streamlit run app.py
```

Run the tests with `pytest`.

## Project structure

```
sequence-stats-dashboard/
├── app.py              # Streamlit app
├── data/               # sample input files
├── tests/              # pytest tests
├── requirements.txt
└── README.md
```

## What I learned

_To be written when the project is finished._

## Author

**Elpidio Marquez** · [Portfolio](https://elpidiomarquez.com/) · [LinkedIn](https://www.linkedin.com/in/elpidio-guillermo-marquez-166bb3241/) · [GitHub](https://github.com/ElpidioG)
