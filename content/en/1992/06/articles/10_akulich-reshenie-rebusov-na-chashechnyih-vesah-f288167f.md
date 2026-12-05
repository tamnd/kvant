---
id: 1992-6-akulich-reshenie-rebusov-na-chashechnyih-vesah-f288167f
issue: kvant_1992_6
year: 1992
number: "6"
title: Solving Cryptarithms on Pan Scales
authors:
  - Акулич И. Ф.
rubric: kvant-dlya-mladshih-shkolnikov
rubric_sub: «Квант» для младших школьников
page_first: 38
page_last: 42
page_labels: 36-40
lang: en
source: kvant_digital
extraction: vision
content_sha256: 3db738eaf157da35adf186d04681f60e3e4b321fbe336d86b44996e51b2a5eb7
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1992/06/articles/10_akulich-reshenie-rebusov-na-chashechnyih-vesah-f288167f.md
source_content_sha256: 842acc00a7d053dbf026beed3e519899b26439aa4b0295d2d475a485ba284386
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 36⟧

---
running_head:
folio:
---

I. AKULICH

As a rare bird must fly to the middle of the Dnieper, so a rare issue of Kvant gets by without arithmetic cryptarithms. Most often these are addition problems. For example:
$$EINS + EINS + EINS + EINS + EINS = FUNF$$
(Kvant No. 5, 1990).
As in all the cryptarithms published in Kvant, in this problem equal letters stand for equal digits and different letters for different digits, none of the numbers begins with a zero, and the cryptarithm can be deciphered in only one way.

Many of you have surely solved such cryptarithms more than once; some come more easily, some harder, and often one has to rack one's brains to find some inconspicuous property that lets one untangle the problem and obtain the required answer. As a rule, trial and error is not avoided either, and the number of cases considered often depends on the ingenuity and resourcefulness of the solver. In short, one cryptarithm is not another, and each requires an individual approach.

After such a well-argued and seemingly incontestable introduction, allow me to remark the following. It turns out that with an ordinary pocket calculator most of these cryptarithms can be solved in a few minutes by one and the same almost mechanical method, requiring neither special resourcefulness nor, still less, ingenuity. Do not believe it? You will be convinced at once.

"Weighing" a cryptarithm

We shall show the essence of the method on examples taken from issues of Kvant of the last three years.

Example 1 (Kvant No. 4, 1989).
АИСТ+АИСТ+АИСТ=
=СТАЯ.

Obviously, АИСТ=1000А+100И+10С+Т, and СТАЯ=1000С+100Т+10А+Я. Then the cryptarithm can be written in the form:
$$4(1000А+100И+10С+Т) =
=1000С+100Т+10А+Я.$$

⟦folio 37⟧

---
running_head:
folio:
---

It remains to solve this equation in non-negative and (most important!) distinct integers, with А and С not equal to 0.

Let us move all the unknowns to the left-hand side and write them in order of decreasing absolute value of the coefficients:

3990А—960С+400И—96Т—Я=0.

The first term is 3990А. Let us choose А so that it differs as little as possible from zero. Since А≠0, we have to take А=1, and 3990А=3990.

Then the sum of the first two terms is 3990 — 960С. Since the next, third, term (400И) has the sign "plus", let us choose such a C that the sum of the first two terms is as close to zero as possible but remains not greater than zero. This happens at C=5; then 3990А — 960С=—810.

Consider the sum of the first three terms, equal to —810+400И. Since the fourth term has the sign "minus", let us choose such an И that the sum is as close to zero as possible but not less than zero. We get И=3, and the sum of the first three terms is +390.

Let us pass to the sum of the first four terms, equal to 390—96Т. Since the fifth term has the sign "minus", we must choose such a T that the sum remains not less than zero while being as close to zero as possible. This happens at T=4, and the sum is +6.

The rest is clear: the last sum is equal to 6 — Я and must equal zero, that is, Я=6.

The answer is ready: АИСТ=1354, СТАЯ=5416.

I hope the essence of the method is clear? Of course, at each step the value of the next letter must be chosen from the digits not yet used. In general, the method considered is very much like the following practical problem. There are scales and a set of weights of various sizes, which must be balanced quickly. The most natural way is this: we put the heaviest weight on one pan,

⟦folio 38⟧

---
running_head:
folio:
---

Number of terms in the sum
Form of the sum
Sign of the next term
Value of the letter
Value of the sum

1
3990А
not used
A=1
+3990

2
3990—960С
+
C=5
—810

3
—810+400И
—
И=3
+390

4
390—96Т
—
T=4
+6

5
6—Я
none
Я=6
0

Table 2.

Number of terms in the sum
Form of the sum
Sign of the next term
Value of the letter
Value of the sum

1
11 110—2060·3
—
3=5
+810

2
810—400·A
—
A=2
+10

3
10—8·O
—
O=1
+2

4
2—P
none
P=3
—1

Table 3.

Number of terms in the sum
Form of the sum
Sign of the next term
Value of the letter
Value of the sum

1
11 110—2060·3
—
3=4
+2870

2
2870—400·A
—
A=7
+70

3
70—8·O
—
O=8
+6

4
6—P
none
P=6
0

Table 4.

Number of terms in the sum
Form of the sum
Sign of the next term
GCD of the following coefficients
Value of the letter
Value of the sum

1
500·E
not used
1
E=1
+5000

2
5000—1001·F
+
5
F=5
—5

3
—5+500·I
—
5
I=2
+995

4
995—100·U
+
5
U=9
+95

5
95+40·N
+
5
N=0
+95

6
95+5·S
none
none
S=3
+110

⟦folio 39⟧

---
running_head:
folio:
---

First let us divide the given equation by 5:

$$11110 - 2060 \cdot 3 - 400 \cdot A - 8 \cdot 0 - P = 0.$$

Now let us make for it a table of the same kind (Table 2), the constant term not being assigned a separate term number.

As we see, we did not manage to obtain a zero sum. If only P=2 had been taken, but this value is already taken by the letter A! What is to be done?

Let us apply a "shake-up", that is, we shall change by small steps the values of the letters standing before P, in order of increasing coefficients. If, leaving 3 and A unchanged, we shake up O, then, as we see, the final sum becomes either negative or two-digit, and no admissible value of P will compensate it. If we shake up A, leaving 3 unchanged, then when A changes by 1 the sum changes by 400. Here no values of O and P with their small coefficients can cover it. There is only one way out: we must shake up 3. Obviously, 3>5 cannot be taken: the sum would become negative and could never become positive again. Let us take the number nearest to 5 and smaller, that is, 3=4, and again make a table by the same rules (see Table 3).

All in order! The problem is solved: ЗАЗОР=47486.

The greatest common divisor

Let us point out one more device that allows us to cut off in advance some unpromising values of the letters. Let us call it GCD (which, naturally, means the greatest common divisor).

Let us now solve the cryptarithm given at the beginning of the article.

Example 3.

$$EINS \times 5 = FUNF.$$

Its equivalent form is

$$5000 \cdot E + 1001 \cdot F + 500 \cdot I - 100 \cdot I + 40 \cdot N + 5 \cdot S = 0.$$

The "GCD" device is applied only if the smallest of the coefficients (in this case the one at S) is not equal to 1. Then, obviously, the sum obtained on "approaching" the last term must be divisible by this coefficient. Moreover, the sum obtained on "approaching" the next-to-last term must be divisible by the GCD of the coefficients at the last two terms, and so on. In other words, in choosing the values of the letters one must make sure that the sum obtained is divisible by the GCD of the coefficients at the following terms. This allows us to discard obviously unpromising values, but it makes it necessary to introduce an additional column in our table (Table 4).

Brief comments: here, as we see, the sum is divisible by 5 for only two values of F: F=0 and F=5. But F stands first in the number FUNF and therefore cannot equal zero. After the term (-100·U) all the terms are positive, so the sum had to be made negative without fail, but even the greatest possible value U=9 does not allow it to be compensated. The result is plain: no solution has been found.

Let us proceed to the shake-up. Obviously, we must shake up the variables standing before U, that is, we must begin with I. If we take I>2, the mismatch will become still greater. The value I=1 is taken. Let us try I=0. Let us redo the table, and not even the whole of it, but only the rows beginning with the third (see Table 5 on p. 42).

Done: EINS=1049, FUNF=5245.

Well, after such a rosy picture it is probably time to add a spoonful of tar. Not always (and, please note, far from always) shall we arrive at the answer after the first shake-up. Sometimes one has to work quite hard. And here is the proof.

Example 4 (Kvant No. 12, 1989).

$$KНИГА + КНИГА + КНИГА = HАУКА.$$

(Continued on p. 42)

⟦folio 40⟧

---
running_head:
folio:
---

Compressing the surrounding air, they [the hemispheres] joined so firmly that sixteen horses either could not tear them apart at all, or could do so only with great effort.
Otto von Guericke
