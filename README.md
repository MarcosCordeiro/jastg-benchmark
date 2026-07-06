# JASTG Structural Graph Benchmark

**Version 1.0.1** · DOI: [10.5281/zenodo.18744313](https://doi.org/10.5281/zenodo.18744313)

## Overview

The JASTG Structural Graph Benchmark is a curated dataset of 21
structural dependency graphs extracted from open-source Java systems
using [JASTG (Java AST Structural Graph)](https://github.com/MarcosCordeiro/jastg).

Each graph represents explicit class-level structural dependencies
derived from static Abstract Syntax Tree (AST) analysis, together with
per-class object-oriented metrics (LCOM4, CBO, RFC, NOM, NOA) and full
run provenance. The dataset is intended to support reproducible
research in:

- Software modularity analysis
- Community detection
- Architectural recovery
- Structural evolution studies
- Graph-based software engineering research

This dataset does not redistribute source code. All graphs were
extracted from publicly available repositories, respecting their
original licenses.

---

## Repository Structure

```
jastg-benchmark/
├── projects.csv               # input manifest: systems, repos, commits
├── benchmark_summary.csv      # graph-level statistics for all 21 systems
├── data_dictionary.csv        # machine-readable schema of all files
├── README.md
├── LICENSE
├── CITATION.cff
└── projects/
    └── <project>/
        ├── graph_<project>.graphml     # dependency graph + OO metrics
        └── metadata_<project>.json     # run provenance
```

The 21 analyzed systems are: ant, camel, commons-collections,
commons-io, commons-lang, commons-math, dropwizard,
eclipse-collections, flink, gson, javalin, jpetstore-6, junit5, kafka,
maven, mockito, okhttp, pdfbox, pmd, retrofit, and tika.

---

## File Formats

### `graph_<project>.graphml`

Each GraphML file is **self-contained**:

- **Nodes** represent Java classes and interfaces (including inner
  classes, using the JVM `$` convention, e.g. `Outer$Inner`). Each node
  carries a `label` attribute in the form
  `<project>/<fully.qualified.ClassName>` and the object-oriented
  metrics `LCOM4`, `CBO`, `RFC`, `NOM`, and `NOA` as attributes.
- **Edges** represent explicit typed structural dependencies; the
  `weight` attribute encodes the number of distinct dependency
  occurrences.
- **Graph-level attributes** embed all provenance fields from the
  companion JSON metadata, so a single GraphML file carries graph,
  metrics, and provenance together.

Note that `CBO` and `RFC` are lower bounds with respect to their
canonical definitions, since JASTG performs purely syntactic analysis
without classpath access (external library classes are not nodes, and
call targets are not type-resolved). See the
[JASTG documentation](https://github.com/MarcosCordeiro/jastg) for
details.

### `metadata_<project>.json`

Run provenance for reproducibility: repository URL, commit hash,
extraction timestamp, JASTG version, parser (`javalang`) and graph
library (`networkx`) versions, Python version, platform string,
configuration hash (`config_hash`), graph mode flags, and file/parse
statistics (`total_java_files`, `parse_errors`, `num_classes`,
`num_edges`).

### `benchmark_summary.csv`

Consolidated graph-level statistics for all 21 systems: identification
and provenance columns (project, repository, license, commit, release
tag, extraction date, JASTG version), parse coverage
(`total_java_files`, `parse_errors`), and graph statistics
(`number_of_classes`, `number_of_edges`, `graph_density`,
`average_degree`, `maximum_degree`).

### `projects.csv`

Input manifest listing the analyzed systems (name, repository URL,
license, optional release tag, commit hash). This is the file needed to
re-clone all systems at the exact analyzed commits.

### `data_dictionary.csv`

Machine-readable schema describing every column and attribute of the
files above (file, field, type, description).

---

## Loading the Graphs

### Python / NetworkX

```python
import networkx as nx

G = nx.read_graphml("projects/jpetstore-6/graph_jpetstore-6.graphml")

print(G.graph["commit_hash"])            # embedded provenance
print(G.number_of_nodes(), G.number_of_edges())

# Node metrics travel with the graph
for n, data in list(G.nodes(data=True))[:3]:
    print(data["label"], data["CBO"], data["LCOM4"])

# Example: Louvain community detection on the undirected projection
import networkx.algorithms.community as nx_comm
communities = nx_comm.louvain_communities(G.to_undirected(), weight="weight", seed=42)
print(len(communities), "communities")
```

### Python / igraph

```python
import igraph as ig

g = ig.Graph.Read_GraphML("projects/jpetstore-6/graph_jpetstore-6.graphml")
print(g.summary())
partition = g.as_undirected(combine_edges="sum").community_multilevel(weights="weight")
print(partition.modularity)
```

### Gephi

`File → Open` any `graph_<project>.graphml`. Node attributes (LCOM4,
CBO, RFC, NOM, NOA) appear in the Data Laboratory and can drive node
size/color in the Appearance panel; edge `weight` is recognized
automatically. Neo4j and other graph tools can consume the files via
standard GraphML conversion.

---

## Project Selection Criteria

Projects were selected according to the following criteria:

- Open-source Java systems
- Permissive licenses (Apache 2.0, MIT, BSD, EPL 2.0)
- Non-trivial modular structure
- Publicly accessible repositories
- Representative diversity in size and architectural style

The corpus spans four orders of magnitude in size (43 to 24,679 source
files; 43 to 29,695 classes) and covers foundational libraries (Apache
Commons family, Gson, OkHttp, Retrofit), build and tooling
infrastructure (Ant, Maven, JUnit5, Mockito, PMD), and large-scale
platforms and frameworks (Kafka, Flink, Camel, PDFBox, Tika, Eclipse
Collections, Dropwizard, Javalin, jPetStore-6).

---

## Extraction Methodology

Graphs were generated with **JASTG v1.0.0** (commit `b62a943`,
archived at [10.5281/zenodo.18749599](https://doi.org/10.5281/zenodo.18749599)):

- Static AST-based parsing (`javalang`), no compilation or classpath
- Explicit typed structural dependencies only
- Class-level granularity
- Deterministic extraction (sorted file traversal and ID assignment)
- Weighted directed edges
- GraphML export

Each extraction was performed on a frozen repository snapshot; the
commit hash is recorded in the metadata.

### Parse coverage

JASTG parses Java sources with `javalang 0.13.0`, whose grammar does
not cover some post-Java-8 constructs (records, sealed classes, pattern
matching). Files that fail to parse are skipped and counted in the
`parse_errors` field of each project's metadata (also a column in
`benchmark_summary.csv`). Across the corpus this affects 2,464 of
65,384 files (3.8%); most systems are below 2%, with okhttp (21.1%,
Kotlin-core project) and junit5 (17.5%, modern-Java codebase) as the
notable outliers.

---

## Reproducing a Graph

```bash
pip install jastg  # or: pip install git+https://github.com/MarcosCordeiro/jastg@v1.0.0

mkdir -p projects
git clone https://github.com/mybatis/jpetstore-6 projects/jpetstore-6
git -C projects/jpetstore-6 checkout 41207bd96c35dce3e746d4af0fdf343f4560ea68

jastg analyze --domain jpetstore-6 --path projects/jpetstore-6
```

All 21 systems were extracted with this exact command pattern and
default parameters (`--weighted --directed`,
`qualifier_heuristic=upper`). The configuration is verifiable: the
`config_hash` recorded in each metadata file is the SHA-256 digest of
the analysis parameters, so a reproduction run with the same parameters
yields an identical hash. Repository URLs and commits for all systems
are listed in `projects.csv`.

---

## Related Software and Publications

- **JASTG – Java AST Structural Graph** (extraction tool):
  https://github.com/MarcosCordeiro/jastg
- **Tool paper**: Brito Jr., M. C., & Silva, L. A. *JASTG: Java AST
  Structural Graph — A tool for reproducible extraction of structural
  dependency graphs from Java systems.* SoftwareX 35 (2026) 102802.
  https://doi.org/10.1016/j.softx.2026.102802

---

## License

This dataset is distributed under **Creative Commons Attribution 4.0
International (CC BY 4.0)**.

Source code of the original projects is not included in this dataset.
Users must comply with the original licenses of the respective
projects.

---

## Citation

If you use this dataset, please cite:

> Brito Jr., M. C., & Silva, L. A.
> *JASTG Structural Graph Benchmark* (v1.0.1).
> Zenodo. https://doi.org/10.5281/zenodo.18744313

See also `CITATION.cff` in this repository.

---

## Changelog

### v1.0.1
- Added `total_java_files` and `parse_errors` columns to
  `benchmark_summary.csv` (values consolidated from the per-project
  metadata files; graph data unchanged).
- Added `data_dictionary.csv` (machine-readable schema).
- Expanded README: repository structure, file format details, loading
  examples (NetworkX, igraph, Gephi), parse coverage notes,
  reproduction instructions.

### v1.0.0
- Initial release: 21 systems, GraphML graphs with embedded OO metrics,
  per-project provenance metadata, `benchmark_summary.csv`.