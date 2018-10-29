The following describes various ways of looking at different data pathologies. Each description includes a discussion about a prior on the betas that might represent this behavior. The goal of specifying a prior is described in Kaipio and Somersalo's book *Statistical and Computational Inverse Problems*. They write,

> The general goal in designing priors is to write down a density $\pi_{pr}(x)$ with the following property. If $E$ is a collection of *expectable* vectors $x$ representing possible realizations of the unknown $X$ and $U$ is a collection of *unexpectable* ones, we should have $\pi_{pr}(x) >> \pi_{pr}(x')$ when $x \in E, x' \in U$.

## Attribute Non-Attendance

1. Blind Respondent. The respondent totally ignores certain features as if they couldn't see them. This violates IIA since they may make different decisions if they were aware of the other features. A possible way to model this scenario is to randomly exclude certain variables or combinations of variables in the analysis (from the design matrix X); they can't just be zeroed out because they are technically not in the consideration set. For $L$ levels, this requires $(L-1)!$ models to be fit.

2. Respondent Apathy. The respondent is aware of the other features but doesn't care about them. In this case, we include all variables since they are all in the consideration set but we expect to see more zeros from the posterior betas than those from the standard MVN prior. These extra zero coefficients could be modeled with a multi Cauchy or multi student t prior but empirically, these do little to identify pathological respondents.


## Screening Behavior

1. Respondent's who would rather die. In this case, the respondent is totally against one or more levels of a certain feature and will avoid it at all costs. In the case that it shows up in all of the alternatives, the respondent considers that feature irrelevant and makes their choice accordingly. Infinity itself is pathological so I haven't found a prior that is able to account for this kind of extreme behavior without breaking the sampler.

2. Feature Avoidance. In this case, the respondent is averse to certain feature levels (betas take on extreme values) and whenever possible, they avoid choosing alternatives with these levels present. This is somewhat more reasonable but I don't know a good empirical estimate of the coefficient magnitude (~10000?). This could be allowed to vary by making it a parameter with a cauchy distribution, which is known to be more sensitive to the data. However, it will not capture behavior of betas with infinite magnitude.

## EBA

WIP

## Respondent Quality and Fatigue

WIP

## Interactions

WIP: Isn't this is typically taken care of in the standard HBMNL model?

## IIA Violations

WIP: Can we do anything about this in the form of a prior?

## Bad Sample

WIP: Bootstrap draws from the sample?