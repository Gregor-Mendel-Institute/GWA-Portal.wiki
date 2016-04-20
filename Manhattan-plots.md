# Interactive Manhattan Plots
*Updated on April, 20th 2016*

## Contents
1. [Introduction](#Introduction)
1. [Interactions](#Interactions)
  1. [Zooming](#Zooming)
  1. [Settings](#Settings)
    1. [Filter](#Filter)
    1. [Display](#Display)
    1. [Color](#Color)
    1. [Tracks](#Tracks)
  1. [Searching](#Searching)
  1. [Download plots](#Download plots)

[[images/manhattanplot.jpg|alt=Manhattan plots]]
*Figure 1 - Manhattan plots*

## Introduction

User can view GWAS results using the interactive Manhattan plots (see Figure 1).   
The Manhattan plots are basically scattercharts for displaying the p-values of genetic markers. Each marker in the scatterplot represents a Single Nucleotide Polymorphism (SNP). Each Manhattan plot shows the SNPs of one chromosomes. The Y-axis displays the score and the x-axis the genomic position.   
The higher the score, the more significant the association. A horizontal dotted line represents the multiple testing threhsold and assists the user to distinguish between significant and insignificant associations. 

The shape of the marker in the scatterplot tells you something about the annotation:

* **Rectangle:** Synonymous SNPs
* **Triangle:** Non-Synonymous SNPs
* **Circle:** Unknown annotation

Moving the mouse over a SNP will display some statistics such as minor allele frequency (MAF), minor allele count (MAC) and annotation, as well as position and score in the upper left corner.

## Interactions

The user can interct with the Manhattan plots in different ways:

### Zooming

The user can zoom into a specific region to see the genes underneath a specific region. This can be done by using a click hold and drag gestures with the mouse (see figure 2): 

> click + hold -> drag + release

Once the user is zoomed in a small enough region, a basic gene annotation Track will be displayed underneath the Manhattan plot. The gene annotation track shows the genes in that region as simple arrows. Moving the mouse over a SNP in the Manhattan plot will display vertical line in the annotation track. If the SNP is on top of a gene it will highlight the corresponding gene.  
Moving the mouser over a gene will display a popup with additional information about the gene. Clicking on the gene will open the TAIR information page for that gene.  
If the user zooms further down, a more detailed gene annotation track containing single gene features will be displayed. This time the vertical line will not only highlight the corresponding gene but also the gene feature. 

[[images/zooming.gif|align=center|width=970px]]  
Figure 2 - Zooming interactions

### Settings

In the top left corner there is a gear icon. Clicking on that will open a settings menu with 4 different tabs (see figure 3)

[[images/settings.gif|align=center|width=970px]]
Figure 3 - Settings

#### Filter

Here the user can filter the displayed SNPs based on minor allele frequency or minor allele count. By default the plots are filtered by a minor allele count of **15**. This setting is applied to all chromosomes/Manhattan plots.

#### Display

Here the user can filter the displayed SNPs based on the annotation. It can only display non-synonymous SNPs or genic SNPs. By default all SNPs are displayed. Once the user selects an option, the number of SNPs for that category is displayed next to the symbol. 

#### Color

Here the user can control the coloring of each marker/SNP based. By default the SNPs have the same color. As of now it is possible to color the SNPs based on their minor allele frequency. In future there might be additional options.

#### Tracks

Here the user can activate additional tracks to be displayed underneath the Manhattan plot. 
As of now only one the gene density track is available. In future more tracks will be added and we will add the option to upload user defined tracks. 

### Searching

On the top of the page an autocomplete field enables the user to search for a specific gene or a candidate gene list. By selecting the gene or candidate gene list will highlight the genes in the Manhattan plots with a vertical line. It is possible to add multiple genes/candidate gene lists (see figure 4).

[[images/search.gif|align=center|width=970px]]  
Figure 4 - Searching for genes/candidate gene lists

### Download plots

By clicking on the download button on the top right side of the page, a popup will be displayed. The user can select a chromosome and a MAC/MAF cutoff for the static plots.

[[images/download_popup.png|align=center]]