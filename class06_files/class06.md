# Class 06 R functions
Xiaoxian Song (200290702

\##Background

All functions in R have at least 3 things:

- a *name* (we pick this and use it to call the function)
- input *argument* (one or more comma separated inputs)
- the *body* (the lines of R code that do the work of the function)

## A first function

``` r
add <- function(x, y=0) {
  x + y 
}
```

We can test it out

``` r
add (1,100)
```

    [1] 101

``` r
add (c(1,2,10), 100)
```

    [1] 101 102 110

``` r
add (100)
```

    [1] 100

Function argument can be *required* or *optional*. THis hust means they
have a default fall back value that is used if the user does not supply
one (like ‘y’ input above)

``` r
add (1, 100)
```

    [1] 101

``` r
add2 <- function(x, y=0, z) {
  x + y + z
}
```

``` r
add2 (1, 100, 10)
```

    [1] 111

**Side-notes** R has the ablility to take take any number of inputs but
you don’t have to spell out like our `x`, `y`, `z` via `...` called
“dots” or “elipses” inpute argument.

We can explicitly output or **return** a value fro a function with the
special function `return()`. It’s often a good idea to use this even
though we might not need it.

``` r
generate_dna <- function(seqlength=25){
  sample(c("A", "T", "G", "C"), size =20, replace =TRUE)
}
```

``` r
generate_dna(15)
```

     [1] "G" "C" "T" "G" "G" "A" "G" "G" "G" "G" "T" "C" "T" "G" "C" "C" "C" "A" "A"
    [20] "C"

\###Optional formate switch At the minute our lovely function returns
sequences like this “G” “G” “T” “A” i.e. A multi charactor vector with
one nucleotide per element of the vector.

We may want it to look like this “GGGT”, which will likely be more
useful.

A base R function thay might help us here is `paste()`

``` r
generate_dna <- function(seqlength=25, fasta = TRUE){
  output <- sample(c("A", "T", "G", "C"), size =seqlength, replace =TRUE)
  cat("Hello...")
  
  if(fasta){
    cat("...is it me your looking for...")
    output <- paste(output, collapse="")
  }
  return(output)
}
```

``` r
generate_dna(10, fasta = TRUE)
```

    Hello......is it me your looking for...

    [1] "GCACCCCTAC"

``` r
x <- generate_dna(6, fasta=TRUE)
```

    Hello......is it me your looking for...

We want FASTA format like the rest of the world uses \>len6

``` r
generate_dna <- function(seqlength=25, fasta = TRUE){
  n <- sample(c("A", "T", "G", "C"), size =seqlength, replace =TRUE)
  
  if(fasta){
    id <-paste(">len", seqlength, sep="")
    n <- paste( n, collapse="")
    
    cat(id, n, sep = "\n")
  }
  return(n)
}
```

``` r
x <- generate_dna(7)
```

    >len7
    CTCTGGT

> Q. Write a function called `generate_protein()` that makes random
> peptide of a user specified length in FASTA formate?.

``` r
generate_protein <- function(seqlength=10, fasta = TRUE){
  n <- sample(c("A", "C", "D", "E", "F", "G", "H", "I", "K", "L", "M", "N", "P", "Q", "R", "S", "T", "V", "W", "Y"), size = seqlength, replace = TRUE)
  
    if(fasta){
    id <-paste(">len", seqlength, sep="")
    n <- paste( n, collapse="")
    
    cat(id, n, sep = "\n")
  }
}
```

``` r
generate_protein(10)
```

    >len10
    LAEDPVCCVH

> Q. Use our new `generate_protein()` function to make a series of
> random protein sequences ranging from 6-13 amino acids in length.

``` r
for(i in 6:13){
  x <- generate_protein(i)
}
```

    >len6
    NFSCDE
    >len7
    SATKMTL
    >len8
    QYNWGPID
    >len9
    LSPGYSYPD
    >len10
    TGLGMMDPQH
    >len11
    YIIACHEPQVG
    >len12
    HGVCIRQGWNFD
    >len13
    VFEFQNQLLMLVY

Another very R specific way to do this is with the `sapply()` function

``` r
sapply(6:13, generate_protein)
```

    >len6
    IYHRAS
    >len7
    FWHKTMM
    >len8
    QEMLHWPV
    >len9
    YWDLHHYQK
    >len10
    ENMMHNFSIL
    >len11
    FLMADHIIFHW
    >len12
    HTESYYCEDREE
    >len13
    NHQGTVNAVIKDI

    [[1]]
    NULL

    [[2]]
    NULL

    [[3]]
    NULL

    [[4]]
    NULL

    [[5]]
    NULL

    [[6]]
    NULL

    [[7]]
    NULL

    [[8]]
    NULL

> Q. Are these sequences in nature. To test this we will BLASRp all of
> then against the NR database.

| Len | Cover | Ide | Uniq |
|-----|-------|-----|------|
| 6   | 100   | 100 | no   |
| 7   | 100   | 100 | no   |
| 8   | 100   | 100 | no   |
| 9   | 89    | 100 | yes  |
| 10  | 100   | 80  | yes  |
| 11  | 100   | 77  | yes  |
| 12  | 83    | 90  | yes  |
| 13  | 62    | 100 | yes  |

MHC molecule boud and present short peptide sequences to T cells. MHC-I
bind peptides with 8-10 amino acids and MHC-II bind 13-25 amino acids.
The number of 8 renders peptide uniqueness so that T cell will not be
triggered nonspecifically.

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
