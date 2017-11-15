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

**Variance**

 Variance gives a measure of how the data distributes itself about the mean or expected value.

![](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAA0-AAAAJDgzOGM0ZGE5LWVkYmItNGIyZS1hNDQ2LWZmMmZhMzExODA3ZQ.png)

Where,

σ2 = Variance

x = Values given in a set of data

x̄ = Mean of the data

n = Total number of values.

**Normal Distribution** 

The normal distribution is defined by the Normal equation.Normal equation - The value of the random variable Y is:

![](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAAznAAAAJDAwNjUxYzBiLTNkYTEtNGMxYi05NDkyLTU2MDBjODk5MTVmMQ.png)


where X is a normal random variable, μ is the mean, σ is the standard deviation, π is approximately 3.14159, and e is approximately 2.71828.The random variable X in the normal equation is called the normal random variable. The normal equation is the probability density function for the normal distribution.

**LOGIC**

The calculations of ANOVA can be characterized as computing a number of means and variances, dividing two variances and comparing the ratio to a handbook value to determine statistical significance. Calculating a treatment effect is then trivial, "the effect of any treatment is estimated by taking the difference between the mean of the observations which receive the treatment and the general mean"

**Partitioning of the sum of squares**

ANOVA uses traditional standardized terminology. The definition equation of sample variance is 

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/33c50972d063f3b4b311d216c53b67a376a3be57)

, where the divisor is called the degrees of freedom (DF), the summation is called the sum of squares (SS), the result is called the mean square (MS) and the squared terms are deviations from the sample mean. ANOVA estimates 3 sample variances: a total variance based on all the observation deviations from the grand mean, an error variance based on all the observation deviations from their appropriate treatment means, and a treatment variance. The treatment variance is based on the deviations of treatment means from the grand mean, the result being multiplied by the number of observations in each treatment to account for the difference between the variance of observations and the variance of means.

The fundamental technique is a partitioning of the total sum of squares SS into components related to the effects used in the model. For example, the model for a simplified ANOVA with one type of treatment at different levels.

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/8c14dce05d2630d72f059194ebb5ee4313076460)

The number of degrees of freedom DF can be partitioned in a similar way: one of these components (that for error) specifies a chi-squared distribution which describes the associated sum of squares, while the same is true for "treatments" if there is no treatment effect.

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/15f1d15917c292f1222c03d0684fda8d075c2c77)

**The F-test**

The F-test is used for comparing the factors of the total deviation. For example, in one-way, or single-factor ANOVA, statistical significance is tested for by comparing the F test statistic

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/0ade25bf617936071e81b18854b055fe70b3aea2)

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/12ace46c6898830709e4c0940817597d6d0119b0)

where MS is mean square,![](https://wikimedia.org/api/rest_v1/media/math/render/svg/535ea7fc4134a31cbe2251d9d3511374bc41be9f) = number of treatments and ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/1972fb23b45426057388210f0927fb46d6ff64ca)= total number of cases

to the F-distribution with ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/223af0e915179ab1ee23d7c85a34b76f6d5bf071) , ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/8504189094a94b413c98f05b20738611c1a019b5)degrees of freedom. Using the F-distribution is a natural candidate because the test statistic is the ratio of two scaled sums of squares each of which follows a scaled chi-squared distribution.

The expected value of F is ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/1213400260b18cf5a8c6b2216543e1bcdea72849) which is 1 for no treatment effect. As values of F increase above 1, the evidence is increasingly inconsistent with the null hypothesis. Two apparent experimental methods of increasing F are increasing the sample size and reducing the error variance by tight experimental controls.

There are two methods of concluding the ANOVA hypothesis test, both of which produce the same result:

1. The textbook method is to compare the observed value of F with the critical value of F determined from tables. The critical value of F is a function of the degrees of freedom of the numerator and the denominator and the significance level (α). If F ≥ FCritical, the null hypothesis is rejected.
2. The computer method calculates the probability (p-value) of a value of F greater than or equal to the observed value. The null hypothesis is rejected if this probability is less than or equal to the significance level (α).

The ANOVA F-test is known to be nearly optimal in the sense of minimizing false negative errors for a fixed rate of false positive errors (i.e. maximizing power for a fixed significance level).

5.** Example problem with the solution **

ANOVA is considered to be a special case of linear regression. which in turn is a special case of the general linear model.All consider the observations to be the sum of a model (fit) and a residual (error) to be minimized.

The Kruskal–Wallis test and the Friedman test are nonparametric tests, which do not rely on an assumption of normality.Connection to linear regression is explained as follows:
connection between multi-way ANOVA and linear regression. Linearly re-order the data so that ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/4972c293a203ef44247bcdc01bc77d6df0e21719) observation is associated with a response ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/dfd980bd28882b4d8cd3a2615dadf66eff4af64b) where ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/ef45a3e38168411ee8b7b62cbcd60ee6d2946b65) denotes the different factors and ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/47136aad860d145f75f3eed3022df827cee94d7a) is the total number of factors. In one-way ANOVA ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/3f9cd3a9b87af7f457ce808ce2020f4af99d543d) and in two-way ANOVA ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/4a46dbc619c25f03bb05880f1c44bdcf0753d52d). Furthermore, we assume the ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/4b65aea2de26be927d9e8b2388b4da2e22caf405) factor has ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/5468195bb8c7d158a80efe38ceadcdb2b8fe4d4e) levels. Now, we can one-hot encode the factors into the ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/9aef47053d212430735bf958f96904550c5c9d6d)dimensional vector ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/d142b4083872eb72f81c1e20fd2c91d02b4a9838).

The one-hot encoding function {\displaystyle g_{b}:I_{b}\mapsto \{0,1\}^{I_{b}}} {\displaystyle g_{b}:I_{b}\mapsto \{0,1\}^{I_{b}}} is defined such that the {\displaystyle i^{th}} i^{th} entry of {\displaystyle g_{b}(Z_{k,b})} {\displaystyle g_{b}(Z_{k,b})} is

{\displaystyle g_{b}(Z_{k,b})_{i}={\begin{cases}1&{\text{if }}i=Z_{k,b}\\0&{\text{otherwise}}\end{cases}}} {\displaystyle g_{b}(Z_{k,b})_{i}={\begin{cases}1&{\text{if }}i=Z_{k,b}\\0&{\text{otherwise}}\end{cases}}}
The vector {\displaystyle v_{k}} v_{k} is the concatenation of all of the above vectors for all {\displaystyle b} b. Thus, {\displaystyle v_{k}=[g_{1}(Z_{k,1}),g_{2}(Z_{k,2}),\ldots ,g_{B}(Z_{k,B})]} {\displaystyle v_{k}=[g_{1}(Z_{k,1}),g_{2}(Z_{k,2}),\ldots ,g_{B}(Z_{k,B})]}. In order to obtain a fully general {\displaystyle B} B-way interaction ANOVA we must also concatenate every additional interaction term in the vector {\displaystyle v_{k}} v_{k} and then add an intercept term. Let that vector be {\displaystyle x_{k}} x_{k}.
With this notation in place, we now have the exact connection with linear regression. We simply regress response {\displaystyle y_{k}} y_{k} against the vector {\displaystyle X_{k}} X_{k}. However, there is a concern about identifiability. In order to overcome such issues we assume that the sum of the parameters within each set of interactions is equal to zero. From here, one can use F-statistics or other methods to determine the relevance of the individual factors.

