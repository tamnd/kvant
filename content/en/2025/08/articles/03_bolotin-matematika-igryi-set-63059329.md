---
id: 2025-8-bolotin-matematika-igryi-set-63059329
issue: kvant_2025_8
year: 2025
number: "8"
title: The Mathematics of the Game "Set"
authors:
  - Болотин А. С.
rubric: osnovnye-stati
page_first: 4
page_last: 8
page_labels: 3, 3, 5
lang: en
source: kvant_digital
extraction: vision
content_sha256: 6760c9d863fc6cba3e29fa3b1b48e2a505bf581b5f4127796e43246a67f5be95
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/2025/08/articles/03_bolotin-matematika-igryi-set-63059329.md
source_content_sha256: d0265d54d4856a81969cd8b480221716b0d69fafca2b1e22e9afd314409d4451
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 3⟧

---
running_head:
folio:
---

The Mathematics of the Game "Set"
A.BOLOTIN

THE CARD GAME "SET" WAS
invented in 1974 by Marsha Falco,
a specialist in population genetics at Cambridge University. She
studied vision defects in cows, gait
disorders in horses, epilepsy in German shepherds. Explaining to veterinarians
the combinatorial questions that arose in
genetics, she used cards with
special symbols. Later
she realised that combining these cards could underlie a game. That is how
"Set" came about.
First we consider the game "Set" itself and
a few elementary combinatorial questions
related to it, and then we move on
to generalisations and open
questions of mathematics connected with the game.
The game "Set" needs a deck of cards. On
each card there are one, two or
three identical figures: diamonds, ovals
or squiggles. All the figures on a card are
coloured blue, red or green and
may have one of three types of fill:
solid, striped and empty.
Figure 1 shows examples of cards

Fig. 1. Examples of cards
from the set. Thus each card
has four attributes: the number of figures,
the shape of the figures, the colour and the fill, each of
which can take three different

DOI: https://doi.org/10.4213/kvant20250801

values. From now on we will write the
attributes of a card in the form
(number, shape, colour, fill).

At the start of the game 12
cards are laid out on the table. The task is to find three
cards that form a set. A set is
a collection of three cards such that in each
attribute they either all coincide or are
all different. For example, the cards
(1, diamond, blue, solid), (2, diamond, red, solid), (3, diamond, green, solid)
form a set, since in the first and
third attributes (number and colour)
they are all different, and in the second and
fourth attributes (shape, fill)
they coincide. When a player finds one,
he takes the three corresponding cards
for himself, and new ones are laid out on the table in their place.
If the players agree that there is no set among the cards laid out, three more cards are laid out from the deck.
The game goes on until
the deck runs out and the players agree
that among the remaining cards on the table there is no set any more. The player who has taken
the most cards wins.

The first natural question is how many
cards are needed for such a game, if the cards are not
repeated. It is also interesting to count
how many combinations of three cards in all
form a set. The following two statements
contain the answers to these questions,
but the reader is first invited to think about them
on his own.

Statement 1. The deck contains
81 cards.

Proof. Each card has
4 attributes, each of which may
take 3 values, so the total number of
cards is $3^4 = 81$.

Statement 2. There are 1080 combinations of 3 cards that form a set.

⟦folio none⟧

---
running_head:
folio:
---

Proof. Consider an arbitrary pair of cards. Note that exactly one card forms a set together with the given pair. Consider an arbitrary attribute. If the first two cards coincide in this attribute, then the third must coincide with them in this attribute too. For example, if the first two cards are red, then the third must be red. If the first two cards differ in this attribute, then the third must differ from each of them in this attribute. For example, if the first card is red and the second is blue, then the third must be green.

Thus any pair of cards extends in a unique way to a set, and any set arises from three pairs. The total number of pairs of distinct cards is $C_{81}^2$, so the number of sets is equal to
$$\frac{C_{81}^2}{3} = \frac{81 \cdot 80}{3 \cdot 2} = 1080.$$
Note that the total number of collections of three distinct cards is
$$C_{81}^3 = \frac{81 \cdot 80 \cdot 79}{3!} = 85320.$$
Then the proportion of sets is $\frac{1080}{85320} = \frac{1}{79} \approx 0,012658$, that is, only one of seventy-nine triples of cards forms a set.

Exercise 1. Let us say that a set has type $(a,b)$ if the cards are completely different in $a$ attributes and completely coincide in $b$ attributes. For example, the triple (1, diamond, blue, solid), (1, diamond, red, solid), (1, diamond, green, solid) has type (1,3), since the cards differ only in colour but coincide in the other attributes. How many sets of each possible type are there? What proportion of all sets does each type make up?

Let us note the following detail: the rules of the game allow that among the 12 cards laid out there may be no set at all. How many cards must be laid out for there to be at least one set guaranteed?

Let us try to find a sufficiently large set of cards among which there is no set. Consider the collection of cards that have either 1 or 2 figures, the figure is either a diamond or an oval, it is coloured either blue or red, and the fill is either solid or striped. There are $2^4 = 16$ such cards in all, since each of the attributes can take only 2 values. Note that among them there are no three forming a set. Indeed, suppose that some three cards form a set. Consider the first attribute; by the pigeonhole principle it coincides for some two cards, but then the third card coincides with them in this attribute too. Arguing similarly for the remaining attributes, we get that the cards coincide in all attributes. But this contradicts the fact that all the cards are distinct. So for a set to be present, it is necessary to lay out at least 17 cards. However, it is still unclear whether 17 cards are enough.

Exercise 2. Check that the cards highlighted in yellow in Figure 2 form a collection in which there is no set.

The exercise just given shows that in fact it is necessary to lay out at least 21 cards. It turns out that this condition

⟦folio 3⟧

---
running_head:
folio:
---

is also sufficient: among 21 cards there are always three that form a set. This fact was proved in 1971 by the Italian mathematician Giuseppe Pellegrino. The proof is hard, however, so we do not give it here.

Note that Pellegrino proved something about the game "Set" even before it was invented! The point is that similar questions had arisen independently in mathematics earlier.

So let us formalise the problem mathematically. Encode each of the values of each attribute by the numbers 0, 1, 2. Then each card can be represented as a vector $\vec{x} = (x_1; x_2; x_3; x_4)$, where $x_i$ take the values 0, 1, 2, with $x_1$ encoding the number, $x_2$ the shape, $x_3$ the colour, $x_4$ the fill. Now we can define the addition of cards. Namely, we add two vectors corresponding to cards coordinatewise, modulo 3:
$$(x_1; \ldots; x_4) + (y_1; \ldots; y_4) = (x_1 + y_1 \pmod{3}; \ldots; x_4 + y_4 \pmod{3}).$$
Subtraction of cards and multiplication of a card by a number are defined similarly.

Statement 3. Prove that the cards $\vec{x}, \vec{y}, \vec{z}$ form a set if and only if $\vec{x} + \vec{y} + \vec{z} = (0; 0; 0; 0)$. Check that this condition is equivalent to each of the following two conditions:
$$\vec{x} + \vec{z} = 2\vec{y} \text{ and } \vec{y} - \vec{x} = \vec{z} - \vec{y}.$$
Proof. Let $\vec{x}, \vec{y}, \vec{z}$ form a set. Consider the first coordinates $x_1, y_1, z_1$. If they coincide, then
$$x_1 + y_1 + z_1 \equiv 3x_1 \equiv 0 \pmod{3}.$$
If they are all different, then
$$x_1 + y_1 + z_1 \equiv 0 + 1 + 2 \equiv 0 \pmod{3}.$$
The argument for the remaining coordinates is similar, so $\vec{x} + \vec{y} + \vec{z} = (0; 0; 0; 0)$.
Conversely, let $\vec{x} + \vec{y} + \vec{z} = (0; 0; 0; 0)$. Consider the first coordinates. Suppose that two of them coincide. Without loss of generality we may assume that $x_1 = y_1$. Then
$$z_1 \equiv 0 - x_1 - y_1 \equiv -2x_1 \equiv x_1 \pmod{3}.$$
that is, all the first coordinates of the vectors coincide. Thus either the first coordinates of the vectors coincide, or among them there are no two equal. The argument for the remaining coordinates is similar. But this condition means precisely that the cards form a set.

The equivalence
$$\vec{x} + \vec{y} + \vec{z} = (0; 0; 0; 0) \Leftrightarrow \vec{x} + \vec{z} = 2\vec{y}$$
follows from the fact that $-1 \equiv 2 \pmod{3}$, and the equivalence
$$\vec{x} + \vec{z} = 2\vec{y} \Leftrightarrow \vec{y} - \vec{x} = \vec{z} - \vec{y}$$
is obvious. The statement is proved.

Note that the last condition means that $\vec{x}, \vec{y}, \vec{z}$ form an arithmetic progression.

Using the statement just proved, we can now easily solve the following exercise.

Exercise 3. During a game the players collected 26 sets. Prove that the remaining three cards also form a set.

Let us now imagine that the cards have not 4 attributes but $n$, where $n$ is some natural number. Then the cards can be represented as vectors $\vec{x} = (x_1; x_2; \ldots; x_n)$, where $x_i$ take the values 0, 1, 2. Let us give a geometric interpretation for the case $n = 2$ (the case of other $n$ can be treated similarly). Mark on the plane 9 points in which each coordinate takes the values 0, 1, 2. Each card thus corresponds to a point of the plane. Statement 3 says that sets in this interpretation are lines that "go modulo 3" (Fig. 3). The geometric interpretation helps us further on as well.

Denote by $r(n)$ the largest size of a collection of cards among which there is no set. Thus above we have already understood that $r(4) = 20$. It is also easy to see that $r(1) = 2$, $r(2) = 4$ (check it!).

Fig. 3. Sets as "lines"

⟦folio 5⟧

---
running_head:
folio:
---

4. Prove that $r(n) \geq 2^n$.
5. Prove that $r(3) \geq 9$.

Using the geometric interpretation, we prove the estimate $r(3) \leq 9$, which together with Exercise 5 gives $r(3) = 9$.

Statement 4. For three attributes the number of cards among which there is no set is at most 9.

Proof. Similarly to the two-dimensional case, consider 27 points in three-dimensional space with coordinates 0, 1, 2 and suppose that $r(3) \geq 10$. Then among the given points there is a set $M$ of 10 points, no three of which lie on one line (that is, do not form a set). Note that our whole space can be partitioned into 3 parallel planes. But since $r(2) = 4$, each of these planes contains at most 4 points of $M$. Then the points of $M$ can be distributed over these planes only according to the partitions $10 = 4 + 4 + 2 = 4 + 3 + 3$.

Let $\alpha_0 - \tau$ be one of these planes on which 2 or 3 points lie (say, $A$, $B$ and, possibly, $C$). Draw through $A$ and $B$ the line $l$. There are exactly three planes $\alpha_1, \alpha_2, \alpha_3$ that intersect $\alpha_0$ in $l$ (Figure 4 gives an example of the arrangement of these planes and of the points $A$ and $B$; make sure that the general case is similar). Together they cover all 27 points.

Since $r(2) = 4$, on each of the planes $\alpha_1, \alpha_2, \alpha_3$, besides $A$ and $B$, there lie at most 2 more points of $M$. It remains to recall that on $\alpha_0$, besides $A$ and $B$, there lies at most 1 more point of $M$. Thus $M$ contains in all at most $2 + (1 + 2 + 2) = 9$ points,

Fig. 4. Four planes passing through a line

a contradiction. Hence $r(3) \leq 9$. The statement is proved.

So we have understood that $r(1) = 2$, $r(2) = 4$, $r(3) = 9$, $r(4) = 20$. At present it is also known that $r(5) = 45$, $r(6) = 112$. Surprisingly, even the value of $r(7)$ has not been computed to this day! This is probably because people are mostly interested in the behaviour of $r(n)$ for large $n$. And since it is hard to compute $r(n)$ exactly, upper and lower bounds are constructed. On the basis of the equality $r(3) = 9$ just established, we obtain an estimate of $r(n)$ that is better than the one in Exercise 4 for sufficiently large $n$.

Let $k = \left[ \frac{n}{3} \right] - целая часть $\frac{n}{3}$, $A = \{\overrightarrow{a_1}, \ldots, \overrightarrow{a_9}\} - множество (построенное в упражнениям 5) из 9 карт с 3 признаками, не содержащие сета. Consider now the following collection of cards with $n$ attributes: split all the attributes into blocks of 3 and in each block put the attributes of some $\overrightarrow{a_i}$. Set the last $n - 3k$ equal to 0. So, for example, if $n = 8$, then the constructed collection consists of cards of the form

$(\overrightarrow{a_i}, \overrightarrow{a_j}, 0, 0)$.

It is easy to see that the constructed collection contains no three cards forming a set, and that it has $9^k$ cards in all. Thus,

$r(n) \geq 9^k = 9^{[n/3]} \geq 9^{n/3-1} = \frac{1}{9} \left( \sqrt[3]{9} \right)^n \approx \frac{1}{9} \cdot 2,08^n$.

It is not hard to check that for $n \geq 56$ the estimate obtained is stronger than the one in Exercise 4. Thus for large $n$ only the quantity $\left( \sqrt[3]{9} \right)^n$ turns out to matter, and the constant $\frac{1}{9}$ plays no role. Therefore, when obtaining estimates one follows only the base of the power.

Using the values of $r(4), r(5), r(6)$ and similar arguments, the estimate obtained can be improved.

Exercise 6. On the basis of $r(4) = 20$, obtain for $r(n)$ a lower bound of order $\left( \sqrt[3]{20} \right)^n \approx 2,11^n$.

⟦folio none⟧

---
running_head:
folio:
---

The best lower bound known at present has order 2,2202^n.
Besides lower bounds, upper bounds are of interest too. As we saw, the lower bounds have order $c^n$, where $c$ is some constant. Of course, the obvious upper bound $r(n) \leq 3^n$ (that is how many cards there are in all with $n$ attributes, each of which takes only three values) has the same form. However, in 1987 the conjecture was put forward that $r(n) \leq c^n$, where $c < 3$. The outstanding mathematician Terence Tao called this conjecture his favourite open problem. One of the first upper bounds obtained looked like this:

$$r(n) \leq \frac{2 \cdot 3^n}{n}.$$

Make sure that this estimate is worse than $c^n$, where $c < 3$. This estimate was improved several times, but only in 2016 was the conjecture mentioned fully proved. The best upper bound known at present has order 2,756^n. The question of the exact behaviour of $r(n)$ remains open to this day.

The problem we have considered is a classical one in additive combinatorics (from the English addition). Informally, additive combinatorics is concerned with the search for connections between combinatorial structure and additive structure; sometimes multiplicative structure (from the English multiplication) is added to this list. These notions are not rigorous, but to understand what is being talked about, let us consider an example.

The set of natural numbers is defined "additively": its first element is 1, each following one is obtained from the preceding one by adding 1. On the other hand, by the fundamental theorem of arithmetic every natural number greater than one can be decomposed in a unique way into a product of primes. Thus in a certain sense the primes form the multiplicative structure of the natural numbers, and the magnitude of each number (the number of additions of one) forms the additive structure. When the additive and multiplicative structures are mixed, difficult problems often result, which mathematicians have been thinking about for many years. For example, the following questions arise:

• Additive questions about multiplicative structure:
  - How does the size of the $n$-th prime $p_n$ behave?
  - What can be said about the difference $p_{n+1} - p_n$ between neighbouring primes?

The first question is connected with the prime number theorem and the Riemann hypothesis, one of the few unsolved Hilbert problems. As for the second question, only in 2013 was the existence of some constant $C$ proved such that for infinitely many pairs $p_{n+1} - p_n \leq C$. It was later shown that $C$ can be taken equal to 246. The well-known twin prime conjecture says that $C = 2$ will do as well.

• Multiplicative questions about additive structure:
  - How to decompose the number $n$ into prime factors?
  - How are the prime factorisations of the numbers $n$ and $n+1$ related?

The first question is connected with the theory of algorithms. At present not a single "sufficiently fast" algorithm for factoring a number into primes is known. However, there is the Agrawal–Kayal–Saxena test, which allows one to check "sufficiently fast" whether a number is prime, and also the "sufficiently fast" quantum (requiring computation on a quantum computer) Shor algorithm for factoring a number into primes. The second question turns out to be connected with the Collatz conjecture, about which Erdős said that mathematics is not yet ready for such problems.

The game "Set" arises as a combinatorial object: we considered cards that have certain attributes taking different values. However, Statement 3 showed that the question of forming a set can be posed in terms of additive structure. On the other hand, we also saw a purely geometric interpretation, in which sets are lines in a certain space.

Such interesting and varied mathematics can hide behind a simple children's game!
