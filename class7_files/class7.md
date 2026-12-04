# Class07
Xiaoxian Song (200290702)

## Background

Today we will explore some unsupervised machine learning methods that
are very popular in bioinformatics, including clustering and
dimensioality reduction methods.

## K-means clustering

The main function in “base R” for K-means is called `kmeans()`.

Before going to deep let’s make up some data to cluster where we know
the answer should be. For this we can use the `rnorm()` function:

``` r
rnorm(10)
```

     [1]  0.002526766 -1.116690148 -0.319044799 -0.343942613 -1.557083124
     [6] -1.975161177 -1.083151620  0.772263654 -0.805779209 -0.597073952

``` r
hist(rnorm(100000))
```

![](class7_files/figure-commonmark/unnamed-chunk-2-1.png)

> Q. Return 30 numbers centered at +3.

``` r
x <- c(rnorm (n=30, mean=3),
       rnorm (30, mean=-3))

z <- cbind(x=x, y=rev(x))
z
```

                  x         y
     [1,]  3.327158 -2.024806
     [2,]  3.338607 -2.524276
     [3,]  2.118585 -3.577001
     [4,]  3.925919 -3.333252
     [5,]  2.303276 -2.951979
     [6,]  3.302199 -2.312394
     [7,]  3.881064 -3.362466
     [8,]  2.217268 -2.883777
     [9,]  2.342846 -3.358910
    [10,]  2.456219 -2.541543
    [11,]  1.722968 -3.628477
    [12,]  4.703069 -3.588149
    [13,]  3.270169 -2.825254
    [14,]  2.507729 -2.575527
    [15,]  3.852609 -2.900012
    [16,]  1.561027 -4.249191
    [17,]  2.655285 -2.340520
    [18,]  3.896783 -1.538266
    [19,]  3.653291 -1.198401
    [20,]  2.996917 -1.382684
    [21,]  2.636627 -3.479189
    [22,]  4.668319 -2.637050
    [23,]  2.615040 -1.180553
    [24,]  2.827347 -3.273667
    [25,]  3.262892 -3.362795
    [26,]  3.158973 -3.376689
    [27,]  3.825845 -3.437588
    [28,]  3.050018 -1.937031
    [29,]  2.835029 -1.701806
    [30,]  2.939443 -2.338275
    [31,] -2.338275  2.939443
    [32,] -1.701806  2.835029
    [33,] -1.937031  3.050018
    [34,] -3.437588  3.825845
    [35,] -3.376689  3.158973
    [36,] -3.362795  3.262892
    [37,] -3.273667  2.827347
    [38,] -1.180553  2.615040
    [39,] -2.637050  4.668319
    [40,] -3.479189  2.636627
    [41,] -1.382684  2.996917
    [42,] -1.198401  3.653291
    [43,] -1.538266  3.896783
    [44,] -2.340520  2.655285
    [45,] -4.249191  1.561027
    [46,] -2.900012  3.852609
    [47,] -2.575527  2.507729
    [48,] -2.825254  3.270169
    [49,] -3.588149  4.703069
    [50,] -3.628477  1.722968
    [51,] -2.541543  2.456219
    [52,] -3.358910  2.342846
    [53,] -2.883777  2.217268
    [54,] -3.362466  3.881064
    [55,] -2.312394  3.302199
    [56,] -2.951979  2.303276
    [57,] -3.333252  3.925919
    [58,] -3.577001  2.118585
    [59,] -2.524276  3.338607
    [60,] -2.024806  3.327158

``` r
x <- c(rnorm (n=30, mean=3),
       rnorm (30, mean=-3))

z <- cbind(x=x, y=rev(x))
plot(z)
```

![](class7_files/figure-commonmark/unnamed-chunk-4-1.png)

``` r
x <- c(rnorm (n=30, mean=3),
       rnorm (30, mean=-3))

z <- cbind(x=x, y=rev(x))
kmeans(z, centers=2)
```

    K-means clustering with 2 clusters of sizes 30, 30

    Cluster means:
              x         y
    1  2.827066 -2.659359
    2 -2.659359  2.827066

    Clustering vector:
     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

    Within cluster sum of squares by cluster:
    [1] 78.58846 78.58846
     (between_SS / total_SS =  85.2 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

``` r
k <- kmeans(z, centers = 2)
k
```

    K-means clustering with 2 clusters of sizes 30, 30

    Cluster means:
              x         y
    1 -2.659359  2.827066
    2  2.827066 -2.659359

    Clustering vector:
     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

    Within cluster sum of squares by cluster:
    [1] 78.58846 78.58846
     (between_SS / total_SS =  85.2 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

> Q. How do you get at the main clusterinf result (i.e. the “clustering
> vector” a.k.a. membership vector)

``` r
k$cluster
```

     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

> Q. Make a results figure showing our data colored by cluster
> membership and bonus points add the cluster centers in a different
> color.

``` r
plot(z, col = k$cluster)
points(k$centers, col = "blue", pch=16, cex=2)
```

![](class7_files/figure-commonmark/unnamed-chunk-8-1.png)

> Q. Run K-means again and clustrer into 4 groups and show the resul
> figure as above.

``` r
k2 <- kmeans(z, centers=4)
k2
```

    K-means clustering with 4 clusters of sizes 13, 17, 17, 13

    Cluster means:
              x         y
    1  1.502754 -2.908969
    2  3.839775 -2.468480
    3 -2.468480  3.839775
    4 -2.908969  1.502754

    Clustering vector:
     [1] 1 2 2 2 1 2 2 1 1 1 2 1 2 2 2 2 1 1 2 2 2 1 2 2 1 1 1 1 2 2 3 3 4 4 4 4 3 3
    [39] 4 3 3 3 4 4 3 3 3 3 4 3 4 4 4 3 3 4 3 3 3 4

    Within cluster sum of squares by cluster:
    [1] 20.29160 16.63321 16.63321 20.29160
     (between_SS / total_SS =  93.0 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

``` r
plot(z, col = k2$cluster)
```

![](class7_files/figure-commonmark/unnamed-chunk-10-1.png)

> Q. Run kmwans with different values of `centers`between 1 and 10

``` r
ans <- NULL

for(i in 1:10) {
  cat(i, "\n")
  k <- kmeans(z, centers = i)
  ans <- c(ans, k$tot.withinss)
}
```

    1 
    2 
    3 
    4 
    5 
    6 
    7 
    8 
    9 
    10 

``` r
ans
```

     [1] 1060.20247  157.17692  115.51327   73.84961   97.97884   55.90218
     [7]   50.91269   49.85533   36.11472   32.45582

``` r
plot(ans, type = "o")
```

![](class7_files/figure-commonmark/unnamed-chunk-13-1.png)

## Hierarchical Clustering

The main function for hierarchical clustering in base R is called
`hclust()`. This function does not take our “raw” date directly, father
you must provide it with a “distance matrix” computed from your data.

``` r
d <- dist(z)
hc <- hclust(d)
hc
```


    Call:
    hclust(d = d)

    Cluster method   : complete 
    Distance         : euclidean 
    Number of objects: 60 

``` r
plot(hc)
```

![](class7_files/figure-commonmark/unnamed-chunk-15-1.png)

``` r
plot(hc)
abline(h=8, col = "red")
```

![](class7_files/figure-commonmark/unnamed-chunk-16-1.png)

We can “cut” our tree at a given height to yield groupings (i.e,
clusters). In R we do this with the `cutree()`.

``` r
cutree(hc, h=8)
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

We can also run `cutree()` with `k=2` instead of a given `h=` height
value.

``` r
grps <- cutree(hc, k=2)
grps
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

> Q. Make a results figure of our data `z` colored

## Principal Component Analysis

### data import

``` r
url <- "https://tinyurl.com/UK-foods"
x <- read.csv(url)
```

``` r
dim(x)
```

    [1] 17  5

``` r
head (x)
```

                   X England Wales Scotland N.Ireland
    1         Cheese     105   103      103        66
    2  Carcass_meat      245   227      242       267
    3    Other_meat      685   803      750       586
    4           Fish     147   160      122        93
    5 Fats_and_oils      193   235      184       209
    6         Sugars     156   175      147       139

``` r
rownames(x) <- x[ ,1]
```

``` r
x <- x[ ,-1]
```

``` r
barplot(as.matrix(x), beside=T, col=rainbow(nrow(x)))
```

![](class7_files/figure-commonmark/unnamed-chunk-23-1.png)

``` r
barplot(as.matrix(x), beside=F, col=rainbow(nrow(x)))
```

![](class7_files/figure-commonmark/unnamed-chunk-24-1.png)

``` r
pairs(x, col=rainbow(nrow(x)), pch=16)
```

![](class7_files/figure-commonmark/unnamed-chunk-25-1.png)

\##Heatmap

``` r
library(pheatmap)

pheatmap( as.matrix(x) )
```

![](class7_files/figure-commonmark/unnamed-chunk-26-1.png)

## PCA to the rescue

The main function in “base R” for PCA is called `prcomp()`

For this function we will want to take the transpose of our data so we
analyze the foods

``` r
pca <- prcomp(t(x))
```

we can see how well our PCAs are doing:

``` r
summary(pca)
```

    Importance of components:
                                PC1      PC2      PC3       PC4
    Standard deviation     324.1502 212.7478 73.87622 2.921e-14
    Proportion of Variance   0.6744   0.2905  0.03503 0.000e+00
    Cumulative Proportion    0.6744   0.9650  1.00000 1.000e+00

``` r
library(ggplot2)
```

Let’s make our main PC plot results figure.

``` r
ggplot(pca$x) + 
  aes(PC1, PC2) + 
  geom_point(col=c("orange","red", "blue", "darkgreen"))
```

![](class7_files/figure-commonmark/unnamed-chunk-30-1.png)

Finally, let’s plot the variable “loadings” i.e. how the original
variables contribute to the PC1.

``` r
ggplot(pca$rotation) + 
  aes(PC1, rownames(pca$rotation)) + 
  geom_col()
```

![](class7_files/figure-commonmark/unnamed-chunk-31-1.png)

Fresh fruits and fresh potatoes are the most standing out foods.

## Quarto

Quarto enables you to weave together content and executable code into a
finished document. To learn more about Quarto see <https://quarto.org>.

## Running Code

When you click the **Render** button a document will be generated that
includes both content and the output of embedded code. You can embed
code like this:

``` r
1 + 1
```

    [1] 2

You can add options to executable code like this

    [1] 4

The `echo: false` option disables the printing of code (only output is
displayed).
