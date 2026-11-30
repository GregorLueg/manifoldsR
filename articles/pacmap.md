# Using PaCMAP

## PaCMAP in manifoldsR

`manifoldsR` provides a fast Rust-based implementation of
[PaCMAP](https://arxiv.org/abs/2012.04456) (Pairwise Controlled Manifold
Approximation), a dimensionality reduction method that explicitly
balances local and global structure preservation through a principled
pair-type decomposition and phased optimisation schedule.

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

PaCMAP constructs its embedding through three types of point pairs, each
targeting a different aspect of structure. **Near pairs** (k-nearest
neighbours) preserve local neighbourhoods. **Mid-near pairs** are the
second closest of six random points, and act as a medium-range
attractive force that anchors global structure. **Further pairs** are
random distant points, excluding the near pairs, that contribute a
repulsive force preventing collapse.

The key insight in PaCMAP is its **phased optimisation schedule**. In
the first phase, the mid-near weight decays from 1000 to 3, pulling
points into a globally coherent arrangement before local structure is
resolved. In the second phase, the mid-near weight holds at 3 while the
near pair weight rises to 3, allowing fine local structure to emerge
without destroying the global layout established in phase 1. The third
and last phase runs with near and further pairs only, refining the local
structure.

This stands in contrast to UMAP, which optimises a single objective from
the start and consequently trades off local against global structure
throughout. The practical effect is that PaCMAP tends to preserve
inter-cluster distances more faithfully than UMAP, without sacrificing
local separation.

A few things to keep in mind:

- **PCA initialisation is strongly recommended.** Unlike UMAP, where
  spectral initialisation works well, PaCMAP with random initialisation
  degrades global structure significantly. The default here is `"pca"`
  for this reason.
- **`n_near` is less sensitive than `k` in UMAP.** The paper default of
  10 works well across a wide range of datasets. The kNN search runs
  `n_near + 50` wide, and the near pairs are the best of those by
  locally scaled distance.
- **Mid-near pairs don’t come from the kNN graph.** Each one is the
  second closest of six random points. A pre-computed graph needs at
  least `n_near` neighbours, but the near pairs are ranked from what it
  holds, so build it `n_near + 50` wide.

### Running PaCMAP

We use the same synthetic datasets as in the other vignettes.

``` r

cluster_data <- manifold_synthetic_data(
  type = "cluster",
  n_samples = 25000L,
  parameters = params_clusters(n_clusters = 15L)
)

swissroll_data <- manifold_synthetic_data(
  type = "swiss_roll",
  n_samples = 1000L
)

trajectory_data <- manifold_synthetic_data(
  type = "trajectory",
  n_samples = 25000L
)
```

#### Clustered data

PaCMAP handles discrete cluster structure well. The mid-near phase
anchors the global inter-cluster distances before local structure is
resolved, so clusters end up at geometrically meaningful relative
positions rather than arranged arbitrarily as in UMAP.

``` r

pca_clusters <- prcomp(cluster_data$data)

pca_clusters_df <- as.data.table(pca_clusters$x[, 1:2]) %>%
  `colnames<-`(c("PC1", "PC2")) %>%
  .[, cluster := as.factor(cluster_data$membership)]

ggplot(
  data = pca_clusters_df,
  mapping = aes(x = PC1, y = PC2)
) +
  geom_point(
    mapping = aes(colour = cluster),
    size = 0.75,
    alpha = 0.5
  ) +
  theme_bw() +
  ggtitle("PCA on clustered data")
```

![](pacmap_files/figure-html/clustered%20data%20-%20pca-1.png)

Let’s check out how PaCMAP looks like … ?

``` r

pacmap_clusters <- pacmap(
  data = cluster_data$data,
  pacmap_params = params_pacmap(
    optimiser = "adam"
  ),
  seed = 42L
)

pacmap_clusters_df <- as.data.table(pacmap_clusters) %>%
  `colnames<-`(c("PaCMAP1", "PaCMAP2")) %>%
  .[, cluster := as.factor(cluster_data$membership)]

ggplot(
  data = pacmap_clusters_df,
  mapping = aes(x = PaCMAP1, y = PaCMAP2)
) +
  geom_point(
    mapping = aes(colour = cluster),
    size = 0.75,
    alpha = 0.5
  ) +
  theme_bw() +
  ggtitle("PaCMAP on clustered data") +
  scale_color_viridis_d(option = "turbo")
```

![](pacmap_files/figure-html/clustered%20data%20-%20pacmap-1.png)

The clusters are well-separated. Another interesting detail is that we
have some points that are further away from the rest and the actual
statistical noise of the data is being better captured here.

#### Swiss roll

The Swiss roll tests continuous manifold preservation. PaCMAP should
unroll it cleanly, with the colour gradient along the roll preserved in
the embedding.

``` r

pacmap_swissroll <- pacmap(
  data = swissroll_data$data,
  knn_method = "exhaustive",
  pacmap_params = params_pacmap(
    optimiser = "adam_parallel"
  ),
  seed = 42L
)

pacmap_swissroll_df <- as.data.table(pacmap_swissroll) %>%
  `colnames<-`(c("PaCMAP1", "PaCMAP2")) %>%
  .[, z_axis := swissroll_data$data[, 3]]

ggplot(
  data = pacmap_swissroll_df,
  mapping = aes(x = PaCMAP1, y = PaCMAP2)
) +
  geom_point(
    mapping = aes(fill = z_axis),
    shape = 21,
    size = 2,
    alpha = 0.5
  ) +
  scale_fill_viridis_c() +
  theme_bw() +
  ggtitle("PaCMAP on Swiss roll data")
```

![](pacmap_files/figure-html/swissroll%20data%20-%20pacmap-1.png)

Also, in this case, PaCMAP can actually identify the underlying
Swissrole structure better than tSNE or UMAP (please refer to these
vignettes to see the differences).

#### Trajectory

The trajectory data tests whether branching structure is preserved.
PaCMAP’s mid-near phase should keep the branches at sensible relative
positions, though PHATE remains the stronger choice if trajectory
recovery is the primary goal.

``` r

pacmap_trajectory <- pacmap(
  data = trajectory_data$data,
  pacmap_params = params_pacmap(
    optimiser = "adam_parallel"
  ),
  seed = 42L
)

pacmap_trajectory_df <- as.data.table(pacmap_trajectory) %>%
  `colnames<-`(c("PaCMAP1", "PaCMAP2")) %>%
  .[, branch := trajectory_data$membership]

ggplot(
  data = pacmap_trajectory_df[
    sample(1:nrow(pacmap_trajectory_df), nrow(pacmap_trajectory_df)),
  ],
  mapping = aes(x = PaCMAP1, y = PaCMAP2)
) +
  geom_point(
    mapping = aes(colour = branch),
    alpha = 0.5,
    size = 1
  ) +
  theme_bw() +
  scale_colour_viridis_c(option = "turbo") +
  ggtitle("PaCMAP on trajectory data")
```

![](pacmap_files/figure-html/trajectory%20data%20-%20pacmap-1.png)

#### Hierarchical structure

The hierarchical cluster data is where the difference between PaCMAP and
UMAP is most stark. UMAP tends to collapse supergroup distances
arbitrarily — clusters from different supergroups can end up adjacent,
and the global relational structure is lost. PaCMAP’s mid-near phase
anchors the supergroup distances before local structure is resolved.
Let’s generate first the hierarchical data.

``` r

hierarchical_data <- manifold_synthetic_data(
  type = "hierarchical",
  n_samples = 25000L,
  parameters = params_hierarchical(point_std = 0.8)
)
```

And now let’s run PacMAP over that hierarchical data

``` r

pacmap_hierarchical <- pacmap(
  data = hierarchical_data$data,
  pacmap_params = params_pacmap(
    optimiser = "adam"
  ),
  seed = 42L
)

pacmap_hierarchical_df <- as.data.table(pacmap_hierarchical) %>%
  `colnames<-`(c("PaCMAP1", "PaCMAP2")) %>%
  .[, supergroup := as.factor(hierarchical_data$membership$supergroup)] %>%
  .[, subgroup := as.factor(hierarchical_data$membership$subgroup)]

ggplot(
  data = pacmap_hierarchical_df,
  mapping = aes(x = PaCMAP1, y = PaCMAP2)
) +
  geom_point(
    mapping = aes(colour = subgroup, shape = supergroup),
    size = 1,
    alpha = 0.5
  ) +
  theme_bw() +
  ggtitle("PaCMAP on hierarchical data") +
  scale_colour_viridis_d()
```

![](pacmap_files/figure-html/hierarchical%20data%20-%20pacmap-1.png)

And compare to UMAP

``` r

umap_hierarchical <- umap(
  data = hierarchical_data$data,
  k = 15L,
  seed = 42L,
  .verbose = TRUE
)
#> Using n_epochs = 500 (Adam optimiser or dataset <=10k samples)

umap_hierarchical_df <- as.data.table(umap_hierarchical) %>%
  `colnames<-`(c("UMAP1", "UMAP2")) %>%
  .[, supergroup := as.factor(hierarchical_data$membership$supergroup)] %>%
  .[, subgroup := as.factor(hierarchical_data$membership$subgroup)]

ggplot(
  data = umap_hierarchical_df,
  mapping = aes(x = UMAP1, y = UMAP2)
) +
  geom_point(
    mapping = aes(colour = subgroup, shape = supergroup),
    size = 1,
    alpha = 0.5
  ) +
  theme_bw() +
  ggtitle("UMAP on hierarchical data") +
  scale_colour_viridis_d()
```

![](pacmap_files/figure-html/hierarchical%20data%20-%20umap-1.png)

In the PaCMAP embedding, the three supergroups occupy clearly distinct
regions of the embedding space at distances roughly proportional to
their true separation. Within each supergroup the subclusters are
cleanly resolved. In the UMAP embedding the supergroup distances are
arbitrary — subclusters from different supergroups may be placed closer
together than subclusters within the same supergroup. The global
structure is lost in UMAP compared to PacMAP.

### LocalMAP

[LocalMAP](https://arxiv.org/abs/2412.15426) (Wang et al. 2024) keeps
PaCMAP’s first two phases and swaps out the third. The mid-near pairs
drop out, the near-pair pull is scaled by distance, and every 10 epochs
each point redraws its further pairs from points within `max_distance`
in the current embedding. Repulsion then comes from points that are
close in the layout but not in the data, which is exactly where PaCMAP
leaves clusters touching. Same parameters as
[`params_pacmap()`](https://gregorlueg.github.io/manifoldsR/reference/params_pacmap.md)
plus `max_distance` (default `10`), and like PaCMAP it gives the same
coordinates at a given seed whatever the thread count.

``` r

localmap_hierarchical <- localmap(
  data = hierarchical_data$data,
  seed = 42L
)

localmap_hierarchical_df <- as.data.table(localmap_hierarchical) %>%
  `colnames<-`(c("LocalMAP1", "LocalMAP2")) %>%
  .[, supergroup := as.factor(hierarchical_data$membership$supergroup)] %>%
  .[, subgroup := as.factor(hierarchical_data$membership$subgroup)]

ggplot(
  data = localmap_hierarchical_df,
  mapping = aes(x = LocalMAP1, y = LocalMAP2)
) +
  geom_point(
    mapping = aes(colour = subgroup, shape = supergroup),
    size = 1,
    alpha = 0.5
  ) +
  theme_bw() +
  ggtitle("LocalMAP on hierarchical data") +
  scale_colour_viridis_d()
```

![](pacmap_files/figure-html/hierarchical%20data%20-%20localmap-1.png)

Same arrangement as PaCMAP, supergroups in the same places. PaCMAP
already keeps these clusters well apart, so there’s nothing for the
local repulsion to fix here; the clusters just come out a bit wider.
LocalMAP earns its keep where PaCMAP leaves neighbouring clusters fused.

``` r

localmap_swissroll <- localmap(
  data = swissroll_data$data,
  knn_method = "exhaustive",
  seed = 42L
)

localmap_swissroll_df <- as.data.table(localmap_swissroll) %>%
  `colnames<-`(c("LocalMAP1", "LocalMAP2")) %>%
  .[, z_axis := swissroll_data$data[, 3]]

ggplot(
  data = localmap_swissroll_df,
  mapping = aes(x = LocalMAP1, y = LocalMAP2)
) +
  geom_point(
    mapping = aes(fill = z_axis),
    shape = 21,
    size = 2,
    alpha = 0.5
  ) +
  scale_fill_viridis_c() +
  theme_bw() +
  ggtitle("LocalMAP on Swiss roll data")
```

![](pacmap_files/figure-html/swissroll%20data%20-%20localmap-1.png)

The flip side: on a sparse continuous sheet the local repulsion works
against you. The 1k swiss roll falls apart into strips where PaCMAP kept
it in one piece. For continuous manifolds, stick with PaCMAP.

### Using pre-computed kNN graphs

As with the other methods, if you want to vary PaCMAP-specific
parameters without repeating the kNN search, precompute the graph first.

``` r

precomputed_knn <- generate_knn_graph(
  data = cluster_data$data,
  k = 60L, # n_near + 50, as the internal search
  knn_method = "balltree",
  .verbose = FALSE
)

pacmap_from_knn <- pacmap(
  data = cluster_data$data,
  knn = precomputed_knn,
  seed = 42L
)
```

With the kNN fixed, we can quickly vary the phase schedule. For example,
extending phase 1 to give the global structure more time to settle:

``` r

pacmap_long_phase1 <- pacmap(
  data = cluster_data$data,
  knn = precomputed_knn,
  pacmap_params = params_pacmap(
    n_further = 5L,
    phase1_end = 250L,
    phase2_end = 400L
  ),
  seed = 42L
)

pacmap_long_phase1_df <- as.data.table(pacmap_long_phase1) %>%
  `colnames<-`(c("PaCMAP1", "PaCMAP2")) %>%
  .[, membership := as.factor(cluster_data$membership)]

ggplot(
  data = pacmap_long_phase1_df,
  mapping = aes(x = PaCMAP1, y = PaCMAP2)
) +
  geom_point(mapping = aes(colour = membership), alpha = 0.5, size = 0.75) +
  theme_bw() +
  scale_colour_viridis_d(option = "turbo") +
  ggtitle("PaCMAP with extended phase 1")
```

![](pacmap_files/figure-html/pacmap%20-%20pre-computed%20kNN,%20different%20params-1.png)

We can appreciate that the points are now all squashed into single
points. This is the overall macrostructure in the data.

### Benchmarks

> **Note**
>
> Vignettes were built locally on a MacBook Pro M1 Max, not on GH
> runners. This gives an idea of speed on a decent, but older machine.

``` r

benchmark_data <- manifold_synthetic_data(
  type = "cluster",
  n_samples = 10000L
)

microbenchmark::microbenchmark(
  manifold_umap = {
    umap(
      data = benchmark_data$data,
      k = 15L,
      seed = 42L,
      .verbose = FALSE
    )
  },
  manifold_pacmap = {
    pacmap(
      data = benchmark_data$data,
      seed = 42L,
      .verbose = FALSE
    )
  },
  times = 3L
)
#> Warning in microbenchmark::microbenchmark(manifold_umap = {: less accurate
#> nanosecond times to avoid potential integer overflows
#> Unit: milliseconds
#>             expr      min       lq     mean   median       uq      max neval
#>    manifold_umap 431.0772 436.8415 440.1295 442.6058 444.6556 446.7055     3
#>  manifold_pacmap 173.9652 176.0795 179.3040 178.1939 181.9734 185.7530     3
#>  cld
#>   a 
#>    b
```

PaCMAP is generally slower than UMAP on the same data since it processes
all pairs every epoch rather than sampling. The three-phase schedule
with 450 epochs (vs UMAP’s 200 to 500) compounds this. For most datasets
up to ~50k samples this is not a concern in practice, but on very large
data the difference becomes noticeable.
