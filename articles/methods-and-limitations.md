# Methods and limitations

![gatekeepR logo](figures/logo.svg)![gatekeepR
logo](figures/logo-dark.svg)

`gatekeepR` separates measurement preparation, correction, threshold
estimation, classification, review, and export. Each decision can
therefore be examined separately. This separation does not replace
biological validation of a panel or threshold choice.

Threshold methods can be sensitive to support, outliers, density shape,
and embedding settings. A returned status and callability flag must be
carried into downstream analysis. Small or ambiguous structures remain
reviewable rather than being silently promoted to a phenotype.

The package uses simulated examples in its tests and vignettes. Project
users should add independent positive and negative controls and record
the assay, image-processing, and panel versions in their own provenance
layer.
