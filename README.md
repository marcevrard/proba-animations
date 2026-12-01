# Probability: interactive animations

Interactive animations for an undergraduate probability course.
Each animation is a standalone web page built with [Plotly](https://plotly.com/javascript/).

**Open them at <https://marcevrard.github.io/proba-animations/>.**

The site follows the course, Modules 1 to 5.

## Animations

### Module 1: Counting

- **[The birthday problem](https://marcevrard.github.io/proba-animations/module1/birthday/birthday.html)**

  This page shows how likely it is that at least two of $n$ people share a birthday, $P(A) = 1 - \frac{365 \cdot 364 \cdots (365 - n + 1)}{365^n}$, with 365 equally likely days.
  A class fills a calendar person by person, and shared days turn orange.
  Beside it, $P(A)$ is plotted against $n$, with the share of 10,000 simulated classes: an even chance from 23 people.
  The $\binom{n}{2}$ pairs explain why it grows so fast, unlike the chance that someone shares *my* birthday, $1 - (364/365)^{n-1}$.

- **[Secret Santa: the matching problem](https://marcevrard.github.io/proba-animations/module1/secret-santa/secret-santa.html)**

  This page shows how likely it is that nobody in a Secret Santa draws their own name: a derangement.
  Friends draw names from a hat, arrows show who gives to whom, and someone who draws their own name means a new draw.
  By inclusion–exclusion, a draw is valid with probability $1 - 1 + \frac{1}{2!} - \cdots \pm \frac{1}{n!}$, close to $e^{-1} \approx 36.8\%$ from 6 friends on, whatever the size of the group.
  One view plots the probabilities against $n$ with simulated draws, the other shows the formula converge term by term.
  Montmort's card game (1708) is the same problem.

### Module 2: Conditional probability

- **[Screening for a rare disease](https://marcevrard.github.io/proba-animations/module2/screening/screening.html)**

  This page shows why a positive test for a rare disease often means that the person is healthy.
  Sliders set the prior (how rare the disease is), the sensitivity and the specificity of the test, and a list sets the population size.
  A tree of natural frequencies and the confusion matrix show who tests positive: with a 1% prior and a 95% test, only 95 of the 590 positives are sick, so $P(D \mid T) \approx 16\%$, while $P(T \mid D) = 95\%$.
  A curve shows how $P(D \mid T)$ falls as the disease gets rarer.
  The counts can be expected values or random counts, and retesting the positives updates the prior with Bayes' theorem.

- **[The gambler's ruin](https://marcevrard.github.io/proba-animations/module2/gamblers-ruin/gamblers-ruin.html)**

  This page plays a gambler against the bank, 1 € at a time, until one of them is broke.
  The bets are on red at the roulette ($p = 18/37$) or on a coin whose $p$ is set by a slider, and sliders set the money of each side.
  A walk shows each game, and a curve gives the probability that the gambler breaks the bank, against their money or against $p$.
  A slight disadvantage adds up: at $p = 0.49$, with 100 € on each side, the gambler is ruined 98.2% of the time.

- **[Simpson's paradox](https://marcevrard.github.io/proba-animations/module2/simpson/simpson.html)**

  This page shows how a trend in every group can reverse when the groups are pooled.
  Two stories share one model: red and blue states, and two doctors with easy and hard operations.
  Sliders set the rates of each group and how the cases are spread between the two classes.
  Dots group the cases by group or by class, and the rates, or a Baker–Kramer plot of the weights, show when the pooled comparison reverses.
  The law of total probability explains it: the pooled rate weighs each class by its share.

### Module 3: Discrete random variables

- **[Capture–recapture: how many bugs are left?](https://marcevrard.github.io/proba-animations/module3/bugs/bugs.html)**

  This page estimates the number of bugs in a program from two testers' finds.
  Alice finds $m$ bugs, Bob finds $n$, and $K$ of them are in common: $\hat N = mn/K$ estimates the total, and the bugs still hidden.
  Since Bob cannot find the same bug twice, $K$ follows a hypergeometric law, $\mathrm{HGeom}(N, m, n)$; the binomial $\mathrm{Bin}(n, m/N)$ would let him.
  Sliders set $N$ (from 20 to 10,000), Alice's share and Bob's finds: as $N$ grows, the hypergeometric merges into the binomial.
  With easy and hard bugs, both testers find the easy ones, and the estimate falls short.

### Module 4: Continuous random variables

- **[PDF and CDF](https://marcevrard.github.io/proba-animations/module4/pdf-cdf/pdf-cdf.html)**

  This page shows that $F_X(x) = P(X \le x)$ is the area under the PDF up to $x$ and the height of the CDF at $x$.
  You can drag $x$ along the axis of the PDF or of the CDF, or drag a probability along the axis of the CDF.
  A toggle switches to an interval, $P(x_1 < X \le x_2) = F_X(x_2) - F_X(x_1)$.
  $X$ follows a normal, logistic, exponential, or uniform distribution, and sliders set its parameters.
  The page shows its PDF, CDF, and quantile function.
  A zoom on $x$ helps with narrow densities.
  Add `#norm`, `#logis`, `#expon`, or `#unif` to the URL to choose the starting distribution.

- **[Universality of the uniform](https://marcevrard.github.io/proba-animations/module4/uniform-universality/universality.html)**

  This animation shows both directions of the theorem, $X = F^{-1}(U)$ and $F(X) \sim \mathrm{Unif}(0, 1)$.
  Quantiles of $U$ are projected through the quantile function of $X$ and gather where its density is high.
  In the other direction, the same points are projected through the CDF and spread evenly over $(0, 1)$.
  You can choose the distribution of $X$: $\mathcal{N}(0, 1)$, $\mathrm{Logistic}(0, 1)$, $\mathrm{Exp}(1)$, or $\mathrm{Unif}(-2, 2)$.
  You can also choose the number of quantiles, the mode (all at once or random order), and the unit.
  The curve is dashed outside the support of $X$, where the CDF is flat at 0 or 1.
  Add `#quantile` or `#cdf` to the URL to choose the starting direction.

- **[Memoryless property](https://marcevrard.github.io/proba-animations/module4/memoryless/memoryless.html)**

  This page shows the memoryless property of $X \sim \mathrm{Exp}(\lambda)$, $P(X \ge s + t \mid X \ge s) = P(X \ge t)$.
  After waiting $s$, the density of the remaining time is the density of $X$ again, whatever $s$.
  Press play to let $s$ grow, or drag $s$ and $t$ along the axes.
  A toggle replaces the densities with the survival functions, $S_X(x) = P(X \ge x)$, so that probabilities become heights.
  For comparison, switch to the Weibull distribution, in the form $P(X \ge x) = e^{-\lambda x^\gamma}$.
  It has less time left for $\gamma > 1$ (wear) and more for $\gamma < 1$ (survival of the fittest).
  Another toggle shows the hazard rate, which is flat for the exponential distribution because it does not age.
  A note links $\mathrm{Exp}(\lambda)$ to the Poisson process: it is the wait for the first event, since $X > t \iff N_t = 0$ with $N_t \sim \mathrm{Pois}(\lambda t)$.
  Add `#exp` or `#weibull` to the URL to choose the starting distribution.

- **[Memoryless property: raindrops](https://marcevrard.github.io/proba-animations/module4/raindrops/raindrops.html)**

  This page shows the same property with a simulated shower.
  Each tile of a pavement gets drops at rate $\lambda$, so its wait for the first drop follows $\mathrm{Exp}(\lambda)$.
  The time already waited, $s$, changes how many tiles are still dry, but not the law of their remaining wait.
  A table compares the tiles still dry at $s$ with all tiles: the same share gets its drop within one second, and the mean wait is $1/\lambda$ for both.
  Three views show it: the histograms of the waits, the share still dry $t$ later, and the mean wait against $s$.
  The drops on a tile form a Poisson process, as a note says.
  A fourth view counts the drops per tile after $s$ seconds of rain (or the time of the play), against $\mathrm{Pois}(\lambda t)$.
  Its bar at 0 drops is the share of tiles still dry.
  The number of tiles ranges from 4 to 100,000 (the default).
  With few tiles, the statistics are noisy.
  As the number grows, the mean wait against $s$ flattens to $1/\lambda$.
  The pavement shows every tile up to $40 \times 40$, and a $40 \times 40$ part beyond.

### Module 5: Expectation and limit theorems

- **[The law of large numbers](https://marcevrard.github.io/proba-animations/module5/lln/lln.html)**

  This page shows the running mean $\bar X_n$ of $n$ draws settle on the expectation $\mu$.
  The draws are coin flips, die rolls, or exponential waits, and sliders set $p$ or $\lambda$.
  A few series wander inside the band $\mu \pm 2\sigma/\sqrt{n}$, which shrinks as $n$ grows.
  Over 2,000 series, one view shows the histogram of $\bar X_n$ narrow around $\mu$.
  The other plots the share of series farther than $\varepsilon$ from $\mu$ against $n$, under Chebyshev's bound $\sigma^2/(n\varepsilon^2)$: the weak law of large numbers.

- **[The central limit theorem](https://marcevrard.github.io/proba-animations/module5/clt/clt.html)**

  This page shows that the mean of $n$ draws becomes normal, whatever the law of the draws.
  It starts from a skewed binomial, a Poisson, an exponential, or a uniform law.
  The histogram of 20,000 means $\bar X_n$ turns into the bell of $\mathcal{N}(\mu, \sigma^2/n)$ as $n$ grows.
  A toggle standardizes it, $\sqrt{n}(\bar X_n - \mu)/\sigma$, on fixed axes under $\mathcal{N}(0, 1)$.
  The page gives the largest gap between their CDFs, which falls as $n$ grows.

- **[The St. Petersburg paradox](https://marcevrard.github.io/proba-animations/module5/st-petersburg/st-petersburg.html)**

  This page flips a coin until heads: after $N$ flips, the game pays $2^N$ €, so its expectation is infinite.
  The mean gain over $n$ games keeps growing, roughly like $\log_2 n$, instead of settling.
  One view shows the contribution of each length to the expectation, 1 € each.
  The other caps the bank: with $2^{20}$ €, the game is worth only 21 €.

- **[The post office problem](https://marcevrard.github.io/proba-animations/module5/post-office/post-office.html)**

  Bob and Claire are at the two counters, and Alice is next: how likely is she to leave last?
  With exponential services, the memoryless property gives exactly 1/2.
  With dice, each service ends when the dice meet a rule (two 6s, a double, an even total…), so it is memoryless too.
  One pair of dice for the office, given to a counter at random, gives 1/2 again.
  If the pair alternates between the counters, or with a pair per counter, the answer moves away from 1/2.
  A Weibull law, which is not memoryless, moves it too.

## Using the pages

- In the birthday page, drag $n$ along the axis or press play, and draw a new class.

- In the Secret Santa page, drag $n$ along the axis, press play to watch the draws, or add 1,000 draws at once.

- In the screening page, move the sliders, choose the population size, and retest the positives.

- In the gambler's ruin page, choose the game, move the sliders, and press play.

- In the Simpson's paradox page, choose the story, move the sliders, and group the dots by group or by class.
  Press play to sweep the weights.

- In the bugs page, move the sliders, press play to watch a test campaign, or draw a new one.

- In the PDF and CDF page, drag the dots on the axes.

- In the universality animation, play, pause, or drag the slider.
  The space bar also plays or pauses.

- In the memoryless page, press play or drag the dots on the axes.

- In the raindrops page, move the slider for $s$ and choose the number of tiles.
  Press play to watch the shower in real time, or draw a new one.

- In the law of large numbers page, drag $n$ along the axis or press play, and choose $\varepsilon$.

- In the central limit theorem page, move the slider for $n$ or press play.

- In the St. Petersburg page, press play or play many games at once, and cap the bank with the slider.

- In the post office page, choose continuous time or dice, a law or a rule, and how the dice are handed out.
  Press play, step through a visit, or add 1,000 visits at once.

- The pages work offline.
  Download or clone the repo and open `index.html` in a browser.
  Keep the folders together, since every page loads the shared `plotly.min.js` from the root.

## Layout

```text
index.html                          landing page, one card per module
plotly.min.js                       Plotly library shared by all pages
module<N>/index.html                the animations of a module
module<N>/<animation>/<page>.html   one folder per animation
<animation>/<page>.html             redirects from the old paths (printed QR codes)
```

## How the pages are made

This repo only holds the published pages.
Each page is generated by a Python script, with Plotly, from the course materials, which are kept elsewhere.
Please do not edit the HTML files by hand, since the next update overwrites them.
To report a problem or suggest an improvement, open an issue.
