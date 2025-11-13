Personal Project
================
Cecily Tornow
2025-11-13

- [ABSTRACT](#abstract)
- [BACKGROUND](#background)
- [STUDY QUESTION and HYPOTHESIS](#study-question-and-hypothesis)
  - [Question](#question)
  - [Hypothesis](#hypothesis)
  - [Prediction](#prediction)
- [METHODS](#methods)
  - [Boxplot Analysis](#boxplot-analysis)
  - [t-test](#t-test)
- [DISCUSSION](#discussion)
- [CONCLUSION](#conclusion)
- [REFERENCES](#references)

# ABSTRACT

# BACKGROUND

Fibromyalgia is a chronic pain disorder manifested as widespread
musculoskeletal pain without an identifiable cause (Clauw, 2009).
Because of this, most traditional medications cannot provide long-term
relief and alternative therapies are considered. Music therapy may be a
viable approach for chronic disorders like Fibromyalgia. Music has been
used to relieve stress, relax, and manage pain (Kemper & Danhauer,
2005). This study looks to find if music can be used to relieve pain of
patients with Fibromyalgia. Our hypothesis is that if music can be used
to relieve pain than after listening to music, patients will report less
pain.

# STUDY QUESTION and HYPOTHESIS

## Question

Can listening to music provide pain relief?

## Hypothesis

If music can be used to relieve pain than after listening to music,
patients will report less pain.

## Prediction

The average pain level after listening to music will be less than the
average pain level before.

# METHODS

## Boxplot Analysis

``` r
library(ggplot2)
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
#changed column setup to make boxplot work
data <- read.csv("dataset.csv")
#control treatment
data_total <- data %>%
  select(1, 5, 6, 7, 8) %>%
  pivot_longer(
    cols = c(2, 3, 4, 5),
    names_to = "treatment",
    values_to = "value" )


#plot control
    ggplot(data_total, aes(x=treatment, y=value, fill=treatment)) + 
    geom_boxplot(alpha=0.6) +
    
    scale_y_continuous(limits = c(0, 10), breaks = seq(0, 10, 1)) +
  
    theme_classic() +
    theme(legend.position="none") +
    scale_fill_manual(values = c("pic1" ="#B16C02" , "pic2" = "#FFB501", "pim1" ="#003F80" , "pim2" = "#1E88E5")) +
    theme(axis.text.x = element_text(size=12)) +
      theme(axis.title.x = element_text(size=16, face="bold", margin = margin(t = 10))) +
    theme(axis.text.y = element_text(size=12)) + 
    theme(axis.title.y = element_text(size=16, face="bold", margin = margin(r = 10))) +
    theme(plot.title = element_text(face = "bold", size=16, margin = margin(b = 10))) +
    ylab("Pain Level") +
    xlab("Pain Intensity") +
      scale_x_discrete(labels = c("pic1" = "Before Control", "pic2" = "After Control", "pim1" = "Before Music", "pim2" = "After Music")) +
    ggtitle("Pain Level")
```

![](musicproject_files/figure-gfm/total%20boxplot-1.png)<!-- -->

``` r
library(ggplot2)
library(tidyr)
library(dplyr)

#changed column setup to make boxplot work
data <- read.csv("dataset.csv")
#control treatment
data_control <- data %>%
  select(1, 5, 6) %>%
  pivot_longer(
    cols = c(2, 3),
    names_to = "treatment",
    values_to = "value" )


#plot control
    ggplot(data_control, aes(x=treatment, y=value, fill=treatment)) + 
    geom_boxplot(alpha=0.6) +
    
    scale_y_continuous(limits = c(0, 10), breaks = seq(0, 10, 1)) +
  
    theme_classic() +
    theme(legend.position="none") +
    scale_fill_manual(values = c("pic1" ="#B16C02" , "pic2" = "#FFB501")) +
    theme(axis.text.x = element_text(size=12)) +
      theme(axis.title.x = element_text(size=16, face="bold", margin = margin(t = 10))) +
    theme(axis.text.y = element_text(size=12)) + 
    theme(axis.title.y = element_text(size=16, face="bold", margin = margin(r = 10))) +
    theme(plot.title = element_text(face = "bold", size=16, margin = margin(b = 10))) +
    ylab("Pain Level") +
    xlab("Pain Intensity") +
      scale_x_discrete(labels = c("pic1" = "Before", "pic2" = "After")) +
    ggtitle("Pain Level with Control")
```

![](musicproject_files/figure-gfm/control%20boxplot-1.png)<!-- -->

``` r
library(ggplot2)
library(tidyr)
library(dplyr)

#changed column setup to make boxplot work
data <- read.csv("dataset.csv")
#music treatment
data_music <- data %>%
  select(1, 7, 8) %>%
  pivot_longer(
    cols = c(2, 3),
    names_to = "treatment",
    values_to = "value")

#plot music
    ggplot(data_music, aes(x=treatment, y=value, fill=treatment)) + 
    geom_boxplot(alpha=0.6) +
    
    scale_y_continuous(limits = c(0, 10), breaks = seq(0, 10, 1)) +
    scale_fill_manual(values = c("pim1" ="#003F80" , "pim2" = "#1E88E5")) +
    theme_classic() +
    theme(legend.position="none") +
    theme(axis.text.x = element_text(size=12)) +
      theme(axis.title.x = element_text(size=16, face="bold", margin = margin(t = 10))) +
    theme(axis.text.y = element_text(size=12)) + 
    theme(axis.title.y = element_text(size=16, face="bold", margin = margin(r = 10))) +
    theme(plot.title = element_text(face = "bold", size=16, margin = margin(b = 10))) +
    ylab("Pain Level") +
    xlab("Pain Intensity") +
    scale_x_discrete(labels = c("pim1" = "Before", "pim2" = "After")) +
    ggtitle("Pain Level with Music")
```

![](musicproject_files/figure-gfm/music%20boxplot-1.png)<!-- -->

``` r
library(ggplot2)
library(tidyr)
library(dplyr)

#changed column setup to make boxplot work
data <- read.csv("dataset.csv")
#control treatment
data_after <- data %>%
  select(1, 6, 8) %>%
  pivot_longer(
    cols = c(2, 3),
    names_to = "treatment",
    values_to = "value" )


#plot control
    ggplot(data_after, aes(x=treatment, y=value, fill=treatment)) + 
    geom_boxplot(alpha=0.6) +
    
    scale_y_continuous(limits = c(0, 10), breaks = seq(0, 10, 1)) +
  
    theme_classic() +
    theme(legend.position="none") +
    scale_fill_manual(values = c("pic2" = "#FFB501", "pim2" = "#1E88E5")) +
    theme(axis.text.x = element_text(size=12)) +
      theme(axis.title.x = element_text(size=16, face="bold", margin = margin(t = 10))) +
    theme(axis.text.y = element_text(size=12)) + 
    theme(axis.title.y = element_text(size=16, face="bold", margin = margin(r = 10))) +
    theme(plot.title = element_text(face = "bold", size=16, margin = margin(b = 10))) +
    ylab("Pain Level") +
    xlab("Pain Intensity") +
      scale_x_discrete(labels = c("pic2" = "Control", "pim2" = "Music")) +
    ggtitle("Pain Level After Treatments")
```

![](musicproject_files/figure-gfm/after%20boxplot-1.png)<!-- -->

## t-test

``` r
t.test(data$pic1, data$pic2, paired = TRUE)
```

    ## 
    ##  Paired t-test
    ## 
    ## data:  data$pic1 and data$pic2
    ## t = -1.9262, df = 16, p-value = 0.07204
    ## alternative hypothesis: true mean difference is not equal to 0
    ## 95 percent confidence interval:
    ##  -0.98850753  0.04733106
    ## sample estimates:
    ## mean difference 
    ##      -0.4705882

``` r
t.test(data$pim1, data$pim2, paired = TRUE)
```

    ## 
    ##  Paired t-test
    ## 
    ## data:  data$pim1 and data$pim2
    ## t = 3.0822, df = 16, p-value = 0.007141
    ## alternative hypothesis: true mean difference is not equal to 0
    ## 95 percent confidence interval:
    ##  0.3489427 1.8863514
    ## sample estimates:
    ## mean difference 
    ##        1.117647

``` r
t.test(data$pic2, data$pim2, paired = TRUE)
```

    ## 
    ##  Paired t-test
    ## 
    ## data:  data$pic2 and data$pim2
    ## t = 0.82416, df = 16, p-value = 0.422
    ## alternative hypothesis: true mean difference is not equal to 0
    ## 95 percent confidence interval:
    ##  -0.8323362  1.8911597
    ## sample estimates:
    ## mean difference 
    ##       0.5294118

# DISCUSSION

# CONCLUSION

# REFERENCES

1.  Clauw, Daniel J. “Fibromyalgia: an overview.” The American journal
    of medicine vol. 122,12 Suppl (2009): S3-S13.
    <doi:10.1016/j.amjmed.2009.09.006>

2.  Kemper, Kathi J., and Suzanne C. Danhauer. “Music as therapy.” South
    Med J 98.3 (2005): 282-8.

3.  ChatGPT. OpenAI, version Jan 2025. Used as a reference for functions
    such as plot() and to correct syntax errors. Accessed 2025-11-13.
