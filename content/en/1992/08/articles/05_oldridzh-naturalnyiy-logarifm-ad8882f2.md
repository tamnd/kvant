---
id: 1992-8-oldridzh-naturalnyiy-logarifm-ad8882f2
issue: kvant_1992_8
year: 1992
number: "8"
title: The Natural Logarithm
authors:
  - Олдридж Б.
rubric: osnovnye-stati
page_first: 17
page_last: 21
page_labels: 15-19
lang: en
source: kvant_digital
extraction: vision
content_sha256: df4e7ba9c220d09a0c431f03af6e6ca6c6d43372fd0f080245fc70256d2e6a42
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1992/08/articles/05_oldridzh-naturalnyiy-logarifm-ad8882f2.md
source_content_sha256: 76865b82b04840ab278fc520d84dab843719414523e42d32475c3e15f0668a0d
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 15⟧

---
running_head:
folio:
---

Bill D. Aldridge is executive director of the National Science Teachers Association (USA) and one of the organizers and directors of the Russian-American journal "Quantum."
The article was written for American schoolchildren and published in that journal in 1990.

B. ALDRIDGE

I wonder what is so "natural" about the number 2.71828..?

You certainly know what a logarithm is: the word is used for the exponent of some number $n$. Let us choose a base, for example the number 10, and represent $n$ in the form $n=10^x$; then the number $x$ is written as $x=\log_{10}n$ (for decimal logarithms the notation $\lg n$ is usually used). The greatest interest of the logarithmic notation of numbers is that with its help calculations are greatly simplified.

The great mathematician Laplace (1749—1827) once said: "The invention of logarithms makes it possible to perform in a matter of days calculations that formerly took months, and calculators now live twice as long" (in those times there was a profession of "calculator," a person who did calculations by hand). Here is the simplest example: to multiply two numbers "logarithmically" one simply needs to add the exponents. What is the product of 5673 and 1347? Looking in the tables of decimal logarithms, we see that $\lg 5673=3,75381$ and $\lg 1347=3,12937$. The task of multiplication thus reduces to multiplying $10^{3,75381}$ by $10^{3,12937}$. Adding the exponents, we get $10^{6,88318}$. Turning again to the table of logarithms and taking $\lg n=6,88318$, we find $n$, which is approximately $7,6415 \times 10^6$, or $7641500$. Had we multiplied our two numbers in the ordinary way, we would have got 7641531. As you have already noticed, the use of logarithmic tables gives a certain error. This is because the values of the logarithms given in the tables were computed with a certain accuracy (with a certain number of decimal places). However, for most applications the accuracy obtained is quite sufficient.

Perhaps in the example given you did not see any great simplification of the calculation, but in calculating complicated expressions, especially ones containing roots, the use of logarithms (and the rules for working with them) gave a substantial simplification. I used the word "gave" because today, with a pocket calculator, one can perform in a fraction of a second calculations that formerly, even with logarithms, took several hours or even days. However, even today other important properties of logarithms find application both in science and in engineering.

The base 10 (of decimal logarithms) is connected with the use of the decimal system of numbers. As a result, all logarithmic relationships have another base. For that reason such logarithms are called real, or natural. Unlike the decimal one, the natural base is an irrational number. If so, what is "natural" about it?

This number is denoted by the letter $e$, and as a rule its rational approximation 2.71828... is used. Although

⟦folio 16⟧

---
running_head:
folio:
---

I studied natural logarithms both at school and at college, and computed the number $e$ by mathematical methods, in reality I never understood where it came from. The computation of the number $e$ can be found in many works on mathematics, and always this number appeared as some kind of abstraction. This troubled me.

In the end, long after finishing school, I nevertheless decided to find out for myself how the number $e$ could be "extracted" from the real world. I could have chosen for this purpose the process of radioactive decay, or the discharge of a capacitor in an electric circuit, or the abstract theory of entropy for statistical thermodynamics. But although I am a physicist by profession, I decided to investigate the number $e$ using a biological phenomenon as the example.

The Biological Aspect of the Multiplication of Bacteria

I studied the multiplication of staphylococcus bacteria in a special nutrient medium (Staphylococcus 110 agar). The process goes roughly as follows. A cell begins to increase in size, after some time a partition forms in it, and in the end this enlarged cell divides into two completely identical daughter cells. All the components of the old cell are distributed evenly between the two new ones. In turn each of the daughter cells also begins to increase in size, preparing for a new cycle of division. Each time cells divide, the number of bacteria increases. This process is called binary transverse fission.

The multiplication time, that is, the time required for the number of bacteria to double, varies from 20 minutes to several days, depending on the specific features of the bacteria and the nutrient medium in which they multiply. The mean multiplication time can be determined by observing several cycles of multiplication. (Since for this I would have needed a microscope, which I did not have at hand, I took the figures from an appropriate textbook.)

It turns out that bacteria multiply exponentially (doubling every 20 minutes) only over a certain stretch of time. At first the bacteria must adapt to the medium (the lag phase), then their multiplication goes exponentially. When the nutrient has all been used up, a stationary period sets in, and in the end the bacteria begin to die, and the curve describing the process turns sharply downward. I confined myself to considering the phase of exponential growth.

If one begins observation at the moment when the first daughter cells have only just formed, one can notice that they multiply synchronously, at least over the course of several generations of bacteria, and then begin to drop out of rhythm. However, if one takes a random sample of bacteria, one can notice that some of the bacteria are already ready to divide, some have only begun to increase in size, and the rest are in the stage of growth. Since all the bacteria are in different phases, any arbitrarily chosen bacterium may begin to divide at an arbitrary

⟦folio 17⟧

---
running_head:
folio:
---

moment. If there are enough bacteria, cell division occurs asynchronously and almost continuously.

The Multiplication of Bacteria
from the Point of View of Mathematics

From each bacterium after a certain period of time two bacteria are obtained. Each of the two new daughter bacteria in its turn begins to grow, and then also divides into two parts, and the process continues as long as there is enough space and nutrient for the new bacteria.

If we have at the start 5000 bacteria, and the multiplication time is 20 minutes, how many bacteria will there be after 2 hours? Suppose we began observations at 8 o'clock. At 8:20 we shall have 10 000 bacteria, at 8:40 20 000 bacteria, at 9:00 40 000 bacteria, at 9:20 80 000 bacteria, at 9:40 160 000 bacteria, and at 10:00, after 2 hours, our 5000 bacteria will have grown to 320 000. How many will there be after another 2 hours?

The next step was an attempt to set up an equation describing the relation between the time $t$ and the number of bacteria $N$ (in time $t$ from $N_0$ bacteria $N$ bacteria are obtained). (One may assume that at the start we have such a number of bacteria, in such different phases of development, that the process of cell division is random and continuous.) We can divide the time $t$ into $n$ small equal intervals of time, each of these intervals being denoted $\Delta t$, that is, we can write

$$\Delta t = t/n.$$

Let during each interval of time $\Delta t$ $\Delta N$ cells divide. Suppose that $\Delta t = 0,01$ second and that a certain number of divisions takes place in this time. If this interval is increased, say, to 0.02 or 0.03 second, then the number of divisions will also increase by a factor of 2 or 3. If at the start of the interval we had twice as many cells, then at the end of the interval there would also be twice as many. In other words, the number of cells $\Delta N$ that divide during the interval of time $\Delta t$ is proportional to this interval of time and to the number of cells $N$ that there was at the beginning of the interval under consideration. Mathematically this relation can be represented in the form of a proportion

$$\Delta N \sim N \Delta t.$$

This proportion means, for example, that if $\Delta t$ or $N$ is doubled, then the number of cells that can divide is also doubled, and if one of the factors is halved, then the number of cells is also halved.

Introducing a proportionality coefficient $k$ and writing this proportion as an equality, I obtained

$$\Delta N = kN \Delta t.$$

As I have already mentioned, there is a very large number $n$ of very small intervals of time $\Delta t$. For each such interval of time one can write an equation determining the number of new bacteria $\Delta N$. For the first interval

$$\Delta N = kN_0 \Delta t,$$

where $N_0$ is the number of bacteria at the beginning of the first interval of time, that is, the initial number of cells.

The number of bacteria at the end of the first interval of time is $N_0 + \Delta N$, and if we use the preceding equalities, the number of bacteria can be written as

$$N_1 = N_0 + kN_0 \Delta t = N_0(1 + k \Delta t).$$

Now I had to determine the number of bacteria at the end of the second interval of time. The increase of bacteria $\Delta N$ must again be proportional to the initial number of bacteria $N_1$ and to the length of the interval of time. Using the proportionality coefficient $k$ once more, we obtain the equation for the increase of bacteria in the second interval:

$$\Delta N = kN_1 \Delta t.$$

⟦folio 18⟧

---
running_head:
folio:
---

Obviously, the total number of bacteria at the end of the second interval of time is the number of bacteria at the beginning of this interval plus the increase of bacteria over this interval of time:
$$N_2 = N_1 + kN_1\Delta t = N_1(1 + k\Delta t) = N_0(1 + k\Delta t)^2.$$
Now, I am sure, you have guessed that the next step was to determine the number of bacteria at the end of the third interval of time. By the beginning of the third interval there were $N_2$ bacteria, so the increase of bacteria is written as
$$\Delta N = kN_2\Delta t.$$
As before, the number of bacteria at the end of the third interval of time is $N_2 + \Delta N$. So we have
$$N_3 = N_2 + kN_2\Delta t = \ldots = N_0(1 + k\Delta t)^3.$$
From these calculations you have of course already grasped the method of solving the problem, and probably it has rather bored you. However, now we can turn to generalizing the results, which is always pleasant.
If we continue calculating the number of bacteria at the end of each interval of time, we shall see that this number equals the number of bacteria multiplied by $(1 + k\Delta t)$. Passing successively from one interval to the next back to the initial moment, we obtain the following equation for the number of bacteria at the end of the $n$-th interval of time:
$$N_n = N_0(1 + k\Delta t)^n.$$
The quantity $N_n$ is the total number of bacteria obtained after the time $t$ has elapsed. We divided the time $t$ into $n$ intervals of length $\Delta t$. Thus $t = n\Delta t$ and $\Delta t = t/n$. (I apologize for the clarifying repetitions, but my aim is a complete exposition of the chain of my reasoning, and so I dwell on the points that are usually omitted.) So, substituting for $\Delta t$ its value from the preceding equality, I obtained
$$N_n = N_0(1 + kt/n)^n.$$
The expression $(1 + kt/n)^n$ can be expanded in a binomial series:
$$\left(1 + \frac{kt}{n}\right)^n = 1 + n \frac{kt}{n} + n(n-1)\frac{(kt/n)^2}{2!} + n(n-1)(n-2)\frac{(kt/n)^3}{3!} + \ldots.$$
If the interval $\Delta t$ is sufficiently small, the time $t$ consists of an enormous number of such intervals. We want to compute the sum of the terms of this binomial series for very large $n$. For sufficiently large values of $n$ every term of this expansion simplifies considerably. This happens because all the factors containing $n$, such as $n(n-1)(n-2)$, become simply powers of $n$, in this case simply $n^3$. And then they all cancel with the powers of $n$ in the denominators of the expressions $(kt/n)$, the exponents always coinciding. Thus the limit of our binomial series is
$$1 + kt + \frac{(kt)^2}{2!} + \frac{(kt)^3}{3!} + \ldots + \frac{(kt)^m}{m!} + \ldots.$$
So the number of bacteria obtained in time $t$ can be represented in the form
$$N_n = N_0\left(1 + kt + \frac{(kt)^2}{2!} + \frac{(kt)^3}{3!} + \ldots + \frac{(kt)^m}{m!} + \ldots\right).$$
Suppose that $kt = 1$; substituting this value in our series and, for example, for $m = 8$ we get
$$1 + 1 + 1/2 + 1/6 + 1/24 + 1/120 + 1/720 + 1/5040 + 1/40320,$$
or in decimal form
$$1 + 1 + 0,5 + 0,166666667 + 0,041666667 + 0,008333333 + 0,0013888889 + 0,0001984127 + 0,0000248016.$$
When I added all these numbers, I got 2.71828... Eureka! (Or perhaps it would be more correct to say "déjà vu," "I have seen this somewhere before"?)

⟦folio 19⟧

---
running_head:
folio:
---

A Small, Convenient,
Nonperiodic Constant

The most interesting thing here is that if we put $kt=2$, then the sum of this series will be 7.389056..., which is exactly equal to $(2,71828\dots)^2$. If $kt=3$, then the sum of this series is equal to the cube of the number 2.71828..., and so on. This infinite nonperiodic decimal fraction, which we obtained as the base of a power, is not even a rational number. Let us denote this number by the letter "e." (It is beautiful and irrational, is it not?) The value of this number (to 16 places) is 2.718281828459045. Then our equation for the number of bacteria obtained in time $t$ becomes quite simple:

$$N=N_0 e^{kt}.$$

Now let us define (as we once already did) the natural logarithm as the power to which the number $e$ must be raised to obtain the given number. (Similarly to the way logarithms to base 10 are denoted lg, the short notation for the logarithm to base $e$ is ln.) Rewriting our equation for the multiplication of bacteria in logarithmic form, we get

$$kt=\ln(N/N_0),$$
or for the time $t$ —
$$t=1/k \ln(N/N_0).$$

The last equation shows how much time is needed for the initial number of bacteria $N_0$ to yield $N$ bacteria. To use this equality you will need a table of natural logarithms, but such tables are given in textbooks, and almost all electronic calculators can compute natural logarithms.

Of course, I was very pleased when all my calculations were successfully completed and I had clarified for myself the connection between the base of natural logarithms, the number 2.71828..., and a phenomenon of the real world. However, nothing would have come of it had I not decided for myself that something here was wrong. So if something ever seems senseless to you, do not be afraid of it and do not be ashamed, but set about getting to the bottom of it, however trivial an occupation it may seem to someone.

Translated from the English by I. Vakhurina

Creators of the New Astronomy

(For the beginning see p. 10)

...but also to an imprisonment. The latter was, however, at once replaced by house arrest at the villa Montrivalto in the parish of Arcetri. Here Galileo died on 8 January 1642 of a wasting fever. Even death did not reconcile the church with him; no funeral oration was pronounced at his grave, his body was not allowed to be placed in the family vault of the Galilei, and on his grave no monument or tombstone was permitted. Only a hundred years later was Galileo reburied with honours in a resting place worthy of his memory, in the cathedral of Santa Croce in Florence, beside the tomb of Michelangelo.

The scientific work of Kepler and Galileo is hard to characterize: they created a new astronomy. In the history of culture, in the history of the change of world view, they enter together and inseparably; they equally prepared that final fusion of mechanics and astronomy which was made by Newton, who maintained that he "stood on the shoulders of giants."
