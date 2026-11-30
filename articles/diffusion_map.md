# Using diffusion maps

## Diffusion maps in manifoldsR

`manifoldsR` provides a fast Rust-based implementation of [diffusion
maps](https://doi.org/10.1016/j.acha.2006.04.006) (Coifman & Lafon,
2006), a spectral method for non-linear dimensionality reduction. Like
PHATE, diffusion maps is built on the idea of modelling the data
manifold via a random walk, but it produces its embedding directly from
the spectrum of the diffusion operator rather than going through a
potential-distance MDS step.

``` r

library(manifoldsR)
library(magrittr)
library(ggplot2)
library(data.table)
#> 
#> Attaching package: 'data.table'
#> The following object is masked from 'package:base':
#> 
#>     %notin%
```

### Intro

Diffusion maps shares its early pipeline with PHATE: a kNN graph is
built over the data, an adaptive Gaussian kernel is applied to produce
an affinity graph, and an anisotropic normalisation (the `alpha_norm`
parameter) is applied to correct for variations in sampling density. The
result is a row-stochastic diffusion operator P modelling random walks
on the manifold.

Where diffusion maps diverges from PHATE is what happens next. Rather
than running diffusion for t steps and computing potential distances,
diffusion maps eigendecomposes the symmetric form of P. The top
non-trivial eigenvectors are the embedding coordinates, scaled by
lambda_k^t where lambda_k are the corresponding eigenvalues. The
diffusion time t therefore appears as an exponent on the eigenvalues
rather than as the number of diffusion steps taken explicitly. Larger t
emphasises the dominant manifold directions and suppresses fine
structure; smaller t retains more local detail.

The `alpha_norm` parameter is the distinctive knob in diffusion maps.
With `alpha_norm = 0` you recover the normalised graph Laplacian;
`alpha_norm = 0.5` gives the Fokker-Planck operator (removing the effect
of sampling density on the drift but keeping it on the diffusion);
`alpha_norm = 1` gives the Laplace-Beltrami operator, which recovers the
underlying manifold geometry independently of sampling density. The
default is `1.0`.

Compared to PHATE specifically:

- **More geometrically transparent.** The embedding coordinates are
  eigenvectors of a well-defined operator, and the embedding dimensions
  are orthogonal by construction and ordered by importance. Each
  additional dimension captures a progressively finer scale of
  variation.
- **Tends to produce axis-aligned, symmetric embeddings.** Where PHATE
  produces organic-looking trajectories, diffusion maps often gives more
  “horseshoe”-shaped layouts, especially for linear trajectories.
- **Different failure mode on clusters.** When the data is genuinely
  clustered with little connectivity between clusters, the top
  eigenvectors of the diffusion operator approximate cluster-indicator
  functions.
- **No MDS step.** This makes the final embedding deterministic given
  the diffusion operator, and avoids the stochastic element that MDS
  introduces in PHATE.

In practice, for trajectory-like data the two methods give broadly
similar answers with different aesthetics. For clean manifold structure
diffusion maps is often the cleaner mathematical choice; PHATE tends to
be the more visually appealing one.

### Running diffusion maps

We use the same synthetic datasets as elsewhere for direct comparison.

``` r

cluster_data <- manifold_synthetic_data(
  type = "cluster",
  n_samples = 10000L
)

swissroll_data <- manifold_synthetic_data(
  type = "swiss_roll",
  n_samples = 1000L
)

trajectory_data <- manifold_synthetic_data(
  type = "trajectory",
  n_samples = 10000L
)
```

#### Clustered data

As with PHATE, diffusion maps is not well-suited to discrete cluster
structure. However, the failure mode differs, and it is worth
understanding the contrast. With near-disconnected clusters, the top
non-trivial eigenvectors of the diffusion operator are approximately
cluster-indicator functions: constant within each cluster and near-zero
elsewhere. Each cluster therefore collapses to roughly a single point in
the embedding. PHATE on the same data shows the same underlying issue
but less aggressively: the log transform and MDS step preserve a small
amount of within-cluster spread, so you see tight blobs rather than
literal points. Neither is particular useful for visualising
within-cluster structure, but if diffusion maps collapses harder than
PHATE on your data, that is itself a signal: your data is more
cluster-like than manifold-like, and you should reach for t-SNE or UMAP!
A second caveat: only the top two eigenvectors are plotted here. With 15
near-disconnected components, the spectrum has roughly 15 eigenvalues
close to 1, and a 2D plot cannot separate them all: this is why several
clusters pile up near the origin. Embedding into a higher `n_dim` would
resolve them, at the cost of no longer being a 2D visualisation.

``` r

dm_clusters <- diffusion_maps(
  data = cluster_data$data,
  k = 15L,
  dm_params = params_diffusion_maps(),
  seed = 42L
)

dm_clusters_df <- as.data.table(dm_clusters) %>%
  `colnames<-`(c("DM1", "DM2")) %>%
  .[, cluster := as.factor(cluster_data$membership)]

ggplot(
  data = dm_clusters_df,
  mapping = aes(x = DM1, y = DM2)
) +
  geom_point(mapping = aes(colour = cluster), size = 0.75, alpha = 0.5) +
  theme_bw() +
  ggtitle("Diffusion maps on clustered data")
```

![](diffusion_map_files/figure-html/clustered%20data%20-%20diffusion%20maps-1.png)

You can typically read off cluster identity from the discrete positions,
but any internal structure within each cluster is gone. If this is what
your data looks like, reach for t-SNE, UMAP or PaCMAP instead.

#### Swiss roll

The swiss roll is a textbook example for diffusion maps, one of the
canonical test cases in the original literature. The anisotropic
normalisation should recover the underlying 2D manifold cleanly.

``` r

dm_swissroll <- diffusion_maps(
  data = swissroll_data$data,
  k = 15L,
  knn_method = "kmknn",
  seed = 42L
)

dm_swissroll_df <- as.data.table(dm_swissroll) %>%
  `colnames<-`(c("DM1", "DM2")) %>%
  .[, z_axis := swissroll_data$data[, 3]]

ggplot(
  data = dm_swissroll_df,
  mapping = aes(x = DM1, y = DM2)
) +
  geom_point(
    mapping = aes(fill = z_axis),
    shape = 21,
    size = 2,
    alpha = 0.5
  ) +
  scale_fill_viridis_c() +
  theme_bw() +
  ggtitle("Diffusion maps on swissroll data")
```

![](diffusion_map_files/figure-html/swissroll%20data%20-%20diffusion%20maps-1.png)

The roll unfolds along a clean gradient along the colour axis, which is
the behaviour we want. For this class of problem, diffusion maps is
arguably the most principled choice available.

#### Trajectory

Branching trajectories are another strong use case, though the embedding
aesthetic differs from PHATE.

``` r

dm_trajectory <- diffusion_maps(
  data = trajectory_data$data,
  k = 15L,
  seed = 42L
)

dm_trajectory_df <- as.data.table(dm_trajectory) %>%
  `colnames<-`(c("DM1", "DM2")) %>%
  .[, branch := trajectory_data$membership]

ggplot(
  data = dm_trajectory_df[
    sample(1:nrow(dm_trajectory_df), nrow(dm_trajectory_df)),
  ],
  mapping = aes(x = DM1, y = DM2)
) +
  geom_point(
    mapping = aes(colour = branch),
    alpha = 0.5,
    size = 0.75
  ) +
  theme_bw() +
  scale_colour_viridis_c(option = "turbo") +
  ggtitle("Diffusion maps on trajectory data")
```

![](diffusion_map_files/figure-html/trajectory%20data%20-%20diffusion%20maps-1.png)

The branches come out as distinct directions in the embedding with the
branching point in between. Compared to PHATE on the same data,
diffusion maps tends to place branches along more orthogonal-looking
axes. Both are valid representations of the same underlying structure.

### Using pre-computed kNN graphs

As with PHATE and t-SNE, you can skip repeated kNN searches across
parameter sweeps by precomputing the graph once.

``` r

precomputed_knn <- generate_knn_graph(
  data = trajectory_data$data,
  k = 15L,
  .verbose = FALSE
)

dm_from_knn <- diffusion_maps(
  data = trajectory_data$data,
  knn = precomputed_knn,
  k = 15L,
  seed = 42L
)

dm_from_knn_df <- as.data.table(dm_from_knn) %>%
  `colnames<-`(c("DM1", "DM2")) %>%
  .[, branch := trajectory_data$membership]

ggplot(
  data = dm_from_knn_df[
    sample(1:nrow(dm_from_knn_df), nrow(dm_from_knn_df)),
  ],
  mapping = aes(x = DM1, y = DM2)
) +
  geom_point(mapping = aes(colour = branch), alpha = 0.5, size = 0.75) +
  theme_bw() +
  scale_colour_viridis_c(option = "turbo") +
  ggtitle("Diffusion maps from kNN graph")
```

![](diffusion_map_files/figure-html/diffusion%20maps%20-%20pre-computed%20kNN-1.png)

With the graph fixed, you can iterate on `alpha_norm`, `t_custom`,
`bandwidth_scale`, and the landmark settings at minimal additional cost.

### Landmark diffusion maps

The same landmark approach as in PHATE is available: select a
representative subset, eigendecompose the L x L landmark operator, and
Nystroem-extend the result back to the full dataset. Unlike PHATE, it is
off by default (`n_landmarks = NULL`). The full operator stays sparse
and is eigendecomposed with a sparse solver, while the landmark operator
is dense. On moderate data the full operator is usually the faster of
the two (see the benchmarks below), so reach for landmarks on very large
data.

`landmark_method` accepts the same three options as PHATE:

- **`"spectral"`** (default): spectral-clustering-based selection, most
  geometrically representative, most expensive.
- **`"random"`**: uniform random sampling, fast, uneven coverage on
  non-uniform density.
- **`"density"`**: dampened degree-weighted sampling, cheaper than
  spectral, may miss rare branches.

``` r

large_trajectory <- manifold_synthetic_data(
  type = "trajectory",
  n_samples = 25000L
)

dm_landmark <- diffusion_maps(
  data = large_trajectory$data,
  k = 15L,
  dm_params = params_diffusion_maps(
    n_landmarks = 1024L,
    landmark_method = "spectral"
  ),
  seed = 42L
)

dm_landmark_df <- as.data.table(dm_landmark) %>%
  `colnames<-`(c("DM1", "DM2")) %>%
  .[, branch := large_trajectory$membership]

ggplot(
  data = dm_landmark_df[
    sample(1:nrow(dm_landmark_df), nrow(dm_landmark_df)),
  ],
  mapping = aes(x = DM1, y = DM2)
) +
  geom_point(mapping = aes(colour = branch), alpha = 0.5, size = 0.75) +
  theme_bw() +
  scale_colour_viridis_c(option = "turbo") +
  ggtitle("Diffusion maps with 1024 landmarks (spectral)")
```

![](diffusion_map_files/figure-html/diffusion%20maps%20-%20landmarks-1.png)

And the cheaper random-landmark version:

``` r

dm_landmark_random <- diffusion_maps(
  data = large_trajectory$data,
  k = 15L,
  dm_params = params_diffusion_maps(
    n_landmarks = 1024L,
    landmark_method = "random"
  ),
  seed = 42L
)

dm_landmark_random_df <- as.data.table(dm_landmark_random) %>%
  `colnames<-`(c("DM1", "DM2")) %>%
  .[, branch := large_trajectory$membership]

ggplot(
  data = dm_landmark_random_df[
    sample(1:nrow(dm_landmark_random_df), nrow(dm_landmark_random_df)),
  ],
  mapping = aes(x = DM1, y = DM2)
) +
  geom_point(mapping = aes(colour = branch), alpha = 0.5, size = 0.75) +
  theme_bw() +
  scale_colour_viridis_c(option = "turbo") +
  ggtitle("Diffusion maps with 1024 landmarks (random)")
```

![](diffusion_map_files/figure-html/diffusion%20maps%20-%20landmarks,%20using%20random-1.png)

The trajectory topology is recovered in both cases, with minor
differences in how uniformly the branches are sampled.

### Benchmarks

> **Note**
>
> Vignettes were built locally on a MacBook Pro M1 Max, not on GH
> runners. This gives an idea of speed on a decent, but older machine.

#### Against destiny

The most widely used R implementation of diffusion maps is
[`destiny`](https://bioconductor.org/packages/destiny/) (Bioconductor),
which implements the Haghverdi et al. variant aimed at single-cell data.
Its defaults line up with ours: a local (adaptive) Gaussian kernel and
density normalisation, which corresponds to `alpha_norm = 1`. We match
`k` and ask destiny for two eigenvectors only, and skip its diffusion
pseudotime step.

``` r

dm_destiny <- destiny::DiffusionMap(
  data = trajectory_data$data,
  k = 15L,
  n_eigs = 2L,
  suppress_dpt = TRUE,
  verbose = FALSE
)

comparison_df <- rbind(
  data.table(
    DM1 = destiny::eigenvectors(dm_destiny)[, 1],
    DM2 = destiny::eigenvectors(dm_destiny)[, 2],
    branch = trajectory_data$membership,
    method = "destiny"
  ),
  data.table(
    DM1 = dm_trajectory[, 1],
    DM2 = dm_trajectory[, 2],
    branch = trajectory_data$membership,
    method = "manifoldsR"
  )
)

ggplot(
  data = comparison_df[sample(1:nrow(comparison_df), nrow(comparison_df)), ],
  mapping = aes(x = DM1, y = DM2)
) +
  geom_point(mapping = aes(colour = branch), alpha = 0.5, size = 0.75) +
  facet_wrap(~method, scales = "free") +
  theme_bw() +
  scale_colour_viridis_c(option = "turbo") +
  ggtitle("destiny vs manifoldsR on trajectory data")
```

![](diffusion_map_files/figure-html/dm%20-%20destiny%20comparison-1.png)

Same picture, up to sign and scale: eigenvectors have no fixed sign, and
`manifoldsR` scales them by lambda^t while destiny returns them
unscaled. Now the timings:

``` r

microbenchmark::microbenchmark(
  destiny = {
    destiny::DiffusionMap(
      data = trajectory_data$data,
      k = 15L,
      n_eigs = 2L,
      suppress_dpt = TRUE,
      verbose = FALSE
    )
  },
  manifoldsR = {
    diffusion_maps(
      data = trajectory_data$data,
      k = 15L,
      seed = 42L,
      .verbose = FALSE
    )
  },
  times = 1L
)
#> Unit: milliseconds
#>        expr       min        lq      mean    median        uq       max neval
#>     destiny 9702.1298 9702.1298 9702.1298 9702.1298 9702.1298 9702.1298     1
#>  manifoldsR  196.2598  196.2598  196.2598  196.2598  196.2598  196.2598     1
```

As elsewhere in `manifoldsR`, the whole pipeline (kNN, kernel, choosing
t, eigendecomposition) stays inside Rust.

#### Full operator vs landmarks

On the larger trajectory data from above, the full operator against the
two landmark methods:

``` r

microbenchmark::microbenchmark(
  full_operator = {
    diffusion_maps(
      data = large_trajectory$data,
      k = 15L,
      seed = 42L,
      .verbose = FALSE
    )
  },
  landmarks_spectral = {
    diffusion_maps(
      data = large_trajectory$data,
      k = 15L,
      dm_params = params_diffusion_maps(n_landmarks = 2048L),
      seed = 42L,
      .verbose = FALSE
    )
  },
  landmarks_random = {
    diffusion_maps(
      data = large_trajectory$data,
      k = 15L,
      dm_params = params_diffusion_maps(
        n_landmarks = 2048L,
        landmark_method = "random"
      ),
      seed = 42L,
      .verbose = FALSE
    )
  },
  times = 1L
)
#> Unit: milliseconds
#>                expr       min        lq      mean    median        uq       max
#>       full_operator  464.2636  464.2636  464.2636  464.2636  464.2636  464.2636
#>  landmarks_spectral 1316.8816 1316.8816 1316.8816 1316.8816 1316.8816 1316.8816
#>    landmarks_random  730.2522  730.2522  730.2522  730.2522  730.2522  730.2522
#>  neval
#>      1
#>      1
#>      1
```

The landmark path pays a fixed cost for choosing t on the dense landmark
operator, and spectral selection adds to it. The Nystroem extension
itself is cheap. Landmarks are there for data where the full operator no
longer fits comfortably.
