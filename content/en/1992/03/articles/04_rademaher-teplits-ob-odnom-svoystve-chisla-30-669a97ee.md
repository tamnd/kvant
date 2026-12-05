---
id: 1992-3-rademaher-teplits-ob-odnom-svoystve-chisla-30-669a97ee
issue: kvant_1992_3
year: 1992
number: "3"
title: On a Property of the Number 30
authors:
  - Радемахер Г.
  - Тёплиц О.
rubric: raznoe
page_first: 8
page_last: 12
page_labels: 6, 8, 9, 10
lang: en
source: kvant_digital
extraction: vision
content_sha256: 532479f6f5493468b5fa7e17e9979f0a2e8cd5829a841835abe7c6239247dcd5
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1992/03/articles/04_rademaher-teplits-ob-odnom-svoystve-chisla-30-669a97ee.md
source_content_sha256: 7bcdbf90b989f997b8b1a3b568c81d458118e9230465e8bb21687e17205757aa
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 6⟧

---
running_head:
folio:
---

ON A PROPERTY
OF THE NUMBER 30

H. RADEMACHER,
O. TOEPLITZ

This article is a slightly revised chapter from the remarkable book "Von Zahlen und Figuren" by the well-known German mathematicians Hans Rademacher and Otto Toeplitz, published in 1930.
It was translated in our country and appeared in three editions, in 1936, 1938 and 1962, and is now a bibliographic rarity.
In its day this book, consisting of 27 popular essays on various questions of mathematics, had a great influence on several generations of schoolchildren keen on mathematics, and helped many of them to become professional mathematicians.

Statement of the problem

Both 10 and 21 are not prime numbers, but among the factors into which these numbers decompose there is not a single one that is contained in both of these numbers at once. Therefore the numbers 10 and 21 are called relatively prime. The numbers 6 and 10 cannot be called relatively prime, since they have a common factor 2.

6

⟦folio 8⟧

---
running_head:
folio:
---

In fact, a much stronger statement than inequality (1) requires is satisfied: the nearest prime following $p_5=11$ is not merely less than
$$\sqrt{2 \cdot 3 \cdot 5 \cdot 7 \cdot 11} = \sqrt{2310} = 48,06...$$
but equals just 13, and so on; but given the extreme irregularities of the sequence of primes, it is exceedingly hard to say anything general about the whole sequence.

To give you an idea of how irregularly the primes are placed in the natural sequence of numbers, note that, on the one hand, there are primes such as 3 and 5, 11 and 13, 17 and 19, ..., whose difference is two. Such pairs are called twin primes. Incidentally, it is still unknown whether the number of these pairs is finite or infinite. On the other hand, there are arbitrarily long stretches of the natural sequence containing no primes at all.

Exercise 2. Prove that for any natural number $N$ there exist $N$ consecutive composite numbers. Hint. Consider the numbers $(N+1)!+2, (N+1)!+3, ..., (N+1)!+N+1$.

By very complicated auxiliary means P. L. Chebyshev proved that the prime following $p_n$ satisfies $p_{n+1}<2p_n$. This is, of course, considerably stronger than what is asserted by relation (1). But the question arises whether the considerably weaker inequality (1) can be proved simply, and moreover by elementary means.

Exercises
3. Prove inequality (1) without using Chebyshev's theorem.
4. Prove that $p_n>3n$ for $n \geq 9$.

A preliminary result
A student from Münster, Bonse, succeeded in 1907, under the guidance of his teacher M. Dehn*), in arriving at an extremely ingenious conclusion,

*) Max (1878—1952) was a German mathematician who worked in geometry, algebra and topology.

which not only does not need the auxiliary means that Chebyshev uses, but in general requires almost no mathematical knowledge at all.

The basic idea of the proof is directly connected with Euclid's theorem, which we have proved. Only instead of forming from the first $n$ primes the expression
$$M=p_1p_2...p_n-1,$$
we take from the whole sequence of these numbers $p_1p_2...p_n$ only $i$ terms, and instead of the single expression $M$ we form from them the following $p_i$ expressions:
$$M_1=p_1p_2...p_{i-1} \cdot 1-1,$$
$$M_2=p_1p_2...p_{i-1} \cdot 2-1,$$
$$M_3=p_1p_2...p_{i-1} \cdot 3-1,$$
$$M_4=p_1p_2...p_{i-1} \cdot 4-1,$$
...
$$M_{p_i}=p_1p_2...p_{i-1} \cdot p_i-1.$$

Just as for the expressions considered by Euclid, the following can be asserted about these expressions:
a) none of these expressions is divisible by any of the numbers $p_1, p_2, ..., p_{i-1}$;
b) of all these expressions, no more than one is divisible by $p$. Indeed, if some two of these expressions, for example $p_1...p_{i-1}x-1$ and $p_1...p_{i-1}y-1$, were divisible by $p_i$, then they would be divisible by $p_i$, and so would the difference of these expressions $p_1...p_{i-1}(x-y)$, and since none of the first $i-1$ factors is divisible by $p_i$, the difference $x-y$ would have to be divisible by it. But $x$ and $y$ are among the numbers of the sequence 1, 2, 3, 4, ..., $p_i$, and the difference of two such numbers, even when the smaller of them is 1 and the larger is $p_i$, is only $p_i-1$ and is therefore in any case less than $p_i$. Thus, since the larger number is a multiple, the difference $x-y$ is not divisible by $p_i$;

c) in exactly the same way, only one of these expressions can be divisible by $p_{i+1}$, only one of them can be divisible by $p_{i+2}$, and so on, only one of them can be divisible by $p_n$.

⟦folio 9⟧

---
running_head:
folio:
---

We arrive at the first important conclusion: if the number of the numbers $p_i, p_{i+1}, \dots, p_n$ is less than the number of expressions $M_1, \dots, M_p$, that is, in other words, if
$$n-i+1<p_i,$$
(2)

then among the expressions $M$ there is at least one that is not divisible by any of the numbers $p_i, p_{i+1}, \dots, p_n$, since each of the primes $p_i, p_{i+1}, \dots, p_n$ enters as a factor, at most, into only one of the expressions $M_i, \dots, M_p$.

By assertion a), none of the numbers $p_1, \dots, p_{i-1}$ can enter this expression as a factor either, and we conclude that it is not divisible by any prime at all. Let this be the expression $M_k$. Now the proof follows exactly the method of Euclid. The expression $M_k$ must either itself be prime, in which case it is necessarily greater than $p_n$, or decompose into several prime factors, among which, however, there can be none from the sequence $p_i, \dots, p_n$, and which must therefore all be greater than $p_n$. But in any case there must exist some prime greater than $p_n$ that enters $M_k$ as a factor or equals it, and therefore is not greater than $M_k$. Since of all the expressions $M$ the largest is $M_p$, it is clear that our number in any case does not exceed $M_p$. We do not claim that the number determined in this way is exactly the nearest prime following $p_n$, that is, $p_{n+1}$. But even if it is not, it is in any case still greater than $p_{n+1}$, and therefore $p_{n+1}$ cannot exceed $M_p$ all the more:

$$p_{n+1} \leq p_1 \dots p_{i-1} p_i - 1 < p_1 \dots p_i.$$

The preliminary result of the investigation thus comes to the following: if relation (2) holds, then the inequality holds:

$$p_{n+1} < p_1 \dots p_i.$$

(3)

Sharpening the estimate

What we have obtained is, evidently, an improvement on what Euclid's proof gives:

$$p_{n+1} < p_1 \dots p_n,$$

Since $i$ is less than $n$, the right-hand side of inequality (3) is reduced in comparison with Euclid's inequality. The only question is how large this reduction is. Indeed, condition (2) does not allow us to take arbitrarily small values for $i$; $i$ must be large enough that the number of the numbers $p_i, \dots, p_n$, equal to $n-i+1$, is less than $p_i$, that is, the first of them. Let us try to get an idea of the meaning of this condition from one simple example.

Let $n=5$: this means that we deal only with the first 5 primes 2, 3, 5, 7, 11. Choose the value 2 for $i$; then $p_i=3$, and the group of numbers $p_i, \dots, p_n$ will consist of the numbers 3, 5, 7, 11, and their number $n-i+1=5-2+1=4$ will be greater than $p_i=3$, that is, the first of them. It turns out, then, that we chose too low a value for $i$. Take for $i$ the value greater by 1: $i=3$; then $p_i=5$, and there will now be only 3 numbers $p_i, \dots, p_n$, namely 5, 7, 11, and this quantity 3 is indeed less than the first of these three numbers, namely 5. That any larger value of $i$ must satisfy requirement (2) all the more needs no explanation.

The proposition that we now want to prove is formulated as follows: if for $i$ we choose the smallest possible value satisfying condition (2), then the relation holds:

$$p_1 \dots p_i < p_{i+1} \dots p_n.$$

(4)

Completing the proof

Inequality (4) is true for $n=5$, since, as is seen from direct computation, $2 \cdot 3 \cdot 5 < 7 \cdot 11$. To find out whether it remains valid further on, we need to picture clearly how

⟦folio 10⟧

---
running_head:
folio:
---

the choice of the best $i$ proceeds as $n$ increases.

If from $n=5$ we pass to $n=6$, that is, consider the first 6 primes, then obviously for $p_i$ we can keep the previous value 5. Indeed, $n-i+1$ was less than 5 by 2 units. If we now add the number 13 to the group, the quantity $n-i+1$ grows to 4, but still remains less than $p_i=5$. Only when we pass to $n=7$ and our group contains 5 numbers (the number 17 is added) does this number turn out to be not less than $p_i=5$. Here, therefore, the value of $i$ must be increased by 1, and then $p_i=7$. In this case the group may contain up to 6 numbers, that is, the numbers $7 \cdot 11 \cdot 13 \cdot 17 \cdot 19 \cdot 23$. The choice $p_i=7$ is therefore sufficient for the next three steps, that is, for $k=7, 8, 9$; after that we must take $p_i=11$ and, since this time the nearest prime following 7 is greater than it not by 2 but by 4, this choice will be sufficient not for 3 further steps but already for 5. These relations are best understood from the table below, in which the $p_i$ are set in bold type:

$$n=5: 2, 3, 5, 7, 11$$
$$n=6: 2, 3, 5, 7, 11, 13$$
$$n=7: 2, 3, 5, 7, 11, 13, 17$$
$$n=8: 2, 3, 5, 7, 11, 13, 17, 19$$
$$n=9: 2, 3, 5, 7, 11, 13, 17, 19, 23$$
$$n=10: 2, 3, 5, 7, 11, 13, 17, 19, 23, 29$$
$$n=11: 2, 3, 5, 7, 11, 13, 17, 19, 23, 29$$
$$n=12: 2, 3, 5, 7, 11, 13, 17, 19, 23, 29$$
$$n=13: 2, 3, 5, 7, 11, 13, 17, 19, 23, 29$$
$$n=14: 2, 3, 5, 7, 11, 13, 17, 19, 23, 29$$
$$n=15: 2, 3, 5, 7, 11, 13, 17, 19, 23, 29$$
$$n=16: 2, 3, 5, 7, 11, 13, 17, 19, 23, 29$$

Having made clear how the choice of the best $i$ proceeds as $n$ increases, let us now verify the validity of proposition (4) stated above. That it remains true for $n=6$ as well is beyond doubt, for if

$$2 \cdot 3 \cdot 5 < 7 \cdot 11,$$
(5)

then also

$$2 \cdot 3 \cdot 5 < 7 \cdot 11 \cdot 13,$$
(6)

since in passing from $n=5$ to $n=6$ the $i$ remained the same.

In passing from $n=6$ to $n=7$ the situation changes. A factor 7 appears on the left-hand side here, and 17 on the right. We must find out whether the inequality

$$2 \cdot 3 \cdot 5 \cdot 7 < 11 \cdot 13 \cdot 17.$$

holds. We cannot decide this directly on the basis of inequality (6) without calculation. Inequality (6) remains true, however, if we attach to it the factor 7 on the left and 17 on the right; we then obtain the inequality

$$2 \cdot 3 \cdot 5 \cdot 7 < 11 \cdot 13 \cdot 17,$$

in which the right-hand side has an undesirable factor 7. If we use not (6) but (5), then inequality (7) can be obtained from it without any calculation. For this we insert the factor 7·7 into the left-hand side of inequality (5), and 13·17 into the right-hand side; then we get 2·3·5·7·7 < 7·11·13·17. Cancelling 7, we find the desired inequality (7).

These arguments were made for the passage from $n=6$ to $n=7$, but since at all stages of our proof we did without any computational operations whatever, it is clear that the proof is suitable equally for every subsequent passage. It rests on the simple fact that as $n$ increases the number $i$, as is clearly seen from our table, is never increased twice in succession in two neighbouring passages; each time there is a "respite", which in fact spans not only two but three (and often more) passages. A relation analogous to (7) holds for every $i$.
