# gatekeepR ![gatekeepR logo](reference/figures/logo-with-name.png)

DOI: [10.5281/zenodo.24426372](https://doi.org/10.5281/zenodo.24426372)

`gatekeepR` turns per-cell marker measurements from multiplexed tissue
images into cell types that a person has reviewed.

- **Suggest cut-offs:** estimates a threshold for each marker on each
  slide, and says openly when a marker cannot be called.
- **Classify:** applies one declared phenotype hierarchy.
- **Review:** lets a reviewer adjust cut-offs, decide on epithelial
  structures and exclude artefacts in a Shiny app.
- **Lock:** freezes the result into a single immutable review snapshot,
  which every exported file and every later analysis refers to.

> **Status: 1.0.0.** The configuration, preparation, correction,
> threshold, classification, review, export and plotting paths are
> implemented. The package is being checked for its first CRAN
> submission.

## Why

Semi-automated gating is where multiplex imaging studies are most
fragile:

- **Automatic cut-offs look confident even when a marker has no
  signal.** Gating code tends to produce a threshold for every marker,
  including a channel that was never stained.
- **Batch scripts and review apps drift apart.** Each carries its own
  copy of the phenotype rules.
- **Review decisions get lost.** An import can overwrite them, and
  exported files cannot be traced back to the one review they came from.

`gatekeepR` is built so that each of these failures becomes an error or
a visible status instead:

- one classifier shared by batch and app;
- explicit callability;
- append-only review ledgers;
- content-addressed, verifiable export packages.

## Scope

**In scope**

- **Panel definition:** a marker panel with roles (identity, state,
  context, conditional), signal compartments, and localisation rules for
  markers such as nuclear FOXP3 or Ki67.
- **Callability:** checks run before any threshold is estimated (absent,
  constant or unsupported channels).
- **Threshold methods:**
  - manual
  - density valley
  - density tail
  - two-component mixture
  - population density crossing on an embedding
  - parent-specific estimation for state markers
- **Phenotype hierarchy:** declarative, ordered and versioned, with
  explicit classes for ambiguous objects and for cells awaiting review.
- **State calls:** every marker × parent combination is estimated and
  exported, not just the one currently displayed.
- **Review support:** spatial grouping of candidate epithelial
  structures for tumour vs. benign decisions.
- **Review app:** cut-offs, structures, exclusions and deletions, state
  markers. Downloads come only from a locked snapshot.
- **Export verification:** replays and reconciles labels, decisions and
  deletion histories.

**Out of scope**

- Reading tool exports (→ `cellspecR`).
- Segmentation (→ QuPath / `qupflowR`, `segmantR`).
- Spatial statistics, neighbourhoods and cohort analysis (→
  `phenoscapR`).
- Shipping study-specific panels or cut-offs: those live with each
  study.

## Where it sits in CTTIR

    cellspecR (validated cell table + signal policy)
          │
          ▼
    gatekeepR: callability → thresholds → hierarchy → state calls
          │           ▲
          │           └── review app (cut-offs, structures, exclusions)
          ▼
    locked snapshot (review_id, hashes, ledgers, calls)
          │
          ▼
    phenoscapR / cohort statistics / reports

## Interface

| Area | Functions |
|----|----|
| Panel and rules | [`gk_panel()`](reference/gk_panel.md), [`gk_hierarchy()`](reference/gk_hierarchy.md), [`gk_read_config()`](reference/gk_write_config.md), [`gk_write_config()`](reference/gk_write_config.md) |
| Signals | [`gk_prepare()`](reference/gk_prepare.md), [`gk_callability()`](reference/gk_callability.md), [`gk_correct()`](reference/gk_correct.md) |
| Thresholds | [`gk_thresholds()`](reference/gk_thresholds.md), [`gk_threshold_methods()`](reference/gk_threshold_methods.md), [`gk_embed()`](reference/gk_embed.md) |
| Classification | [`gk_classify()`](reference/gk_classify.md), [`gk_state_calls()`](reference/gk_state_calls.md), [`gk_structures()`](reference/gk_structures.md) |
| Review | [`gk_review()`](reference/gk_review.md), [`gk_set_cut()`](reference/gk_set_cut.md), [`gk_decide_structure()`](reference/gk_decide_structure.md), [`gk_dispose()`](reference/gk_dispose.md), [`gk_set_state()`](reference/gk_set_state.md), [`gk_revert_last()`](reference/gk_revert_last.md), [`gk_import_cuts()`](reference/gk_import_cuts.md), [`gk_replace_review()`](reference/gk_replace_review.md), [`gk_save_review()`](reference/gk_save_review.md), [`gk_load_review()`](reference/gk_load_review.md) |
| Snapshot | [`gk_lock()`](reference/gk_lock.md), [`gk_export()`](reference/gk_export.md), [`gk_verify_export()`](reference/gk_verify_export.md), [`gk_read_export()`](reference/gk_read_export.md), [`gk_replay()`](reference/gk_replay.md) |
| Plots | [`gk_plot_overview()`](reference/gk_plot_overview.md), [`gk_plot_density()`](reference/gk_plot_density.md), [`gk_plot_map()`](reference/gk_plot_map.md), [`gk_plot_embedding()`](reference/gk_plot_embedding.md), [`gk_plot_dotplot()`](reference/gk_plot_dotplot.md), [`gk_plot_thresholds()`](reference/gk_plot_thresholds.md), [`gk_plot_states()`](reference/gk_plot_states.md) |
| Example data | [`gk_example_config()`](reference/gk_example_config.md), [`gk_example_path()`](reference/gk_example_path.md), [`gk_simulate()`](reference/gk_simulate.md) |
| App | [`gk_app()`](reference/gk_app.md), a review application that also runs from shinylaunchR |

``` r

config <- gk_example_config()
x      <- gk_read_cellspec(gk_example_path("example-slide"))
prep   <- gk_prepare(x, config, quiet = TRUE)
fixed  <- gk_correct(prep, method = "robust_z")
emb    <- gk_embed(prep, correction = fixed, seed = 42)
thr    <- gk_thresholds(prep, config, embedding = emb, correction = fixed)
cls    <- gk_classify(prep, thr, config, correction = fixed)
states <- gk_state_calls(prep, thr, cls, config)
shapes <- gk_structures(cls, prep)

rev    <- gk_review(cls, states, shapes, thr, prep)
snap   <- gk_lock(rev, reviewer = "reviewer-01", status = "PENDING")
gk_export(snap, "reviews/example-01")
gk_verify_export("reviews/example-01", expected_review_id = snap$review_id_full)
```

`robust_z` scores are clipped to the range from -5 to 5. On the example
slide the strongly stained markers CD8, CD20, CD68 and CD31 pile up at
5, and the `mixture` method reports them as not callable instead of
placing a cut next to the clip. Leave out `correction`, or give such
markers the `valley` method in the panel, to call them (see the article
on threshold methods).

## Installation and first use

R 4.1 or later is required. Install the source archive prepared for this
version into a project library (a compiler is needed for dependencies
without binaries). Replace the archive path with the actual built
package:

``` sh
mkdir -p .Rlib
R_LIBS_USER="$PWD/.Rlib" Rscript -e 'install.packages(c("cli", "data.table", "digest", "filelock", "jsonlite", "lifecycle", "MASS", "rlang", "dbscan", "ggplot2", "shiny", "uwot", "patchwork"), repos="https://cloud.r-project.org")'
R_LIBS_USER="$PWD/.Rlib" R CMD INSTALL /path/to/gatekeepR_1.0.0.tar.gz
R_LIBS_USER="$PWD/.Rlib" R
```

For the published GitHub development branch, use
`pak::pak("CTTIR/gatekeepR")`; unpublished maintenance changes are
available only in the prepared local archive. Canonical cellspec
directories use the optional adapter:
`install.packages("cellspecR", repos = c("https://cttir.r-universe.dev", "https://cloud.r-project.org"))`.
The bundled legacy example also works without that adapter.

`EBImage` is optional for the basin method, and is installed through
`BiocManager::install("EBImage")`; its fftwtools dependency needs FFTW
headers and libraries when built from source. It is unnecessary for the
example below.

``` r

library(gatekeepR)
config <- gk_example_config()
prep <- gk_prepare(gk_example_path("example-slide"), config, quiet = TRUE)
thr <- gk_thresholds(prep, config, seed = 1L)
cls <- gk_classify(prep, thr, config)
states <- gk_state_calls(prep, thr, cls, config)
shapes <- gk_structures(cls, prep)
review <- gk_review(cls, states, shapes, thr, prep)
shiny::runApp(gk_app(review = review, workdir = "my-review"))
```

The app provides marker cuts, structure IDs or rectangular spatial
selections, cell/region dispositions, state cuts and enablement, and
undo. Every change requires a reviewer and reason. Save explicitly to
create a checkpoint; resume with
`shiny::runApp(gk_app(workdir = "my-review"))` in the owning R process.
The owner lock persists after that process ends. Only after confirming
the prior review process has stopped, claim its checkpoint with
`gk_load_review("my-review", takeover = TRUE)` and then open
`gk_app(workdir = "my-review")` in the same new R process. Do not take
over a live reviewer. A concurrent stale session must reload before
saving. Maps and the table are bounded for interactive use.

Lock as PENDING until scientific review is complete. REVIEWED requires
an explicit human choice; the label records that assertion and does not
validate the assay or authenticate the reviewer. Each edit invalidates
the previous snapshot download. An export opens as a read-only inspector
with `shiny::runApp(gk_app(export = "reviews/example-01"))`.

## Version 1.1 migration and verification

Preserve existing source data, model files, checkpoints and exports.
Version 2 exports bind typed replay inputs, scores, localisation,
effective cells and states, reviewer decisions, correction parameters,
actual source identity and review status. Verification checks exact
numeric transport and shared-API replay. Keep `snapshot$review_id_full`
separately; pass it as `expected_review_id` to reject a substituted
whole export. Hash verification is not a digital signature.

Legacy exports remain inspectable with
`gk_read_export(path, verify = FALSE)`; that explicitly bypasses
verification. Regenerate analytical objects from the original
source/configuration, review the changed results, and save a new
checkpoint/export to a new path. Old correction/source bindings cannot
be reused with the stronger numerical and provenance contract. Frozen
residual models need explicit parameter import and requalification as
described in
[`?gk_import_residual_model`](reference/gk_import_residual_model.md);
retain their original files and provenance. Do not refit a frozen model
merely to migrate its storage.

The bundled panel and simulated data are examples. Study-specific method
qualification, human review, hosted CI and submission acceptance are
separate from local package checks.

## Authors

- R. Heller (maintainer; Ulm University; [ORCID
  0000-0001-8006-9742](https://orcid.org/0000-0001-8006-9742))
- Emil Chteinberg (Ulm University; [ORCID
  0000-0002-9231-9291](https://orcid.org/0000-0002-9231-9291))
- Hanno Witte (Ulm University; [ORCID
  0000-0001-5767-7125](https://orcid.org/0000-0001-5767-7125))

## Citation

Please cite gatekeepR as follows (`citation("gatekeepR")` gives the same
entry with the installed version):

> R. Heller, E. Chteinberg, H. Witte (2026). gatekeepR: Reviewable
> Marker Gating and Phenotyping for Multiplexed Imaging. R package
> version 1.0.0. <https://doi.org/10.5281/zenodo.24426372>

## Contributing

Follows the [CTTIR contributing
guide](https://github.com/CTTIR/.github/blob/main/CONTRIBUTING.md).

## Licence

MIT

## Use of LLM tools

Where applicable, LLM tools were used for narrowly defined,
non-authorial tasks: copyediting, prose refinement, Markdown/LaTeX
formatting, boilerplate scaffolding (such as CI configurations and build
scripts), and code refactoring. Tools included [Chat
AI](https://kisski.gwdg.de/leistungen/2-02-llm-service/), the KISSKI
(GWDG) service, and self-hosted **Mistral Small (24B, Apache-2.0)**
served through a local **vLLM architecture** on an Ubuntu Linux
workstation with Intel processors and NVIDIA GPUs. Self-hosted use also
includes models that were further trained (fine-tuned) or weight-edited
in-house for specific tasks. All self-hosted models ran locally, with no
data sent to third parties.

All scientific claims, methodological choices, analyses, interpretations
and conclusions remain the authors’ own. Where applicable, LLM-generated
material must be reviewed and revised before inclusion, and references
must be verified against their DOI, arXiv ID or ISBN.

Local software setup: vLLM with Python/PyTorch, plus R and RStudio.

## Branding

Editable R sources and regeneration instructions are in
[tools/branding](https://github.com/CTTIR/gatekeepR/tree/main/tools/branding).
