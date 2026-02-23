# JASTG Structural Graph Benchmark v1.0

## Overview

JASTG Structural Graph Benchmark v1.0 is a curated dataset of 21
structural dependency graphs extracted from open-source Java systems
using JASTG (Java AST Structural Graph).

Each graph represents explicit class-level structural dependencies
derived from static Abstract Syntax Tree (AST) analysis. The dataset
is intended to support reproducible research in:

- Software modularity analysis
- Community detection
- Architectural recovery
- Structural evolution studies
- Graph-based software engineering research

This dataset does not redistribute source code. All graphs were
extracted from publicly available repositories, respecting their
original licenses.

---

## Dataset Contents

The dataset contains 21 Java projects:

- ant
- camel
- commons-collections
- commons-io
- commons-lang
- commons-math
- dropwizard
- eclipse-collections
- flink
- gson
- javalin
- jpetstore-6
- junit5
- kafka
- maven
- mockito
- okhttp
- pdfbox
- pmd
- retrofit
- tika

Each project directory contains:

- `graph_<project>.graphml`  
  Structural dependency graph in GraphML format.

- `metadata_<project>.json`  
  Metadata describing extraction parameters and project information.

---

## Project Selection Criteria

Projects were selected according to the following criteria:

- Open-source Java systems
- Permissive licenses (Apache 2.0, MIT, BSD, EPL 2.0)
- Non-trivial modular structure
- Publicly accessible repositories
- Representative diversity in size and architectural style

---

## Graph Extraction Methodology

Graphs were generated using:

JASTG (Java AST Structural Graph)

Extraction characteristics:

- Static AST-based parsing
- Explicit structural dependencies only
- Class-level granularity
- Deterministic extraction
- Weighted structural edges
- GraphML export format

Each extraction was performed on a frozen repository snapshot
(commit hash recorded in metadata).

---

## File Format

Graphs are stored in GraphML format.

Nodes represent Java classes.
Edges represent structural dependencies.
Edge weights represent dependency frequency.

GraphML enables interoperability with:

- Gephi
- NetworkX
- igraph
- Neo4j (via conversion)
- Other graph analysis tools

---

## Metadata Description

Each `metadata_<project>.json` contains:

- Repository URL
- Commit hash
- Release tag (if available)
- Extraction date
- JASTG version
- Number of classes
- Number of edges
- Structural statistics

---

## Reproducibility

All graphs were generated deterministically using JASTG.

To reproduce:

1. Clone the original repository.
2. Checkout the recorded commit.
3. Run JASTG with identical parameters.

The dataset ensures full methodological transparency.

---

## Related Software

JASTG – Java AST Structural Graph
https://github.com/MarcosCordeiro/jastg

---

## License

This dataset is distributed under:

Creative Commons Attribution 4.0 International (CC BY 4.0)

Source code of the original projects is not included in this dataset.
Users must comply with the original licenses of the respective projects.

---

## Citation

If you use this dataset, please cite:

Brito Jr., M. C., & Silva, L. A.
JASTG Structural Graph Benchmark v1.0.
Zenodo. DOI: https://doi.org/10.5281/zenodo.18744313
---

## Related Software

JASTG – Java AST Structural Graph  
https://github.com/MarcosCordeiro/jastg
