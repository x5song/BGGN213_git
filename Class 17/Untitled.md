# Class 17
Xiaoxian Song

``` r
pop_file <- read.table("https://bioboot.github.io/bggn213_F26/class-material/rs8067378_ENSG00000172057.6.txt", header = TRUE)
head(pop_file)
```

       sample geno      exp
    1 HG00367  A/G 28.96038
    2 NA20768  A/G 20.24449
    3 HG00361  A/A 31.32628
    4 HG00135  A/A 34.11169
    5 NA18870  G/G 18.25141
    6 NA11993  A/A 32.89721

> Q13.Read this file into R and determine the sample size for each
> genotype and their corresponding median expression levels for each of
> these genotypes.

``` r
#sample size for each genotype:
table(pop_file$geno)
```


    A/A A/G G/G 
    108 233 121 

``` r
#Corresponding median:

median(pop_file$exp[pop_file$geno == "A/A"])
```

    [1] 31.24847

``` r
median(pop_file$exp[pop_file$geno == "A/G"])
```

    [1] 25.06486

``` r
median(pop_file$exp[pop_file$geno == "G/G"])
```

    [1] 20.07363

``` r
library(ggplot2)
ggplot(pop_file) + 
  aes(x = geno, y = exp)+
  geom_boxplot()+
  labs(x = "rs8067378 genotype", y = "ORMDL3 expression")
```

![](Untitled_files/figure-commonmark/unnamed-chunk-4-1.png)

The boxplot shows that samples with the A/A genotype have higher ORMDL3
expression than those with G/G, with median expression levels of
approximately 30 and 20, respectively. A/G samples show intermediate
expression. These results suggest that rs8067378 genotype is associated
with ORMDL3 expression, with the G allele associated with lower
expression.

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
