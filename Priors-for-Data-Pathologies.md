The following describes various ways of looking at different data pathologies. Each description includes a discussion about a prior on the betas that might represent this behavior. The goal of specifying a prior is described in Kaipio and Somersalo's book *Statistical and Computational Inverse Problems*. They write,

> [T]he prior probability distribution should be concentrated on those values of x that we expect to see and assign a clearly higher probability to them than to those that we do not expect to see.

Some general recommendations for specifying priors can be found on the [Stan Prior wiki](https://github.com/stan-dev/stan/wiki/Prior-Choice-Recommendations).

## Attribute Non-Attendance

1. **Blind Respondent** The respondent totally ignores certain features as if they couldn't see them. This violates IIA since they may make different decisions if they were aware of the other features. A possible way to model this scenario is to randomly exclude certain variables or combinations of variables in the analysis (from the design matrix X); they can't just be zeroed out because they are technically not in the consideration set. So this means fitting lots of models on subsets of the data.

2. **Respondent Apathy** The respondent is aware of the other features but doesn't care about them. In this case, we include all variables since they are all in the consideration set but we expect to see more zeros from the posterior betas than those from the standard MVN prior. These extra zero coefficients could be modeled with a multi Cauchy or multi student t prior but empirically, these do little to identify pathological respondents.

*Notes*

+ Some priors that model this behavior: multi student t, multi cauchy, Horseshoe.
+ In particular, the Horseshoe or the [Finnish Horseshoe](https://betanalpha.github.io/assets/case_studies/bayes_sparse_regression.html) works well for ANA.


## Screening Behavior

1. **I'd Rather Die**. In this case, the respondent is totally against one or more levels of a certain feature and will avoid it at all costs. In the case that it shows up in all of the alternatives, the respondent considers that feature irrelevant and makes their choice accordingly. Infinity itself is pathological so I haven't found a prior that is able to account for this kind of extreme behavior without breaking the sampler.

2. **I'd Rather Not** In this case, the respondent is averse to certain feature levels (betas take on large negative values) and whenever possible, the respondent avoids choosing alternatives with these levels present. This will not capture behavior of betas with infinite magnitude and it may be confounded with other variables that are .

3. **Thresholding** The respondent can tolerate some levels of an attribute but once the level crosses a threshold, the respondent chooses the option with this undesirable level with zero probability. This kind of behavior is similar to the I'd Rather Not scenario but instead of focusing on how much (dis)utility a respondent gets from the presence of a feature, they directly assign a probability of 0 to choosing options with that feature present beyond a certain threshold. This sort of thresholding behavior may manifest as a discontinuity in the distribution of the coefficients.

*Notes*

+ Priors that model this behavior: mixture of gaussians, Leaky ReLU\*

## Elimination By Aspects (EBA)

WIP

\* Leaky ReLU stands for [Leaky Rectified Linear Unit](https://en.wikipedia.org/wiki/Rectifier_(neural_networks)#Leaky_ReLUs). Each coefficient is passed through a thresholding function. In the case of screening behavior, we've found that the function f(x) = -x^2 if x <= -1; else x provides a good fit.