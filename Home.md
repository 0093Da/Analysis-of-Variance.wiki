Welcome to the Analysis-of-Variance wiki!

# **ABSTRACT**

Exploratory and Confirmatory data analysis has an extremely important method that is Analysis of variance (ANOVA). It contains a statistical test of whether or not the means of several groups are equal, and therefore generalizes the t-test to more than two groups.Commonly, researchers are using ANOVA in three ways: one-way ANOVA, two-way ANOVA and N-way Multivariate ANOVA. So in this section different types of ANOVA , there application are discussed.

#  **INTRODUCTION**

ANOVA is a collection of statistical models used to analyze the differences among group means and their associated procedures (such as "variation" among and between groups) developed by statistician and evolutionary biologist Ronald Fisher. ANOVA provides a statistical test of whether or not the means of several groups are equal, and therefore generalizes the t-test to more than two groups.In the ANOVA setting, the observed variance in a particular variable is partitioned into components attributable to different sources of variation. For testing three or more means (groups or variables) for statistical significance ANOVAs are useful. It is conceptually similar to multiple two-sample t-tests, but is less conservative (results in less type I error) and is therefore suited to a wide range of practical problems. ANOVA are commonly used in three ways: one-way ANOVA, two-way ANOVA and N-way Multivariate ANOVA. There explanation is given below:

## **One-Way**

when comparison is done on the basis of one factor i.e., independent variable for more than two groups, than this is called as one way ANOVA. For example, it is used if a manufacturing company wants to compare the productivity of three or more employees based on working hours. This is called one way ANOVA.

## **Two-Way**

when comparison is done on the basis of two factors i.e., 2 independent variables then it said to be two way (Factorial) ANOVA. For example, based on the working hours and working conditions, if a company wants to compare employee productivity, it can do that through two way ANOVA. Two-way ANOVA can be used to see the effect of one of the factors after controlling for the other, or it can be used to see the interaction between the two factors. 

## **N-Way ANOVA**

When the comparison is purely based on factors, then it said to be n-way ANOVA. For example, in productivity measurement if a company takes all the factors for productivity measurement, then it is said to be n-way ANOVA.

Classical ANOVA for balanced data does three things at once:
* As exploratory data analysis, an ANOVA is an organization of an additive data decomposition, and its sums of squares indicate the variance of each component of the decomposition (or, equivalently, each set of terms of a linear model).
* Comparisons of mean squares, along with an F-test ... allow testing of a nested sequence of models.
* Closely related to the ANOVA is a linear model fit with coefficient estimates and standard errors.

In short, ANOVA is a statistical tool used in several ways to develop and confirm an explanation for the observed data.The terminology of ANOVA is largely from the statistical design of experiments. ANOVA is the synthesis of several ideas and it is used for multiple purposes.It is computationally elegant and relatively robust against violations of its assumptions.
ANOVA provides industrial strength (multiple sample comparison) statistical analysis.It has been adapted to the analysis of a variety of experimental designs.

# **HISTORY**

Previously used approaches include hypothesis testing, the partitioning of sums of squares, experimental techniques and the additive model than in the 20th century Analysis of variance was recognized. Ronald Fisher introduced the term variance and proposed its formal analysis in a 1918 article, "The Correlation Between Relatives on the Supposition of Mendelian Inheritance".In 1770 hypothesis testing was performed by Laplace. Laplace and Gauss circa developed least-squares method in 1800 provided an improved method of combining observations .It also initiated much study of the contributions to sums of squares. Laplace soon knew how to estimate a variance from a residual (rather than a total) sum of squares.By 1827 Laplace was using least squares methods to address ANOVA problems regarding measurements of atmospheric tides
Ronald Fisher in 1921 published first application of the analysis of variance. Analysis of variance became widely known after being included in Fisher's 1925 book Statistical Methods for Research Workers.Randomization models were developed by several researchers on the basis of this. The first was published in Polish by Jerzy Neyman in 1923.One of the attributes of ANOVA which ensured its early popularity was computational elegance. The structure of the additive model allows solution for the additive coefficients by simple algebra rather than by matrix calculations. In the era of mechanical calculators this simplicity was critical. The determination of statistical significance also required access to tables of the F function which were supplied by early statistics texts.

# **ALGORITHM** 

## **Variance**

 Variance gives a measure of how the data distributes itself about the mean or expected value.

![](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAA0-AAAAJDgzOGM0ZGE5LWVkYmItNGIyZS1hNDQ2LWZmMmZhMzExODA3ZQ.png)

Where,

σ2 = Variance

x = Values given in a set of data

x̄ = Mean of the data

n = Total number of values.

## **Procedure** 

To apply an ANOVA,you have to first sets up the null and alternative hypothesis. The null hypothesis assumes that there is no significant difference between the groups. The alternative hypothesis assumes that there is a significant difference between the groups. After cleaning the data, you must test the above assumptions and see if the data meets them. They must then do the necessary calculation and calculate the F-ratio. Simply look at the p value against the established alpha. Accordingly, we reject the null hypothesis or we fail to reject the null hypothesis. Rejecting the null hypothesis, we will conclude that the mean of the groups are not equal.

## **Logic**

The calculations of ANOVA can be characterized as computing a number of means and variances, dividing two variances and comparing the ratio to a handbook value to determine statistical significance. Calculating a treatment effect is then trivial, "the effect of any treatment is estimated by taking the difference between the mean of the observations which receive the treatment and the general mean"

## **Partitioning of the Sum of Squares**

ANOVA uses traditional standardized terminology. The definition equation of sample variance is 

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/33c50972d063f3b4b311d216c53b67a376a3be57)

, where the divisor is called the degrees of freedom (DF), the summation is called the sum of squares (SS), the result is called the mean square (MS) and the squared terms are deviations from the sample mean.
ANOVA estimates 3 sample variances: a total variance based on all the observation deviations from the grand mean, an error variance based on all the observation deviations from their appropriate treatment means, and a treatment variance.
The fundamental technique is a partitioning of the total sum of squares SS into components related to the effects used in the model. For example, the model for a simplified ANOVA with one type of treatment at different levels.

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/8c14dce05d2630d72f059194ebb5ee4313076460)

The number of degrees of freedom DF can be partitioned in a similar way: one of these components (that for error) specifies a chi-squared distribution which describes the associated sum of squares, while the same is true for "treatments" if there is no treatment effect.

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/15f1d15917c292f1222c03d0684fda8d075c2c77)

## **The F-test**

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

# **EXAMPLE**

ANOVA is considered to be a special case of linear regression. which in turn is a special case of the general linear model.All consider the observations to be the sum of a model (fit) and a residual (error) to be minimized.We can consider the 2-way interaction example where we assume that the first factor has 2 levels and the second factor has 3 levels.

Define ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/6240a76a2092902c5f04b31c60b8ff185eec3310) if ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/1948a4549000943bbe4ae7ce88ba29a5b1fb1bfb) and ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/e9be70edf0d554ce09ecff0b8c16e5a53a9c606a) if ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/9204c28b958ea4365e44516853afed3ab1d0286c) , i.e. ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/ffd2487510aa438433a2579450ab2b3d557e5edc) is the one-hot encoding of the first factor and ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/f11423fbb2e967f986e36804a8ae4271734917c3) is the one-hot encoding of the second factor.

With that,
![](https://wikimedia.org/api/rest_v1/media/math/render/svg/9b0fb1da30e53e31a5462b3d096076dada5f8295)

where the last term is an intercept term. For a more concrete example suppose that

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/deacd9a80d03305b59c1c4480d824ed25eb80ae9)

Then,
![](https://wikimedia.org/api/rest_v1/media/math/render/svg/71b98d7ab058cee5179fa785b602b7b6a44ff624)

### **Eg. 1** 
Significance level 0.05 in comparison of two groups (A and B) indicates that the possibility of taking true hypothesis is 95% and taking wrong hypothesis is 5%. When we do paired comparison of three groups (A with B, B with C and A with C), the possibility of such mistake would be:

1-(0.95×0.95×0.95) = 14.3%.

If we have four groups (A, B, C and D), to compare all them we would do six comparisons: A with B, A with C, A with D, B with C, B with D and C with D. In this case, the probability of accepting wrong hypothesis would be:

1-(0.95×0.95×0.95×0.95×0.95×0.95) = 26.5%.

With increasing the number of paired comparison in multiple groups the probability of accepting wrong statistical hypothesis dramatically increases

# **APPLICATIONS**

ANOVA has following applications:

1. Practical Applications of Statistics in the Social Science .For this one practical Research Question is that Confidence in the police is tested doing Bivariate analysis on ANOVA
In the following link its explanation is given in detail https://www.southampton.ac.uk/passs/confidence_in_the_police/bivariate_analysis/anova.page

2. The application of analysis of variance (ANOVA) to different experimental designs in optometry, Ophthalmic and Physiological Optics is also one of its application. This paper can be referred for this:
_Armstrong, Richard A., Frank Eperjesi, and Bernard Gilmartin. "The application of analysis of variance (ANOVA) to different experimental designs in optometry." Ophthalmic and Physiological Optics 22.3 (2002): 248-256._

3. Statistical technique one-way ANOVA can be used in many engineering and manufacturing applications and presents its application. This technique is intended to analyze variability in data in order to infer the inequality among population means. The application data were analyzed using computer program MATLAB that performs these calculations are explained in this paper :
_ Ostertagová, Eva, and Oskar Ostertag. "Methodology and application of oneway ANOVA." American Journal of Mechanical Engineering 1.7 (2013): 256-261._


# **DISCUSSION**

So after going through the concept of ANOVA we can conclude that there are several types of ANOVA. Many statisticians base ANOVA on the design of the experiment,especially on the protocol that specifies the random assignment of treatments to subjects; the protocol's description of the assignment mechanism should include a specification of the structure of the treatments and of any blocking. It is also common to apply ANOVA to observational data using an appropriate statistical model.
Some popular designs use the following types of ANOVA:

* One-way ANOVA is used to test for differences among two or more independent groups (means),e.g. different levels of urea application in a crop, or different levels of antibiotic action on several bacterial species, or different levels of effect of some medicine on groups of patients. Typically, however, the one-way ANOVA is used to test for differences among at least three groups, since the two-group case can be covered by a t-test.[65] When there are only two means to compare, the t-test and the ANOVA F-test are equivalent; the relation between ANOVA and t is given by F = t2.

* Factorial ANOVA is used when the experimenter wants to study the interaction effects among the treatments.

* Repeated measures ANOVA is used when the same subjects are used for each treatment (e.g., in a longitudinal study).

* Multivariate analysis of variance (MANOVA) is used when there is more than one response variable.

Here is the link to understand how F-test is calculated https://www.youtube.com/watch?v=-yQb_ZJnFXw.

# **LANDMARK RESEARCH PAPER**

1.Box, George EP. "Some theorems on quadratic forms applied in the study of analysis of variance problems, I. Effect of inequality of variance in the one-way classification." The annals of mathematical statistics 25.2 (1954): 290-302.

2.Box, George EP. "Non-normality and tests on variances." Biometrika 40.3/4 (1953): 318-335.

3. Stigler, Stephen M. The history of statistics: The measurement of uncertainty before 1900. Harvard University Press, 1986.

4. Moore, David S., and George P. McCabe. Introduction to the Practice of Statistics. WH Freeman/Times Books/Henry Holt & Co, 1989.

# **RESOURCES** 

1. http://www.southampton.ac.uk/~cpd/anovas/datasets/index.htm

2. https://web.archive.org/web/20150405053021/http://biostat.katerynakon.in.ua/en/multiplegroups/anova.html

3. http://wiki.stat.ucla.edu/socr/index.php/AP_Statistics_Curriculum_2007_ANOVA_1Way

4. https://www.youtube.com/watch?v=0Vj2V2qRU10

5. https://www.youtube.com/watch?v=ITf4vHhyGpc

6. Lentner, Marvin; Thomas Bishop (1993). Experimental design and analysis (Second ed.). P.O. Box 884, Blacksburg, VA 24063: Valley Book Company

7. https://www.youtube.com/watch?v=7vLp8MDwgcE&t=183s

8. https://www.youtube.com/watch?v=rMnlVIkdukU

# **REFERENCES**

1.https://en.wikipedia.org/wiki/Analysis_of_variance

2. Gelman, Andrew. "Analysis of variance—why it is more important than ever." The annals of statistics 33.1 (2005): 1-5

3. Gelman, Andrew. "Variance, analysis of. The new Palgrave dictionary of economics." (2008).

4. http://pubs.sciepub.com/ajme/1/7/21/

5. https://www.youtube.com/watch?v=rMnlVIkdukU

6. Blocking, A. "filezilla. pengacara. mh-magister-hukum. sh-sarjana-hukum. kepala-daerah. depokmart. com Layanan Informasi 17 Jam."

7. Moore, David S., and George P. McCabe. Introduction to the Practice of Statistics. WH Freeman/Times Books/Henry Holt & Co, 1989.

***
