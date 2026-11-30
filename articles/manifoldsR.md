# Getting started with manifoldsR

manifoldsR gives R the embedding and clustering methods of the Rust
crates [manifolds-rs](https://github.com/GregorLueg/manifolds-rs),
[ann-search-rs](https://github.com/GregorLueg/ann-search-rs) and
[evoc-rs](https://github.com/GregorLueg/evoc-rs). UMAP, t-SNE, PHATE,
PaCMAP and friends all share one interface: a numeric matrix in, an
embedding out.

``` r

library(manifoldsR)
```

## Data

[`manifold_synthetic_data()`](https://gregorlueg.github.io/manifoldsR/reference/manifold_synthetic_data.md)
generates the toy data sets the tests use. Here, 2,000 points spread
across Gaussian clusters in 32 dimensions.

``` r

dat <- manifold_synthetic_data(type = "clusters", n_samples = 2000L)
dim(dat$data)
#> [1] 2000   32
```

## Embed

``` r

emb <- umap(dat$data, .verbose = FALSE)

plot(
  emb,
  col = dat$membership,
  pch = 16,
  cex = 0.4,
  xlab = "UMAP1",
  ylab = "UMAP2"
)
```

![](manifoldsR_files/figure-html/umap-1.png)

## Reuse the kNN graph

Every method starts with a kNN search. Build it once with
[`generate_knn_graph()`](https://gregorlueg.github.io/manifoldsR/reference/generate_knn_graph.md)
and hand it to as many methods as you like via `knn =`, so the search
only runs once. Check each method’s `knn` docs for how wide the graph
needs to be: t-SNE and PHATE want more neighbours than UMAP.

``` r

knn <- generate_knn_graph(dat$data, k = 15L, .verbose = FALSE)
knn
#> NearestNeighbours
#>   n_samples:    2000 
#>   k_neighbours: 15

emb_umap <- umap(dat$data, knn = knn, .verbose = FALSE)
emb_densmap <- densmap(dat$data, knn = knn, .verbose = FALSE)
```

## Cluster

EVoC clusters straight off the same graph:

``` r

clusters <- evoc(dat$data, knn = knn, .verbose = FALSE)
table(best_membership(clusters)$labels, dat$membership)
#>     
#>        0   1   2   3   4   5   6   7   8   9  10  11  12  13  14
#>   0    0   0   0   0   0   0  70   0   0   0   0   0   0   0   0
#>   1    0   0   0   0   0   0   0   0   0   0   0   0   0   0 182
#>   2    0   0   0   0 139   0   0   0   0   0   0   0   0   0   0
#>   3    0   0   0   0   0   0   0   0   0 152   0   0   0   0   0
#>   4    0   0   0   0   0   0   0  53   0   0   0   0   0   0   0
#>   5    0   0   0   0   0   0   0   0   0   0   0   0 144   0   0
#>   6  140   0   0   0   0   0   0   0   0   0   0   0   0   0   0
#>   7    0   0   0   0   0 215   0   0   0   0   0   0   0   0   0
#>   8    0 123   0   0   0   0   0   0   0   0   0   0   0   0   0
#>   9    0   0   0   0   0   0   0   0   0   0 134   0   0   0   0
#>   10   0   0   0   0   0   0   0   0   0   0   0 225   0   0   0
#>   11   0   0 142   0   0   0   0   0   0   0   0   0   0   0   0
#>   12   0   0   0  91   0   0   0   0   0   0   0   0   0   0   0
#>   13   0   0   0   0   0   0   0   0   0   0   0   0   0  64   0
#>   14   0   0   0   0   0   0   0   0 126   0   0   0   0   0   0
```

## Where next

The [articles](https://gregorlueg.github.io/manifoldsR/articles/) on the
package website go through each method in depth, with comparisons
against `uwot`, `Rtsne`, `phateR` and friends.
