# PRA3006: Programming in Life Sciences

## Functional Similarity and Gene Overlap Between Human Metabolic Pathways

### Webpage:
[Open the live PRA3006 website](https://ozzeybekasya-debug.github.io/PRA3006/)

### Description

This project is part of the Programming in Life Sciences practical at the
Maastricht Science Programme (Maastricht University). The goal is to retrieve
data from the Wikidata SPARQL endpoint, analyze the results in JavaScript,
and visualize them on a webpage using D3.js.

### Research Question

To what extent is gene overlap associated with Enzyme Comission (EC) classification based functional similarity among enzymes encoded by non-shared genes across 12 selected human metabolic pathways from WikiPathways, and how does this association vary across the four EC classification level?

### Running the Project
Open `index.html` directly in a modern web browser.
No installation or local server is required.
An internet connection is necessary to retrieve live data
from Wikidata and load the D3.js library.

### Data Sources

Pathway–gene associations were retrieved from Wikidata using SPARQL. Human metabolic pathways were selected using their WikiPathways identifiers.
Protein-coding status and EC annotations are queried separately in Wikidata.

### Files

### Files
- `index.html` — Contains the complete project webpage, including
  CSS styling, embedded SPARQL
  queries, JavaScript analysis, and interactive D3.js visualisations.
- `images/` — Contains the images used to illustrate EC classification
  and the Jaccard similarity index.
- `HTMLtree.txt` — Provides a hierarchical representation of the HTML
  document structure, illustrating the relationships between HTML elements.
- `LICENSE` 
- `README.md` — Provides an overview of the project, my research question, and instructions for running the webpage.

### License

This project is licensed under the MIT License. See [LICENSE](LICENSE).