Effects of Music Exposure on Pain Intensity
================
Cecily Tornow
2025-12-06

- [ABSTRACT](#abstract)
- [BACKGROUND](#background)
- [STUDY QUESTION and HYPOTHESIS](#study-question-and-hypothesis)
  - [Question](#question)
  - [Hypothesis](#hypothesis)
  - [Prediction](#prediction)
- [METHODS](#methods)
- [RESULTS](#results)
  - [Boxplot Analysis](#boxplot-analysis)
  - [T-test Analysis](#t-test-analysis)
- [DISCUSSION](#discussion)
- [CONCLUSION](#conclusion)
- [REFERENCES](#references)

# ABSTRACT

Fibromyalgia is a chronic pain disorder traditionally treated with
pharmaceutical medication with inconsistent results. This study examines
whether listening to music can be used to provide pain relief for
individuals with fibromyalgia. Data was obtained from Pando-Naude et
al.’s (2019) dataset. Participants rated pain on a 1-10 scale before and
after 5-minute control and music treatments. Results showed a slight
increase after control treatment and a significant decrease after music
treatment. These findings suggest that listening to music can be used as
an effective pain relief for individuals with fibromyalgia.

# BACKGROUND

Fibromyalgia is a chronic pain disorder manifested as widespread
musculoskeletal pain without an identifiable cause (Clauw, 2009).
Because most traditional medications cannot provide long-term relief,
alternative therapies are often considered. Music therapy may be a
viable approach for chronic disorders like Fibromyalgia. Music has been
used to relieve stress, provide relaxation, and manage pain (Kemper &
Danhauer, 2005). This study looks to find if listening to music can be
used to relieve pain in patients with Fibromyalgia.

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

Our dataset was obtained from the study, Functional connectivity of
music-induced analgesia in fibromyalgia (Pando-Naude et al., 2019).
Twenty participants diagnosed with fibromyalgia rated their pain on a
1-10 scale before and after each five-minute treatment. The two
treatment conditions were a pink noise control and music. Participants
chose their own music under the criteria that it had to be familiar and
pleasant to them, and under 120 bpm. Pain intensity scores from the data
were graphed in R to visualize the change across treatments. Two paired
t-tests were conducted for the control and music groups to compare pain
ratings before and after treatments.

# RESULTS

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
    scale_fill_manual(values = c("pic1" ="#FFB501" , "pic2" = "#FFB501", "pim1" ="#1E88E5" , "pim2" = "#1E88E5")) +
    theme(axis.text.x = element_text(size=12)) +
      theme(axis.title.x = element_text(size=16, face="bold", margin = margin(t = 10))) +
    theme(axis.text.y = element_text(size=12)) + 
    theme(axis.title.y = element_text(size=16, face="bold", margin = margin(r = 10))) +
    theme(plot.title = element_text(face = "bold", size=16, margin = margin(b = 10))) +
    ylab("Pain Intensity") +
    xlab("") +
      scale_x_discrete(labels = c("pic1" = "Before Control", "pic2" = "After Control", "pim1" = "Before Music", "pim2" = "After Music")) +
    ggtitle("Treatment Effects on Pain Intensity")
```

![](FinalProject_Tornow_files/figure-gfm/total%20boxplot-1.png)<!-- -->

A small increase in pain intensity occurred after the control treatment.
The music treatment resulted in a 30% decrease in pain intensity.

## T-test Analysis

``` r
t.test(data$pic2, data$pic1, paired = TRUE)
```

    ## 
    ##  Paired t-test
    ## 
    ## data:  data$pic2 and data$pic1
    ## t = 1.9262, df = 16, p-value = 0.07204
    ## alternative hypothesis: true mean difference is not equal to 0
    ## 95 percent confidence interval:
    ##  -0.04733106  0.98850753
    ## sample estimates:
    ## mean difference 
    ##       0.4705882

The control treatment was not found to be significant from our test (t =
1.926, p = 0.072). The pink noise control may have had some effect, but
the decrease seen was likely due to chance.

``` r
t.test(data$pim2, data$pim1, paired = TRUE)
```

    ## 
    ##  Paired t-test
    ## 
    ## data:  data$pim2 and data$pim1
    ## t = -3.0822, df = 16, p-value = 0.007141
    ## alternative hypothesis: true mean difference is not equal to 0
    ## 95 percent confidence interval:
    ##  -1.8863514 -0.3489427
    ## sample estimates:
    ## mean difference 
    ##       -1.117647

The music treatment was statistically significant (t = -3.082, p =
0.007). The decrease in pain intensity from before to after treatment
was likely due to listening to music rather than chance.

# DISCUSSION

These results support our hypothesis that listening to music will
relieve pain for individuals with fibromyalgia. Participants reported a
significant decrease in pain intensity after the music treatment. Some
limitations of this experiment may be the small sample size and limited
treatment time. Future studies could use a larger sample size and longer
treatment time for more consistent results.

# CONCLUSION

Our findings suggest that listening to music can be used as an effective
pain relief for individuals with fibromyalgia. This may be a beneficial
alternative for individuals who don’t have access to opioid medications
or prefer not to use them. Music can also be used alongside medication
to better control pain. Further research can examine how other forms of
chronic pain or injury-related pain may also be affected by music.

# REFERENCES

1.  ChatGPT. OpenAI, version Jan 2025. Used as a reference for functions
    such as plot() and to correct syntax errors. Dec 2025.

2.  Clauw, Daniel J. “Fibromyalgia: an overview.” The American journal
    of medicine vol. 122,12 Suppl (2009): S3-S13.
    <doi:10.1016/j.amjmed.2009.09.006>

3.  Kemper, Kathi J., and Suzanne C. Danhauer. “Music as therapy.” South
    Med J 98.3 (2005): 282-8.

4.  Pando-Naude, V., Barrios, F.A., Alcauter, S. et al. Functional
    connectivity of music-induced analgesia in fibromyalgia. Sci Rep 9,
    15486 (2019). <https://doi.org/10.1038/s41598-019-51990-4>
