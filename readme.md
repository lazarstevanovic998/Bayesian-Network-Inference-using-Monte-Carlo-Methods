🎲 Bayesian Network Inference using Monte Carlo Methods

 [Language: MATLAB R2020a] [Topic: Bayesian Networks]

This repository contains a small but complete experiment in probabilistic inference on a Bayesian network using three classic Monte Carlo sampling methods:

🧱 Rejection Sampling

⚖️ Likelihood Weighting

🔁 Gibbs Sampling

The goal is to estimate the conditional probability

P(E− | F+) ≈ 0.6428

in a directed acyclic Bayesian network, and compare how efficiently and accurately each method recovers this value.



🧠 Problem overview

We work with a small Bayesian network with binary variables. After removing nodes that are irrelevant for the query and evidence, the inference problem reduces to a subnet containing the variables A, B, D, E, F.

The task is to compute:

P(E− | F+) – the probability that event E is negative given that F is positive.

Using the variable elimination method and analytical manipulation of the conditional probability tables, the theoretical value is:

✅ P(E− | F+) = 0.6428

The Monte Carlo methods are then used to estimate this probability from samples and to study their convergence and variance.

⚙️ Tech stack

[MATLAB R2020a] [Bayesian Networks] [Monte Carlo Simulation] [Probability & Statistics]

Language / Environment: MATLAB R2020a

Core topics: Bayesian networks, conditional probabilities, Monte Carlo methods

Visualization: MATLAB plotting (histograms, reference lines for true value, mean, ±1σ)

🚀 How to run

Open MATLAB (R2020a or later).



**Open code.m**

File: code.m 

Contains all three methods split into MATLAB sections.

**Run everything at once**

Click Run (▶) to execute the whole script.

The script will:

Run Nr = 100 independent simulations for each method.

In each simulation, generate N = 10 000 samples from the Bayesian network.

Compute an estimate of P(E− | F+) for each run.

Plot the histogram of estimated probabilities for each method with:

🟢 Green line – true value 0.6428

🔴 Red line – empirical mean of the estimates

🔷 Cyan lines – ± one standard deviation around the mean

The resulting figure is saved as histogram.PNG and also displayed on screen.


**Run a single algorithm**

Place the cursor in the desired section (Rejection Sampling, Likelihood Weighting, Gibbs Sampling).

Click Run Section.


📚 Methods implemented
1️⃣ Rejection Sampling (Sampling with rejection) – 🧱

Idea:
Generate full samples from the joint distribution and reject any sample where the evidence is not satisfied (here, where F ≠ F+).

Implementation notes:

Sample variables in topological order: A → D → F → B → E.

Keep only samples where F = F+ (others are thrown away).

Estimate P(E− | F+) as the fraction of retained samples with E = E−.

Pros:

Very simple to implement.

Conceptually close to direct sampling.

Cons:

Can be inefficient when evidence is rare: in this problem, only around 3 750 out of 10 000 samples on average satisfy F+.

High variance if many samples are discarded.

2️⃣ Likelihood Weighting – ⚖️

Idea:
Instead of rejecting samples, we fix the evidence variables and assign each sample a weight equal to the likelihood of the evidence given the sampled parents.

In this network, F is the only evidence variable and has just one parent D, so the weights reduce to:

w(d+) = P(F+ | D = d+) = 0.7

w(d−) = P(F+ | D = d−) = 0.2

Implementation notes:

Sample A, D, B, E as usual, but treat F = F+ as fixed.

For each sample, assign a weight w_d1 or w_d0 depending on the sampled value of D.

Estimate P(E− | F+) as the weighted fraction of samples with E−.

Pros:

No sample is discarded, so data efficiency is higher than rejection sampling.

In this project, likelihood weighting gives the most accurate estimate, with the empirical mean almost exactly matching the theoretical value and small variance.

Cons:

For deeper networks or many evidence nodes, weights can become extremely small (weight degeneracy).

3️⃣ Gibbs Sampling – 🔁

Idea:
Use Markov Chain Monte Carlo (MCMC): iteratively resample each non-evidence node from its conditional distribution given its Markov blanket (parents, children and co-parents), while keeping the evidence fixed.

Implementation notes:

Evidence variable F is fixed to F+.

At each iteration we update A, B, E, and D in sequence using their conditional distributions:

P(A | B, D, E) – depends on its children B, D, E and prior P(A).

P(B | A, E) – depends on parent A and child E.

P(E | A, B) – depends on parents A and B.

P(D | A, F = F+) – depends on parent A and child F.

After a burn-in period, the chain approximates the posterior distribution, and we estimate P(E− | F+) from the sampled values of E.

Pros:

Works well even when evidence is unlikely, because no sample is ever rejected.

Can scale to larger networks compared to pure rejection sampling.

Cons:

Samples are correlated (Markov chain), so more iterations are needed to reduce variance.

Requires correct implementation of all conditional distributions.

📊 Results at a Glance

Across 100 runs with 10 000 samples per run for each method, all three algorithms converged close to the theoretical value 0.6428, but with different variance profiles.

Method	Samples per run	Evidence handling	Accuracy vs 0.6428	Variance / comments
Rejection Sampling
	10 000 total, but only ~3 750 kept	Rejects any sample with F ≠ F+	Mean near 0.64	✅ Correct on average, ⚠️ noticeably higher spread due to many discarded samples

Likelihood Weighting
	10 000 weighted samples	F fixed to F+, samples weighted by P(F+ | D)	Mean almost exactly 0.6428	💚 Best performance – smallest variance; histogram tightly centered around the true value

Gibbs Sampling
	10 000 MCMC iterations	F fixed to F+, resample A,B,E,D from conditionals	Mean close to 0.64	🔁 Good accuracy, variance between rejection sampling and likelihood weighting

The histogram.PNG image shows these results in one figure: three stacked histograms, one for each method, all centered near the true probability, with likelihood weighting clearly the most concentrated.

🎯 What this project demonstrates

Building and simplifying a Bayesian network for a concrete inference query.

Implementing three different Monte Carlo methods in MATLAB from scratch.

Comparing algorithms in terms of:

Bias vs the exact theoretical value,

Variance across repeated simulations,

Sample efficiency (wasted vs weighted vs correlated samples).

Producing clear visualizations (histograms with reference lines) and a structured written report summarizing the insights.

