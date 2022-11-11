# Foreword

Here I will be posting weekly progress updates summarizing new ideas, implementations, and results that I have produced to build and improve this quantum super-resolution imaging algorithm. I will try to describe any mathematical details introduced in the implementation of the algorithm that are not fully discussed in the pre-print. This is in part for keeping track of the avenues I have explored and for motivating some of the more subtle design choices in the algorithm. For accessibility, the Notebook entries are organized from most recent to most historic as one scrolls downwards.

-Nico Deshler


***
# Week 11-11-2022
Implementation Ideas 
- Add a parser for whatever the input data type is
- Make data parser disjoint from the estimation task (i.e. A_vec)
- Make the priors a class (i.e. an object that carries data and dedicated functions)
- The only reason you need to upsample the wavelet basis is to better get integrals for A_vec.
  So, keep the dimensionality of the W matrix and the input signal the same, just upsample W before computing A_vec
  How much you upsample should somehow be related to the num_HG_modes paramter. Higher upsampling is necessary for 
  higher order HG modes.
- Make the posterior an object with:
     - an MCMC sampler
     - a prior
     - a likelihood

# Week 10-31-2022

## Main Updates:
- Fit GBM prior hyper-parameters to statistics of the cifar-10 natural image dataset to use as our target image generator in the 'db1' basis.

TODO

- Refactored code to make it agnostic to the multi-parameter estimation task (e.g. 2D wavelet coefficient estimation, 1D wavelet coefficient estimation, imaging, spectroscopy, etc).
- Redefine formalism to have $\tilde{\vec{a}} = [1; \vec{a}]$
- Identified algorithm characterization tests and parameter scans to run on cluster. These include:
  1. number of photons collected per Bayesian iteration
  2. cumulative likelihood v. forced posterior
  3. oracle initialization v. direct imaging estimate initialization
  4. natural image GBM prior over 'db1' wavelets


**Common Items:**
1. Measurement outcome
2. Prior over the estimation parameters
3. Truncated Hilbert Space representation basis (e.g. HG modes) for expressing states as numerical vectors and operators as numerical matrices.

**Task-Specific Items:**
1. The operational form of the basis-functions $\Upsilon_i \rightarrow \hat{A_i}$ that we've chosen to sparsely represent the incoherent optical signal. Note that these inherently incorporate the PSF (or more generally the impulse response) of the system optics.


I briefly want to make note of potential future projects in this field that I may want to complete during my Phd. Our group met with professor Guha's group some time ago to identify [future directions](https://docs.google.com/document/d/10tGahch38ODXqdlFhuLJJmKj60mz6Bg35qKD-1mW-AU/edit). I've also independently identified some others and configured them in an impact-time plot to determine their feasibility.


![Project_list](https://user-images.githubusercontent.com/27661861/199587690-b708aa15-4107-4c4b-9bfa-14e0e84ffb85.png)
![impact-time-plot](https://user-images.githubusercontent.com/27661861/199588225-36aa8314-e1a3-4303-a953-e60c3b42beef.png)

## Statistically-driven GBM Prior
I generated a GBM prior for the daubechies 1 wavelet coefficients for natural images using the [cifar10 image dataset](https://www.cs.toronto.edu/~kriz/cifar.html). This dataset contains 60,000 RGB 32x32 images with uint8 bit precision in each color channel. The images consist of target objects chosen from a set of 10 possible object classes embedded in natural backgrounds. I ran Estimation Maximization on the parameters of a multivariate GBM applied to the wavelet coefficients of the transformed images. This gave rise to the prior parameters contained [here](). Importantly, we determined the global sparsity parameter $q=0.1105$ of the dataset.



## Characterizing Algorithm Performance on 4x4 reconstructions
1. Number of photons per bayesian adaptation needed as a function of decomposition depth
   - 
2. Number of posterior samples needed as a function of decomposition depth
   - 

3. Is reconstruction fidelity object-dependent?
   - which distributions over the parameters are more recoverable?
   - does the dynamic range of the image (or the wavelet coeffs) affect the reconstructions?
  
4. Measurement initialization
   - Direct imaging parameter estimate with gaussian posterior
   - Oracle measurement



# Week 10-25-2022

- Discovered a small bug in the likelihood calculation function. log-likelihood was producing NaNs because I was not properly zeroing the negative probability entries that come from numerical instabilities in eigendecomposition.
- An interesting observation: It seems like there is a threshold number of photons per iteration wherein the parameters don't go to zero or stay stagnant from the initial estimate. It seems like the algorithm reverts to estimating the DC term only if the signal is lost in the noise. Conversely, if the number of photons is too high, then the likelihood seems to approach a delta and the algorithm also doesn't converge.


|Decomposition Depth     |   Depth 1   |   Depth 2   |   Depth 3   |
| ------------- | ------------- | ------------- | ------------- |
| # Posterior Samples/Adaptation  | $10^3$ | $10^5$  | $10^6$  |
| ------------- | ------------- | ------------- | ------------- |
| $10^2$ Photons/Adaptation  | N | N  | Content Cell  |
| $10^3$ Photons/Adaptation  | Y | N  | Content Cell  |
| $10^4$ Photons/Adaptation  | Y | N  | Content Cell  |
| $10^5$ Photons/Adaptation  | Y | Y  | Content Cell  |
| $10^6$ Photons/Adaptation  | - | Y | Content Cell  |
| $10^7$ Photons/Adaptation  | - | - | Content Cell  |

*Legend*:
- 'Y' = sufficient SNR
- 'N' = insufficient SNR
- '-' = excessive SNR (for numerical stability of simulation)

*Quantum Cramer Rao Bounds*
![QCRB plot 4x4](https://user-images.githubusercontent.com/27661861/197858056-8508a1bf-d2e4-4882-acab-bcc6da516aa9.png)




***
# Week 9-25-2022

Theory Updates:

- Wrote up derivation for wavelet operators $\hat{A} _i$ represented in the Hermite-Gauss Basis. The previous implementation was using an erroneous implementation wherein the exponentials had a factor of $\frac{1}{8}$ rather than the correct factor of $\frac{1}{4}$.

$$\hat{A} _i  = \frac{1}{\sqrt{p!q!m!n!}} \sum _{p,q,m,n = 0 }^{\infty} \int _{-\infty} ^{\infty} dX \int _{-\infty} ^{\infty} dY  \bigg[ \Upsilon _{i}(X,Y) e^{- \big( \frac{X}{2\sigma_x} \big) ^{2}}e^{-\big( \frac{Y}{2\sigma_y} \big) ^{2}} \bigg( \frac{X}{2\sigma_x} \bigg) ^{p+m} \bigg( \frac{Y}{2\sigma_y} \bigg) ^{q+n} \bigg] \ket{\phi _{pq}}\bra{\phi _{mn}}$$ 

- Wrote up derivation of the QFI matrix for the wavelet coefficients whose elements are given by the equation below wherein $\ket{e_i}$ are the eigenstates of the density operator $\hat{\rho}$ and $\rho_i$ are their associated eigenvalues such that $\hat{\rho}\ket{e_i} = \rho_i \ket{e_i}$. 

$$Q _{\mu \nu} = \frac{1}{4} Re \bigg(\sum _{\rho_i + \rho_j \neq 0} \rho_i \frac{\bra{e_i} \hat{A} _{\mu} \ket{e_j} \bra{e_i} \hat{A} _{\nu} \ket{e_j}}{(\rho_i + \rho_j)^2} \bigg)$$

- Wrote up a digression clarifying the distinction between an object-plane formulation of the density operator and an image-plane formulation. It essentially comes down to two different Hilbert Spaces. In the context of SPADE, it makes sense to formulate the density operator within the image plane Hilbert space.

Algorithm Updates:

- Bug discovered: An inverse wavelet transform was being applied to $g(X,Y)$ rather than a forward wavelet transform when computing the $\hat{A}_i$ operators (the wavelet operators)

- Bug discovered: The granularity with which we discretize the image plane has a major effect on whether or not the density operator is trace-1. This is related to the numerical integration step performed in the evaluation of the wavelet operator equation represented in the HG basis. I've since rewritten part of the code so that the number of wavelet coefficients we wish to estimate is independent of the dimensionality image plane discretization.

- Implementation Update: the function for calculating the posterior was rewritten to vectorize operations as much as possible without breaking the program due to Matlab's memory limits. The array sizes get very large at certain points, so I've implemented batch computation that limits how many posterior samples we process in a vectorized fashion at a time. This has drastically sped up the rate at which posterior samples are processed. On my local machine I can compute the posteriors for 100,000 samples of $\tilde{\vec{a}}$ in <1 minute. Previously this took about 5-10 minutes.

### UPDATE: 9-29-2022

MATLAB Version R2017A does not support `pagemtimes` function, so the optimized version of `PersonickWaveletEstimation_polytope.m` which I had written to work on my local machine (running MATLAB Version R2021a) do not run on the cluster. These optimizations improved the run time so much that it would be a shame to return to for-loops. Instead, I found the [`mtimesx`](https://github.com/nonkreon/mtimesx) package. The underlying execution of these array computations are in C which make the very fast. It took me some time to install this on the cluster due to access privileges. Now the repository contains mtimesx package and the algorithm makes use of it. _An in-depth discussion on setting up this supporting package should be written for the setup section of this algorithm's README.


## Week 9-18-2022


After running reconstructions with the log-posterior shift applied, I found that the cumulative likelihood approach was not as effective as casting the posterior into the same form as the prior (at least for GBM).


After finding the bug in the covariance matrix calculation, the problem that I think lies at the root of remaining scalability issues is the granularity with which I am discritizing the image plane. If the discretization granularity is low then the HG modes are represented with poor fidelity. This affects probabilities for photon counts in different modes - I've observed that the residual mode (i.e. the mode consisting of all modes not in the truncated subspace of HG modes) receives a large number of photon counts even when the truncation dimension very large. I don't think this should be happening.

Kwan's implementation for imaging constellations does not have to contend with the issue of image plane discretization because he finds a closed form for the projection of the HG modes onto the field at the image plane for a scene consisting of point sources. In my case though, I have been numerically computing the projection of the HG modes and the field at the image plane because I wanted to leave the algorithm adaptable to any wavelet bases. Like Kwan's work, my formulation can be cast into closed form description, however it first requires specifying a wavelet basis. While I have been using the 'Haar' wavelets in these simulations, I opted for a numerical integration method in case we wanted to explore other wavelet bases. Therefore, I think there is reason to try the following:

1. increase the sampling density of the image plane
2. fix the wavelet basis to 'haar' and calculate the necessary integrals in closed form.


### Initializing covaraince matrix $\Sigma_1$
For sparsity parameter $q \approx 0.25$, I found that the spread of non-sparse elements in the GBM prior spans $\Delta = 10^{-(d-1)}$ where $d$ is the wavelet decomposition level. Therefore I've decided to initialize the covariance matrix of the GBM prior to $\Sigma_1 = \Delta^2 I$.

### To Do:
- Average the reconstructions for multiple stochastic realizations of the photon measurements for the same target image (eliminate possibility of variability to stochastic nature of photon counts as opposed to object-dependent reconstruction fidelity)
- Explore new error metrics: break error up into non-zero coeff component (sparse coeff error) error and zero coeff component error (residual error). Use Minkowski error.
- Initialize the estimate of $\vec{a}$ by linearly transforming the direct imaging estimate.
 



## Week 9-11-2022
I have begun implementing the log rescaling approach detailed last week in the importance sampling routine. The number of valid samples is greatly improved from previous iterations even when applying cumulative likelihood (which should become harder to sammple as the number iterations increases). I have made one adaptation to shift parameter $s$. Instead of choosing $s = log(realmax) - max(log(\vec{p}))$, I instead choose $s$ to be the shift which puts the maximum number of log posteriors in the window $[log(realmin), log(realmax)]$. Mathematically, let us define a constant $c$ as a parameter for the set 

$\mathcal{P}_{c} = \bigg[ log(\vec{p}) + c \quad | \quad log(\vec{p}) + c \in  [log(realmin), log(realmax)] \bigg] $

Then, we choose $s$ by finding the $c$ which maximizes the cardinality of $P_{c}$ 

$s = argmax_{c} \mid \mathcal{P}_{c} \mid$


Another implementation detail I am considering refining is the granularity of the object plane discretization. Currently, the object plane is discretized to the dimensionality of the target image. For example, if the input image is 2x2 there are only 4 samples total of the optical field in the object plane. However, this means that when we project into an HG modal basis, we are only sampling the field and modal functions at 4 points. Perhaps instead it would be more valuable to upsample the image (and hence the object plane) to a level that more finely samples the modal functions.

After discussing the principles of open science to the group we have decided to move forward with some actionable items:
- Setting up I2SL github account
- Setting up I2SL slack channel
- Writing up lab notation guide
- Writing up onboarding procedure for new members (documentation protocols, using git, collaboration on version control etc.)


Prof Ashok asked whether Github and Overleaf documents could be linked. It turns out they can and the details of this cross-platform functionality are [given here](https://www.overleaf.com/learn/how-to/Using_Git_and_GitHub#Overleaf_GitHub_Synchronization). THis requires the paid premium version of Overleaf though.

**UPDATE 9-16-2022:**

I realized that shifting the log posteriors by the amount which maximizes the number of samples whose log posteriors fall into the interval $[log(realmin),log(realmax)]$ was a bad idea because this scheme may eliminate samples with the highest log posterior. These are the most valuable samples as they indicate where the bulk of the pdf is. Instead I realized that there is a new bound we must enforce with the log shift given the details of importance sampling.

$$\log(g(x_i)/f(x_i)) < \log(realmax) \qquad \forall x_i$$

which is equivalent to 

$$\log(g(x_i)) - \log(f(x_i)) < \log(realmax)$$

$$\implies \log(g(x_i)) < \log(realmax) + \log(f(x_i)) \qquad \forall x_i$$

so

$$s_i \leq [ \log(realmax) + \log(f(x_i)) ] - log(g(x_i)) \qquad \forall x_i$$

but since we need to apply just one shift to all the entries, we pick the global lower bound shift $s = min(s_i)$ so that the inequality is held for all $x_i$. Thus,

$$log(g(x_i)) \leftarrow log(g(x_i)) + s$$ 

I also found that there was a bug in how I was calculating the covariance matrix in importance sampling. 

## Week 9-4-2022
I Spoke to Kwan Kit Lee this week about posterior moment estimation. For simplicity, the algorithm currently employs [importance sampling](https://towardsdatascience.com/importance-sampling-introduction-e76b2c32e744) to estimate the mean and covariance of the posterior distribution after photons are collected. These two features are necessary for computing the optimal joint-parameter measurement operator $\hat{B}_{\gamma}$ in the subsequent adaptive measurement.

I am currently running into the issue that the multinomial likelihood probability is too small for Matlab to numerically treat as a non-zero value. In other words, the probabilities for many of the samples begin to go below the dynamic range of a double-precision float. Because of this, I thought that perhaps it would be more valuable to work directly with the log-posterior. This transformation increases the dynamic range that we can handle for the posterior at the expense of reducing the precision of the probabilities.

The multinomial distribution is related to the terms in a polynomial expansion of the form 

$$(p_1 + p_2 + \ldots + p_m)^n$$

where 

$$\sum_{i=1}^{m} p_i = 1$$

To ground this in a physical example, suppose I have $n$ balls that I wish to throw into $m$ buckets. Suppose the buckets have different diameters so that the probability that I throw a single ball into the $i^{th}$ bucket is $p_i$. At the end of my $n$ throws, I have $n_1$ balls in bucket 1, $n_2$ balls in bucket 2, and so forth so that $n_1 + \cdots + n_m = n$. The probability of the configuration I've ended up with is given by the term in the polynomial expansion with $p_{1}^{n_1} \cdots p_{m}^{n_m}$. Therefore, the PMF of the multinomial distribution is given by


$$\text{Multinom}(\lbrace n_{i} \rbrace ; \lbrace p_{i} \rbrace ) = \frac{(\sum_{i=1} n_i)!}{n_1 ! \cdots n_m !} p^{n_1} \cdots p^{n_m}$$


After speaking with Kwan, he explained a method of artificially shifting the range of the posteriors into the dynamic range of the double-precision float by adding a constant to the log-posterior. In this shifted version, we can compute the mean and covariance of the posterior from samples more effectively.


$$ ln(p(\mathbf{\theta}|\mathbf{l})) = ln(p(\mathbf{l}|\mathbf{\theta})) + ln(p_0(\mathbf{\theta})) + \text{const.}$$

Smallest and largest numbers that matlab can represent are `realmin` and `realmax` which we will denote as $u_1$ and $u_2$ respectively. 
Let the vector of posterior probabilities computed for a collection of sample vector parameters $\mathbf{\theta_i}$ be  $\mathbf{p} = [p(\mathbf{\theta_1}|\mathbf{l}),p(\mathbf{\theta_2}|\mathbf{l}),\ldots,p(\mathbf{\theta_N}|\mathbf{l})]^{T}$.

 We can rescale the log-posteriors $ln(\mathbf{p})$ to fall more within the range $[ln(u_1), ln(u_2)]$ by including an additive constant $s$

$$ln(\mathbf{p}) \leftarrow  ln(\mathbf{p}) + s$$

where, 

$$c \approx u_2 - max(ln(\mathbf{p}))$$

This amounts to multiplying the posteriors by $e^s$ so that $\mathbf{p} \rightarrow e^s \mathbf{p}$.



We can use this to our advantage by when using importance sampling in the following way. Let us briefly review how importance sampling works. Suppose we have a target distribution $h[x] \propto g[x]$ that we wish to compute the expectation of. We 'do not' have access to $h[x]$ (i.e. we cannot draw samples from $h[x]$ but we 'can' compute $g[x]$ ). Let us suppose we instead have access to a reference distribution $f[x]$.

Note the following sequence of relations for the expectation of a random variable $X$ with pmf $h[x]$ :

$$\mathbb{E} _h [X] = \sum _\chi h[x] x = \sum _\chi  f[x] \frac{h[x]}{f[x]} x = \mathbb{E} _f \bigg[ \frac{h[X]}{f[X]} X \bigg]$$

To numerically approximate this expectation suppose we draw $N$ iid samples $x_i$ from the reference distribution $f[x]$. Then by the central limit theorem we have the following fact

$$\mathbb{E} _h [X] = \mathbb{E} _f \bigg[ \frac{h[X]}{f[X]} X \bigg]  = \lim _{ N \rightarrow \infty } \frac{1}{N} \sum_i \frac{h[x_i]}{f[x_i]} x_i$$

Again, we cannot compute $h[x]$ but we can compute $g[x] = \alpha \cdot h[x]$ for some unknown constant $\alpha$. Thus,

$$\mathbb{E}_g [X] = \alpha \mathbb{E}_h [X] = \lim _{ N \rightarrow \infty } \frac{\alpha}{N} \sum_i \frac{g[x_i]}{f[x_i]} x_i$$

To approximate $\alpha$, we perform the computation,

$$\alpha = \lim _{ N \rightarrow \infty } \frac{1}{N} \sum_i \frac{g[x_i]}{f[x_i]}$$

In the context of the posterior sampling problem coupled with Kwan's rescaling technique, $g[x]$ takes the role of $e^{s} \cdot p(\mathbf{l}|\mathbf{\theta})p _0 (\mathbf{\theta})$ which is proportional to the posterior $p(\mathbf{\theta}|\mathbf{l})$ by a factor of $\alpha = \frac{e ^{-s}}{p(\mathbf{l})}$.


## Week 8-28-2022

[Hamiltonian Monte-Carlo (HMC)](https://en.wikipedia.org/wiki/Hamiltonian_Monte_Carlo) is a method that uses the log-posterior and its gradient to efficiently sample a posterior distribution. This is a Markov Chain Monte-Carlo approach that uses Hamiltonian physics to evolve the current state of the chain into a proposal for the next state of the chain. The Hamiltonian that governs the dynamics this evolution is given by a Boltzmann-like partition function defined in terms of the target distribution. The idea is that, by evolving the state with this thermal Hamiltonian, the samples will come to thermal equilibrium (i.e. samples drawn from the chain follow the target distribution). The mathematics of this approach are as follows:

Suppose we have a target distribution $f(\mathbf{x})$ (does not have to be normalized) that we wish to sample from, and a chain of random vectors $\mathbf{X}_0,\mathbf{X}_1,\mathbf{X}_2,\ldots$ is required.

The canonical position and momentum are related to each other by Hamilton's equations 

$$ \frac{dx_i}{dt} = \frac{\partial H}{\partial p_i}$$ 

$$\frac{dp_i}{dt} = - \frac{\partial H}{\partial x_i} $$

where $H$ is the Hamiltonian. Let $M$ be a mass matrix which is symmetric positive definite. Then the Hamiltonian is given by

$$H(\mathbf{x},\mathbf{p}) = U(\mathbf{x}) + \frac{1}{2}\mathbf{p}^{T} M^{-1} \mathbf{p}$$

where $U(\mathbf{x})$ is the potential energy. We relate the potential energy to the target distribution by $U(\mathbf{x}) = - ln(f(\mathbf{x}))$. Why does it make sense to define it in this way? Recall that in thermodynamics, the Boltzmann factor for an energy-eigenstate $E_n$ is given by $\exp(-\frac{E_n}{\tau})$ where $\tau = k_{B}T$ in most textbooks. So if we define the log of $ln(f(\mathbf{x}))$ to be the energy, we are implicitly stating that $f(\mathbf{x})$ is a partition function.

The HMC algorithm requires that we numerically integrate the equations of motion for the state vector by $L$ steps (or equivalently some time $T = L \Delta t$) to generate the next proposal chain state. We do this via the leap-frog method (basically a form of forward-Euler for coupled differential equations that includes an intermediate step). The position and momentum vectors after a time $\Delta t$ are updated as follows

$$ 
\begin{align}
\mathbf{p}_n (t + \frac{\Delta t}{2}) &= \mathbf{p}_n (t)  - \frac{ \Delta t}{2} \nabla{U( \mathbf{x} )} \mid _{\mathbf{x} = \mathbf{x}_n (t)}\\
\mathbf{x}_n (t + \Delta t) &= \mathbf{x}_n (t) - \Delta t M^{-1} \mathbf{p}_n (t+\frac{\Delta t}{2})\\
\mathbf{p}_n (t + \Delta t) &=  \mathbf{p}_n (t + \frac{\Delta t}{2}) - \frac{ \Delta t}{2} \nabla{U( \mathbf{x} )} \mid _{\mathbf{x}_n = \mathbf{x}_n (t+\Delta t)}
\end{align}
$$

These updates are applied $L$ times to $\mathbf{x}_n(0)$ and $\mathbf{p}_n(0)$ get $\mathbf{x}_n(L \Delta t)$ and $\mathbf{p}_n(L \Delta t)$. The figurative particles (MCMC chain) evolves towards thermal equilibrium in this way. However, we include a Metropolis-Hastings step to determine whether the evolved sample gets accepted or not as the transition state for the $\mathbf{x}_n(L \Delta t)$ chain.

$$ 
\mathbf{X}_{n+1} \mid [\mathbf{X}_n = \mathbf{x}_n(0)] = 
\begin{cases}
\mathbf{x}_n(L \Delta t) \text{  with probability  } \alpha(\mathbf{x}_n(0),\mathbf{x}_n(L \Delta t))\\
\mathbf{x}_n(0)  \text{  otherwise  }
\end{cases}
$$

where the acceptance probability is related to the fractional probability (fractional Boltzmann factors) of the start and end states

$$ \alpha(\mathbf{x}_n(0),\mathbf{x}_n(L \Delta t)) = \min \bigg( 1 , 
\frac{ 
\exp \big[ -H( \mathbf{x}_n (L \Delta t), \mathbf{p}_n (L \Delta t)) \big] }{
\exp \big[ -H( \mathbf{x}_n (0),          \mathbf{p}_n (0))          \big] 
}  \bigg)$$
