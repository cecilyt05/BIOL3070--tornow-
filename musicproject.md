Personal Project
================
Cecily Tornow
2025-10-30

- [ABSTRACT](#abstract)
- [BACKGROUND](#background)
- [STUDY QUESTION and HYPOTHESIS](#study-question-and-hypothesis)
  - [Question](#question)
  - [Hypothesis](#hypothesis)
  - [Prediction](#prediction)
- [METHODS](#methods)
  - [Boxplot Analysis](#boxplot-analysis)
  - [Parallel Coordinates Chart
    Analysis](#parallel-coordinates-chart-analysis)
  - [ANOVA Analysis](#anova-analysis)
- [DISCUSSION](#discussion)
- [CONCLUSION](#conclusion)
- [REFERENCES](#references)

# ABSTRACT

# BACKGROUND

# STUDY QUESTION and HYPOTHESIS

## Question

Can listening to music cause pain relief?

## Hypothesis

After listening to music, intesity of pain will decrease.

## Prediction

# METHODS

## Boxplot Analysis

``` r
library(ggplot2)

#changed column setup to make boxplot work
library(tidyr)
library(dplyr)
```

    ## 
    ## Attaching package: 'dplyr'

    ## The following objects are masked from 'package:stats':
    ## 
    ##     filter, lag

    ## The following objects are masked from 'package:base':
    ## 
    ##     intersect, setdiff, setequal, union

``` r
data <- read.csv("dataset.csv")
data_long <- data %>%
  pivot_longer(cols = c(5, 6,7,8), names_to = "treatment", values_to = "value")

#plot
    ggplot(data_long, aes(x=treatment, y=value, fill=treatment)) + 
    geom_boxplot(alpha=0.6) +
    
    scale_y_continuous(limits = c(0, 10), breaks = seq(0, 10, 1)) +
  
    theme_classic() +
    theme(legend.position="none") +
    scale_fill_brewer(palette="Spectral") +
    theme(axis.text.x = element_text(size=15)) +
    theme(axis.text.y = element_text(size=12)) + 
    theme(axis.title.y = element_text(size=16, face="bold", margin = margin(r = 10))) +
    ylab("Pain Level") +
    xlab("")
```

![](musicproject_files/figure-gfm/boxplot-1.png)<!-- -->

## Parallel Coordinates Chart Analysis

``` r
# Libraries
library(GGally)
library(viridis)
```

    ## Loading required package: viridisLite

``` r
# Data set is provided by R natively
data <- read.csv("dataset.csv")

# Plot
ggparcoord(data,
    columns = 5:8, groupColumn = 1,
    scale = "globalminmax",
    showPoints = TRUE, 
    alphaLines = 0.6) + 
  scale_fill_brewer(palette="Spectral") +
  theme_classic() +
  theme(
    legend.position="none",)+
  
  scale_y_continuous(limits = c(0, 10), breaks = seq(0, 10, 1)) +

    theme(axis.text.x = element_text(size=15)) +
    theme(axis.text.y = element_text(size=12)) + 
    theme(axis.title.y = element_text(size=16, face="bold", margin = margin(r = 10))) +
    ylab("Pain Level") +
    xlab("")
```

![](musicproject_files/figure-gfm/parallel%20coordinates%20chart-1.png)<!-- -->

## ANOVA Analysis

# DISCUSSION

# CONCLUSION

# REFERENCES

2.  ChatGPT. OpenAI, version Jan 2025. Used as a reference for functions
    such as plot() and to correct syntax errors. Accessed 2025-10-30.
