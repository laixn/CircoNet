# RingNet: an interactive platform for multi-modal data visualization in networks
[![Static Badge](https://img.shields.io/badge/Preprint-BioRxiv-darkred)](https://doi.org/10.64898/2026.01.20.700593)

RingNet is a tool for visualizing multimodal data in networks and is accessible at https://ringnet.rd.tuni.fi. You can use it to create networks with one or more data sets in your browser. 
Alternatively, you can use the R package to export a `JSON` file that can be customized and visualized further using our JavaScript frontend.
<img width="1900" height="652" alt="Image" src="https://github.com/user-attachments/assets/229ba007-7f1a-4a86-ab71-acd61612552d" />

[Open the gene network demo](https://ringnet.rd.tuni.fi/cmt_figures/viewer.html?demo=1)

In the browser, use **CSV dataset** to drop a dataset ZIP or individual CSV/TSV files, check the file assignments, and select **Upload** followed by **Run**. Under **Download example data**, complete CSV archives let you try the analysis workflow, and ready-to-view JSON examples open directly in the viewer. Use **Import JSON** to open a JSON file locally, or **JSON / snapshot** to upload a JSON file or a saved snapshot ZIP and create a session link.

The viewer provides directed and undirected views, interactive layout and filtering, and an inspector for gene profiles, sample measurements, and variation scores. Use **Export** to save the current view as PNG, the full network as SVG, or the current session as JSON.

## Overview
The core function of the R package is `ringnet`, which:

- loads an interaction graph (edges + nodes),

- loads community membership (meglist),

- optionally loads multi-omics matrices and sample stage/index,

- intersects samples and genes across inputs,builds community subgraphs and computes layouts/degree statistics,

- writes a compact JSON for downstream visualization.

The current web builder retains all nodes by default (`TOP_N = Inf`). It aligns samples across the supplied data layers and sample-group table, when present. It keeps graph nodes with missing feature values and represents those values as missing in the corresponding layers. When numeric matrices are provided, at least one feature must match the network.

## Repository Structure
```
ringnet/
├── R/
│   └── ringnet.R          # ringnet() implementation
├── man/
│   └── ringnet.Rd         # documentation
├── DESCRIPTION
├── NAMESPACE
└── README.md              # this file
```
## Installation
##### Local installation (GitHub)
```
install.packages("remotes")
remotes::install_github("laixn/RingNet",
                        dependencies = TRUE,
                        upgrade = "never")
library(ringnet)
```
##### Installation on a server (user folder)
```
libdir <- "PATH/TO/YOUR/USER/RLIB"   # change this
dir.create(libdir, recursive = TRUE, showWarnings = FALSE)
.libPaths(c(libdir, .libPaths()))
install.packages("remotes", lib = libdir, repos = "https://cloud.r-project.org")
remotes::install_github("laixn/RingNet",
                        lib = libdir,
                        dependencies = TRUE,
                        upgrade = "never")
library(ringnet, lib.loc = libdir)
```
## Inputs and Data Preparation
### Required inputs

The web portal accepts dataset ZIPs or individual CSV/TSV files. Its numbered input slots are `00` Edges, `01` Nodes, `02` Node groups (optional), `03`–`06` Data 1–4, and `07` Sample groups. Review the file assignments before uploading. All four web data slots accept finite numeric values, including continuous values, and retain missing entries. The web builder requires at least one numeric matrix or a sample-group table. A node-group file can use `community` or `index` for the group column. Sample groups can use nonnegative integer codes or text labels.

The R package requires three CSV files:

 - Graph Edges: interaction network edges

 - Graph Nodes: node list / node metadata

 - Node Group: nodes group

 - and one output out_json: output JSON path

At least one of the following omics matrices must be provided:
- Data1
- Data2
- Data3
- Data4

******1) Graph Edges CSV format (required)******

Must contain either `from` and `to`, or `source` and `target`.
Optional columns: `weight` and `interact`.

******2) Graph Nodes CSV format (required)******

Must contain either: `cellgroup` which is used for `single cell data` or `name` which is used for `general data`.

RingNet will standardize node identifiers to a column named name.

******3) Node Group CSV format (required)******

Must contain: `community`,and `cellgroup` or `name` or `gene`. RingNet will build a membership vector from this table.

******4) omics matrices (optional but at least one required)******

Each omics matrix is a CSV with row identifiers in the first column. In a gene–gene network, rows are samples and columns are genes. In a patient–patient network, rows are genes or features and columns are patient IDs. For the R package's single-cell input route, rows are genes or proteins and columns are cell-group IDs. The package transposes the supplied matrices when it detects non-empty `cellgroup` identifiers in the nodes CSV.

******5) Important alignment rules:******

RingNet will intersect samples across all provided omics matrices (and stage file if provided).RingNet will intersect genes across all provided omics matrices.The network is then restricted to genes present in the final intersection.

******6) Sample Group: CSV format (optional)******

A two-column CSV containing:a sample identifier column (name matching `sample`/`id`/`name` is auto-detected; otherwise first column),a stage/index/group column (name matching `index`/`stage`/`class`/`group` is auto-detected; otherwise second column)

If provided, samples are ordered by stage/index before export. Each sample in the first column belongs to exactly one class in the second column. Multiple samples may belong to the same class, but no sample belongs to more than one class.

## Main Function: ringnet
#### Description

This section describes the installable R package. The examples below use `TOP_N = Inf` to match the current web builder’s uncapped behavior.

Build per-community node/edge maps from an interaction network and multi-omics matrices, then export JSON.

****Usage****

The example call below uses the uncapped setting.

```
ringnet(graph_edges,
        graph_nodes,
        node_group,
        Data1 = NULL,
        Data2 = NULL,
        Data3 = NULL,
        Data4 = NULL,
        sample_group = NULL,
        out_json,
        TOP_N = Inf,
        KEEP_DIRECTED = TRUE,
        n_cores = max(1L, parallel::detectCores() - 1L))
```
****Arguments****

- `graph_edges` (required): Path to edges CSV. Must contain from/to or source/target.

- `graph_nodes` (required): Path to nodes CSV. Must contain cellgroup or name.

- `node_group` (required): Path to community membership CSV. Must contain community and one of cellgroup/name/gene.

- `Data1` (optional): Matrix CSV. A file containing continuous values for the outermost ring.

- `Data2` (optional): Matrix CSV. A file containing continuous values for the second ring.

- `Data3` (optional): Matrix CSV. The R package uses this slot for SNV values.

- `Data4` (optional): Matrix CSV. The R package uses this slot for CNV values.

- `sample_group` (optional): Stage/index CSV with a sample identifier and an integer stage, index, or group code for each bar in the ring (e.g., genes in a patient similarity network or patients in a gene–gene interaction network).

- `out_json` (required): Output JSON path.

- `TOP_N`: Set to `Inf` to retain all nodes when using the standalone R package. The package source still defaults to 100 if this argument is omitted.

- `KEEP_DIRECTED` (default: TRUE): Whether to treat graph as directed.

- `n_cores` (default: detectCores()-1): Number of CPU cores for parallel community processing in Linux platform.

****Output****

A JSON file written to `out_json`

The function returns (invisibly) a list of per-community maps

`Example:` Loading the ringnet lib.
```
library(ringnet)
cwd <- getwd()
edges_path <- file.path(cwd, "data", "cellchat_edges_cell_level.csv")
nodes_path <- file.path(cwd, "data", "cellchat_nodes.csv")
nodegroup_path  <- file.path(cwd, "data", "cellchat_nodes_with_cellgroup.csv")
expression <- file.path(cwd, "data", "cell_group_expression_matrix.csv")
out_json   <- file.path(cwd, "data", "ringnet_community.json")
```
`Example:` Basic run (expression only)
```
ringnet(graph_edges = edges_path,
        graph_nodes = nodes_path,
        node_group = nodegroup_path,
        Data1 = expression,
        out_json = out_json,
        TOP_N = Inf,
        KEEP_DIRECTED = TRUE)
```

`Example:` Multi-omics run (expression + methylation + SNV + CNV + stage)
```
ringnet( `graph_edges` = "data/edges.csv",
        `graph_nodes` = "data/nodes.csv",
        `node_group` = "data/membership.csv",
        `Data1` = "data/expression.csv",
        `Data2` = "data/methylation.csv",
        `Data3` = "data/snv.csv",
        `Data4` = "data/cnv.csv",
        `sample_group` = "data/stage.csv",
        `out_json` = "output/ringnet_community.json",
        `TOP_N` = Inf,
        `KEEP_DIRECTED` = FALSE,
        `n_cores` = 8)
```
### Notes on Behavior and Common Pitfalls ####

You must provide `at least one omics matrix` (`Data1`/`Data2`/`Data3`/`Data4`), otherwise the function stops.

RingNet uses the intersection of:
-  samples across all inputs (omics + stage if provided)

-  genes across all provided omics matrices

-  The network is reduced to genes retained after intersection. If your graph nodes do not match gene symbols used in matrices, you may end up with an empty or tiny graph.

-  If your nodes.csv uses `cellgroup`, RingNet renames it to name and follow the process of single cell route.

- If the nodes CSV contains non-empty `cellgroup` identifiers, the R package transposes all supplied omics matrices. Ensure the original matrix columns contain the cell-group identifiers.

****Output JSON Schema****

The output JSON is a list of communities, each containing:

- `comm`: community id

- `max_deg`: maximum node degree in the community (after filtering)

- `nodes`: list of node objects (id, gene, optional cellgroup, layout x/y, degree, omics vectors and normalized versions, stage index)

- `edges`: list of edges (source, target, weight, w_raw, w_norm, w_z, optional interact_id),w_raw is the `original` weight value, w_norm is `min-max` weight value, and w_z is the `z-score` weight value.

-  This JSON is designed to be consumed by downstream JavaScript visualization code.

The HTML viewer directly loads the topology JSON, its index, and the binary sample values and layer statistics as needed. Adjust the layout, filters, and colors in the viewer, then use **Export → JSON · Current session** to save the configured view.

## Usage & Citation 
If you find our work useful, please consider citing it:
```bash
@article{Zhang_RingNet_2026,
  title={RingNet: an interactive platform for multi-modal data visualization in networks},
  author={Liang Zhang, Xin Lai},
  journal={bioRxiv},
  doi={10.64898/2026.01.20.700593},
  year={2026}}
```

© [Lai Lab](https://sites.google.com/view/lai-lab) - This code is available under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0) license.
