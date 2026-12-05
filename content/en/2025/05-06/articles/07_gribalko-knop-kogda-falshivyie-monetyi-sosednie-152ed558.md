---
id: 2025-5-6-gribalko-knop-kogda-falshivyie-monetyi-sosednie-152ed558
issue: kvant_2025_5-6
year: 2025
number: 5-6
title: When the Counterfeit Coins Are Adjacent
authors:
  - Грибалко А. В.
  - Кноп К. А.
rubric: zadachnik-kvanta
rubric_sub: Задачник «Кванта»
page_first: 32
page_last: 34
page_labels: 30-31
lang: en
source: kvant_digital
content_sha256: 7a7bf1557f0f6302ac0d0a0c5bfc62f8513c700a7eecfc3c5daf304f3f90edd8
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/2025/05-06/articles/07_gribalko-knop-kogda-falshivyie-monetyi-sosednie-152ed558.md
source_content_sha256: bfe4c2db63a78a1ad2e166807fd44ae5b88d740b086102b443c81de9a6dcc74e
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 30⟧

---
running_head:
folio:
---

When
the counterfeit
coins
are adjacent

A. GRIBALKO, K. KNOP

In this article we give the solution of the hard problem M2833 from the Kvant Problem Book.
We consider it in a generalised formulation.
N coins, identical in appearance, lie in a circle. It is known that exactly two of them are counterfeit. The genuine coins weigh the same, and so do the counterfeit ones, but they are lighter than the genuine ones. One must determine in K weighings on a balance scale without weights whether the counterfeit coins lie next to each other or not.
In addition, we would like to understand for what maximum number N of coins this can be done in K weighings.
Note that variants of this problem have appeared before: the case K = 2, N = 8 – see Kvantik No. 9 for 2023 (problem 3 on p. 22); the case K = 3, N = 20 – see Kvant No. 9 for 2023 (problem 16 on p. 39).
Finally, in problem M2833 one is required to find an algorithm for K = 3 and a) N = 26, b) N = 30.
We number the coins clockwise by the numbers from 1 to N. Coins about which it has not yet been proved whether they are counterfeit or genuine we will traditionally call suspicious. In our problem the suspicious coins fall into two categories: those that still have a chance of being counterfeit together with one of the neighbouring coins, and those that no longer have such a chance.
We will give several solution algorithms for each of the cases considered, to stress their variety.

Case K = 1, N = 4
In one weighing the problem can be solved for N = 4 coins by the following weighing:
(1,3) ? (2,4).
If it gives equality, the answer to the problem is "yes", i.e. the counterfeit coins are adjacent, and if it gives inequality, the answer is "no".
Another possible algorithm is
1 ? 3.
That this result cannot be improved can be proved by exhaustive search.

Case K = 2, N = 8
This result can also be obtained by different algorithms; we give two of them.
First algorithm
First weighing:
(2,3) ? (6,7).
1) In the case of equality (2,3) = (6,7) it is clear that on each pan of the scale there is the same number of counterfeit coins (0 or 1 each). All the coins 2, 3, 6, 7 remain suspicious, but none of them can be counterfeit together with a neighbouring coin. The only possible pairs of adjacent counterfeit coins are the two pairs (4,5) and (8,1).
In the second weighing these pairs can be compared with each other:
(4,5) ? (8,1).
Now after the equality (4,5) = (8,1) we arrive at the answer "no", and after an inequality we understand that a counterfeit coin is present, so there are no counterfeit coins either among the coins in the first weighing or on the heavier pan, and hence both counterfeit coins are on the lighter pan, so the answer "yes" can be given.
2) In the case of inequality, without loss of generality we assume that (2,3) < (6,7), and we understand that among the coins 2 and 3 there is either one counterfeit coin or both are counterfeit; in the first case the possible pairs of adjacent counterfeit coins can be (1,2) and (3,4). Then the second weighing is:
(1,3) ? (2,4).
Equality in it proves that both counterfeit coins are on the scale, and also that the pair

⟦folio 31⟧

---
running_head:
folio:
---

of counterfeit coins is one of the three pairs of neighbours or the pair (1,4). But the last case is impossible, so equality on the scale means the answer "yes" to the question of the main problem.
Thus, inequality in the second weighing means "no".
Second algorithm
First weighing:
(2,3) ? (5,8).
1) In the case of equality the only possible pair of adjacent counterfeit coins is (6,7). The other possible pairs of counterfeit coins, taking the coins 6 and 7 into account, do not contain the coins 2,3,5,8, i.e. they necessarily contain one of the coins 1 and 4. Therefore after equality in the second weighing we can compare
(6,7) ? (1,4)
and in the case (6,7) < (1,4) give the answer "yes", and in any other outcome "no".
2) The case of inequality (2,3) ≠ (5,8) splits here.
a) If the left pan is lighter, then at least one of the coins 2 and 3 is counterfeit, and then in the second weighing we can proceed as in the first algorithm:
(1,3) ? (2,4).
b) If the right pan is lighter, then 2 and 3 are genuine coins, and the possible pairs of adjacent counterfeit coins that remain are (4,5), (5,6), (7,8), (8,1), so in the second weighing we can compare
(4,5,6) ? (1,7,8).
Equality, obviously, means the answer "no".
Let us prove that each of the inequalities, we will assume that the right pan is heavier. Then we solve analogously to the first algorithm for 8 coins, for the coins from 20 to 7 in a row. The only catch: if (1,2) = (5,6), then the pair of adjacent counterfeit coins can only be (3,4), but we do not know whether there is one counterfeit coin or two in the group (20,1,2,3,4,5,6,7). Therefore to check we add to the coins 3, 4 a coin known to be genuine and make the third weighing:
(3,4,11,12,13,14,15,16) ?
(7,8,9,10,17,18,19,20).
Second algorithm
First weighing (Fig. 2):
(2,4,6,8,10) ? (12,14,16,18,20).
If (2,4,6,8,10) = (12,14,16,18,20), then the answer is immediately "no". If there is inequality, then without loss of generality we will assume
(Continued on p. 34)

⟦folio none⟧

This letter is so long because I did not have time to write it shorter. Blaise Pascal

An abyss has opened, full of stars; the stars have no number, the abyss no bottom. Mikhail Lomonosov

Finite man does not dare to regard the infinite as something given and accessible to his habitual intuition. Carl Friedrich Gauss

If an infinitely small quantity of heat is imparted to a body, the question is what effect it will produce… Rudolf Clausius

⟦column⟧

There are only two infinite things: the Universe and stupidity. Although I am not quite sure about the Universe. Albert Einstein

… why is the slightest excess or deficiency of positive or negative charges enough to produce a noticeable electrical effect? Richard Feynman

Let me draw the infinitesimal triangles larger. From a lecture
