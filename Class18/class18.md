# Class 18: Pertussis Mini-Project
Shuaa (TSS: 200177532)

## Background

Pertussis, also known as whooping cough, is a highly contagious
respiratory disease caused by the bacterium *Bordetella pertussis*. It
is characterized by severe coughing fits that can last for weeks and can
be particularly dangerous for infants and young children. Vaccination
has significantly reduced the incidence of pertussis, but outbreaks
still occur, especially in areas with low vaccination coverage.

Vaccination has significantly reduced the incidence of pertussis, but
outbreaks still occur, especially in areas with low vaccination
coverage.

## Case numbers over time

The CDC tracks Pertussis case numbers in the US since the 1920s.

> Q1. Using either the archival file (pertussis.csv)or the most recent
> data on the NNDSS assign the CDC pertussis case number data to a data
> frame called cdc and use ggplot to make a plot of cases numbers over
> time.

``` r
library(readr)
read_csv("pertussis.csv")
```

    Rows: 104 Columns: 3
    ── Column specification ────────────────────────────────────────────────────────
    Delimiter: ","
    chr (1): Status
    dbl (1): Year
    num (1): Cases

    ℹ Use `spec()` to retrieve the full column specification for this data.
    ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

    # A tibble: 104 × 3
        Year  Cases Status   
       <dbl>  <dbl> <chr>    
     1  1922 107473 Finalized
     2  1923 164191 Finalized
     3  1924 165418 Finalized
     4  1925 152003 Finalized
     5  1926 202210 Finalized
     6  1927 181411 Finalized
     7  1928 161799 Finalized
     8  1929 197371 Finalized
     9  1930 166914 Finalized
    10  1931 172559 Finalized
    # ℹ 94 more rows

``` r
library(ggplot2)
cdc <- read.csv("pertussis.csv")
ggplot(cdc) +
  aes(Year, Cases) +
  geom_line()
```

    `geom_line()`: Each group consists of only one observation.
    ℹ Do you need to adjust the group aesthetic?

![](class18_files/figure-commonmark/unnamed-chunk-1-1.png)

> Q2. Using the ggplot geom_vline() function add lines to your previous
> plot for the 1948 introduction of the wP vaccine (DTP) and the 1992
> switch to aP vaccine (DTaP), along with the roll-out of “booster
> shots” in 2005 (Tdap). See example in the hint below. What do you
> notice?

``` r
ggplot(cdc) +
  aes(Year, Cases) +
  geom_line() +
  geom_vline(xintercept = 2020, col="grey") +
  geom_vline(xintercept = 1948, col="blue") +
  geom_vline(xintercept = 1992, col="red") +
  geom_vline(xintercept = 2005, col="green")
```

    `geom_line()`: Each group consists of only one observation.
    ℹ Do you need to adjust the group aesthetic?

![](class18_files/figure-commonmark/unnamed-chunk-2-1.png)

> Q3. Describe what happened after the introduction of the aP vaccine?
> Do you have a possible explanation for the observed trend?

It is clear from the CDC data that pertussis cases are once again
increasing. For example, we can see that in 2012 the CDC reported 48,277
cases of pertussis in the United States. This is the largest number of
cases reported since 1955, when 62,786 cases were reported. The
pertussis field has several hypotheses for the resurgence of pertussis
including (in no particular order): 1) more sensitive PCR-based testing,
2) vaccination hesitancy 3) bacterial evolution (escape from vaccine
immunity), 4) waning of immunity in adolescents originally primed as
infants with the newer aP vaccine as compared to the older wP vaccine.

## The CMI-PB Project

The goal of the \[CMI-PB projects\] (https://www.cmi-pb.org/) is to
track and make freely available long-term humoral and cellular immune
response data for a large number of individuals who received either
**DTwP** or **DTaP** combination vaccines in infancy followed by **Tdap
booster vaccinations**.

CMI-PB makes all their data available via a JSON format API. We can read
this into R with the **jsonlite** package.
`install.packages("jsonlite")`

``` r
library(jsonlite)
subject <- read_json("https://www.cmi-pb.org/api/v5_1/subject", 
                     simplifyVector = TRUE)
head(subject)
```

      subject_id infancy_vac biological_sex              ethnicity  race
    1          1          wP         Female Not Hispanic or Latino White
    2          2          wP         Female Not Hispanic or Latino White
    3          3          wP         Female                Unknown White
    4          4          wP           Male Not Hispanic or Latino Asian
    5          5          wP           Male Not Hispanic or Latino Asian
    6          6          wP         Female Not Hispanic or Latino White
      year_of_birth date_of_boost      dataset
    1    1986-01-01    2016-09-12 2020_dataset
    2    1968-01-01    2019-01-28 2020_dataset
    3    1983-01-01    2016-10-10 2020_dataset
    4    1988-01-01    2016-08-29 2020_dataset
    5    1991-01-01    2016-08-29 2020_dataset
    6    1988-01-01    2016-10-10 2020_dataset

> Q. How many “subject” i.e. people are in this study?

``` r
nrow(subject)
```

    [1] 172

> Q4. How many aP and wP individuals are in this study?

``` r
table(subject$infancy_vac)
```


    aP wP 
    87 85 

> Q5. What about biological_sex breakdown?

``` r
table(subject$biological_sex)
```


    Female   Male 
       112     60 

> Q6. What about race and biological_sex breakdown? Is this
> representative of the US population?

``` r
table(subject$race, subject$biological_sex)
```

                                               
                                                Female Male
      American Indian/Alaska Native                  0    1
      Asian                                         32   12
      Black or African American                      2    3
      More Than One Race                            15    4
      Native Hawaiian or Other Pacific Islander      1    1
      Unknown or Not Reported                       14    7
      White                                         48   32

No it is not representative of the US population. The majority of the
subjects are white and female, which does not reflect the diversity of
the US population.

``` r
specimen <- read_json("https://www.cmi-pb.org/api/v5_1/specimen", 
                     simplifyVector = TRUE)
head(specimen)
```

      specimen_id subject_id actual_day_relative_to_boost
    1           1          1                           -3
    2           2          1                            1
    3           3          1                            3
    4           4          1                            7
    5           5          1                           11
    6           6          1                           32
      planned_day_relative_to_boost specimen_type visit
    1                             0         Blood     1
    2                             1         Blood     2
    3                             3         Blood     3
    4                             7         Blood     4
    5                            14         Blood     5
    6                            30         Blood     6

We need to “join” or merge/link these two tables to have the full info
we need about the specimens collected and who they are from:

> Q10. Complete the code to join specimen and subject tables to make a
> new merged data frame containing all specimen records along with their
> associated subject details:

``` r
library(dplyr)
```


    Attaching package: 'dplyr'

    The following objects are masked from 'package:stats':

        filter, lag

    The following objects are masked from 'package:base':

        intersect, setdiff, setequal, union

``` r
meta <- inner_join(subject, specimen) 
```

    Joining with `by = join_by(subject_id)`

``` r
head(meta)
```

      subject_id infancy_vac biological_sex              ethnicity  race
    1          1          wP         Female Not Hispanic or Latino White
    2          1          wP         Female Not Hispanic or Latino White
    3          1          wP         Female Not Hispanic or Latino White
    4          1          wP         Female Not Hispanic or Latino White
    5          1          wP         Female Not Hispanic or Latino White
    6          1          wP         Female Not Hispanic or Latino White
      year_of_birth date_of_boost      dataset specimen_id
    1    1986-01-01    2016-09-12 2020_dataset           1
    2    1986-01-01    2016-09-12 2020_dataset           2
    3    1986-01-01    2016-09-12 2020_dataset           3
    4    1986-01-01    2016-09-12 2020_dataset           4
    5    1986-01-01    2016-09-12 2020_dataset           5
    6    1986-01-01    2016-09-12 2020_dataset           6
      actual_day_relative_to_boost planned_day_relative_to_boost specimen_type
    1                           -3                             0         Blood
    2                            1                             1         Blood
    3                            3                             3         Blood
    4                            7                             7         Blood
    5                           11                            14         Blood
    6                           32                            30         Blood
      visit
    1     1
    2     2
    3     3
    4     4
    5     5
    6     6

``` r
dim(meta)
```

    [1] 1503   13

## Ab data

Read Antibody titer levels table:

``` r
titer <- read_json("https://www.cmi-pb.org/api/v5_1/plasma_ab_titer", 
                     simplifyVector = TRUE)
head(titer)
```

      specimen_id isotype is_antigen_specific antigen        MFI MFI_normalised
    1           1     IgE               FALSE   Total 1110.21154       2.493425
    2           1     IgE               FALSE   Total 2708.91616       2.493425
    3           1     IgG                TRUE      PT   68.56614       3.736992
    4           1     IgG                TRUE     PRN  332.12718       2.602350
    5           1     IgG                TRUE     FHA 1887.12263      34.050956
    6           1     IgE                TRUE     ACT    0.10000       1.000000
       unit lower_limit_of_detection
    1 UG/ML                 2.096133
    2 IU/ML                29.170000
    3 IU/ML                 0.530000
    4 IU/ML                 6.205949
    5 IU/ML                 4.679535
    6 IU/ML                 2.816431

One more “join” to merge these data with all the metadata about the
subjects and specimens:

> Q11. Now using the same procedure join meta with titer data so we can
> further analyze this data in terms of time of visit aP/wP, male/female
> etc.

``` r
abdata <- inner_join(meta, titer)
```

    Joining with `by = join_by(specimen_id)`

``` r
head(abdata)
```

      subject_id infancy_vac biological_sex              ethnicity  race
    1          1          wP         Female Not Hispanic or Latino White
    2          1          wP         Female Not Hispanic or Latino White
    3          1          wP         Female Not Hispanic or Latino White
    4          1          wP         Female Not Hispanic or Latino White
    5          1          wP         Female Not Hispanic or Latino White
    6          1          wP         Female Not Hispanic or Latino White
      year_of_birth date_of_boost      dataset specimen_id
    1    1986-01-01    2016-09-12 2020_dataset           1
    2    1986-01-01    2016-09-12 2020_dataset           1
    3    1986-01-01    2016-09-12 2020_dataset           1
    4    1986-01-01    2016-09-12 2020_dataset           1
    5    1986-01-01    2016-09-12 2020_dataset           1
    6    1986-01-01    2016-09-12 2020_dataset           1
      actual_day_relative_to_boost planned_day_relative_to_boost specimen_type
    1                           -3                             0         Blood
    2                           -3                             0         Blood
    3                           -3                             0         Blood
    4                           -3                             0         Blood
    5                           -3                             0         Blood
    6                           -3                             0         Blood
      visit isotype is_antigen_specific antigen        MFI MFI_normalised  unit
    1     1     IgE               FALSE   Total 1110.21154       2.493425 UG/ML
    2     1     IgE               FALSE   Total 2708.91616       2.493425 IU/ML
    3     1     IgG                TRUE      PT   68.56614       3.736992 IU/ML
    4     1     IgG                TRUE     PRN  332.12718       2.602350 IU/ML
    5     1     IgG                TRUE     FHA 1887.12263      34.050956 IU/ML
    6     1     IgE                TRUE     ACT    0.10000       1.000000 IU/ML
      lower_limit_of_detection
    1                 2.096133
    2                29.170000
    3                 0.530000
    4                 6.205949
    5                 4.679535
    6                 2.816431

``` r
dim(abdata)
```

    [1] 61956    20

> Q12. How many specimens (i.e. entries in abdata) do we have for each
> isotype?

``` r
table(abdata$isotype)
```


      IgE   IgG  IgG1  IgG2  IgG3  IgG4 
     6698  7265 11993 12000 12000 12000 

## Examine IgG Ab titer levels

We can use dplyr and the `filter()` function to focus on IgG only:

``` r
igg <- abdata |> 
  filter(isotype == "IgG")
```

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen) +
  geom_boxplot()
```

![](class18_files/figure-commonmark/unnamed-chunk-16-1.png)

> Q13. Complete the following code to make a summary boxplot of Ab titer
> levels (MFI) for all antigens:

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen) +
  geom_boxplot() +
  xlim(0,75) +
facet_wrap(vars(visit), nrow=2)
```

    Warning: Removed 5 rows containing non-finite outside the scale range
    (`stat_boxplot()`).

![](class18_files/figure-commonmark/unnamed-chunk-17-1.png)

> Q. Which major antigens are changing over time and why do you think it
> is these ones and not others?

We can attempt to examine differences between wP and aP

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen, col=infancy_vac) +
  geom_boxplot()
```

![](class18_files/figure-commonmark/unnamed-chunk-18-1.png)

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen, col=infancy_vac) +
  geom_boxplot() +
  xlim(0,75) +
facet_wrap(vars(visit), nrow=2)
```

    Warning: Removed 5 rows containing non-finite outside the scale range
    (`stat_boxplot()`).

![](class18_files/figure-commonmark/unnamed-chunk-19-1.png)

``` r
igg |>
  filter(visit < 9) |>
  ggplot() +
  aes(MFI_normalised, antigen, col=infancy_vac) +
  geom_boxplot() +
  xlim(0,75) +
  facet_wrap(vars(visit), nrow=2)
```

    Warning: Removed 5 rows containing non-finite outside the scale range
    (`stat_boxplot()`).

![](class18_files/figure-commonmark/unnamed-chunk-20-1.png)

There is not a clear difference in Ab responses between wP and aP primed
individuals. It is the same key antigen levels that are changing over
time…

> Q15. Filter to pull out only two specific antigens for analysis and
> create a boxplot for each. You can chose any you like. Below I picked
> a “control” antigen (**“OVA”**, that is not in our vaccines) and a
> clear antigen of interest (**“FIM2/3”**, one of the key virulence
> factors produced by the bacterium B. pertussis).

``` r
igg |>
  filter(antigen %in% c("FIM2/3", "OVA")) |>
  filter(visit %in% c(1:8)) |>
  ggplot() +
  aes(MFI_normalised, antigen, col=infancy_vac) +
  geom_boxplot()
```

![](class18_files/figure-commonmark/unnamed-chunk-21-1.png)

> Q16. What do you notice about these two antigens time courses? What
> other antigens follow this trend of FIM2/3 and why?

``` r
igg |>
  filter(antigen %in% c("FIM2/3", "OVA")) |>
  filter(visit %in% c(1:8)) |>
  ggplot() +
  aes(MFI_normalised, antigen, col=infancy_vac) +
  geom_boxplot() +
  facet_wrap(vars(visit), nrow=2)
```

![](class18_files/figure-commonmark/unnamed-chunk-22-1.png)

Some antigen levels clearly rise over time and far exceed those of OVA.
They also appear to peak at visit 5 and then decline. This trend appears
similar for wP and aP subjects.

> Q17. Do you see any clear difference in aP vs. wP responses?

Not really, we dont see a difference in the overall trend of Ab
responses between wP and aP primed individuals. It is the same key
antigen levels that are changing over time, regardless of the type of
vaccine received in infancy.

Lets finish this section by looking at the 2021 dataset IgG PT antigen
levels time-course:

``` r
abdata |> 
  filter(dataset == "2021_dataset") |> 
  filter(isotype == "IgG") |>
  filter(antigen == "PT") |>
  ggplot() +
    aes(x=planned_day_relative_to_boost,
        y=MFI_normalised,
        col=infancy_vac,
        group=subject_id) +
    geom_point() +
    geom_line() +
    geom_vline(xintercept=0, linetype="dashed") +
    geom_vline(xintercept=14, linetype="dashed") +
  labs(title="2021 dataset IgG PT",
       subtitle = "Dashed lines indicate day 0 (pre-boost) and 14 (apparent peak levels)")
```

![](class18_files/figure-commonmark/unnamed-chunk-23-1.png)

> Q. Can you make a plot with a smooth trend line for wP and aP that
> clearly shows a difference in the levels and duration of Ab responses.

``` r
abdata |>
  filter(dataset == "2021_dataset") |>
  filter(isotype == "IgG") |>
  filter(antigen == "PT") |>
  ggplot() +
    aes(x = planned_day_relative_to_boost,
        y = MFI_normalised,
        col = infancy_vac,
        group = subject_id) +
    geom_point() +
    geom_line() +
    geom_smooth(aes(group = infancy_vac),
                method = "loess", span = 0.5,
                se = FALSE, linewidth = 2) +
    geom_vline(xintercept = 0, linetype = "dashed") +
    geom_vline(xintercept = 14, linetype = "dashed") +
  labs(title = "2021 dataset IgG PT",
       subtitle = "Dashed lines indicate day 0 (pre-boost) and 14 (apparent peak levels)")
```

    `geom_smooth()` using formula = 'y ~ x'

![](class18_files/figure-commonmark/unnamed-chunk-24-1.png)

## RNA-Seq Data

we can obtain RNA-Seq results for a specific ENSEMBLE gene identifier or
multiple identifiers combined with the & character:

For example use the following URL for the IGHG1 gene with ENSEMBLE ID
ENSG00000211896.7:
https://www.cmi-pb.org/api/v2/rnaseq?versioned_ensembl_gene_id=eq.ENSG00000211896.7

``` r
url <- "https://www.cmi-pb.org/api/v2/rnaseq?versioned_ensembl_gene_id=eq.ENSG00000211896.7"

rna <- read_json(url, simplifyVector = TRUE)
head(rna)
```

      versioned_ensembl_gene_id specimen_id raw_count      tpm
    1         ENSG00000211896.7         344     18613  929.640
    2         ENSG00000211896.7         243      2011  112.584
    3         ENSG00000211896.7         261      2161  124.759
    4         ENSG00000211896.7         282      2428  138.292
    5         ENSG00000211896.7         345     51963 2946.136
    6         ENSG00000211896.7         244     49652 2356.749

We need to join this with our metadata just like we did for Ab data
before

``` r
ssrna <- inner_join(meta, rna)
```

    Joining with `by = join_by(specimen_id)`

> Q18. Make a plot of the time course of gene expression for IGHG1 gene
> (i.e. a plot of visit vs. tpm).

``` r
ggplot(ssrna) +
  aes(visit, tpm, group=subject_id) +
  geom_point() +
  geom_line(alpha=0.2) +
  geom_vline(xintercept = 4, col="blue", lty=2)
```

![](class18_files/figure-commonmark/unnamed-chunk-27-1.png)

> Q19.: Change your last plot to use x axis of
> planned_day_relative_to_boost and filter to include only days less
> than 100. What do you notice about the expression of this gene
> (i.e. when is it at it’s maximum level)?

``` r
ssrna |>
  filter(planned_day_relative_to_boost < 100) |>
  ggplot() +
    aes(planned_day_relative_to_boost, tpm, group = subject_id) +
    geom_point() +
    geom_line(alpha = 0.2) +
    geom_vline(xintercept = 3, col = "blue", lty = 2) +
    labs(x = "Days relative to boost",
         y = "Expression (TPM)")
```

![](class18_files/figure-commonmark/unnamed-chunk-28-1.png)

The expression of this gene (IGHG1) peaks at around day 3 after the
boost, which is earlier than the antibody (IgG PT) levels you plotted
before, which peak near day 14. This makes sense biologically. Gene
expression in plasmablasts rises first, and the antibody protein that
results from that expression accumulates and peaks later. Expression
then falls back toward baseline by about day 7 to 14, so the
transcriptional response is brief and sharp.

> Q20. Does this pattern in time match the trend of antibody titer data?
> If not, why not? What peaks first gene expression or antibody levels?

No, the patterns are offset in time. Gene expression peaks first, at
about day 3 after the boost, while antibody (IgG PT) levels peak later,
at about day 14. This is expected because transcription must happen
before the protein is translated, secreted, and accumulated in serum.
Also, the RNA signal comes from short-lived plasmablasts circulating
briefly in the blood, whereas secreted antibodies persist for weeks, so
titers stay elevated long after the transcript signal has dropped back
to baseline.

> \[Bonus Q.\] Can you make the same plot for the CCL3 gene?

``` r
gene <- read_json("https://www.cmi-pb.org/api/v5_1/gene", simplifyVector = TRUE)
names(gene)   # check the column names
```

     [1] "versioned_ensembl_gene_id" "gene_symbol"              
     [3] "gene_name"                 "synonyms"                 
     [5] "biotype"                   "ncbi_id"                  
     [7] "summary"                   "start"                    
     [9] "end"                       "strand"                   
    [11] "description"              

``` r
hits <- gene[apply(gene, 1, function(r) any(grepl("CCL3$", r))), ]
hits 
```

          versioned_ensembl_gene_id gene_symbol
    9279          ENSG00000277632.1        CCL3
    21746         ENSG00000278567.2        CCL3
    52034         ENSG00000274221.2        CCL3
                                                                 gene_name
    9279  C-C motif chemokine ligand 3 [Source:HGNC Symbol;Acc:HGNC:10627]
    21746 C-C motif chemokine ligand 3 [Source:HGNC Symbol;Acc:HGNC:10627]
    52034 C-C motif chemokine ligand 3 [Source:HGNC Symbol;Acc:HGNC:10627]
                                     synonyms        biotype ncbi_id
    9279  SCYA3,MIP-1-alpha,LD78ALPHA,G0S19-1 protein_coding    6348
    21746 SCYA3,MIP-1-alpha,LD78ALPHA,G0S19-1 protein_coding    6348
    52034 SCYA3,MIP-1-alpha,LD78ALPHA,G0S19-1 protein_coding    6348
                                                                                                                                                                                                                                                                                                                                                                                                      summary
    9279  This locus represents a small inducible cytokine. The encoded protein, also known as macrophage inflammatory protein 1 alpha, plays a role in inflammatory responses through binding to the receptors CCR1, CCR4 and CCR5. Polymorphisms at this locus may be associated with both resistance and susceptibility to infection by human immunodeficiency virus type 1.[provided by RefSeq, Sep 2010]
    21746 This locus represents a small inducible cytokine. The encoded protein, also known as macrophage inflammatory protein 1 alpha, plays a role in inflammatory responses through binding to the receptors CCR1, CCR4 and CCR5. Polymorphisms at this locus may be associated with both resistance and susceptibility to infection by human immunodeficiency virus type 1.[provided by RefSeq, Sep 2010]
    52034 This locus represents a small inducible cytokine. The encoded protein, also known as macrophage inflammatory protein 1 alpha, plays a role in inflammatory responses through binding to the receptors CCR1, CCR4 and CCR5. Polymorphisms at this locus may be associated with both resistance and susceptibility to infection by human immunodeficiency virus type 1.[provided by RefSeq, Sep 2010]
             start      end strand
    9279  36088256 36090169     -1
    21746 36088256 36090169     -1
    52034 36088598 36090511     -1
                                                               description
    9279  C-C motif chemokine ligand 3 [Source:HGNC Symbol;Acc:HGNC:10627]
    21746 C-C motif chemokine ligand 3 [Source:HGNC Symbol;Acc:HGNC:10627]
    52034 C-C motif chemokine ligand 3 [Source:HGNC Symbol;Acc:HGNC:10627]

``` r
id <- "ENSG00000277632.1"  

url <- paste0("https://www.cmi-pb.org/api/v3/rnaseq?versioned_ensembl_gene_id=eq.", id)
rna_ccl3 <- read_json(url, simplifyVector = TRUE)

ssrna_ccl3 <- inner_join(rna_ccl3, meta)   
```

    Joining with `by = join_by(specimen_id)`

``` r
ssrna_ccl3 |>
  filter(planned_day_relative_to_boost < 100) |>
  ggplot() +
    aes(planned_day_relative_to_boost, tpm, group = subject_id) +
    geom_point() +
    geom_line(alpha = 0.2) +
    geom_vline(xintercept = 3, col = "blue", lty = 2) +
    labs(title = "CCL3 expression",
         x = "Days relative to boost",
         y = "Expression (TPM)")
```

![](class18_files/figure-commonmark/unnamed-chunk-30-1.png)
