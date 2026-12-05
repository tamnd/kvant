---
id: 2025-1-kohas-chto-ne-tak-6ee13bbe
issue: kvant_2025_1
year: 2025
number: "1"
title: What Is Wrong?
authors:
  - Кохась К. П.
rubric: kvant-dlya-mladshih-shkolnikov
rubric_sub: «Квант» для младших школьников
page_first: 39
page_last: 43
page_labels: 37, 38, 40, 41
lang: en
source: kvant_digital
content_sha256: fc7f874e391c3dd24cbced281ec48aa26646b5ddeb9d30f590a042305f4d6db6
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/2025/01/articles/11_kohas-chto-ne-tak-6ee13bbe.md
source_content_sha256: 35078e7e51a0463e1d1db77685bb323f925336a8de6d558b3e38467d90176603
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 37⟧

---
running_head:
folio:
---

What Is Wrong?
K. KOKHAS

– Good evening, esteemed telewatchers, you are watching the programme "What Is Wrong?" I am your host, Gorgulius, science correspondent of "The Very First Channel". In our programme we debunk pseudoscientific myths and popular misconceptions. Our telewatcher typon Kkhu asks: "What is wrong with the formula for the sum of squares?" The question will be answered by the expert in matters of adequacy, the woodpecker Spyatel. Maestro, if you please.
– Hello, friends! I am the woodpecker Spyatel, and I will announce to you why the formula
$$\left(a + b\right)^2 = a^2 + b^2 + 2ab$$
is even more absurd than it may seem. I have a large square room, that is, a square. In it there is a safe and a table. So we have the safe squared, that is, in the room. But by this formula that is the same as the safe squared – yes, so it is, the safe really is squared, that is, in the room, the table squared, that is also there, since the table is also in the room, and finally, besides this, the safe on the table. How would you have us understand this: if you put the safe on the table twice, it will simply crush it twice! Nonsense results!

Attentive teachers or scoundrels will object to me that "2ab" is some simplification, that a subtler view of things suggests it is merely ab + ba, but as you understand, this changes nothing: the table on the safe is already better, it is less traumatic, but one safe on the table still remains!

– Thank you very much, but could you, esteemed woodpecker, finally move on to the answer to the question of our telewatcher typon Kkhu? After all, so far, esteemed Spyatel, your answer has related rather to the formula for the square of a sum than to the formula for the sum of squares.

– Hello again, friends! I am still the woodpecker Spyatel, and beside me, as before, is the pedantic but for some reason popular television Gorgulius of the programme "What Is Wrong?" We are talking about the formula for the sum of squares! So, let us consider attentively the formula
$$\left(a^2 + b^2\right)\left(p^2 + q^2\right) = \left(ap - bq\right)^2 + \left(aq + bp\right)^2.$$
Although... Why should we consider it? It is called the Brahmagupta identity. Everything is clear with it, Brahmagupta has already considered it, so let us instead consider together this formula
$$\left(a^2 + b^2 + c^2 + d^2\right)\left(p^2 + q^2 + r^2 + s^2\right) =
\left(ap + bq + cr + ds\right)^2 + \left(aq - bp + cs - dr\right)^2 +
\left(ar - bs - cp + dq\right)^2 + \left(as + br - cq - dp\right)^2.$$
It is called Euler's "four-square identity". Frankly speaking, a psychedelic formula. Strictly speaking, one ought to ask "And what is right with it?" A rare reader will manage to read this formula to the end. For example, not everyone notices that in the last bracket there is a minus before dp. Few realise whether a minus before cq in the last bracket is really so necessary. But you know, there are still some reserves here, and I would like to lay on the colours a little thicker and heat up the situation, so instead of discussing this formula we had better pass on to the identity for all squares!
– Maestro, you are getting carried away again! I am convinced that our strange telewatcher typon Kkhu, who sent this strange question, is not asking us about these formulas!
– Dear curious lovers of the exact sciences! I am still the woodpecker Spyatel, expert of the programme "What Is Wrong?", with me is Gorgulius with his dreadful manners and his attempts to interrupt, apt and inapt, and we are discussing the oddities of the formula for the sum of squares! So, let us consider the sum of squares
$$1^2 + 2^2 + 3^2 + \ldots + n^2.$$
What is this sum equal to? It turns out that to this question, besides the naive and immediate answer "it is equal to itself", there is a simple and, it would seem, very clear answer:
$$1^2 + 2^2 + 3^2 + \ldots + n^2 = \frac{n(n+1)(2n+1)}{6}.$$

⟦folio 38⟧

---
running_head:
folio:
---

What, then, is wrong with this formula? Well, how shall I put it... By this formula anyone who wishes can instantly find the sum of the squares of the first hundred natural numbers. Or almost instantly... Or of the first hundred and fifteen. Or of the first hundred and fifteen and a half. Or, if one simply cannot bear it any longer, of minus a hundred and fifteen... er... and a half! Not bad, eh? Let us ask ourselves, though it is not clear why: how many squares of natural numbers must be added to obtain -5 as the answer? And, setting up the equation
$$\frac{x(x+1)(2x+1)}{6} = -5,$$
we immediately find the answer: $x = -3$, that is, we must take -3 squares! Strange, is it not?
- Yes, yes, very strange. Something is wrong here.
- Such splendid possibilities this formula offers us. And how is it proved? By induction, of course. If we assume that for $n = k$ this formula holds, that is,
$$1^2 + 2^2 + 3^2 + \ldots + k^2 = \frac{k(k+1)(2k+1)}{6},$$
then to prove the induction step it remains for us only to check that the same formula holds for $n = k+1$:
$$1^2 + 2^2 + 3^2 + \ldots + k^2 + (k+1)^2 = \frac{(k+1)((k+1)+1)(2(k+1)+1)}{6}.$$
And this is now quite simple, because, applying the induction hypothesis, we can transform the sum on the left-hand side as follows:
$$1^2 + 2^2 + 3^2 + \ldots + k^2 + (k+1)^2 = \frac{k(k+1)(2k+1)}{6} + (k+1)^2.$$
Now any patient case, even typon Kkhu himself, will check without great difficulty that the expression obtained equals the right-hand side of formula (1):
$$\frac{k(k+1)(2k+1)}{6} + (k+1)^2 = \frac{(k+1)((k+1)+1)(2(k+1)+1)}{6}$$

and so complete the proof. For the check it is enough to multiply equality (2) by 6 and expand the brackets.

All this is so, but here is a feature to which I would like to draw your attention: in exactly the same way we could prove that the sum of squares is equal to some other expression, for example
$$\frac{(2n^2+1)(2n+3)}{12}.$$
For this, reasoning similarly, instead of equality (2) we check the equality
$$\frac{(2k^2+1)(2k+3)}{12} + (k+1)^2 = \frac{(2(k+1)^2+1)(2(k+1)+3)}{12}.$$
I will not frighten our telewatchers with this check, I will say only that it is one more quite easy exercise in expanding brackets.
- If I have understood you correctly, maestro, in the formula for the sum of squares something is wrong with the right-hand side. That is, when applying the formula we should not fixate on the right-hand side being exactly
$$\frac{n(n+1)(2n+1)}{6},$$ but should be prepared for it to be equal to something else as well, and something completely different! But that is very inconvenient! How will our telewatcher typon Kkhu be able to use this formula at all?
- He will not! And he has no need to use anything! There is no typon Kkhu! I, the woodpecker Spyatel, personally registered under this pseudonym in honour of our telebroadcast and asked this silly question!
- You mean to say... Aaaah!!! Dear telewatchers, it seems that in our programme "What Is Wrong?" everything has gone wrong again!
In today's issue, with the help of our expert the woodpecker Spyatel, the wrong telebroadcast asked a wrong question about a wrong formula and we must wrongly prove this formula. Has anything become clearer from this? Hardly. With you was Gorgulius, you were watching the most stunning and innovatively advanced programme "What Is Wrong?" See you next week!

⟦folio 40⟧

---
running_head:
folio:
---

a solution must exist. It is shown in Figure 5.

The question arises whether the solution is unique in this case. It is not hard to prove that it is not. For example, in the solution shown we can "flip" the upper right $2 \times 2$ square, that is, colour, as it were, the other diagonal of the square. Obviously we then obtain a new solution.

In fact, the appearance of such "chessboard fours" at the vertices of rectangles with sides parallel to the grid, as, for example, in Figure 6, is the single obstacle to uniqueness of the solution. It follows that if a colouring has somehow been constructed in which there are no "chessboard fours", then the solution constructed is the unique solution of the given problem.

It would seem that if we devise a general colouring algorithm, the problem will be completely solved: first we check the condition for existence of a solution, then we construct it according to the algorithm, and then we check the colouring of all vertices of rectangles with sides parallel to the grid, in order to obtain information about uniqueness of the solution.

Such an algorithm does indeed exist. However, it is not simple at all and we will not set it out here (a description of the algorithm can be read, for example, in [1]). Let us stop at the fact that it exists and works "quickly" in a certain sense.

The problem we have just considered arises in discrete tomography, which is applied, for example, in image processing, medicine and even in questions of information security. The problem has a fairly natural origin: in effect it concerns "X-rays" that shine through some object and yield at the output only certain projections, while it is necessary to reconstruct the structure of the object itself.

Exercise 2. Does the discrete tomography problem shown in Figure 7 have a solution, and is it unique (if it exists)?

Let us return to the problem proposed by the artificial intelligence. Is there an algorithm for solving it? There is, of course: at the least, one can simply go through all possible cases. However, we are rather interested in the question whether there is a "fast" algorithm.

The point is that there are problems that can be solved "quickly"; these are said to be problems of class P; and there are those that can be checked "quickly"; these are assigned to class NP (strict definitions of these notions can be read, for example, in [2]). It is clear that if a problem can be solved "quickly", then it can be checked "quickly", simply by looking at its "quick" solution. Therefore every problem in class P also lies in class NP. But whether every problem in class NP lies in class P is still unknown. Most people nevertheless believe that NP contains sufficiently hard problems that cannot be solved "quickly".

The theory of algorithms introduces a strict definition of a "fast" algorithm, but an intuitive understanding is enough for us. To make it a little clearer what problems we are speaking of, let us consider some examples.

Let, for example, two integers be given. We must find their greatest common divisor. We can use the Euclidean algorithm. At each step we replace the larger of the numbers by the difference of the written numbers. As soon as the numbers become equal, we stop. The number obtained is the greatest common divisor. This problem lies in P.

⟦folio 41⟧

МАТ Е МАТИ ЧЕС КИ Й

Consider another example. Let there be some multiset (a set in which elements may repeat) of integers M and some number S. We must check whether M contains a subset of numbers whose sum is S. No fast algorithms for finding the required subset are known so far. Thus it is not known whether this problem lies in P. However, we can say for certain that the problem lies in NP. If we are given some set of numbers, we need only make sure that we have not been deceived and that we were indeed given a subset of M, and also that the sum of the numbers given to us equals S. Since a solution can be checked quickly, the problem lies in NP. There is, besides, the class of NP-complete problems, that is, the class of the "hardest" NP problems. If a "fast" algorithm is found for solving even one of them, this will automatically mean that a "fast" algorithm exists for every NP problem. And the problem we have considered is precisely NP-complete. Note that the problem of finding a subset of M with sum S is in essence a special case of the game invented by the artificial intelligence. It is simply that here the game is played on a board one of whose sides is equal to 1. Thus, if a good algorithm does exist, it will most likely be hard for a human to guess it, let alone for a modern artificial intelligence. All that remains is to go through the variants in some way. Such problems are often NP-complete. Sudoku, for example, is also among them. So one can be sure that when a new level is generated the numbers on the board appear at random and the "solution" is also chosen at random. Therefore it is likely that some level will have more than one correct combination, and this is, of course, not very good. For then, in solving, one will at some moment have to act at random. Let us sum up our reasoning with the remark that artificial intelligence should be used with (human) sense, and one should not rely on its flawlessness. Yet it is splendid that it can give a thinking person so much food for thought. Im-

К РУЖ ОК

⟦column⟧

agine how many generalisations can be devised on the basis of this game! In conclusion we note that the game under discussion had been invented earlier (see [3]). So it is still not known whether the artificial intelligence really generated such rules itself or made use of existing material after all.

Exercises

3. In the discrete tomography problem the only obstacle to uniqueness of the solution was the existence of "chessboard fours". Give examples of obstacles to uniqueness of the solution that may arise in solving the problem proposed by the artificial intelligence. 4. Is the solution of the problem proposed by the artificial intelligence unique (Fig. 8)?

⟦figure⟧

Fig. 8

References

1. H.J.Ryser. Сombinatorial properties of matrices of zeros and ones. – Canadian Journal of Mathematics, 2010, n. 9, p. 269–275. 2. D.V.Musatov. Computational Complexity. – MIPT, 2016. 3. https: www.digitaltrends.com gaming sumplete-chatgpt-ai-game-design-ethics
