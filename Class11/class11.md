# Class 11: AlphaFold Analysis
Shuaa (TSS: 200177532)

## Background

We ran 3 AlphaFold Predictions,

- HIV-PR_monomer
- HIV-PR_dimer
- My find-a-gene protein sequence

Here we analyze the resulting modles and make some diagnostic plots that
inform on modle realibility

## HIV-PR Monomer

``` r
list.files(path="HIV_monomer_94b5b/",
           full.names = F,
           pattern=".pdb")
```

    [1] "HIV_monomer_94b5b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb"
    [2] "HIV_monomer_94b5b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb"
    [3] "HIV_monomer_94b5b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb"
    [4] "HIV_monomer_94b5b_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb"
    [5] "HIV_monomer_94b5b_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb"

``` r
pdb_files <- list.files(path="HIV_monomer_94b5b",
           full.names = T,
           pattern="*.pdb")
# Print our PDB file names
basename(pdb_files)
```

    [1] "HIV_monomer_94b5b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb"
    [2] "HIV_monomer_94b5b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb"
    [3] "HIV_monomer_94b5b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb"
    [4] "HIV_monomer_94b5b_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb"
    [5] "HIV_monomer_94b5b_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb"

``` r
library(bio3d)

pdbs <- pdbaln(pdb_files, fit=TRUE, exefile="msa")
```

    Reading PDB files:
    HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb
    HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb
    HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb
    HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb
    HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb 
    pdb/seq: 2   name: HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb 
    pdb/seq: 3   name: HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb 
    pdb/seq: 4   name: HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb 
    pdb/seq: 5   name: HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb 

``` r
pdbs
```

                                   1        .         .         .         .         50 
    [Truncated_Name:1]HIV_monome   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:2]HIV_monome   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:3]HIV_monome   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:4]HIV_monome   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:5]HIV_monome   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
                                   ************************************************** 
                                   1        .         .         .         .         50 

                                  51        .         .         .         .        99 
    [Truncated_Name:1]HIV_monome   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:2]HIV_monome   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:3]HIV_monome   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:4]HIV_monome   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:5]HIV_monome   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
                                   ************************************************* 
                                  51        .         .         .         .        99 

    Call:
      pdbaln(files = pdb_files, fit = TRUE, exefile = "msa")

    Class:
      pdbs, fasta

    Alignment dimensions:
      5 sequence rows; 99 position columns (99 non-gap, 0 gap) 

    + attr: xyz, resno, b, chain, id, ali, resid, sse, call

Calculate the RMSD of all models to each other (i.e pairwise RMSD)

``` r
rd <- rmsd(pdbs, fit=T)
```

    Warning in rmsd(pdbs, fit = T): No indices provided, using the 99 non NA positions

and a heatmap display

``` r
library(pheatmap)

colnames(rd) <- paste0("m",1:5)
rownames(rd) <- paste0("m",1:5)
pheatmap(rd)
```

![](class11_files/figure-commonmark/unnamed-chunk-5-1.png)

### RMSF

Calculate RMSF - how far apart each amino-acid is accross all 5
AlphaFold models

``` r
rf <- rmsf(pdbs$xyz)
plot.bio3d(rf)
```

![](class11_files/figure-commonmark/unnamed-chunk-6-1.png)

### Residue conservation

Read the AF MSA

``` r
aln_file <- list.files(path="HIV_monomer_94b5b/",
                       pattern=".a3m$",
                       full.name=TRUE)
aln_file
```

    [1] "HIV_monomer_94b5b//HIV_monomer_94b5b.a3m"

``` r
aln <- read.fasta(aln_file[1], to.upper=TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"

We can score residue conservation in the alignmnet with the `conserv()`
function.

``` r
sim <- conserv(aln)
```

``` r
plot(sim, typ="h")
```

![](class11_files/figure-commonmark/unnamed-chunk-10-1.png)

``` r
con <- consensus(aln, cutoff=0.9)
con$seq
```

      [1] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [19] "-" "-" "-" "-" "-" "-" "D" "T" "G" "A" "-" "-" "-" "-" "-" "-" "-" "-"
     [37] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [127] "-" "-" "-" "-" "-" "-"

For a final visualization of these functionally important sites we can
map this conservation score to the occupancy column of a PDB file for
viewing in molecular viewer programs such as Mol\*, PyMol, VMD. chimera
etc.

``` r
m1.pdb <- read.pdb(pdb_files[1])
occ <- vec2resno(sim[1:99], m1.pdb$atom$resno)
write.pdb(m1.pdb, o=occ, file="m1_conserv.pdb")
```

### AF Scores (plDDT and PAE score plots)

The plDDt scores are stored in the PDB models “B-factor” col and in a
seperate JSON format file in the results directory. We can use either:

``` r
plotb3(pdbs$b[1,], typ="l", lwd=2, sse=m1.pdb)
```

    Warning in pdb2sse(sse): No helix and sheet defined in input 'sse' PDB object:
    try using dssp()

    Warning in plotb3(pdbs$b[1, ], typ = "l", lwd = 2, sse = m1.pdb): Length of
    input 'sse' does not equal the length of input 'x'; Ignoring 'sse'

``` r
points(pdbs$b[2,], typ="l", col="red")
points(pdbs$b[3,], typ="l", col="blue")
points(pdbs$b[4,], typ="l", col="darkgreen")
points(pdbs$b[5,], typ="l", col="orange")
abline(v=100, col="gray")
```

![](class11_files/figure-commonmark/unnamed-chunk-13-1.png)

## 2. HIV-PR Dimer

``` r
list.files(path="HIV_Dimer_23119/",
           full.names = F,
           pattern=".pdb")
```

    [1] "HIV_Dimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb"
    [2] "HIV_Dimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb"
    [3] "HIV_Dimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb"
    [4] "HIV_Dimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_2_seed_000.pdb"
    [5] "HIV_Dimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_3_seed_000.pdb"

``` r
pdb_files <- list.files(path="HIV_Dimer_23119/",
           full.names = T,
           pattern="*.pdb")
# Print our PDB file names
basename(pdb_files)
```

    [1] "HIV_Dimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb"
    [2] "HIV_Dimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb"
    [3] "HIV_Dimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb"
    [4] "HIV_Dimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_2_seed_000.pdb"
    [5] "HIV_Dimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_3_seed_000.pdb"

``` r
library(bio3d)

pdbs <- pdbaln(pdb_files, fit=TRUE, exefile="msa")
```

    Reading PDB files:
    HIV_Dimer_23119//HIV_Dimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb
    HIV_Dimer_23119//HIV_Dimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb
    HIV_Dimer_23119//HIV_Dimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb
    HIV_Dimer_23119//HIV_Dimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_2_seed_000.pdb
    HIV_Dimer_23119//HIV_Dimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_3_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: HIV_Dimer_23119//HIV_Dimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb 
    pdb/seq: 2   name: HIV_Dimer_23119//HIV_Dimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb 
    pdb/seq: 3   name: HIV_Dimer_23119//HIV_Dimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb 
    pdb/seq: 4   name: HIV_Dimer_23119//HIV_Dimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_2_seed_000.pdb 
    pdb/seq: 5   name: HIV_Dimer_23119//HIV_Dimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_3_seed_000.pdb 

``` r
pdbs
```

                                   1        .         .         .         .         50 
    [Truncated_Name:1]HIV_Dimer_   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:2]HIV_Dimer_   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:3]HIV_Dimer_   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:4]HIV_Dimer_   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:5]HIV_Dimer_   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
                                   ************************************************** 
                                   1        .         .         .         .         50 

                                  51        .         .         .         .         100 
    [Truncated_Name:1]HIV_Dimer_   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFP
    [Truncated_Name:2]HIV_Dimer_   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFP
    [Truncated_Name:3]HIV_Dimer_   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFP
    [Truncated_Name:4]HIV_Dimer_   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFP
    [Truncated_Name:5]HIV_Dimer_   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFP
                                   ************************************************** 
                                  51        .         .         .         .         100 

                                 101        .         .         .         .         150 
    [Truncated_Name:1]HIV_Dimer_   QITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIG
    [Truncated_Name:2]HIV_Dimer_   QITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIG
    [Truncated_Name:3]HIV_Dimer_   QITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIG
    [Truncated_Name:4]HIV_Dimer_   QITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIG
    [Truncated_Name:5]HIV_Dimer_   QITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIG
                                   ************************************************** 
                                 101        .         .         .         .         150 

                                 151        .         .         .         .       198 
    [Truncated_Name:1]HIV_Dimer_   GFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:2]HIV_Dimer_   GFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:3]HIV_Dimer_   GFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:4]HIV_Dimer_   GFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:5]HIV_Dimer_   GFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
                                   ************************************************ 
                                 151        .         .         .         .       198 

    Call:
      pdbaln(files = pdb_files, fit = TRUE, exefile = "msa")

    Class:
      pdbs, fasta

    Alignment dimensions:
      5 sequence rows; 198 position columns (198 non-gap, 0 gap) 

    + attr: xyz, resno, b, chain, id, ali, resid, sse, call

### RMSD

``` r
rd <- rmsd(pdbs, fit=T)
```

    Warning in rmsd(pdbs, fit = T): No indices provided, using the 198 non NA positions

heatmap display

``` r
library(pheatmap)

colnames(rd) <- paste0("m",1:5)
rownames(rd) <- paste0("m",1:5)
pheatmap(rd)
```

![](class11_files/figure-commonmark/unnamed-chunk-18-1.png)

### RMSF

Calculate RMSF - how far apart each amino-acid is across all 5 AlphaFold
models

``` r
rf <- rmsf(pdbs$xyz)
plot.bio3d(rf)
```

![](class11_files/figure-commonmark/unnamed-chunk-19-1.png)

### Residue Conservation

Read the AF MSA

``` r
aln_file <- list.files(path="HIV_Dimer_23119/",
                       pattern=".a3m$",
                       full.name=TRUE)
aln_file
```

    [1] "HIV_Dimer_23119//HIV_Dimer_23119.a3m"

``` r
aln <- read.fasta(aln_file[1], to.upper=TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"
    [2] " ** Duplicated sequence id's: 101 **"

We can score residue conservation in the alignment with the conserv()
function.

``` r
sim <- conserv(aln)
```

``` r
plot(sim, typ="h")
```

![](class11_files/figure-commonmark/unnamed-chunk-22-1.png)

``` r
con <- consensus(aln, cutoff=0.9)
con$seq
```

      [1] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [19] "-" "-" "-" "-" "-" "-" "D" "T" "G" "A" "-" "-" "-" "-" "-" "-" "-" "-"
     [37] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [127] "-" "-" "-" "-" "-" "-"

``` r
m1.pdb <- read.pdb(pdb_files[1])
occ <- vec2resno(rep(sim[1:99], 2), m1.pdb$atom$resno)
write.pdb(m1.pdb, o=occ, file="m1_dimer_conserv.pdb")
```

### AF scores (plDDT & PAE score plots)

``` r
plotb3(pdbs$b[1,], typ="l", lwd=2, sse=m1.pdb)
```

    Warning in pdb2sse(sse): No helix and sheet defined in input 'sse' PDB object:
    try using dssp()

    Warning in plotb3(pdbs$b[1, ], typ = "l", lwd = 2, sse = m1.pdb): Length of
    input 'sse' does not equal the length of input 'x'; Ignoring 'sse'

``` r
points(pdbs$b[2,], typ="l", col="red")
points(pdbs$b[3,], typ="l", col="blue")
points(pdbs$b[4,], typ="l", col="darkgreen")
points(pdbs$b[5,], typ="l", col="orange")
abline(v=99, col="gray")
```

![](class11_files/figure-commonmark/unnamed-chunk-25-1.png)

## 3. My Find-AGene Sequence

``` r
list.files(path="Find_A_Gene_Protein_b2c0f/",
           full.names = F,
           pattern=".pdb")
```

    [1] "Find_A_Gene_Protein_b2c0f_unrelaxed_rank_001_alphafold2_ptm_model_3_seed_000.pdb"
    [2] "Find_A_Gene_Protein_b2c0f_unrelaxed_rank_002_alphafold2_ptm_model_1_seed_000.pdb"
    [3] "Find_A_Gene_Protein_b2c0f_unrelaxed_rank_003_alphafold2_ptm_model_4_seed_000.pdb"
    [4] "Find_A_Gene_Protein_b2c0f_unrelaxed_rank_004_alphafold2_ptm_model_2_seed_000.pdb"
    [5] "Find_A_Gene_Protein_b2c0f_unrelaxed_rank_005_alphafold2_ptm_model_5_seed_000.pdb"

``` r
pdb_files <- list.files(path="Find_A_Gene_Protein_b2c0f/",
           full.names = T,
           pattern="*.pdb")
# Print our PDB file names
basename(pdb_files)
```

    [1] "Find_A_Gene_Protein_b2c0f_unrelaxed_rank_001_alphafold2_ptm_model_3_seed_000.pdb"
    [2] "Find_A_Gene_Protein_b2c0f_unrelaxed_rank_002_alphafold2_ptm_model_1_seed_000.pdb"
    [3] "Find_A_Gene_Protein_b2c0f_unrelaxed_rank_003_alphafold2_ptm_model_4_seed_000.pdb"
    [4] "Find_A_Gene_Protein_b2c0f_unrelaxed_rank_004_alphafold2_ptm_model_2_seed_000.pdb"
    [5] "Find_A_Gene_Protein_b2c0f_unrelaxed_rank_005_alphafold2_ptm_model_5_seed_000.pdb"

``` r
library(bio3d)

pdbs <- pdbaln(pdb_files, fit=TRUE, exefile="msa")
```

    Reading PDB files:
    Find_A_Gene_Protein_b2c0f//Find_A_Gene_Protein_b2c0f_unrelaxed_rank_001_alphafold2_ptm_model_3_seed_000.pdb
    Find_A_Gene_Protein_b2c0f//Find_A_Gene_Protein_b2c0f_unrelaxed_rank_002_alphafold2_ptm_model_1_seed_000.pdb
    Find_A_Gene_Protein_b2c0f//Find_A_Gene_Protein_b2c0f_unrelaxed_rank_003_alphafold2_ptm_model_4_seed_000.pdb
    Find_A_Gene_Protein_b2c0f//Find_A_Gene_Protein_b2c0f_unrelaxed_rank_004_alphafold2_ptm_model_2_seed_000.pdb
    Find_A_Gene_Protein_b2c0f//Find_A_Gene_Protein_b2c0f_unrelaxed_rank_005_alphafold2_ptm_model_5_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: Find_A_Gene_Protein_b2c0f//Find_A_Gene_Protein_b2c0f_unrelaxed_rank_001_alphafold2_ptm_model_3_seed_000.pdb 
    pdb/seq: 2   name: Find_A_Gene_Protein_b2c0f//Find_A_Gene_Protein_b2c0f_unrelaxed_rank_002_alphafold2_ptm_model_1_seed_000.pdb 
    pdb/seq: 3   name: Find_A_Gene_Protein_b2c0f//Find_A_Gene_Protein_b2c0f_unrelaxed_rank_003_alphafold2_ptm_model_4_seed_000.pdb 
    pdb/seq: 4   name: Find_A_Gene_Protein_b2c0f//Find_A_Gene_Protein_b2c0f_unrelaxed_rank_004_alphafold2_ptm_model_2_seed_000.pdb 
    pdb/seq: 5   name: Find_A_Gene_Protein_b2c0f//Find_A_Gene_Protein_b2c0f_unrelaxed_rank_005_alphafold2_ptm_model_5_seed_000.pdb 

``` r
pdbs
```

                                   1        .         .         .         .         50 
    [Truncated_Name:1]Find_A_Gen   GSCLADRDCRVDNFEVMKDFLLDNIVANFKIEDNGKMTATAKGRVRILDK
    [Truncated_Name:2]Find_A_Gen   GSCLADRDCRVDNFEVMKDFLLDNIVANFKIEDNGKMTATAKGRVRILDK
    [Truncated_Name:3]Find_A_Gen   GSCLADRDCRVDNFEVMKDFLLDNIVANFKIEDNGKMTATAKGRVRILDK
    [Truncated_Name:4]Find_A_Gen   GSCLADRDCRVDNFEVMKDFLLDNIVANFKIEDNGKMTATAKGRVRILDK
    [Truncated_Name:5]Find_A_Gen   GSCLADRDCRVDNFEVMKDFLLDNIVANFKIEDNGKMTATAKGRVRILDK
                                   ************************************************** 
                                   1        .         .         .         .         50 

                                  51        .         .         .         .         100 
    [Truncated_Name:1]Find_A_Gen   LELCANMVGTFIETNDPAKYRMKYHGALAILERGLDDHWVVDTDYTTYAI
    [Truncated_Name:2]Find_A_Gen   LELCANMVGTFIETNDPAKYRMKYHGALAILERGLDDHWVVDTDYTTYAI
    [Truncated_Name:3]Find_A_Gen   LELCANMVGTFIETNDPAKYRMKYHGALAILERGLDDHWVVDTDYTTYAI
    [Truncated_Name:4]Find_A_Gen   LELCANMVGTFIETNDPAKYRMKYHGALAILERGLDDHWVVDTDYTTYAI
    [Truncated_Name:5]Find_A_Gen   LELCANMVGTFIETNDPAKYRMKYHGALAILERGLDDHWVVDTDYTTYAI
                                   ************************************************** 
                                  51        .         .         .         .         100 

                                 101      108 
    [Truncated_Name:1]Find_A_Gen   TYACRRRN
    [Truncated_Name:2]Find_A_Gen   TYACRRRN
    [Truncated_Name:3]Find_A_Gen   TYACRRRN
    [Truncated_Name:4]Find_A_Gen   TYACRRRN
    [Truncated_Name:5]Find_A_Gen   TYACRRRN
                                   ******** 
                                 101      108 

    Call:
      pdbaln(files = pdb_files, fit = TRUE, exefile = "msa")

    Class:
      pdbs, fasta

    Alignment dimensions:
      5 sequence rows; 108 position columns (108 non-gap, 0 gap) 

    + attr: xyz, resno, b, chain, id, ali, resid, sse, call

### RMSD

``` r
rd <- rmsd(pdbs, fit=T)
```

    Warning in rmsd(pdbs, fit = T): No indices provided, using the 108 non NA positions

heatmap display

``` r
library(pheatmap)

colnames(rd) <- paste0("m",1:5)
rownames(rd) <- paste0("m",1:5)
pheatmap(rd)
```

![](class11_files/figure-commonmark/unnamed-chunk-30-1.png)

### RMSF

Calculate RMSF - how far apart each amino-acid is across all 5 AlphaFold
models

``` r
rf <- rmsf(pdbs$xyz)
plot.bio3d(rf)
```

![](class11_files/figure-commonmark/unnamed-chunk-31-1.png)

### Residue Conservation

Read the AF MSA

``` r
aln_file <- list.files(path="Find_A_Gene_Protein_b2c0f/",
                       pattern=".a3m$",
                       full.name=TRUE)
aln_file
```

    [1] "Find_A_Gene_Protein_b2c0f//Find_A_Gene_Protein_b2c0f.a3m"

``` r
aln <- read.fasta(aln_file[1], to.upper=TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"

We can score residue conservation in the alignment with the conserv()
function.

``` r
sim <- conserv(aln)
```

``` r
plot(sim, typ="h")
```

![](class11_files/figure-commonmark/unnamed-chunk-34-1.png)

``` r
con <- consensus(aln, cutoff=0.9)
con$seq
```

      [1] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [19] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [37] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [127] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [145] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"

``` r
m1.pdb <- read.pdb(pdb_files[1])
n_res <- length(unique(m1.pdb$atom$resno))
occ <- vec2resno(sim[1:n_res], m1.pdb$atom$resno)
write.pdb(m1.pdb, o=occ, file="m1_conserv.pdb")
```

### AF scores (plDDT & PAE score plots)

``` r
plotb3(pdbs$b[1,], typ="l", lwd=2, sse=m1.pdb)
```

    Warning in pdb2sse(sse): No helix and sheet defined in input 'sse' PDB object:
    try using dssp()

    Warning in plotb3(pdbs$b[1, ], typ = "l", lwd = 2, sse = m1.pdb): Length of
    input 'sse' does not equal the length of input 'x'; Ignoring 'sse'

``` r
points(pdbs$b[2,], typ="l", col="red")
points(pdbs$b[3,], typ="l", col="blue")
points(pdbs$b[4,], typ="l", col="darkgreen")
points(pdbs$b[5,], typ="l", col="orange")
abline(v=99, col="gray")
```

![](class11_files/figure-commonmark/unnamed-chunk-37-1.png)
