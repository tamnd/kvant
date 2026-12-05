---
id: 2020-5-kleptsyin-igryi-dzhona-konveya-e96aef12
issue: kvant_2020_5
year: 2020
number: "5"
title: The Games of John Conway
authors:
  - Клепцын В. А.
rubric: osnovnye-stati
page_first: 12
page_last: 15
page_labels: "13"
tag: 0NNG
lang: en
source: kvant_digital
extraction: native
content_sha256: 522e6a408afaf87b2d3cae6179cc540337aa9488cb071336897ccdacad641f33
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/2020/05/articles/01_kleptsyin-igryi-dzhona-konveya-e96aef12.md
source_content_sha256: b9188d96b4ab466bb2b8c382eb1e021d3bc6ce01c3f2a6b23df23788d1158687
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio none⟧

The Games of John Conway

V. KLEPTSYN

John Conway (26.12.1937–11.04.2020) used to say that he had not worked a single day, but only played. A brilliant mathematician of our time, he worked "playfully" in many areas, and I would like to recall part of what he did and is remembered for.

The Game of Life

Perhaps Conway's most widely known discovery is the game of "Life" that he invented. It works as follows: on (infinite) squared paper some of the cells are declared "alive" (or "filled", and usually they are shaded), and the rest "dead" (or "empty"). After that their configuration begins (all at once!) to evolve by the following exceedingly simple rules: 1. If a live cell had 2 or 3 live cells among its 8 neighbours at some moment, then on the next move it survives, otherwise it dies (one usually says that if there are 1 or 0 live neighbours it dies "of loneliness", and if more than 3, "of overpopulation"). 2. If an empty cell has exactly 3 live neighbours, then on the next move life is born in it (otherwise it stays empty). Thus (fig. 1), a 2 u 2 square (the "block") stays still (each of its cells has 3 live neighbours), a line of 3 cells turns through 90 degrees about its centre in 1 move (so it is called the "blin-

Fig. 1. Block, semaphore and beehive

DOI: https://doi.org/10.4213/kvant20200502

⟦column⟧

⟦figure⟧

Fig. 2. Five successive positions of a glider flying right and down

king" or "semaphore"), and a 2 u 3 rectangle becomes in one move a "beehive" (another unchanging configuration). The word "game" is not quite accurate here, since all the "player" influences is the initial placement of cells; everything after that no longer depends on him. But it is often very interesting to watch the life of such a "colony of cells". The glider, shown in figure 2, is a configuration that moves right and down at constant speed at an angle of 45 degrees. And another innocent-looking configuration of five cells, the r-pentomino (fig. 3), evolves over 1103 generations. Looking at the r-pentomino, Conway asked the following interesting question: are there infinitely growing configurations? He offered a prize of 50 dollars for the solution of this question, which was received by Bill Gosper, who discovered the glider gun, a configuration that keeps "shooting" gliders. Some time later the creation of the glider gun made it possible to prove that the game of "Life" is Turing-complete: any program that can be run on any computer can be "emulated" with

⟦folio 13⟧

GAMES

OF JOHN

⟦figure⟧

Fig. 9. A position with value 1 2 and the equation for it; an infinite stalk with value 1 3; two infinite stalks with non-real values

zero (that is, one where the player who starts loses). For finite graphs in the game of "hackenbush" the numbers assigned to them are always dyadic rationals. But if one allows infinite "bamboo stalks" (on which, nevertheless, a game always ends in finite time), one can obtain positions to which any real numbers are assigned. Moreover, it turns out that "inside game theory" one can choose games that can be declared "numbers". And it is natural to define operations on them: addition, multiplication and so on. However, among such numbers there will be not only all the reals but also many others. Look at the three right-hand pictures in figure 9. The second of these three games, the infinite blue "bamboo stalk", will correspond to an "infinite number", the ordinal Z. And an infinite stalk in which only the bottom edge is blue corresponds to the "number" 1 Z, its reciprocal. And all this is the surreal numbers invented by Conway, which I have not, however, defined here. One can read about this in the book by Pierre Deornoy [3]; and surreal numbers (already without connection to game theory) were the subject of the article [4] in Kvant as long ago as 1979. To finish the account of the games, one can mention two books by Conway, "On Numbers and Games" and "Winning Ways for your Mathematical Plays", written with Berlekamp and Guy. Both became bestsellers immediately after publication.

Irrationality of the square root of 2 I would also like to recall a very interesting article, written precisely for schoolchildren,

CONWAY

⟦column⟧

by Conway and Shipman [5], where various proofs of the irrationality of the square root of 2 (and of other square roots) are collected. It is truly interesting reading: how one and the same result can be obtained by completely different methods. Of course, the classical proof is mentioned there too, in which it turns out that both numerator and denominator must be even, but it is not the only one. Thus Tennenbaum's proof appears there. Namely, if 2 were rational, one could take the smallest pair of integers p, q such that the area of a square with side p equals the sum of the areas of two squares with side q. But placing two such squares inside a square with side p (fig. 10, left), we see that in that case the area covered twice (which is a square with side 2q p ) equals the uncovered area (which is two squares with side p q each). And we get a contradiction with the minimality of the pair p, q. And Conway noticed that the irrationality of the square root of 3 can be proved in a similar way: it is shown in figure 10 on the right $.^{1}$ Another of the proofs collected in the same article belongs to Miklós Laczkovich: if one expands the brackets in the ex- pression n

2 1, then one gets a number of the form

A 2 B, where A and B are integers. And if 2

⟦figure⟧

Fig. 10. Tennenbaum's proof of the irrationality of 2 and Conway's modification of it for 3

1 There are also similar proofs for

5

and 6: they can be found in the article by A. Spivak "Irrationality of the square roots of 2, 3, 5 and 6" (Kvant, 2010, No. 1).
