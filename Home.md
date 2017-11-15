Welcome to the Analysis-of-Variance wiki!

1. **ABSTRACT**

Exploratory and Confirmatory data analysis has an extremely important method that is Analysis of variance (ANOVA). It contains a statistical test of whether or not the means of several groups are equal, and therefore generalizes the t-test to more than two groups. ANOVA is used in many ways. Its use depends on the research design. Commonly, researchers are using ANOVA in three ways: one-way ANOVA, two-way ANOVA and N-way Multivariate ANOVA. So in this section different types of ANOVA , there application are discussed.

2 **INTRODUCTION**

ANOVA is a collection of statistical models used to analyze the differences among group means and their associated procedures (such as "variation" among and between groups) developed by statistician and evolutionary biologist Ronald Fisher. ANOVA provides a statistical test of whether or not the means of several groups are equal, and therefore generalizes the t-test to more than two groups.In the ANOVA setting, the observed variance in a particular variable is partitioned into components attributable to different sources of variation. For testing three or more means (groups or variables) for statistical significance ANOVAs are useful. It is conceptually similar to multiple two-sample t-tests, but is less conservative (results in less type I error) and is therefore suited to a wide range of practical problems. ANOVA are commonly used in three ways: one-way ANOVA, two-way ANOVA and N-way Multivariate ANOVA. There explanation is given below:

** One-Way **

when comparison is done on the basis of one factor i.e., independent variable for more than two groups, than this is called as one way ANOVA. For example, it is used if a manufacturing company wants to compare the productivity of three or more employees based on working hours. This is called one way ANOVA.

**Two-Way **

when comparison is done on the basis of two factors i.e., 2 independent variables then it said to be two way (Factorial) ANOVA. For example, based on the working hours and working conditions, if a company wants to compare employee productivity, it can do that through two way ANOVA. Two-way ANOVA can be used to see the effect of one of the factors after controlling for the other, or it can be used to see the interaction between the two factors. 

**N-Way ANOVA**

When the comparison is purely based on factors, then it said to be n-way ANOVA. For example, in productivity measurement if a company takes all the factors for productivity measurement, then it is said to be n-way ANOVA.

Classical ANOVA for balanced data does three things at once:
* As exploratory data analysis, an ANOVA is an organization of an additive data decomposition, and its sums of squares indicate the variance of each component of the decomposition (or, equivalently, each set of terms of a linear model).
* Comparisons of mean squares, along with an F-test ... allow testing of a nested sequence of models.
* Closely related to the ANOVA is a linear model fit with coefficient estimates and standard errors.

In short, ANOVA is a statistical tool used in several ways to develop and confirm an explanation for the observed data.The terminology of ANOVA is largely from the statistical design of experiments. ANOVA is the synthesis of several ideas and it is used for multiple purposes.It is computationally elegant and relatively robust against violations of its assumptions.
ANOVA provides industrial strength (multiple sample comparison) statistical analysis.It has been adapted to the analysis of a variety of experimental designs.

**Procedure** 

To apply an ANOVA,you have to first sets up the null and alternative hypothesis. The null hypothesis assumes that there is no significant difference between the groups. The alternative hypothesis assumes that there is a significant difference between the groups. After cleaning the data, you must test the above assumptions and see if the data meets them. They must then do the necessary calculation and calculate the F-ratio. Simply look at the p value against the established alpha. Accordingly, we reject the null hypothesis or we fail to reject the null hypothesis. Rejecting the null hypothesis, we will conclude that the mean of the groups are not equal.

**3. History/evolution of the approach with related work**

Previously used approaches include hypothesis testing, the partitioning of sums of squares, experimental techniques and the additive model than in the 20th century  Analysis of variance was recognized.Ronald Fisher introduced the term variance and proposed its formal analysis in a 1918 article, "The Correlation Between Relatives on the Supposition of Mendelian Inheritance".Laplace was performing hypothesis testing in the 1770. The development of least-squares methods by Laplace and Gauss circa 1800 provided an improved method of combining observations . It also initiated much study of the contributions to sums of squares. Laplace soon knew how to estimate a variance from a residual (rather than a total) sum of squares.By 1827 Laplace was using least squares methods to address ANOVA problems regarding measurements of atmospheric tides. Before 1800 astronomers had isolated observational errors resulting from reaction times (the "personal equation") and had developed methods of reducing the errors.The experimental methods used in the study of the personal equation were later accepted by the emerging field of psychology which developed strong (full factorial) experimental methods to which randomization and blinding were soon added. An eloquent non-mathematical explanation of the additive effects model was available in 1885.

, His first application of the analysis of variance was published in 1921.[11] Analysis of variance became widely known after being included in Fisher's 1925 book Statistical Methods for Research Workers.Randomization models were developed by several researchers. The first was published in Polish by Jerzy Neyman in 1923.[12]One of the attributes of ANOVA which ensured its early popularity was computational elegance. The structure of the additive model allows solution for the additive coefficients by simple algebra rather than by matrix calculations. In the era of mechanical calculators this simplicity was critical. The determination of statistical significance also required access to tables of the F function which were supplied by early statistics texts.