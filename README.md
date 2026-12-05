## Heyho

### Who am I...?

Computational biologist working across CRISPR screens, genetics, transcriptomics, multi-omics, clinical data and ontologies. Industry background, mostly pharma and biotech. Spare cycles go into open-source tooling: R packages and Python libraries for computational biology and Rust crates under the hood that make them fast. Firm believer that good science needs performant open-source software that runs without a fat compute bill.

### bixverse

Creator and maintainer of [**bixverse**](https://github.com/bixverse): computational biology methods (re)written in Rust and served to R and Python. Single cell, bulk transcriptomics, enrichment, networks, embeddings and nearest neighbour search. Analyse a million cells on a laptop. Where a GPU pays off, the kernels run on Metal, Vulkan or DX12 via wgpu, or MLX on Apple Silicon.

All my OSS work is moving into the org, so issues, PRs and ideas are welcome there. Questions go to [Discussions](https://github.com/orgs/bixverse/discussions).

Some highlights:

- **[bixverse](https://github.com/GregorLueg/bixverse)** (R) and **[bixverse-rs](https://github.com/GregorLueg/bixverse-rs)** (Rust, Python): the kitchen sink. Single cell suite (RNA, ATAC, multiome, trajectories, ligand receptor) that streams a million cells on a laptop, plus enrichment, co-expression modules, bulk DGE, ontologies and graph diffusion.
- **[ann-search-rs](https://github.com/bixverse/ann-search-rs)**: blazingly fast nearest neighbour search. Trees, graphs, IVF, quantised and binary indices.
- **[manifolds-rs](https://github.com/bixverse/manifolds-rs)**: UMAP, tSNE, PaCMAP, PHATE, diffusion maps and friends.
- **[edge-rs](https://github.com/bixverse/edge-rs)**: edgeR, limma-voom and NEBULA in Rust, NEBULA on the GPU.
- **[bixverse.gpu](https://github.com/GregorLueg/bixverse.gpu)**: kNN, PCA, Harmony, SCENIC, NMF, UMAP and more on any GPU.

The full list lives on the [org page](https://github.com/bixverse). All MIT licensed. R binaries on [R-universe](https://gregorlueg.r-universe.dev/packages) (no Rust compile), Python on [PyPI](https://pypi.org/user/GregorLueg/), Rust on [crates.io](https://crates.io/users/GregorLueg).

### Currently...

Building a single cell file format and the infrastructure around it to get hundreds of millions of cells onto small disk, integrated into the bixverse single cell suite. Watch this space.
