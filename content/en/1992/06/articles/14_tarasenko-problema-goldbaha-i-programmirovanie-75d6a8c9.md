---
id: 1992-6-tarasenko-problema-goldbaha-i-programmirovanie-75d6a8c9
issue: kvant_1992_6
year: 1992
number: "6"
title: The Goldbach Problem and Programming
authors:
  - Тарасенко Б.
rubric: raznoe
rubric_sub: Разное
page_first: 52
page_last: 55
page_labels: 50-53
lang: en
source: kvant_digital
extraction: vision
content_sha256: b1f335effdebaa29c888dc88d5fde767db73269b311186037760366c6b993f8e
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1992/06/articles/14_tarasenko-problema-goldbaha-i-programmirovanie-75d6a8c9.md
source_content_sha256: 4e47950ade155924d809a5f84874b420fbe46303de2494560909f7a8cca0fed6
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 50⟧

The Goldbach Problem and Programming

B. TARASENKO

In 1724 the Petersburg Academy of Sciences was founded by Peter I. Many foreign scholars were invited to work in it: the mathematicians Daniel and Nicholas Bernoulli, the astronomer J. N. Delisle, the physicist G. W. Wilfinger and others. A very interesting man came to the opening of the Academy without an invitation: Christian Goldbach (1690—1764), a great inventor of ideas and a restless spirit. Thanks to his energy and erudition, Goldbach soon took the post of permanent secretary of the Academy and became its honorary member. It was evidently to his persistence that the Academy owed the arrival in 1727 of the great mathematician Leonhard Euler (1707—1783).

For Euler his association with D. Bernoulli (with whom he lived in the same lodgings for 6 years) and with Goldbach was of great importance. When direct contact proved impossible, Euler began a correspondence with him. Thus he corresponded with Goldbach for 35 years, from 1729 to 1764.

In 1742 Christian Goldbach wrote to Euler in Berlin: «At least, it seems that every natural number greater than two can be represented as a sum of three primes». It should be noted that at that time unity was considered a prime number, so the numbers $3=1+1+1$, $4=2+1+1$, $5=2+2+1$ satisfied the conjecture made.

In his reply Euler wrote on this subject: «... But that every number is a sum of two primes I consider a completely certain theorem, although I cannot prove it». It is this statement of Euler's, for even numbers greater than 4, that came to be called the «Goldbach prob-

⟦folio 51⟧

---
running_head:
folio:
---

lem», although many scholars take the Goldbach problem to be the question of whether every natural number greater than 6 can be represented as a sum of three primes. (Unity has long ceased to be considered a prime, and there are quite many grounds for this.) Clearly the solution of the problem in Euler's formulation implies the solution of the problem in the second formulation. Indeed, subtracting 2 from an even number and representing the resulting number as a sum of two primes, we obtain the required representation as a sum of three primes; from an odd number one must subtract not 2 but 3.

Not a few eminent scholars have «broken their teeth» on this problem. The outstanding German mathematician Edmund Landau declared at the Fifth International Congress of Mathematicians in 1912 that in the present state of knowledge the Goldbach problem is inaccessible to solution.

In 1922 the English mathematicians Hardy and Littlewood, relying on the so-called generalised Riemann hypothesis, derived that every sufficiently large odd number is representable as a sum of three primes. In 1937 I. M. Vinogradov succeeded in proving this statement without relying on the Riemann hypothesis, which has not been proved to this day.

In this formulation the Goldbach problem would seem to be practically solved already; it remains only to verify it for a finite number of odd numbers, which with modern technology is no great labour. And indeed, by the end of the 1960s the Goldbach conjecture in Euler's formulation had been verified for all even numbers up to 1 000 000 000=10⁹, but the number N from which the theory guarantees the conjecture holds is truly enormous:

$$N = e^{16,3} > 10^{5643232}$$

To check such a quantity of numbers, even the newest computer now being designed, with a speed of 10 000 000=10⁷

operations per second at 10 operations per check of each number, would need a time greater than the hypothetical age of the Universe!

Consequently new ideas are needed. But Euler, in order to settle one problem or another, carried out a gigantic volume of computation (it was said of him: «He calculates as other men breathe»). It is unlikely that among you there is anyone who calculates better than Euler, but in your hands is computing technology. To begin with we can use a programmable calculator MK-52 or MK-61. We present a program that successively outputs the decomposition into two prime summands of each number from 6 to 99 999 998.

After the program is entered, the starting number is entered (not less than six), and the calculator begins to compute. For example, if the starting number is 14, then work with the MK-61 calculator will look like this: F ABT B/O 1 4 «14» С/П «14» С/П «3» С/П «11» С/П «14» С/П «7» С/П «7» С/П «16» С/П «3» С/П «13» С/П «16» С/П «5» С/П «11» С/П «18» and so on. The numbers quoted are those appearing on the display. In this stretch of work the calculator has given all the decompositions of the numbers 14 and 16 into a sum of two primes: 14=3+11=7+7, 16=3+13=5+11.

But a microcalculator is a slow machine. Thus, to «deal with» the number 6 it needs 13 seconds, and further the work grows in proportion to the size of the number tested. For example, for the number 286, which has twelve different decompositions into a sum of two primes, 43 minutes are required. Fortunately, besides microcalculators there are computers, which count much faster. For those who have access to them we give a program in the language BASIC.

Let us describe the algorithm on which this program is based.

Let an even number 2n be given. Take the first odd number k (k=3). Find the difference 2n-k. Test this number for primality by means of

⟦folio 52⟧

---
running_head:
folio:
---

Finder of additive decompositions into primes for even numbers

00 X→Π 4 44 / + Initial setting of H in Pr4 from PrX
01 X→Π 3 43 / + Entry of H from PrX into Pr3, register of the first prime
02 К П→X 3 Г3 / + Decrease the contents of Pr3 by one
03 К П→X 3 Г3 / + Decrease the contents of Pr3 by one
04 К П→X 3 Г3 / + Decrease the contents of Pr3 by one
05 П→X 4 64 / + Call the current even H from Pr4 into PrX
06 П→X 3 63 / + Summand C1 from Pr3 into PrX, H goes to PrY
07 — 11 / + Summand C2=H — C1
08 X→Π 2 42 / + Store C2 in Pr2
09 П→X 3 63 / + Call C1 into PrX
10 П→X 2 62 / + Call C2 into PrX, C1 goes to PrY
11 — 11 / + Form the difference C1 — C2=F
12 F X≥0 59 / + Is F greater than or equal to zero?
13 3 2 32 / + NO, the even number is exhausted, go to step 32
14 П→X 2 62 / + YES, call C2 into PrX from Pr2
15 ПП 53 / + Jump to the primality-test subroutine
16 3 7 37 / + with starting address at step 37 for the number C2
17 F X≠0 57 / + After the subroutine, is the number prime and nonzero?
18 0 3 03 / + NO, the number is composite, equals 0, go to step 03
19 П→X 3 63 / + YES, the number C2 is prime, call C1 from Pr3 into PrX
20 ПП 53 / + Jump to the primality-test subroutine
21 3 7 37 / + with starting address at step 37 for the number C1
22 F X≠0 57 / + After the subroutine, is the number prime and nonzero?
23 0 3 03 / + NO, the number is composite, go to step 03
24 П→X 4 64 / + YES, the number C1 is prime, call H from Pr4 into PrX
25 C/П 50 / + Stop, display the current even number H
26 П→X 2 62 / + Call C2 from Pr2 into PrX, the smaller prime
27 C/П 50 / + Stop, display the smaller prime summand C2
28 П→X 3 63 / + Call C1 from Pr3 into PrX, the larger prime
29 C/П 50 / + Stop, display the larger prime summand C1
30 БП 51 / + Unconditional jump to step
31 0 3 03 / + 03 to form new summands for the same H
32 К П→X 4 Г4 / + Add two by two commands in steps 32 and 33
33 К П→X 4 Г4 / + to the contents of Pr4
34 П→X 4 64 / + Call the new value of H from Pr4 into PrX
35 БП 51 / + Unconditional jump to step
36 0 1 01 / + 01 for a new cycle of computation with the new value of H
37 X→Π 6 46 / + Store the number tested T from PrX in Pr6, start of subroutine
38 3 03 / + Constant «three», T goes to PrY
39 — 11 / + T — three=K
40 F X≠0 57 / + Is K not equal to zero?
41 6 3 63 / + NO, K=0, T=3, go to step 63 to exit the subroutine
42 1 01 / + YES, K≠0, and form the constant «one»
43 X→Π 5 45 / + Store 1 in the divisor counter Pr5 from PrX
44 К П→X 5 Г5 / + Add two to the contents of
45 К П→X 5 Г5 / + Pr5 by the commands in steps 44 and 45
46 П→X 6 66 / + Number tested T from Pr6 into PrX
47 П→X 5 65 / + Call the current divisor D from Pr5, T goes to PrY
48 ÷ 13 / + QUOTIENT=T/D
49 X→Π 9 49 / + Store QUOTIENT=T/D from PrX in Pr9
50 К П→X 9 Г9 / + K=integer part of T/D
51 П→X 6 66 / + Call T from Pr6 into PrX
52 П→X 9 69 / + Call K from Pr9 into PrX, T goes to PrY
53 П→X 5 65 / + Call D into PrX, PrY=K, PrZ=T
54 × 12 / + D×K, T goes from PrZ to PrY
55 — 11 / + REM=T — K×D, remainder of the division
56 F X≠0 57 / + Is REM not equal to zero?
57 6 4 64 / + NO (REM=0), division to step 64
58 П→X 9 69 / + YES (REM=0), call the integer QUOT into PrX
59 П→X 5 65 / + Call D from Pr5 into PrX, K goes to PrY
60 — 11 / + PrX=QUOT — D
61 F X<0 50 / + Is QUOT — D less than zero?
62 4 4 44 / + NO, there are still divisors, go to step 44
63 П→X 9 69 / + YES, divisors exhausted, call T=P into PrX from Pr6
64 B/O 52 / + Return to the main program from the subroutine

⟦folio 53⟧

---
running_head:
folio:
---

the corresponding subroutine.
If the number 2n—k is prime, we test the number k for primality. If it too is prime, we output in turn to the display the numbers 2n—k and k. If at least one of these numbers is composite, we pass to the next odd number k+2 and again repeat the stated actions until the corresponding odd number exceeds n. After that we increase the number n by one, i.e. pass to the next odd number.

The subroutine for testing a number for primality is built on the following algorithm, which tests divisibility by all odd numbers, which is at the same time a test of primality. The number tested is divided by p, the first odd number greater than 1, the quotient is rounded down to an integer, then the product of the divisor and the rounded number is subtracted from the number tested. If this difference is zero, the number is not prime (the given divisor p divides it exactly); if the difference is not zero, the number p is increased by 2, and the same procedure is performed again until the divisor becomes greater than the quotient.

This algorithm can be written in the algorithmic language set out in your textbook of informatics, as follows:

And here is the program in BASIC:
1 PRINT «ГОЛЬДВАХ ЧЕТ»
2 INPUT «N», N: N — 2
3 N=N+2: K=1: Y=0
4 K=K+2: P=N-K: M=P-K
5 IF M<0 THEN 3
6 X=K: GOSUB 10: IF X=0 THEN 4
7 X=P: GOSUB 10: IF X=0 THEN 4
8 Y=Y+1: PRINT N, K; «+»; P, «Y»; Y
9 GOTO 4
10 IF X=3; GOTO 16
11 FOR D=3 TO X STEP 2
12 C=X/D: INT C
13 IF C=E; X=0: GOTO 16
14 IF C<D THEN 16
15 NEXT D
16 RETURN
