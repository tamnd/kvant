---
id: 1970-8-beskin-beskonechnyie-tsepnyie-drobi-b9f97985
issue: kvant_1970_8
year: 1970
number: "8"
title: Infinite Continued Fractions
authors:
  - Бескин Н. М.
rubric: osnovnye-stati
page_first: 12
page_last: 22
page_labels: 10, 11, 12, 13, 15, 16, 17, 19, 20
lang: en
source: kvant_digital
extraction: vision
content_sha256: 8e540d099c7441d93aae6802e0750e2546f2fb2b2f5ac9e85a782096c347ecc1
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1970/08/articles/06_beskin-beskonechnyie-tsepnyie-drobi-b9f97985.md
source_content_sha256: 2100604db4c5c37f7e3f02682bc2730780d0993b2ceed68db8db1c5cc750d2c5
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 10⟧

---
running_head:
folio:
---

continued
fractions

N. M. Beskin

10

⟦folio 11⟧

1. Introduction

1. Statement of the problem.
In the preceding article («Kvant», No. 1) the problem of representing any real number by a continued fraction was outlined. However, it was not solved. Setting out on the further road, let us give ourselves an account of what has been done and what remains to be done.

The problem consists of two parts.

First part. To indicate a method by which every real number $\alpha$ is assigned a continued fraction. Such a method was indicated in the form of a process in which two steps alternate (see «Kvant» No. 1, p. 21).

If the number $\alpha$ is rational, the process terminates and a finite continued fraction is obtained. If $\alpha$ is irrational, the process turns out to be infinite and generates an infinite symbol

$$\alpha \sim [a_0; a_1, a_2, \ldots]$$

(1.1)

The first article already contained examples as well. Let us give some more geometric problems of this type.

Example 1. In an isosceles triangle with apex angle 108°, express (in the form of a continued fraction) the ratio of the base to the lateral side.

In triangle $ABC$ (Fig. 1) the angles are 108°, 36°, 36°. We lay off $BB_1 = b$ (clearly $b$ fits into $a$ once, because $a < 2b$).

We have

$$\frac{a}{b} = \frac{BC}{BB_1} = \frac{BB_1 + B_1C}{BB_1} =$$

$$= 1 + \frac{B_1C}{BB_1} = 1 + \frac{1}{x_1},$$

$$x_1 = \frac{BB_1}{B_1C} = \frac{AC}{B_1C}.$$

But triangle $B_1AC$ is similar to the original triangle $ABC$ (count the angles). In the first formula we determined the ratio $\frac{a}{b}$ of the base to the lateral side. In the second we again face the same problem: $x_1$ is the ratio of the base to the lateral side in a triangle with the same angles. If after the first step we return to the initial position, the process will have no end. One can write

$$\frac{a}{b} \sim [1; 1, 1, \ldots].$$

(1.2)

It is easy to prove that

$$\frac{b}{a} \sim [0; 1, 1, \ldots]^*.$$

(1.3)

Example 2. Express the ratio of the side of a regular decagon inscribed in a circle to the radius.

*) See Problem 4 at the end of the article.

⟦folio 12⟧

In Figure 2 $O$ is the centre of the circle, $AB=a_{10}$, $AL$ is the bisector of angle $A$. Clearly $AB=AL=OL$:
$$\frac{a_{10}}{R} = \frac{AL}{OA}.$$
But triangle $LOA$ has the same angles as the triangle in Figure 1. Hence,
$$\frac{a_{10}}{R} \sim [0; 1, 1, \dots].$$
Example 3. Express the ratio of the diagonal to the side.
This example is more complicated than Example 1. There after one step we return to the initial position, and here after two steps (Fig. 3).

Initial position: one must lay off the side along the diagonal. It fits once (Fig. 3). We have
$$\frac{d}{a} = \frac{CA}{CB} = \frac{CB_1 + B_1A}{CB} = 1 + \frac{1}{x_1},
$$
$$x_1 = \frac{CB}{B_1A} = \frac{AB}{AB_1}.$$
Construct $B_1B_2 \perp AC$. Then $BB_2 = B_1B_2$ (prove it yourself). Complete the triangle $AB_1B_2$ to a square (only for visualisation, this is not needed for the proof). Now lay off $AB$, along $BA$. Laying it off once, we get $BB_2$. What remains is $B_2A$. We must continue laying off $AB_1$ along $B_2A$, but this is precisely the initial position: laying off the side of a square along the diagonal. Hence the process is infinite, that is,
$$x_1 = 1 + \left(1 + \frac{1}{x_1}\right) = 2 + \frac{1}{x_1},$$

$$\frac{d}{a} \sim [1; 2, 2, \dots].$$
$$\frac{a}{d} \sim [0; 1, 2, 2, \dots].$$
But we seem to have been carried away by interesting examples. Let us return to the statement of the problem.

Second part. To indicate a method by which every continued fraction is assigned a real number $\alpha$. If this continued fraction was obtained by expanding the number $\alpha$, the method sought must lead to this very number $\alpha$.

The second part of the problem has so far been solved only for finite continued fractions. A finite continued fraction can be «collapsed», that is, represented as an ordinary («two-storey») fraction. With an infinite continued fraction this cannot be done. The infinite continued fraction (1.1) is so far only a symbol. It can be regarded as a pattern or an ornament, but it has no meaning. This is why in formulas (1.1)—(1.6) we write the sign of correspondence and not the sign of equality. For example, formula (1.6) expresses that if the process of expansion into a continued fraction is applied to the ratio $\frac{a}{d}$, the result is $[0; 1, 2, 2, \dots]$.
But one cannot assert that the left-hand side is equal to the right-hand side, because the right-hand side is so far not a number.

To assign a meaning to the symbol
$$|a_0; a_1, a_2, \dots|$$
is the aim of the present article.
But a long road leads to this aim.
2. The principle of nested segments. It is assumed that the reader is in some form familiar with the theory of real numbers, that is, knows how irrational numbers are introduced and what an infinite decimal fraction is.
Let us recall the principle of nested segments *), which is important for what follows.

*) From the brief exposition that follows this subtle principle can hardly be thoroughly mastered. We suppose that the reader was familiar with it earlier. If not, we advise reading, for example: N. Ya. Vilenkin and S. I. Shvartsburg, Mathematical

⟦folio 13⟧

If on a line an infinite sequence of segments $[a_1, b_1]$, $[a_2, b_2], \ldots, [a_n, b_n]$ is given, possessing two properties:

1) each following segment lies within the preceding one,
$$a_n \leq a_{n+1} < b_{n+1} \leq b_n;$$

2) the lengths of the segments tend to zero as $n \to \infty$, then there exists a point x, and a unique one, which belongs to all these segments.

Remark 1. The segment $[a, b]$ contains all points of the line lying between $a$ and $b$, and also the points $a$ and $b$. The interval $(a, b)$ contains only the points between $a$ and $b$, but does not contain the endpoints. Thus the segment $[a, b]$ contains two extra points compared with the interval $(a, b)$.

Remark 2. The second property means: if any number ε strictly greater than zero is fixed, then in the given sequence there is a segment of smaller length, that is, there is a number $n$ such that $a_n b_n < \epsilon$ (the symbol $a_n b_n$ denotes the length of the segment $[a_n, b_n]$). Of course, all segments with numbers greater than $n$ will also be smaller than $\epsilon$.

The principle of nested segments expresses the continuity of the line. Wherever these segments contract, a point is always found on the line. If even one point is removed from the line, then for the remaining set of points this principle is no longer true. Let us remove, for example, the point O from the number axis and consider the set of segments

$$[-1, 1], \left[-\frac{1}{2}, \frac{1}{2}\right], \left[-\frac{1}{3}, \frac{1}{3}\right], \ldots, \left[-\frac{1}{n}, \frac{1}{n}\right], \ldots$$

analysis (a textbook for grades IX—X of secondary schools with a mathematical specialisation), Moscow, «Prosveshchenie», 1969, ch. 1, p. 31.

*) These will not be segments of a line: each has a puncture inside. They are segments of the set under consideration, consisting of two rays. The segment $[-1, 1]$ contains the endpoints $-1$ and $1$ and all intermediate points of the given set.

There is no point belonging to all of them: they contract to an empty place.

For brevity of statement, points of the number axis are customarily identified with the corresponding numbers: one says «the point x» and «the number x» without making a distinction.

The real numbers fill the whole number axis without gaps, that is, there is a one-to-one correspondence between real numbers and points of the number axis. Therefore the principle of nested segments is valid also for the set of real numbers. For the set of rational numbers it is false.

II. Properties of convergents

To solve the problem posed in the first part, we need to study the properties of convergents in more detail.

3. The law of formation of convergents. Folding up the continued fraction after each partial quotient, we obtain a sequence of rational numbers

$$\alpha_0 = \frac{p_0}{q_0} = \frac{a_0}{1},$$

$$\alpha_1 = \frac{p_1}{q_1} = [a_0; a_1] = a_0 + \frac{1}{a_1} = \frac{a_1 a_0 + 1}{a_1}$$ and so on.

Moreover. This applies equally to finite and infinite continued fractions. Although the meaning of an infinite continued fraction is so far unknown to us, the meaning of the numbers $\alpha_0, \alpha_1, \ldots$ is quite clear.

Let us agree that by the zeroth and first convergents we mean only those forms that are written in the right-hand sides of the last formulas. This means that we definitely fix the numerators and denominators of these fractions, taken separately:

$$p_0 = a_0, p_1 = a_1 a_0 + 1,$$

$$q_0 = 1, q_1 = a_1.$$

For example, for the continued fraction $[2; 3, 1, 6] \alpha_1$ can be written

⟦folio 15⟧

First the whole first row and the first two columns are filled in. The further filling of the table proceeds by the following scheme:

| $a_{n-2}$ | $a_{n-1}$ | $a_n$ |
| :--- | :--- | :--- |
| $p_{n-2}$ | $p_{n-1}$ | |

1) multiply the column $\left| \frac{p_{n-1}}{q_{n-1}} \right|$ by $a_n$,

2) add the preceding column to the column obtained.

It is recommended to use the same scheme if the value of the whole continued fraction is required: the last column $\left| \frac{p_s}{q_s} \right|$ will suffice for the answer.

Practise filling in the table yourself for the continued fraction [0; 3, 14, 1, 2, 5]

| 0 | 3 | 14 | 1 | 2 | 5 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 0 | 1 | 14 | 15 | 44 | 235 |
| 1 | 3 | 43 | 46 | 135 | 721 |

4. The difference of neighbouring convergents. The step from the $n$th convergent to the next is represented by the $n$th difference and denoted $\Delta_n$:

$$\Delta_n = \frac{p_{n+1}}{q_{n+1}} - \frac{p_n}{q_n} = \frac{p_{n+1} q_n - p_n q_{n+1}}{q_n q_{n+1}} = \frac{D_n}{q_n q_{n+1}},$$

where $D_n$ denotes the numerator

$$D_n = p_{n+1} q_n - p_n q_{n+1}.$$

Let us lower the indices of $y$ $p_{n+1}$ and $q_{n+1}$ according to formulas (3.2):

$$D_n = \left( p_n a_{n+1} + p_{n-1} \right) q_n - p_n \left( q_n a_{n+1} + q_{n-1} \right) = -\left( p_n q_{n-1} - p_{n-1} q_n \right).$$

The expression in brackets is of the same type as (**), but all indices are smaller

by one. Hence it represents $D_{n-1}$:

$$D_n = -D_{n-1}.$$

This recurrence relation allows us to lower the index to zero:

$$D_n = -D_{n-1} = D_{n-2} = -D_{n-3} = \dots = (-1)^n D_0.$$

For complete success it remains to compute $D_0$ directly:

$$D_0 = p_1 q_0 - p_0 q_1 = (a_1 a_0 + 1) \cdot 1 - a_0 a_1 = 1.$$

Consequently,

$$D_n = p_{n+1} q_n - p_n q_{n+1} = (-1)^n,$$

(4.1) and by formula (*)

$$\Delta_n = \frac{p_{n+1}}{q_{n+1}} - \frac{p_n}{q_n} = \frac{(-1)^n}{q_n q_{n+1}}.$$

5. Comparison of convergents. Property 1. A convergent with an even number is greater than its neighbouring fractions (the preceding and the following). A convergent with an odd number is smaller than its neighbouring fractions.

In applying this statement to the zeroth and the last convergents, one must take into account that each of them has only one neighbouring fraction.

The validity of this property is seen at once from formula (4.2).

Property 1 means that successive convergents are alternately greater and smaller.

Property 2. The differences between neighbouring convergents decrease in absolute value (meaning: as the index increases).

Let us compare:

$$|\Delta_n| = \frac{1}{q_n q_{n+1}},$$

$$|\Delta_{n+1}| = \frac{1}{q_n+1 q_{n+2}}.$$

We have $q_{n+2} > q_n$. Hence the second fraction has the larger denominator, and it itself is smaller:

$$|\Delta_{n+1}| < |\Delta_n|.$$

6. Irreducibility of convergents. All convergents are irreducible.

⟦folio 16⟧

Recall that the numerators and denominators of convergents are formed by formulas (3.1). Suppose that the fraction $\frac{p_n}{q_n}$ is reducible, that is, its numerator and denominator have a common factor $\lambda$ different from unity:

$$p_n = \lambda p_n', \quad q_n = \lambda q_n'.$$

Then formula (4.1) gives

$$\lambda (p_{n+1} q_n' - p_n' q_{n+1}) = (-1)^n.$$

We have arrived at an absurd equality: the left-hand side is divisible by $\lambda$, and the right-hand side is not. Hence the fraction $\frac{p_n}{q_n}$ is irreducible.

III. Introduction of infinite fractions

7. The meaning of an infinite continued fraction. The principle of nested segments will serve as the key that opens the meaning of an infinite continued fraction. Let us recall an analogous situation: how is an infinite decimal fraction to be interpreted? An infinite decimal fraction can be regarded as a shorthand record of a sequence of nested segments: successive roundings down give the left endpoints of these segments, and roundings up the right ones. What is the meaning of the statement that $\sqrt{2}$ is expressed by the infinite decimal fraction

$$\sqrt{2} = 1,4142...?$$

It means that

$$1 < \sqrt{2} < 2,$$

$$1,4 < \sqrt{2} < 1,5,$$

$$1,41 < \sqrt{2} < 1,42,$$

There is a unique number that satisfies all these inequalities at once. This is $\sqrt{2}$.

Having the symbol of an infinite continued fraction

$$[a_0; a_1, a_2, \dots],$$

one can form an infinite sequence of finite continued fractions

$$a_0, [a_0; a_1], [a_0; a_1, a_2], \dots,$$

$$[a_0; a_1, a_2, \dots, a_n], \dots,$$

(**)

which can be written in the form of convergents

$$\frac{p_0}{q_0}, \frac{p_1}{q_1}, \frac{p_2}{q_2}, \dots, \frac{p_n}{q_n}, \dots$$

(***)

These convergents determine a sequence of nested segments

$$\left[ \frac{p_0}{q_0}, \frac{p_1}{q_1} \right], \left[ \frac{p_2}{q_2}, \frac{p_1}{q_1} \right], \left[ \frac{p_2}{q_2}, \frac{p_3}{q_3} \right],$$

$$\left[ \frac{p_4}{q_4}, \frac{p_3}{q_3} \right], \dots$$

Each following segment lies within the preceding one (Fig. 4) and their lengths tend to zero (see formula (4.2)). Consequently, there exists a number $\alpha$ belonging to all the segments. It is taken as the value of the infinite continued fraction**).

This definition can be stated differently. Here are two variants.

1) The value of an infinite continued fraction lies between any two neighbouring convergents.

2) The value of an infinite continued fraction is greater than every convergent

(*) The marks 0, 1, 2, ... in Figure 4 denote the numbers of the convergents.

**) This explains the term «convergent»: it «approaches» closer and closer to the point $\alpha$.

⟦folio 17⟧

with an even number and smaller than every convergent with an odd number (all this is clearly seen in Figure 5).

It is important to understand that any of these formulations determines a unique number.

It is easy to show (do it) that if an irrational number $\alpha$ is expanded into a continued fraction, then successive convergents are alternately smaller and greater than $\alpha$. It follows that this number $\alpha$ is precisely the value that is now assigned to the infinite continued fraction (uniqueness of the point belonging to all the segments!). Now one is permitted to write

$$\alpha = [a_0; a_1, a_2, \dots].$$

It is now clear that each convergent can be regarded as an approximate value of the continued fraction. The greater the index, the more accurate the approximation.

Almost the same was said about the approximation of a finite continued fraction by convergents. The only difference is that in the case of an infinite continued fraction there is no last convergent, and therefore no convergent gives the exact value of the continued fraction.

For infinite continued fractions the criterion of equality is preserved («Kvant», No. 1, p. 22). Let us formulate it thus:

1) Two infinite continued fractions $[a_0; a_1, a_2, \dots, a_n, \dots]$ and $[b_0; b_1, b_2, \dots, b_n, \dots]$ are equal to each other if and only if their corresponding elements coincide, that is, $a_n = b_n$ for $n=0, 1, 2, \dots$.

2) An infinite continued fraction cannot be equal to a finite one.

8. Approximation by convergents. Does the reader remember why we set out on this long voyage? We are looking for an advantageous way of approximating real numbers (including rational ones) by rational ones.

What is this! Is it not a misprint? Can rational numbers be approximated by rational ones?

They can. For example,

$$\frac{6187}{7425} \approx \frac{5}{6}.$$

In this example we replace a cumbersome rational number by a simpler one.

Having become acquainted with continued fractions, the following project naturally arises: expand the number $\alpha$ into a continued fraction and take successive convergents as approximate values of this number. In other words, truncate the continued fraction, discarding all elements from a certain one onward, and take the remaining truncated fraction as an approximate value of the complete continued fraction. This is just what we do when we truncate a decimal fraction and leave only the desired number of digits after the decimal point.

To accept or reject this project, we must find out what error we make by replacing the number $\alpha$ by a convergent, that is, by putting

$$\alpha \approx \frac{p_n}{q_n}.$$

In all further arguments it is assumed that the fraction $\frac{p_n}{q_n}$ is neither the zeroth nor the last. For $n=0$ the use of continued fractions gives nothing new compared with the use of decimal fractions, and the case $n=s$ is uninteresting, since we get $\alpha=\alpha$ and the error is zero.

⟦folio 19⟧

of the segment is $|\Delta_n| = \frac{1}{q_n q_{n+1}}$. The point $\alpha$ may be an interior point of this segment or may coincide with $\frac{p_{n+1}}{q_{n+1}}$ (if $\alpha$ is rational and $\frac{p_{n+1}}{q_{n+1}}$ is the last convergent). Thus,

$$\left| \alpha - \frac{p_n}{q_n} \right| \leqslant |\Delta_n|. \tag{10.1}$$

Let $\frac{p}{q} - \text{какая-нибудь дробь}$ with a denominator smaller than $q_n$ and hence smaller than $q_{n+1}$:

$$q < q_n < q_{n+1}. \tag{10.2}$$

Since convergents are irreducible, it follows from inequalities (10.2) that

$$\frac{p}{q} \neq \frac{p_n}{q_n}, \quad \frac{p}{q} \neq \frac{p_{n+1}}{q_{n+1}}.$$

Clearly,

$$\left| \frac{p}{q} - \frac{p_n}{q_n} \right| = \frac{|pq_n - p_n|}{qq_n} \geqslant \frac{1}{qq_n},$$

$$\left| \frac{p}{q} - \frac{p_{n+1}}{q_{n+1}} \right| = \frac{|pq_{n+1} - p_{n+1}|}{qq_{n+1}} \geqslant \frac{1}{qq_{n+1}}.$$

These inequalities remain valid if $q$ is replaced by the larger quantity $q_{n+1}$ or $q_n$:

$$\left| \frac{p}{q} - \frac{p_n}{q_n} \right| > \frac{1}{q_{n+1} q_n} = |\Delta_n|,$$

$$\left| \frac{p}{q} - \frac{p_{n+1}}{q_{n+1}} \right| > \frac{1}{q_n q_{n+1}} = |\Delta_n|.$$

The meaning of the last two inequalities is this: the fraction $\frac{p}{q}$ is at a distance from each of the endpoints of the segment $\left[ \frac{p_n}{q_n}, \frac{p_{n+1}}{q_{n+1}} \right]$ greater than the length of this segment $|\Delta_n|$. Laying off, from the points $\frac{p_n}{q_n}$ and $\frac{p_{n+1}}{q_{n+1}}$, to the left and right the segment $|\Delta_n|$ (Fig. 6), we obtain a forbidden zone $AB$ in which the fraction $\frac{p}{q}$ cannot lie (the points $A$ and $B$ are also forbidden). Now it is clear that $\frac{p}{q}$ is a worse approximation to the number $\alpha$ than $\frac{p_n}{q_n}$. Indeed,

$$\left| \alpha - \frac{p_n}{q_n} \right| \leqslant |\Delta_n|,$$

$$\left| \alpha - \frac{p}{q} \right| > |\Delta_n|.$$

Note that the converse theorem is false, that is, there are fractions that are not convergents and nevertheless give a better approximation to the number $\alpha$ than any fraction with a smaller denominator. For example, from the table on p. 18 («Kvant», No. 1) it is seen that the approximations $19/6$, $\frac{16}{5}$ and $\frac{13}{4}$ of the number have this property. Therefore the theorem proved does not mean that convergents are better than others for approximating real numbers. But here are two very strong theorems, which we give without proof.

For a convergent the advantage coefficient $^*$) $\lambda = \frac{1}{2|q_n \alpha - p_n|}$ is greater than for any other fraction with a smaller denominator.

Finally, the most surprising thing: the converse theorem is also true, that is, such a large advantage coefficient $^*$) «Kvant», No. 1, p. 18.

⟦folio 20⟧

is a monopoly of convergents. This very subtle property cannot fail to excite any reader who loves numbers.

If for a number α and a fraction $\frac{p}{q}$ the advantage coefficient $\lambda = \frac{1}{2|q\alpha - p|}$ is greater than for any fraction with a smaller denominator, then $\frac{p}{q}$ is a convergent for α.

Example. From the same table for the number π it is seen that the fraction $\frac{22}{7}$ gives an approximation of π with a greater advantage coefficient than fractions with denominators 1, 2, 3, 4, 5, 6. Consequently, without yet knowing the expansion of π into a continued fraction, on the basis of the last theorem we can conclude that $\frac{22}{7}$ is a convergent.

There are many more theorems of this type. All of them confirm from different points of view one and the same thing: if one needs to approximate a real number by simple rational numbers, it is most advantageous to use convergents.

This is the precious key to the riddles spoken of in the first article.

Exercises.

1. Express (as a continued fraction) the ratio of the base to the lateral side in an isosceles triangle with angle 120°.

2. Find the value of the continued fraction in formula (1.2). Find cos 36°.

3. Find the value of the continued fraction in formula (1.4). Express $a_{10}$ in terms of R. Find sin 18°.

4. Given the expansion into a continued fraction (finite or infinite) of the number α, find the expansion of the number $\frac{\beta}{\alpha}$.

5. The article says that the values of convergents increase (inequalities (3.3)). Can the same be said of the numerator?
