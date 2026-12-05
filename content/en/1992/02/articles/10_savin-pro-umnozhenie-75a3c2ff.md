---
id: 1992-2-savin-pro-umnozhenie-75a3c2ff
issue: kvant_1992_2
year: 1992
number: "2"
title: On Multiplication
authors:
  - Савин А. П.
rubric: kvant-dlya-mladshih-shkolnikov
rubric_sub: «Квант» для младших школьников
page_first: 34
page_last: 37
page_labels: 32-35
lang: en
source: kvant_digital
extraction: vision
content_sha256: 507007e5327b323223c79f9054c066669be0d2a7613354b5f5fdf3119cee9d18
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1992/02/articles/10_savin-pro-umnozhenie-75a3c2ff.md
source_content_sha256: c5362f2d9d06a1695981d9f6b5fbe85e945ea50d076d40731ac4a94a1f25b2b1
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 32⟧

---
running_head:
folio:
---

On Multiplication
Candidate of Physical and Mathematical Sciences
A. SAVIN

Whatever others may say, I found the multiplication table hard going. Of course, "twice two is four" and "five times five is twenty-five" went in easily, but "seven times eight" or "nine times six" would not stay in my head. I worked out the "difficult" products roughly like this: "five times eight is forty, plus twice eight is sixteen, so fifty-six in all." But the teacher demanded fluent answers, and the table had to be "drilled" by rote. I was not the only one who knew this feeling. It is no accident that for hundreds of years schoolchildren in different countries, each in their own language, have called it the "drudgery of multiplication". (Incidentally, among my students, who are physics undergraduates, there are some who know it very shakily.)

In the end I learned the table. Later it turned out that this

was needed not by the teacher but by myself: with its help it became possible to multiply any numbers, and fairly quickly.

So I lived for many years in the complete conviction that numbers cannot be multiplied quickly without the multiplication table. This conviction was reinforced by what I learned about methods of multiplication in India, China, Renaissance Europe...

And then one day I came across the "Russian peasant method of multiplication", which was widespread in Russia two centuries ago, and discovered with astonishment that Russian peasants could multiply numbers without the help of a multiplication table! All they needed was to be able to multiply and divide by two, and to add numbers.

Here is how they did it.

Write one of the numbers on the left and the other on the right, on one line. We divide the left number and multiply the right number by two, and write the results in columns as shown in Figure 1. If at some point we have to divide an odd number by two, we discard the remainder. When only one is left of the left number, we cross out all the rows in which the left number is even. We add up everything that remains on the right. The number obtained is the product of the two numbers we started with!

At first, of course, I did not believe what I had read and carefully multiplied 13 and

Fig. 1. Fig. 2.

⟦folio 33⟧

---
running_head:
folio:
---

17 by the method proposed. The answer came out right: 221. I swapped the numbers and multiplied them again. The answer did not change: 221 again (Fig. 2).

I refused to believe my eyes: it was too much like one of those tricks, like the well-known examples of incorrect operations that give correct results, such as the "cancellation" of fractions shown in Figure 3.

$$\frac{16}{64} = \frac{1}{4}, \frac{49}{98} = \frac{4}{8} = \frac{1}{2}$$

Fig. 3.

But the method turned out to be absolutely correct!

Before reading further, try multiplying a few pairs of numbers in this way, to get used to it and to build up some confidence that it is valid. Have you done so? Now I shall show that this really is a method of multiplication that always gives the correct result.

In the two previous issues of our magazine there were published the articles by I. Yaglom "Number Systems" and "Two Games with Matches", which, among other things, dealt in detail with the binary number system. Every number is written in it with zeros and ones: $32=100\ 000_2, 13=1101_2, 17=10\ 001_2$. The small "tail", the digit 2 attached to the number, shows that the number is written in the binary system. These notations are decoded as follows:

$$32=100\ 000_2=1 \cdot 2^5+0 \cdot 2^4+0 \cdot 2^3+0 \cdot 2^2+0 \cdot 2^1+0,$$

$$13=1101_2=1 \cdot 2^3+1 \cdot 2^2+0 \cdot 2^1+1,$$

$$17=10\ 001_2=1 \cdot 2^4+0 \cdot 2^3+0 \cdot 2^2+0 \cdot 2^1+1.$$

Under each digit of the binary representation of the number 13 write the left

Fig. 4.

column of numbers obtained in multiplying by the "Russian peasant method". Do the same for the number 17 (Fig. 4). Have you noticed the pattern? Yes, yes! If in the binary notation of the number there is a 1 in some place, then under it there is an odd number, and if there is a 0, an even one. Try to prove this.

Let me now reformulate the rule of peasant multiplication. In the right column are written numbers equal to the second factor multiplied by 2 to the power one less than the number of the row in which we write this number. Then the results are multiplied by 1 if the number on the left in the same row is odd, and by zero if it is even. For clarity I suggest adding one more column, in the middle, and writing in it the remainder on division by two of the number standing on the left in the same row (Fig. 5). Thus, in peasant multiplication what is essentially done is to multiply term by term the middle and right columns, and then to add the results obtained. In the example with thirteen and seventeen

Fig. 5.

⟦folio 34⟧

---
running_head:
folio:
---

we get:
$$17 \cdot 1 \cdot 1 + 17 \cdot 0 \cdot 2 + 17 \cdot 1 \cdot 2^2 +
+ 17 \cdot 1 \cdot 2^3 = 17(1 + 0 \cdot 2 + 1 \cdot 2^2 +
+ 1 \cdot 2^3) = 17 \cdot 1101_2 = 17 \cdot 13,$$

or
$$13 \cdot 1 \cdot 1 + 13 \cdot 0 \cdot 2 + 13 \cdot 0 \cdot 2^2 +
+ 13 \cdot 0 \cdot 2^3 + 13 \cdot 1 \cdot 2^4 =
= 13(1 + 0 \cdot 2 + 0 \cdot 2^2 + 0 \cdot 2^3 +
+ 1 \cdot 2^4) = 13 \cdot 10001_2 = 13 \cdot 17.$$

So the Russian peasant method of multiplication is based on representing one of the factors in the binary number system? Is it not simple and beautiful?

Fig. 7.

And how will this method of multiplication work with large numbers, say 567 and 3984? Let us see. At the bottom of Figure 6 the "table" multiplication we are used to is shown. There one has to add fewer numbers, but each of them is obtained in a much more complicated way than in the upper version in the same figure. It turns out that in gaining simplicity of calculation we lose time, so that the usual multiplication is perhaps better after all...

"No!" will say those who are still on bad terms with the multiplication table. "With the peasant method there is no need to cram the table, and that counts for something!" In favour of the multiplication table I shall give this argument: it would perhaps be a nuisance to reach for paper and pen to work out how much 8 pies at 70 kopecks apiece cost, or to rummage in a bag for the exercise book with the "Pythagorean table" on its cover (Fig. 7).

It really is that ancient: more than two thousand years ago the Pythagoreans multiplied numbers with its help. (Recently the Tashkent mathematician A. Azamov noticed a curious property of it: if four numbers of this table are placed at the vertices of a square whose centre is also a number of the Pythagorean table, then the number at the centre of the square is equal to the mean

⟦folio 35⟧

---
running_head:
folio:
---

of the numbers at its vertices. Thus for the numbers marked in Figure 7 we have 42=(25+48+63+32)/4.)

Over the long millennia of the development of mathematics many methods of multiplying numbers have been devised. The Italian mathematician of the late fifteenth and early sixteenth centuries Luca Pacioli in his treatise on arithmetic gives 8 different methods of multiplication. Here are two of them, in my view the most interesting.

In the first, which is called the "little castle", the digits of the upper number (Fig. 8), beginning with the highest, are multiplied in turn by the lower number and written in a column with the necessary number of zeros added, and then the results are added. The advantage of this method over the usual one is that the digits of the highest places are determined right from the start, and this can be important in rough estimates.

The second method has an equally romantic name: "jealousy" (or "lattice multiplication"). A lattice is drawn, and the results of the products are then entered in it (in fact, the necessary entries from the multiplication table). This lattice is a rectangle divided into small squares, each of which is divided

Fig. 9.

by a diagonal (Fig. 9). "Such a lattice resembles the latticed shutters that were hung on Venetian windows, hiding from passers-by in the street the ladies and nuns sitting at the window," writes Luca Pacioli.

Let us multiply the numbers 567 and 3984 by this method. Above the table write one factor, and on the left the other. Then in each cell write the product of the digits of the factors standing in the same row and the same column as that cell. Tens are written in the lower left triangles, and units in the upper right ones. After the table is filled in, the numbers are added along the diagonals drawn, and the result is written to the right of and below the table. This method is computationally simple: the cells of the lattice are filled in directly from the multiplication table, and all that is left for the calculator is addition.

The remaining six methods described by Luca Pacioli, like the first two, are based on the multiplication table. There are many other methods of multiplying numbers using a table, devised at different times and in different countries. But there seems to be no other method than the Russian peasant one that does without it.

Fig. 8.

2*
