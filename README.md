## Heyho

### Who am I...?

Computational biologist working across CRISPR screens, genetics, transcriptomics, multi-omics, clinical data and ontologies. Industry background, mostly pharma and biotech. Spare cycles go into open-source tooling: R packages and Python libraries for computational biology and Rust crates under the hood that make them fast. Firm believer that good science needs performant open-source software that runs without a fat compute bill.

Currently testing more stuff out in the single cell space, especially how to build a file format, infrastructure piece that will enable 100's of million of cells on small disk space with integration into the [bixverse single cell suite](https://github.com/GregorLueg/bixverse-rs).

### Packages

All MIT licensed. R binaries on [R-universe](https://gregorlueg.r-universe.dev/packages) (no Rust compile), Python on [PyPI](https://pypi.org/user/GregorLueg/), Rust on [crates.io](https://crates.io/users/GregorLueg) if you want the crates in your own stuff.

<table>
<thead>
<tr><th>R</th><th>Python</th><th>Rust</th><th>Description</th></tr>
</thead>
<tbody>
<tr>
<td><a href="https://github.com/GregorLueg/bixverse">bixverse</a><br><a href="https://github.com/GregorLueg/bixverse.plots">bixverse.plots</a><br><a href="https://github.com/GregorLueg/bixverse.gpu">bixverse.gpu</a></td>
<td><a href="https://gregorlueg.github.io/bixverse-rs/">bixverse</a><br><a href="https://github.com/GregorLueg/scbix">scbix</a></td>
<td><a href="https://github.com/GregorLueg/bixverse-rs">bixverse-rs</a></td>
<td>The kitchen sink. Enrichment, co-expression modules, bulk DGE, ontologies, graph diffusion and a single cell suite (RNA, ATAC, multiome, trajectories, ligand receptor) that streams a million cells on a laptop. Plots live in <code>bixverse.plots</code>. The Python package ports about 70% of it, i.e., the single cell part; <code>scbix</code> (WIP) brings the in-memory bits to AnnData. SIMD not enough? <code>bixverse.gpu</code> runs kNN, PCA, Harmony, SCENIC, SEACells, Scrublet, NMF, UMAP, tSNE and PHATE on any GPU via wgpu, or MLX on Apple Silicon.</td>
</tr>
<tr>
<td><a href="https://github.com/GregorLueg/annsearchR">annsearchR</a></td>
<td><a href="https://gregorlueg.github.io/ann-search-rs/">ann-search</a></td>
<td><a href="https://github.com/GregorLueg/ann-search-rs">ann-search-rs</a></td>
<td>Blazingly fast nearest neighbour search. Trees, graphs (HNSW, Vamana, NSG, PiPNN, ...), IVF and SOAR, quantised and binary variants (PQ, RaBitQ, TurboQuant). GPU via wgpu or MLX.</td>
</tr>
<tr>
<td><a href="https://github.com/GregorLueg/manifoldsR">manifoldsR</a></td>
<td><a href="https://gregorlueg.github.io/manifolds-rs/">manifolds-rs</a></td>
<td><a href="https://github.com/GregorLueg/manifolds-rs">manifolds-rs</a></td>
<td>UMAP, densMAP, parametric UMAP, tSNE, DREAMS, PaCMAP, LocalMAP, PHATE, NCVis, ForceAtlas2 and diffusion maps. GPU via wgpu or MLX.</td>
</tr>
<tr>
<td></td>
<td><a href="https://gregorlueg.github.io/evoc-rs/">evoc-rs</a></td>
<td><a href="https://github.com/GregorLueg/evoc-rs">evoc-rs</a></td>
<td>Port of <a href="https://github.com/TutteInstitute/evoc">EVoC</a> clustering. In R via <code>manifoldsR</code>.</td>
</tr>
<tr>
<td><a href="https://github.com/GregorLueg/genewalkR">genewalkR</a></td>
<td><a href="https://gregorlueg.github.io/node2vec-rs/">node2vec-rs</a></td>
<td><a href="https://github.com/GregorLueg/node2vec-rs">node2vec-rs</a></td>
<td>node2vec and metapath2vec, plus GeneWalk, GeneDrift and other graph methods.</td>
</tr>
<tr>
<td></td>
<td><a href="https://gregorlueg.github.io/bonsai-rs/">bonsai-rs</a></td>
<td><a href="https://github.com/GregorLueg/bonsai-rs">bonsai-rs</a><br><a href="https://github.com/GregorLueg/sanity-sc-rs">sanity-sc-rs</a></td>
<td>Ports of <a href="https://doi.org/10.1038/s41587-026-03220-2">Bonsai</a> and <a href="https://doi.org/10.1038/s41587-021-00875-x">Sanity</a>. Trees where distances hold at every scale.</td>
</tr>
<tr>
<td></td>
<td><a href="https://gregorlueg.github.io/edge-rs/">edge-rs</a></td>
<td><a href="https://github.com/GregorLueg/edge-rs">edge-rs</a></td>
<td>edgeR, limma-voom and NEBULA in Rust. NEBULA on the GPU. Powers the bulk DGE in <code>bixverse</code>.</td>
</tr>
<tr>
<td></td>
<td><a href="https://gregorlueg.github.io/cnv-sc-rs/">cnv-sc-rs</a></td>
<td><a href="https://github.com/GregorLueg/cnv-sc-rs">cnv-sc-rs</a></td>
<td>Copy number inference from single cell expression. Port of the expression path of <a href="https://github.com/kharchenkolab/numbat">numbat</a>: inferCNV-style smoothing, HMM segments and per-cell clone posteriors.</td>
</tr>
<tr>
<td></td>
<td></td>
<td><a href="https://github.com/GregorLueg/splatter-sc">splatter-sc</a></td>
<td>CLI version of <a href="https://link.springer.com/article/10.1186/s13059-017-1305-0">splatter</a> for synthetic benchmark data.</td>
</tr>
<tr>
<td></td>
<td></td>
<td><a href="https://github.com/GregorLueg/cubecl-utils-rs">cubecl-utils-rs</a></td>
<td>Shared cubecl helpers across my crates: GPU tensors, device-limit checks, validated dispatch geometry and GEMM.</td>
</tr>
</tbody>
</table>
