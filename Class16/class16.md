# Class 16: Analyzing Sequening Data in the Cloud
Shuaa (TSS: 200177532)

## Background

In this class we will learn how to analyze sequencing data in the cloud
using AWS (Amazon Web Services).

To start a new instance we visit https://awsed.ucsd.edu/ \>Q1. Can I
build and connect to a AWS instance?

The connection instructions from the AWS webpage:

    chmod 400 "bimm143_Shuaa.pem"
    ssh -i "bimm143_Shuaa.pem" ubuntu@ec2-34-212-14-51.us-west-2.compute.amazonaws.com

``` bash
KEY=~/Downloads/bimm143_Shuaa.pem
SERVER=ubuntu@ec2-34-222-24-240.us-west-2.compute.amazonaws.com
echo $KEY $SERVER
```

    /Users/apple/Downloads/bimm143_Shuaa.pem ubuntu@ec2-34-222-24-240.us-west-2.compute.amazonaws.com

First move or `cd` to where my keyfile is `cd ~/downloads`

Check this `cd` worked with `pwd` `pwd`

Then run the `ssh` connection command:
`ssh -i "bimm143_Shuaa.pem" ubuntu@ec2-34-212-14-51.us-west-2.compute.amazonaws.com`

> Q2. Can we transfer a file from our new AWS computer back to my
> laptop?

In a new terminal on my laptop, I will: First move or `cd` to where my
keyfile is `cd ~/downloads`

Check this `cd` worked with `pwd` `pwd`

Then run the `scp` connection command:
`scp -i $KEY $SERVER:remote_file local_file`

`scp -i "bimm143_Shuaa.pem" ubuntu@ec2-34-212-14-51.us-west-2.compute.amazonaws.com:test.md .`

> Q3. Can I transfer a local file to my remote AWS instance?

Go to where the file is `cd ~/downloads` Then check the file is there
with `ls` Now I can `scp` to the remote machine:

scp -i \$KEY local.md \$SERVER:.
`scp -i "bimm143_Shuaa.pem" local.md ubuntu@ec2-34-212-14-51.us-west-2.compute.amazonaws.com:.`

> Q4. Can I transfer a local file to my remote AWS instance and name it
> `torture.md`?
> `scp -i "bimm143_Shuaa.pem" local.md ubuntu@ec2-34-212-14-51.us-west-2.compute.amazonaws.com:torture.md`

------------------------------------------------------------------------

## !! Remember to STOP your AWS instance !!

- On \<https://awsed.ucsd.edu/ \>
- Find your running instance
- Click *Instance state* \> *Stop*

This will “suspend” so we stop being charged for resources.

------------------------------------------------------------------------

``` r
#Make a vector x with 1:5
x = 1:5

#Add 10 to x
x + 10
```

    [1] 11 12 13 14 15

Plot x

``` r
plot(x)
```

![](class16_files/figure-commonmark/unnamed-chunk-3-1.png)

``` r
# q: what is the definition of variance?
# A: Variance is the average of the squared differences from the Mean.
```

q: what is the definition of variance? variance is the average of the
squared differences from the Mean.

## Step 1. Specify the task

Q. Write an R function called gc_content() with the help of GitHub
Copilot. Your function should take one input, a DNA sequence supplied as
a single string, and return the percentage of bases that are G or C as a
number.

For example, gc_content(“ATGC”) should return 50. Your function should
accept both uppercase and lowercase letters

``` r
#gc_content() <- function(dna_sequence) {
  # Convert the sequence to uppercase to handle both cases
 # dna_sequence <- toupper(dna_sequence)
  
  # Count the number of G and C bases
  #gc_count <- sum(strsplit(dna_sequence, NULL)[[1]] %in% c("G", "C"))
  
  # Calculate the total length of the sequence
  #total_length <- nchar(dna_sequence)
  
  # Calculate the GC content percentage
  #gc_percentage <- (gc_count / total_length) * 100
  
 # return(gc_percentage)
```

## Step 2. Review the suggestion

fix this Error: Incomplete expression: gc_content() \<-
function(dna_sequence) { \# Convert the sequence to uppercase to handle
both cases dna_sequence \<- toupper(dna_sequence)

\# Count the number of G and C bases gc_count \<-
sum(strsplit(dna_sequence, NULL)\[\[1\]\] %in% c(“G”, “C”))

\# Calculate the total length of the sequence total_length \<-
nchar(dna_sequence)

\# Calculate the GC content percentage gc_percentage \<- (gc_count /
total_length) \* 100

return(gc_percentage)

``` r
gc_content <- function(dna_sequence) {
  # Convert the sequence to uppercase to handle both cases
  dna_sequence <- toupper(dna_sequence)
  
  # Count the number of G and C bases
  gc_count <- sum(strsplit(dna_sequence, NULL)[[1]] %in% c("G", "C"))
  
  # Calculate the total length of the sequence
  total_length <- nchar(dna_sequence)
  
  # Calculate the GC content percentage
  gc_percentage <- (gc_count / total_length) * 100
  
  return(gc_percentage)
}
```

``` r
s1 <- "ATGC"
```

``` r
gc_content(s1)
```

    [1] 50

Test on a longer sequence `s2` that is 30 characters long and has a
known GC content of 50%:

``` r
s2 <- "ATGCGCG"
```

``` r
gc_content(s2)
```

    [1] 71.42857

## Step 3. Predict, test and refine

``` r
gc_content("AAAA")
```

    [1] 0

``` r
gc_content("GCCG")
```

    [1] 100

``` r
gc_content("AtgC")
```

    [1] 50

``` r
gc_content("AATGC")
```

    [1] 40

## Step 4. Document your work

In order to get comfortable with copilot I relied on it to help me
finish this task, I did this by giving it instructions and then using
the ghost text to fill in the function it gave me. After, it gave me the
function, I ran it and I got an error so I asked it fix the error and it
did through me “guiding/steering” it. Finally, I checked the code and it
worked. I learned that copilot is a great tool to help you write code,
but it is not perfect and you have to be able to understand the code it
gives you and be able to fix it if it doesn’t work. I also learned that
copilot can be a great tool to help you learn how to code by giving you
suggestions and helping you understand how to write code.
