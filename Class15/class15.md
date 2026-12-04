# Class 15
Xiaoxian Song

Nano is just a very basic text editor pwd: print working dir ls: list
files and dirs cd: change dir rm: remove (i.e. delete) cp: copy files or
dirs ‘cp SOURCE DESTINATION’ mv: copy files or dirs ‘cp SOURCE
DESTINATION’

> Q1.What does the star character accomplish in gunzip \*.faa.gz command
> here? Ask Barry, or your class neighbor, if you are not sure!

It unzip all file ending with “faa.gz.”

> Q2.How many sequences are in this mouse.1.protein.faa file? Hint: Try
> using grep to figure this out…

57055

> Q5. How would you determine how many sequences are in the mm-second.fa
> file?

grep -c “\>” mm-second.fa

``` r
res <- read.delim( "results.tsv" , header=FALSE)

# Set the colnames
colnames(res) <- c("qseqid", "sseqid", "pident",
                   "length", "mismatch", "gapopen",
                   "qstart", "qend", "sstart",
                   "send", "evalue", "bitscore")
```

``` r
head (res)
```

           qseqid         sseqid pident length mismatch gapopen qstart qend sstart
    1 NP_034603.2 XP_002663941.1 44.444     90       46       1    644  733    295
    2 NP_034603.2 XP_021335885.1 41.667     96       46       2    644  733    295
    3 NP_034603.2 XP_087079376.1 33.333     90       33       2    644  733    295
    4 NP_036084.2 XP_073785644.1 24.265    136       97       1     87  216     18
    5 NP_036084.2 NP_001032795.1 23.392    171      124       2     52  216     53
    6 NP_036084.2 NP_001032763.1 26.573    143       98       3     87  224     87
      send   evalue bitscore
    1  380 4.71e-20     94.4
    2  386 3.44e-18     88.6
    3  357 5.03e-11     66.2
    4  153 1.72e-07     50.4
    5  222 1.74e-07     51.6
    6  227 1.83e-06     48.5

``` r
library(ggplot2)
ggplot(res) + aes(x = bitscore) + 
  geom_histogram()
```

    `stat_bin()` using `bins = 30`. Pick better value `binwidth`.

![](class15_files/figure-commonmark/unnamed-chunk-3-1.png)

``` r
summary(res$bitscore)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
       26.2   184.0   225.0   223.3   266.0   897.0 

``` r
ggplot(res, aes(x = pident, y = bitscore)) +
  geom_point()
```

![](class15_files/figure-commonmark/unnamed-chunk-4-1.png)

``` r
library(ggplot2)

ggplot(res, aes(x = pident * length, y = bitscore)) +
  geom_point(alpha = 0.1) +
  geom_smooth(method = "lm", se = FALSE, color = "red") +
  labs(
    x = "Percent Identity * Alignment Length",
    y = "Bit Score"
  )
```

    `geom_smooth()` using formula = 'y ~ x'

![](class15_files/figure-commonmark/unnamed-chunk-5-1.png)
