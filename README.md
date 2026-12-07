# Twelfth Night: Dialogue & Character Interaction Analysis

Text Analysis

We are studying William Shakespeare's *Twelfth Night* using Python and network graphs to examine character dialogue, relationships, and structural shifts across the play's 5 acts.

---

##  Data Source & Citation

The play text is sourced directly from the **Folger Shakespeare Library Digital Edition**:

* **Corpus File:** `Twelfth_night_full_text.txt` (5 Acts, 18 Scenes)
* **Source:** [Folger Shakespeare Library — Twelfth Night](https://www.folger.edu/explore/shakespeares-works/twelfth-night/)


### Citation
> Shakespeare, William. *Twelfth Night*. Edited by Barbara A. Mowat, Paul Werstine, Michael Poston, and Rebecca Niles, Folger Shakespeare Library, 31 July 2015, https://www.folger.edu/explore/shakespeares-works/twelfth-night/.

The network notebooks use the Folger XML version of the play and build on Kim's code:
> Kim, Heejin (2024). *Shakespearean Character Network*. https://github.com/hkim1596/shakespearean_character_network

---

##  Research Questions

How does Viola's disguise connect the divided households of Twelfth Night, and which computational methods capture it most accurately?

We use two versions of the data: Viola and Cesario as one person, and as two people.

---

## Files

| File | What it does |
|---|---|
| `data_cleaning.ipynb` | Turns the play into a table, one row per speech (saved in `data/`) |
| `Character_line_visualization_1.ipynb` | Visualization 1: how many lines each character has |
| `Visualization_2_networks/` | Visualization 2: character networks (see the README in that folder) |
| `word_frequency.ipynb` | Visualization 3: word frequency, court vs household (graphs in `figures/`) |
| `jupyter_notebook_main.ipynb` | Our presentation notebook with all three parts together |

---

## How to Run

Clone the repository

```bash
git clone https://github.com/SoumyA4348/twelfth-night-dialogue-analysis.git
```

Open a notebook from the folder it is in and run all cells. You need pandas, numpy, matplotlib, nltk, networkx and lxml.



## 👥 Group Members

| Member | What I did |
|---|---|
| Soumya Patel 🪷 | Made `data_cleaning.ipynb` and the dataset in `data/`. Made Visualization 3 (`word_frequency.ipynb` and `figures/`). Wrote Section 1 and Section 3 in `jupyter_notebook_main.ipynb`. |
| Krish Shah | Made `Visualization_2_networks/`: co-presence and Kim's exchange networks, built by reproducing Kim's (2024) code and checking it against his published files. Added the Viola/Cesario split, the bridging analysis and the letter-scene test. Wrote Section 2 in `jupyter_notebook_main.ipynb`. Wrote Results in Group paper. |
| Mason Helman |Made `Character_line_visualization_1.ipynb`. Wrote `Why Visualization 2?` in Jupyter Notebook. Wrote `Methods for Visualization 2` in Group paper. loaded text repository in `Twelfth_night_full_text.txt`. Group organization/role assignment, visible in Slack.|
| Myra Thomas | Created [Myra_Speaking_Networks.ipynb](Visualization_2_networks/Myra_Speaking_Networks.ipynb). Built consecutive-speaker transition networks across the play and individual acts, analyzed Viola and Olivia's dialogue, compared findings with the co-presence networks, and documented methodology and limitations. Also explained why Visualizations 1 and 3 were less effective than Visualization 2 in `jupyter_notebook_main.ipynb`. |
| Abbey Altieri | Wrote descriptive statistics analysis and findings in `Character_line_visualization_1.ipynb` as well as general formatting in that section. Wrote the discussion and suggestions for future research sections in the group paper, and organized other team members' work into academic paper format. 