Why is it important to remove short molecules before doing nanopore
sequencing?
================
Rasmus Kirkegaard
01 October 2025

<img align="right" src="images/Genomic_DNA_screentape.png" width="200">

Preparing high molecular weight DNA can be a pain and if your libraries
do not produce much data you do not always know why. The presence of a
small mass of short molecules can be one of the reasons. Solutions can
be to remove the short fragments or shear your DNA (See **Figure 2 &
3**).

- Short DNA molecules have way more ends/ng than long molecules
- Short fragments ruin your N50 and total yield
- Solutions: Shear long fragments and/or remove short fragments

### Figure 1 - What does the distribution look like if we have equal mass of short (1,000 bp), and somewhat long (10,000 bp) fragments

If we perform an adapter ligation reaction with adapters enough for 50 %
of our molecules and any molecule has the same chance of entering in a
reaction we will have 10 times more short molecules with adapters than
long molecules. If we intend to perform reactions such as PCR, clean
ups, diffusion based sequencing that can favour short molecules we are
going to skew this even more…

<img src="readlengths_files/figure-gfm/unnamed-chunk-1-1.png" style="display: block; margin: auto;" />

### Figure 2 - What does the distribution look like if we have 1% mass of short (1,000 bp), and 99% mass of long (100,000 bp) fragments

<img src="readlengths_files/figure-gfm/unnamed-chunk-2-1.png" style="display: block; margin: auto;" />

### Figure 3 - If you shear the 100,000 bp fragments to 10,000 bp fragments (1% mass of short (1,000 bp), and 99% mass of semi long (10,000 bp) fragments). The numbers game looks much better than before.

<img src="readlengths_files/figure-gfm/unnamed-chunk-3-1.png" style="display: block; margin: auto;" />

### Figure 4 - Efficiency loss

As the sequencing gives you a finite number of molecules the total yield
you get depends on the length of the molecules in the distribution. Here
is an example of how the efficiency drops with increasing mass of short
fragments (1000 bp) vs only 10kbp molecules. At equal mass your yield
drops 82 %!!!

![](readlengths_files/figure-gfm/unnamed-chunk-4-1.png)<!-- -->

<details closed>

### Lab solutions

#### Shear DNA

- Covaris
  [g-tubes](https://www.covaris.com/products-services/consumables/g-tube)
- [needle
  shearing](https://www.pacb.com/wp-content/uploads/2015/09/Needle-Shearing-DNA-for-PacBio-20kb-Libraries-Sanger.pdf)

#### Get rid of short molecules

- [SPRI
  cleanup](https://core-genomics.blogspot.com/2012/04/how-do-spri-beads-work.html)
  (consider adding a washing step with [long fragment
  buffer](https://store.nanoporetech.com/productDetail/?id=lfb-expansion))
- [Pacbio Short read eliminator
  kits](https://www.pacb.com/products-and-services/consumables/sample-prep-kits/)
- [Nanopore short fragment eliminator
  kit](https://store.nanoporetech.com/productDetail/?id=short-fragment-eliminator-kit)

### Number of molecules vs length

Some calculations:

$m_{tot}=m_{singlemolecule} * N_{molecules}$

Where $m_{tot}$ is the total mass, $m_{singlemolecule}$ is the mass of a
single molecule, and $N_{molecules}$ is the number of molecules.

$m_{singlemolecule}=L_{molecule} * constant$

Where L is the length of the molecule, and the constant is the
$X\frac{g}{bp}$

$\Rightarrow$

$m_{tot}=L_{molecule} * constant * N_{molecules}$

$\Rightarrow$

$N_{molecules}=m_{tot} * L_{molecule}^{-1} * constant^{-1}$

Where the $constant^{-1}$ is just another constant. The number of
molecules is proportional to the $mass * length^{-1}$. Thus the
distribution of the molecules is equal to the distribution weighted by
the $length^{-1}$. E.g. if we have equal mass of 1000 bp molecules and
10000 bp molecules we have $\frac{1000}{10000}^{-1}=10$ times more short
molecules than we have long molecules. If we take this concept and look
at some distributions we can explore what that means for your input to a
ligation reaction (**Figure 1 to 10**).

### Molecule size and data generation

Before looking at the distributions we can calculate how the short
molecules affect our sequencing yield.

The amount of data we generate from sequencing is:

$D_{tot}=N_{reads}*L$

Where N is the number of reads, and L is the length of the reads (bp)

The amount of short read data is given by:

$D_{short}=N_{reads}*F_{short}*L_{short}$

Where F is the fraction of reads of a given length.

The amount of long read data is given by:

$D_{long}=N_{reads}*F_{long}*L_{long}$

The maximum amount of data will be where all reads are long and is given
by:

$D_{max}=N_{reads}*L_{long}$

The presence of short reads means that the total amount of data is given
by

$D_{tot}=D_{short}+D_{long}=N_{reads}*F_{short}*L_{short}+N_{reads}*F_{long}*L_{long}$

The impact on our sequencing is a loss in efficiency from the short
reads:

$\frac{D_{tot}}{D_{max}}=\frac{N_{reads}*F_{short}*L_{short}+N_{reads}*F_{long}*L_{long}}{N_{reads}*L_{long}}$

$\Rightarrow$

$\frac{D_{tot}}{D_{max}}=\frac{F_{short}*L_{short}+F_{long}*L_{long}}{L_{long}}$

With the molecules in the example from before (equal mass of 1 kbp, and
10 kbp)

$\frac{D_{tot}}{D_{max}}=\frac{\frac{10}{11}*1000+\frac{1}{11}*10000}{10000}=0.18$

This gives us an efficiency of 18% compared to having only the long
fragments. If you expected 10 Gbp you will only be getting 1.8 Gbp!!!

</details>
