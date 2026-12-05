---
id: 2025-5-6-knop-ispyitaniya-dlya-barona-m-04e602e3
issue: kvant_2025_5-6
year: 2025
number: 5-6
title: Trials for Baron M.
authors:
  - Кноп К. А.
rubric: matematicheskiy-kruzhok
rubric_sub: Математический кружок
page_first: 40
page_last: 44
page_labels: 39-42
tag: YMZW
lang: en
source: kvant_digital
extraction: native
content_sha256: 6d2105ddc0357f78447bb70ee126fecacd1a83f3afed09a9541f733c9ba21d22
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/2025/05-06/articles/10_knop-ispyitaniya-dlya-barona-m-04e602e3.md
source_content_sha256: 069d1017a43ad05b130d418c549c5b7ac2d694a92e2defff7a0e303d652dd9d1
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio none⟧

MATHEMATICAL CIRCLE

Trials for Baron M.

K. KNOP

IN THE MOST STANDARD PLOT of weighing problems there is a balance (or some other instrument) and some information about unknown objects (coins) is given. For example, it is said how many of them are «counterfeit» coins, and whether they are lighter than the genuine coins (or it is said that they may be not only lighter but also heavier). However, there is a separate class of problems in which a most powerful tool is added to all this: an entirely honest expert, Baron M., who knows everything necessary about all the coins. The main difficulty is that the baron must rigorously prove all the information known to him by means of weighings. And since the balance is the traditional symbol of Themis, the second character in such problems is a judge. The judge knows part of the information from the statement of the problem, but not all the information known to the expert. What trials lie ahead of the baron in such proof exercises? What mathematics stands behind this? Without claiming to cover all possible problems, let us dwell on some of them.

DOI: https://doi.org/10.4213/kvant20250504

⟦column⟧

Trial 1. Uninteresting Baron M. has 12 coins. Half of them have a mass of 4 g, and the other half 5 g. The judge knows this information but does not know which coins weigh how much. Can the baron prove to the judge the mass of each coin in one weighing? Hint. All the light coins together weigh 24 g, and five heavy ones 25 g. Trial 2. Scarcely interesting Baron M. has 6 coins of 4 g, 5 coins of 5 g and 4 coins of 6 g. How can he prove to the judge the mass of each coin in one weighing? Hint. Exactly 24 g must be placed on each pan of the balance. Trial 3. Eight weights, one weighing The baron presented 8 weights to the court. He knows the mass of each weight, and the judge knows only that the masses of the weights are the consecutive integers from 1 to 8. The baron is allowed to demonstrate only one weighing. How can he prove to the judge the mass of some one weight? Let us give the floor to the expert, Baron M. – Your honour, I place 5 weights on the left pan of the balance and two on the right. You see that the balance is in equilibrium? So the mass of my 5 weights is the same as that of the other two. But the mass of any two of the available weights is at most 7 + 8 = 15 g, and of any five weights at least 1 + 2 + 3 + 4 + + 5 = 15 g, so equality is possible only when each pan has exactly 15 g, that is, on

⟦folio 39⟧

MATHEMATICAL

the left pan there really lie the weights of mass 1 to 5 g, and on the right the weights of 7 and 8 g. And this means that the single unweighed weight must have a mass of 6 g! Trial 4. Six weights, two weighings The baron presented 6 weights to the court. He knows the mass of each weight, and the judge knows only that the masses of the weights are the consecutive integers from 1 to 6. How should the baron perform two weighings in order to prove to the judge the mass of each weight? The baron proposed these two weighings: 1 + 2 + 3 = 6, 1 + 6 < 3 + 5. Why are the results of these two weighings a proof? In the judge's place we must make sure that no non-identity permutation of the numbers 1, 2, 3, 4, 5, 6 can give the same two results. Let us analyse. The first weighing says that the mass of one of the weights is the same as that of three other weights together. But the mass of the three smallest weights is not less than 1 + 2 + 3 g, and of the largest weight not more than 6 g. Equality is attained only when the 6 g weight lies on the right pan, and the weights 1, 2, 3 g lie on the left in some order. Thus the outcome of this weighing allows the judge to distribute all the weights into three sets {1, 2, 3}, {6} and the remainder {4,5}. Permutations are now possible only within each set, but not between sets. And what happens in the second weighing? On the left pan of the balance is the 6 g weight (already determined) and one of the weights of the first set, and on the right one weight each from the first and the last sets. The left pan is lighter. So what? Shall we go through all the remaining variants? No. Again we apply an analysis based on inequalities: on the left pan there is not less than 7 g, because it holds the sum of the masses of weight 6 and one of the weights 1–3. On the right pan there is not more than 8 g, because it holds the sum of the masses of one of the weights 4–5 and one of the weights 1–3. So the right pan can be heavier than the left only in the case when it holds 8 g and the left 7 g. In other words, the mass of the unknown weight on the left pan is 1 g, and the masses of the weights on the right pan are 3 g and 5 g (it is clear which has which mass, because they are from different sets!). So the masses of the weights 1, 3, 5 are already proved. But then

CIRCLE

⟦column⟧

the masses of the other two are also proved, since they remain the only unidentified ones in their sets. Problem 1. How can one prove to the court in two weighings the correctness of the masses for such a set of eight weights: 10, 20, 25, 30, 35, 201, 203, 207 g? Trial 5. Nine weights, two weighings. An estimate This time the baron has as many as 9 weights whose masses are known to him. Does there exist a set of weights for which he can prove their masses to the judge in two weighings? The baron's speech in court will long be remembered by all lovers of logical reasoning. – Your honour! You have set me not merely a difficult task – no, it is not difficult. It is unsolvable! Let us imagine what I could do now. I place some weights on the balance, weigh, and we look at the result. Then we do the same with another set of weights. In other words, to each of the weights I assign a two-digit «label» from 00 to 22, showing in which weighing I placed it on the left pan (1), on the right (2), or did not use it (0). For the results of the weighings to prove the mass of each weight, all the labels must be distinct, for two weights with the same labels are indistinguishable. So my weighings must be as follows (I indicate the labels of the weights, not their masses!): 10 11 12? 20 21 22, 01 11 21? 02 12 22. But let us look at the possible results. If the result of the weighings is two equilibria, then under the pairwise exchange of weights 10 with 01, 20 with 02 and 12 with 21 the first weighing «turns into» the second, and vice versa. In other words, we shall not be able to determine unambiguously which weight corresponds to which of the labels. The same exchange of weights preserving the results occurs for two identical inequalities. Further, if two different inequalities have resulted, one can consider the pairwise exchange of 01 with 20, 10 with 02 and 11 with 22: both inequalities are preserved, and again we shall not be able to identify the mass. If in the first weighing there was equality and in the second one of the inequalities, an analogous effect is given by the exchange of 10 with 20, 11 with 21 and 12 with 22. And finally, if there was equilibrium only in the second weighing, then

⟦folio 40⟧

KVANT 2025/No. 5–6

the exchange of 01 with 02, 11 with 12 and 21 with 22 applies. Thus for all possible outcomes we have no way of identifying all nine coins with certainty. Problem 2. If instead of a pan balance Baron M. had a spring scale (with a pointer), could Baron M. prove to the court the mass of each weight in three weighings? Trial 6. Forty-five weights, two weighings. «Divide and rule» At the next session the judge was taken aback: Baron M. had dragged in a whole box of weights. The inventory of the box, certified by the court secretary, stated that there was one weight of mass 9 g, two weights of 8 g each, three weights of 7 g each, ..., nine weights of 1 g. «How many weighings do you need to prove all this?» asked the judge. – «Only two», answered Baron M. with the dignity of a nobleman. How should he proceed? The secret of the baron's manipulations is very simple: k weights of mass (10 – k) g each are equal in mass to (10 – k) weights of mass k g each. Therefore if on one pan of the balance one places 9 + 8 + 7 of the lightest weights, and on the other 1 + 2 + 3 of the heaviest, the balance will be in equilibrium, and this allows the baron to divide all the weights into three sets {1, 2, 3}, {4, 5, 6} and {7, 8, 9}. Similarly, if in the second weighing one weighs 9 + 6 + 3 weights of masses 1, 4 and 7 g against 7 + 4 + 1 weights of masses 3, 6 and 9 g respectively, then equality in this weighing allows one to establish exactly the masses of all weights within all the sets (2, 5 and 8 are established by elimination, in the same way as 2 and 4 were determined in the problem about six weights). Problem 3. Does there exist a set of an even larger number of weights for which Baron M. could prove to the judge the masses of all the weights in two weighings? Trial 7. Three weighings, 19 weights. The trans-inequality When the judge and the baron met next, the baron had in his hands a whole set of weights, and the inventory attached to it certified that these were weights of mass from 1 to 19 g, one of each mass. «I give you just three weighings, dear baron!» proclaimed the judge, striking the table with his gavel. The baron silently wrote on each weight a number from 1 to 19 (which most probably

⟦column⟧

was meant to denote its mass), laid before him a sheet on which the numbers 12, 7 and 3 were written, bowed, and set about the weighings:

1 + 2 + 3 + 4 + 5 + 7 + 8 + 10 + 13 = = 16 + 18 + 19,

1 + 2 + 3 + 6 + 9 + 11 + 16 = = 8 + 10 + 13 + 17,

1 + 4 + 6 + 8 + 12 + 18 = = 3 + 7 + 11 + 13 + 15. The judge and all the others present watched the baron with bated breath, but understood nothing at all. At last the judge could not bear it: – What are you doing, baron? Until now you at least looked like a sensible man – you put the heaviest weights on one pan of the balance, the lightest on the other. How do you intend to prove anything to us? – Your honour! Let us carry the experiment to the end. For this, – here the baron turned his gaze to the sheet, – let us multiply all the numbers in the first equality by 12, in the second by 7, and in the third by 3, and add all this together. – Having said this, the baron began slowly to write out the expression

$22 m_{1} 19 m_{2} 16 m_{3} 15 m_{4} 12 m_{5} 10 m_{6} 9 m_{7} 8 m_{8} 7 m_{9}^{5} m_{10}^{4} m_{11} 3 m_{12} 2 m_{13}^{3m} 15 5 m_{16} 7 m_{17} 9 m_{18} 12 m_{19}$.

– You, of course, cannot know the mass of the weight I called «1», just as all the other masses. But you see that on the left-hand side of the equality the coefficients decrease monotonically. According to the $транснеравенству^{1}$, the least possible value of the left-hand side is

22  1 19  2 16  3 15  4 12  5 10  6 9  7 8  8 7  9 5  10 4  11 3  12 2  13 634.

1 More about the trans-inequality (rearrangement inequality) can be found, for example, in the book by A. V. Arbit «Inequalities and the Main Methods of Proving Them» (supplement to the journal «Kvant» No. 3 for 2016) or in the book «Elements of Mathematics in Problems. Through Olympiads and Circles to a Profession», edited by A. A. Zaslavsky et al.

⟦folio 41⟧

MATHEMATICAL

However, on the right-hand side the coefficients increase monotonically, so its greatest possible value is

12  19 9  18 7  17 5  16 3  15

634.

As in the previous problems, equality means that all the equalities $m_{i} i$ are attained simultaneously. – Yes, I see that you are right again, dear baron! Problem 4. The masses of how many weights could Baron M. prove if four weighings were allowed instead of three? The next three trials fell to the baron in one and the same case, so we have not numbered them differently. Trial $8-1.^{2}$ Eighteen coins of two masses. A system of inequalities It seemed that no tricks with weighings could surprise the judge any more. But... the baron presented 18 coins about which the judge knew only that some of them have a mass of 10 g each and the rest 11 g each, and undertook to prove this in only three weighings. – But how, baron?! Very well, in one weighing you will manage to prove to me one heavy coin and one light one. In the next weighing, if you add two heavy ones to the light pan and two light ones to the pan with the heavy coin, the result of the weighing will change, and so you will be able to prove the mass of 2 more heavy and 2 more light coins. In the third weighing, another 4 + 4, in all 7 heavy and 7 light. But you have not 7 but 9 of each kind! – There is nothing impossible here, your honour! Let us only first lay out the coins in piles. Into the first two piles I shall put 2 coins each and shall prove that in one of them lie 2 heavy ones and in the other 2 light ones (I denote them «2h» and «2l»). Into the next two, 3 coins each («3h» and «3l»), and into the last two, 4 each («4h» and «4l»), and I make the following weighings: 2h + 3l < 2l + 3h, 3h + 4l < 3l + 4h, 4h + 2l + 3l < 4l + 2h + 3h.

2 In the simple case of 14 coins this problem was offered at the VII All-Union Olympiad, and was also included in the «Kvant Problem Book» (M212). The author of the problem about 18 coins and of the following problem about 12 + 12 coins is S. Tokarev.

CIRCLE

⟦column⟧

– Yes, baron, I see the results of the weighings. But what exactly do they prove? – You are too impatient, your honour. I shall need just a little algebra. Let x be the difference in mass between the piles «2h» and «2l», and y and z the differences between the piles «3h» and «3l» and «4h» and «4l» respectively. That is not too difficult, is it? – No. Continue! – Next, x, y, z are integers. The first weighing showed that x < y, the second that y < z, and the third that z < x + y. Is it clear why? – Yes. – Let us replace the strict inequalities between integers by non-strict ones: x 1 d y, y 1 d z, z 1 d x y. I want to derive from this that x = 2, y = 3, z = 4. As soon as this is proved, it will be clear that the mass of each pile is exactly as I assert, for the difference between the masses of a pair of coins does not exceed 1, and hence for two pairs the difference is always at most 2, for three pairs at most 3, and for four at most 4, and equalities are attained only when in some piles there are only heavy coins and in the others only light ones. Correct? – Agreed. – Well, let us multiply the first inequality by 2, the second by 4, the third by 3, and add everything. We get 9 d x y z. This in effect means the simultaneous fulfilment of the equalities x = 2, y = 3, z = 4. That is all, your honour! Trial 8-2. Two dozen coins. Another system of inequalities About the next 24 coins presented by the baron, the judge knew that 12 of them have a mass of 10 g each and the other 12 a mass of 11 g each. But the indefatigable baron again proved the mass of each coin in only three weighings! How? Let us follow carefully the baron's reasoning in the previous solution. At first he laid the coins out in piles, and then considered the difference in mass between piles, proving that for each pile this difference is equal to the number of coins in it. From this, of course, everything necessary follows. So let us look at once at what changes in the values of the quantities x, y, z if the total number of coins is now 24, and the inequalities

⟦folio 42⟧

KVANT 2025/No. 5–6

x < y, y < z, z < x + y are to be proved by means of weighings? It is clear that in this problem x y z d 12, and the baron's aim is to prove equality in the last inequality. More precisely, the baron must show that x = 3, y = 4, z = 5, that is, divide the coins into piles of precisely these sizes. Unfortunately the system of inequalities given has a non-unique solution – for example z = 5, y = 4, z = 2 with sum 11 is also suitable. How could the baron act if his previous solution does not work? It turns out that the baron acts in exactly the same way anyway! For if the total mass of all the coins is even, then the quantity x + y + z must be even too, and so cannot be equal to 11. For example, one can proceed in the spirit of the previous replacement of strict inequalities by non-strict ones: x 1 d y, y 1 d z, z 2 d x y. In the last inequality 2 appeared instead of 1 because in it all the coins with even total mass 12 11 10 are laid on the balance, and if one pan outweighed, the difference between the pans is not less than 2. Now if we multiply the first by 2, the second by 4 and the third by 3, then after summation we obtain x y z t 12, as required. Trial 8-3. Twice thirty coins, 4 weighings How many coins could the baron present (with proof) if he were allowed to make four weighings instead of three? It is clear, for example, that from the previous solutions a method for 20 + 20 coins follows immediately: in the fourth weighing the baron places on one pan of the balance 9 coins already identified as light and 11 unknown ones, and on the other 9 identified heavy ones and 11 unknown ones. If the first pan turns out heavier, then the 11 unknown coins on it must be heavy, and the 11 unknown coins from the other pan light, because the unknown heavy coins number only 20 – 9 = 11, and if they were distributed on different pans, the balance would be in equilibrium. Can one do more? Yes, quite. Let us show a method for 30 + 30 coins, for which they must be divided into piles 3 + 3, 7 + 7, 9 + 9 and 11 + 11. Each pair of piles with equal numbers is placed on different pans of the balance, and if the differences of their masses

⟦column⟧

are x, y, z, t, then weighings are performed demonstrating that the system of inequalities z < x + y, x + y < t, t < x + z, x + t < y + z holds. As in the arguments of the previous problems, the strict inequalities here can be replaced by non-strict ones, and in the last inequality the minimum possible difference of the parts will be 2: x y z t 1, t x z t 1, x z t t 1, y z x t t 2. If now we multiply the first by 8, the second by 10, the third by 6, the fourth by 3, and add everything, we obtain the inequality x y z t t 30, which proves everything necessary. Remark. The sequence of values (10 + 10 and 30 + 30) found by the baron in trials 8-1 and 8-3 does not, of course, end at four weighings. It is known (proved by computer search) that it continues: 114 + 114 for five weighings and 454 + 454 for six (https: oeis.org A280432). This sequence is closely connected with such an algebraic construction as Hadamard matrices. As we saw in the examples, weighing problems in which an expert takes part are much less combinatorial (in spirit and content) and much more algebraic than the classical problems of finding counterfeit coins. But they contain far more undisclosed secrets – for example, for almost none of the hard problems from the last trials has it so far been possible to prove without exhaustive search not only exact (upper) bounds but even bounds close to the exact ones.
