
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
