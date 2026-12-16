--- 
title: "Landscape Ecology Course Project Handbook"
subtitle: "Script and worked examples of weekly assignments for the SNRM 610 course project"
date: "Last compiled: 2026-12-15"
site: bookdown::bookdown_site
output: 
  bookdown::gitbook:
    config:
      toc:
        collapse: section
        scroll_highlight: true
documentclass: book
bibliography: [resources.bib, packages.bib]
biblio-style: apalike
link-citations: yes
suppress-bibliography: false
---

# Introduction to the Course Project {- #intro}



## The Landscape Action Plan

The course project will require you to assess current landscape patterns, describe existing challenges and conflicts, and propose management interventions rooted in the theory and practice of landscape ecology to enhance and sustain ecosystem service delivery and optimize conservation outcomes for a landscape of your choice. 
This action plan can be targeted to one or more relevant audiences including federal, state, and/or local agencies; non-governmental organizations; industry; and/or private landowners.
Your final products will be a written Landscape Action Plan and companion presentation. 
The core purpose of this exercise is to help you transfer concepts and techniques from landscape ecology into technical recommendations applicable to resolving real-world natural resource management issues within a social-ecological context. 

### Scenario

An example Course Project Scenario is as follows: 

*As a conservation specialist for a local land trust with various land holdings in the landscape, you have been tasked with designing a management plan that optimizes population viability–-growth and genetic diversity–-of a threatened, disturbance-dependent organism. *

*You must begin by assessing existing habitat quality and connectivity, both within the trust’s holdings and across the landscape outside of the trust’s property. You must also identify major ecological challenges to the organism given current land use, and Interested and Affected Parties (IAPs) for potential collaboration to address those challenges with the goal of increasing and/or improving habitat beyond trust land.*

*Finally, you are expected to make recommendations for disturbance management within specific parcels of trust land given landscape context at multiple scales, along with supporting actions IAPs could potentially collaborate on that align reasonably with their own management objectives.*

### Key components

The key components for developing your Landscape Action Plan include: 

1. Assessing land tenure, identifying IAPs, and quantifying landscape patterns
2. Identifying key ecological processes and conservation issues
3. Identifying Interested and Affected parties and articulating their objectives, perspectives, and concerns 
4. Communicating best practices for future management 

This process combines several quantitative and qualitative skills to apply core concepts of landscape ecology while practicing written, visual, and oral communication in a professional setting. 

### Final Deliverables

In Week 7, you will ultimately submit your plan as a report, 10 pages minimum, that includes supporting material (graphs, tables, images, etc). 
In Week 8, you will complete the course project with a free-standing presentation based on your report.

Along the way---in each of weeks 1-6---you will complete an exercise that will contribute to a 1-2 page section of the final Plan. 
This document exists to support those exercises by providing detailed, step-by-step instructions to work through example exercises in that demonstrate how to achieve the results required for each assignment. 
When data analysis and/or visualization is required, **R** script for the example is provided that you can adapt for your own purposes (See the [Warning against mindless copy-pasting] below).
You are neither required to use **R** nor do you even need to work through these examples if you are confident in your ability to perform the required tasks.

## Getting started with **R**

For students who want support in performing the tasks required to complete weekly assignments, this document provides worked examples that demonstrate how to perform the various steps. 
Based on the "see one, do one" approach, these examples include complete script for each step that you can modify for your own project.
These scripts are written for the **R** statistical environment, to which you were introduced in MATH 510. 
While you are not required to use **R** and are welcome to complete your assignments in any program (QGIS, ArcGIS, etc.) or programming language (Python, Matlab, etc.), the step-by-step instructions are only available in **R**, with a few tips for visualization in QGIS. 
You are on your own if you choose not to use **R** or choose not to work through these examples.

If you do not have **R** installed, visit [https://cran.r-project.org/](https://cran.r-project.org/).
You are also strongly advised to use R Studio [https://docs.posit.co/ide/user/download.html](https://docs.posit.co/ide/user/download.html) or another GUI/IDE of your choice.

### Install required packages {#PackCheckChunk}

Completing these exercises requires several functions available from extension packages that must be installed. 

The scripts provided to complete the example course project assignments manage extension packages with the *pacman* package. 
Before you begin, ensure *pacman* is installed by running this line:


``` r
if (!require("pacman")) install.packages("pacman")
```

Run this little chunk to determine whether packages are currently installed: 


``` r
# All packages that the Handbook examples rely upon 
  req_packs = c('tidyverse','knitr',                   # Data wrangling
                'sf','terra','tidyterra','spatialEco', # GIS packages
                'osmdata','OpenStreetMap',             # OpenStreetMap data
                'tigris', 'FedData', 'rsi')            # Data connectors
# create empty data.frame to store results
  pack_status = data.frame(Package = as.character(), 
                           Installed = as.logical() ) 
# Loop through required packages and populate status table  
  for(i in 1:length(req_packs)) {
        data.frame(
                Package = req_packs[i], 
                Installed = pacman::p_isinstalled(req_packs[i]) 
                ) |>
          rbind(pack_status) -> pack_status }
# Print table of required packages and their current status 
  pack_status 
```

To install missing packages (`Installed = FALSE`), run this script: 


``` r
# create missing packages object
  missing_packs <- pack_status[pack_status$Installed == FALSE,]
# loop through missing packages and install with pacman::p_install
  for(i in 1:length(missing_packs)) {
        pacman::p_install(missing_packs$Package[i])
    }
```

You can run the [Package checking chunk](#PackCheckChunk) again to make sure everything is there. 
If you get an error and/or there are still packages listed as `Installed = FALSE`, go through them one by one with the base function `install.packages`.
You might have issues with specific dependencies or software version mis-matches (this workflow was compiled with **R** version 4.6.1). 

### Syntax

The **R** script for the worked examples is written in `tidy` format, generally following the [tidyverse style guide](https://style.tidyverse.org/). 
This means a heavy reliance on

* Data wrangling with `dplyr` verbs and those of other standard `tidyverse` packages
* `ggplot2` for visualization
* [Pipes](https://style.tidyverse.org/pipes.html)! These continue to use the `%>%` operator and occassionally the `.` convention, which is not supported by the more modern `|>` pipe operator; alter pipe operators at your own risk. $\dagger$
* The [simple features (`sf`)](https://r-spatial.github.io/sf/) package for geospatial data in vector format
* Raster data are handled with [`terra`](https://rspatial.github.io/terra/index.html) supported by [`tidyterra`](https://dieghernan.github.io/tidyterra/)

If you already do a lot of work in **R** and have your own preferences---*e.g.* `stars` vs `terra`---you are certainly not required to write your code as above or use these specific packages.
But for those less familiar with **R**, the script provided will require only minimal modification for you to complete the tasks required for weekly assignments and the course project.

$\dagger$ The savvy---or cynical---among you might note plenty of formatting functions nested/buried inside `dplyr` verbs like `mutate` and `tibble`, *e.g.* `round`; `as.numeric` to deal with quirky output like that from `st_area`; `paste0` to quickly combine means and error, or long and lat, in table builds; etc.
As said above, the script *generally* follows the tidyverse style guide...

### R Markdown

You are encouraged---but not required---to generate homework assignments with [R markdown](https://rmarkdown.rstudio.com/) (`.Rmd` --> Word or PDF) prior to submission.
To learn about or refresh your skills in R markdown, see the [official documentation](https://rmarkdown.rstudio.com/articles_intro.html) from the folks at R studio.
[This introductory resource from another course that lives online](https://www.introranger.org/post/intro-r-markdown/) ought to be helpful as well.

Once you have the basics of R markdown, or have them already, [this post on intermediate R markdown skills](https://www.introranger.org/post/intermediate-r-markdown/) will help you prepare your homework submissions. 

If you chose to use R markdown, note that it is a requirement that the document you submit be free of code chunks and non-results output from **R** such as messages and warnings output by packages and functions. 
While you can delete anything that comes through from the rendered Word document prior to submission, you can also take steps to prevent them from coming through in the first place.
See [step one here for a code chunk to silence messages and warnings](https://www.introranger.org/post/intermediate-r-markdown/#add-script-appendix). 

While code chunks cannot be included in the body of the document, you are welcome (but not required) to provide the **R** script as an Appendix at the end. 
[This post explains how to do so](https://www.introranger.org/post/intermediate-r-markdown/#add-script-appendix). 

## Warning against mindless copy-pasting 

A great feature of Bookdown, the system that generated this document, is the "copy script" button in the upper-right corner of each code chunk. 
Clicking this will allow you to paste the code chunk as-is into your own **R** script or R markdown file.
Great care has been taken to write these scripts such that they can easily be adapted from the example (the landscape around Unity Environmental University) to the specific landscape you are using for your Landscape Action Plan.
*This does not mean you can run every code chunk as-is from the example.*
You will need to edit some chunks. 

As a general rule, functions that include values or names as arguments are likely written specifically for the example and will require your attention to run without error for your landscape.
Examples include (unfortunately hyperlinks to code chunks might not work):

* Specific coordinates being used to [create a geospatial feature](#AOIptcoord) or [define a map extent](#ViewPatches)
* Specific factor level names being used to filter by [place names and objects that refer to them](#PinePisgahCreation) or [land cover class](#ForestNDVI)
* Adjustment values for [position of map labels](#CatLandClassesGG)

Warnings about mindless copy-pasting have been sprinkled liberally throughout the example script, but might not appear everywhere. 
Always copy-paste with care and critical thought.
*If you are trying to apply script from this example to your landscape and get an error and/or crazy output, check that there isn't a value or name you need to manually adjust.*
