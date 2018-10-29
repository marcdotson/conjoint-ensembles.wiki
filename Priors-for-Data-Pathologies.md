The following describes various ways of looking at different data pathologies. Each description includes a discussion about a prior on the betas that might represent this behavior. The goal of specifying a prior is described in Kaipio and Somersalo's book *Statistical and Computational Inverse Problems*. They write,

> [T]he prior probability distribution should be concentrated on those values of x that we expect to see and assign a clearly higher probability to them than to those that we do not expect to see.

Some general recommendations for specifying priors can be found on the [Stan Prior wiki](https://github.com/stan-dev/stan/wiki/Prior-Choice-Recommendations).

## Attribute Non-Attendance

1. **Blind Respondent** The respondent totally ignores certain features as if they couldn't see them. This violates IIA since they may make different decisions if they were aware of the other features. A possible way to model this scenario is to randomly exclude certain variables or combinations of variables in the analysis (from the design matrix X); they can't just be zeroed out because they are technically not in the consideration set. So this means fitting lots of models on subsets of the data.

2. **Respondent Apathy** The respondent is aware of the other features but doesn't care about them. In this case, we include all variables since they are all in the consideration set but we expect to see more zeros from the posterior betas than those from the standard MVN prior. These extra zero coefficients could be modeled with a multi Cauchy or multi student t prior but empirically, these do little to identify pathological respondents.

*Notes*

+ Some priors that model this behavior: multi student t, multi cauchy, Horseshoe.
+ In particular, the Horseshoe or the [Finnish Horseshoe](https://betanalpha.github.io/assets/case_studies/bayes_sparse_regression.html) should work well for ANA.


## Screening Behavior

1. **I'd Rather Die**. In this case, the respondent is totally against one or more levels of a certain feature and will avoid it at all costs. In the case that it shows up in all of the alternatives, the respondent considers that feature irrelevant and makes their choice accordingly. Infinity itself is pathological so I haven't found a prior that is able to account for this kind of extreme behavior without breaking the sampler.

2. **I'd Rather Not** In this case, the respondent is averse to certain feature levels (betas take on extreme values) and whenever possible, they avoid choosing alternatives with these levels present. This is somewhat more reasonable but I don't know a good empirical estimate of the coefficient magnitude (~10000?). This could be allowed to vary by making it a parameter with a cauchy distribution, which is known to be more sensitive to the data. However, it will not capture behavior of betas with infinite magnitude.

## Elimination By Aspects (EBA)

WIP

## Respondent Quality and Fatigue

WIP

## Interactions

WIP: Isn't this is typically taken care of in the standard HBMNL model?

## IIA Violations

WIP: Can we do anything about this in the form of a prior?

## Bad Sample

WIP: Bootstrap draws from the sample?