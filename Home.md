Welcome to the Analysis-of-Variance wiki!

1. **ABSTRACT**

Exploratory and Confirmatory data analysis has an extremely important method that is Analysis of variance (ANOVA). It contains a statistical test of whether or not the means of several groups are equal, and therefore generalizes the t-test to more than two groups. ANOVA is used in many ways. Its use depends on the research design. Commonly, researchers are using ANOVA in three ways: one-way ANOVA, two-way ANOVA and N-way Multivariate ANOVA. So in this section different types of ANOVA , there application are discussed.

2 **INTRODUCTION**

ANOVA is a collection of statistical models used to analyze the differences among group means and their associated procedures (such as "variation" among and between groups) developed by statistician and evolutionary biologist Ronald Fisher. ANOVA provides a statistical test of whether or not the means of several groups are equal, and therefore generalizes the t-test to more than two groups.In the ANOVA setting, the observed variance in a particular variable is partitioned into components attributable to different sources of variation. For testing three or more means (groups or variables) for statistical significance ANOVAs are useful. It is conceptually similar to multiple two-sample t-tests, but is less conservative (results in less type I error) and is therefore suited to a wide range of practical problems. ANOVA are commonly used in three ways: one-way ANOVA, two-way ANOVA and N-way Multivariate ANOVA. There explanation is given below:

**One-Way**

when comparison is done on the basis of one factor i.e., independent variable for more than two groups, than this is called as one way ANOVA. For example, it is used if a manufacturing company wants to compare the productivity of three or more employees based on working hours. This is called one way ANOVA.

**Two-Way**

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

Previously used approaches include hypothesis testing, the partitioning of sums of squares, experimental techniques and the additive model than in the 20th century Analysis of variance was recognized. Ronald Fisher introduced the term variance and proposed its formal analysis in a 1918 article, "The Correlation Between Relatives on the Supposition of Mendelian Inheritance".In 1770 hypothesis testing was performed by Laplace. Laplace and Gauss circa developed least-squares method in 1800 provided an improved method of combining observations .It also initiated much study of the contributions to sums of squares. Laplace soon knew how to estimate a variance from a residual (rather than a total) sum of squares.By 1827 Laplace was using least squares methods to address ANOVA problems regarding measurements of atmospheric tides. Before 1800 astronomers had isolated observational errors resulting from reaction times (the "personal equation") and had developed methods of reducing the errors.The experimental methods used in the study of the personal equation were later accepted by the emerging field of psychology which developed strong (full factorial) experimental methods to which randomization and blinding were soon added. An eloquent non-mathematical explanation of the additive effects model was available in 1885.
Ronald Fisher in 1921 published first application of the analysis of variance. Analysis of variance became widely known after being included in Fisher's 1925 book Statistical Methods for Research Workers.Randomization models were developed by several researchers on the basis of this. The first was published in Polish by Jerzy Neyman in 1923.One of the attributes of ANOVA which ensured its early popularity was computational elegance. The structure of the additive model allows solution for the additive coefficients by simple algebra rather than by matrix calculations. In the era of mechanical calculators this simplicity was critical. The determination of statistical significance also required access to tables of the F function which were supplied by early statistics texts.

**4. Algorithm With Mathematical Notations & Diagrams** 

Variance - Variance gives a measure of how the data distributes itself about the mean or expected value.

![](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAA0-AAAAJDgzOGM0ZGE5LWVkYmItNGIyZS1hNDQ2LWZmMmZhMzExODA3ZQ.png)

Where,

σ2 = Variance

x = Values given in a set of data

x̄ = Mean of the data

n = Total number of values.

Normal Distribution - The normal distribution is defined by the Normal equation :

![](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAAznAAAAJDAwNjUxYzBiLTNkYTEtNGMxYi05NDkyLTU2MDBjODk5MTVmMQ.png)

Normal equation - The value of the random variable Y is:




where X is a normal random variable, μ is the mean, σ is the standard deviation, π is approximately 3.14159, and e is approximately 2.71828.The random variable X in the normal equation is called the normal random variable. The normal equation is the probability density function for the normal distribution.

t - Test - A t-test is a statistical examination of two population means. A two-sample t-test examines whether two samples are different and is commonly used when the variances of two normal distributions are unknown and when an experiment uses a small sample size. For example, a t-test could be used to compare the average floor routine score of the U.S. women's Olympic gymnastic team to the average floor routine score of China's women's team.

F - Distribution - The F-distribution is the distribution of ratios of two independent estimators of the population variances. The main use of F-distribution is to test whether two independent samples have been drawn for the normal populations with the same variance, or if two independent estimates of the population variance are homogeneous or not, since it is often desirable to compare two variances rather than two averages. For instance, college administrators would prefer two college professors grading exams to have the same variation in their grading. For this, the F-test can be used.

In order to perform F-test of two variances, it is important that the following are true:

The populations from which the two samples are drawn are normally distributed.
The two populations are independent of each other.
If the two populations have equal variances, then s12 and s22 are close in value and F is close to 1. But if the two population variances are very different, s12 and s22 tend to be very different, too.

Choosing s12 as the larger sample variance causes the ratio to be greater than 1. If s12 and s22 are far apart, then F is a large number. Therefore, if F is close to 1, the evidence favours the null hypothesis (the two population variances are equal). But if F is much larger than 1, then the evidence is against the null hypothesis, and we can infer that possibly the population variances differ to a large extent.






P - Value - A p-value helps you determine the significance of your results. The calculated value of the F-test with its associated p-value is used to infer whether one has to accept or reject a null hypothesis.

A small p-value (typically ≤ 0.05) indicates strong evidence against the null hypothesis, so you reject the null hypothesis.
A large p-value (> 0.05) indicates weak evidence against the null hypothesis, so you fail to reject the null hypothesis.
p-values very close to the cutoff (0.05) are considered to be marginal (could go either way).
Degrees of Freedom - The number of degrees of freedom is the number of values in the final calculation of a statistic that are free to vary. The number of independent ways by which a dynamic system can move, without violating any constraint imposed on it, is called number of degrees of freedom. In other words, the number of degrees of freedom can be defined as the minimum number of independent coordinates that can specify the position of the system completely. Estimates of statistical parameters can be based upon different amounts of information or data. The number of independent pieces of information that go into the estimate of a parameter are called the degrees of freedom. In general, the degrees of freedom of an estimate of a parameter are equal to the number of independent scores that go into the estimate minus the number of parameters used as intermediate steps in the estimation of the parameter itself (i.e. the sample variance has N-1 degrees of freedom, since it is computed from N random scores minus the only 1 parameter estimated as intermediate step, which is the sample mean).

