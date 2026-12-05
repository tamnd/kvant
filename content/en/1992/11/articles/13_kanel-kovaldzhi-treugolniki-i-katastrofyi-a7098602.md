---
id: 1992-11-kanel-kovaldzhi-treugolniki-i-katastrofyi-a7098602
issue: kvant_1992_11
year: 1992
number: "11"
title: Triangles and Catastrophes
authors:
  - Канель А.
  - Ковальджи А. К.
rubric: matematicheskiy-kruzhok
rubric_sub: Математический кружок
page_first: 44
page_last: 52
page_labels: 42, 44, 45, 46, 47, 48, 49, 50
lang: en
source: kvant_digital
extraction: vision
content_sha256: c531c9b35870bfd57b5f045267ff25e41578c7f3b8911a26e7cb86035487897b
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1992/11/articles/13_kanel-kovaldzhi-treugolniki-i-katastrofyi-a7098602.md
source_content_sha256: 0b069759953a247d193b19000fd1a8b65773c76945589e6ab4891aabbe61e83c
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 42⟧

---
running_head:
folio:
---

Triangles
and Catastrophes
Candidate of Physical and Mathematical Sciences
A. KANEL,
A. KOVALDZHI

In the second issue of our magazine this year, on the suggestion of D. Fomin, Problem M1330 was published:
n lines in general position are drawn in the plane (no three pass through one point and no two are parallel). Prove that among the parts into which they divide the plane there are at least a) n/3; b) (n—1)/2; c)* n—2 triangles.

We shall be interested in the exact estimate of the number of triangles. This problem, simple and attractive in its formulation, was posed as long ago as 1870 and remained a problem for over a hundred years. It draws one in, and it seems that the solution is about to come. But somehow every "Eureka!" only added to our collection of subtle errors.

The first solution was obtained in 1979 by the well-known geometers Grünbaum and Shephard. Here we present a shorter elementary solution found by A. Kanel. In essence it can be expressed in three sentences, but the formal text does little for understanding. We shall try to retrace the path by which the solution was obtained and to bring out the key ideas, so at first our argument will be conducted at an intuitive level.

The Weakened Statement
At the Moscow City Mathematical Olympiad in 1972 the following was proposed

⟦folio 44⟧

---
running_head:
folio:
---

Fig. 2. A triangle remains from each triangle.

among the parts of the partition of the plane there are n—2 triangles, and this estimate is exact.

Exercise 4. Arrange n lines in general position so that there are exactly n—2 triangular pieces.

At the basis of all the initial attempts to prove the exact estimate lay the observation that a triangle is "indestructible", that is, a cutting line divides it into two parts, one of which is a triangle. (Incidentally, is the analogous statement true for a tetrahedron and a cutting plane?)

Here is one of the false "solutions". If we find any n—2 triangles, then after the intersection n—2 triangular pieces remain from them, and the problem is solved. For this, single out one line. The others meet it in n—1 points. These points cut out n—2 segments. The lines passing through the ends of the segments form with them n—2 triangles (Fig. 2). That is all!

Exercise 5 *. Find the error in this "solution".

An Attempt to Apply Induction

Since a triangle is indestructible, it is natural to try to apply induction: for example, to prove that adding a line increases the number of triangles.

It is on this path that most of the errors were obtained. The point is that the statement itself is false: adding a line may add no triangles!

Exercise 6. Draw several lines in general position so that when some of them are removed the number of triangles does not decrease.

There were attempts to prove that there is always a line whose removal decreases the number of triangles (then the induction would go through), but the solution was obtained from other considerations. The question remained open whether such a line always exists.

So adding and removing lines did not help us, and we look for another way.

Avoiding Extremes Is Also an Extreme

In the notion of general position one notices a wish to get away from degenerate cases. The very word "degenerate" creates an impression of pathology, of something that should not be. And school habituates one to this, forbidding, for example, a parallelogram to be regarded as a trapezoid. However, it is precisely the idea of degeneration that proved to be the cornerstone of the solution of the problem of triangles. Let us begin with an example.

Problem 2. In a convex pentagon each diagonal cuts off a triangle. Prove that the sum of the areas of these triangles is greater than the area of the pentagon.

Solution. It is rather hard to deal with an arbitrary pentagon. Can it not be "simplified"? Not for the sake of examining a particular case (although that is also useful), but in order to reduce the general solution to a particular one.

Let us move the vertex of one of the triangles parallel to its base (Fig. 3). Then the areas of the triangle and the pentagon will not change, but will be smaller than the areas of the neighbouring triangles.

The key idea: if a vertex of a triangle is moved along a line, its area will either increase, or decrease, or not change. (Since the base is the same, and the height either grows, or decreases, or does not change.) In other words:

⟦folio 45⟧

---
running_head:
folio:
---

if a vertex moves along a line with constant speed, the area of the triangle also changes with constant speed.

Hence the sum of the areas of all the triangles also changes with constant speed. It is well if it does not grow, because we hope to prove the inequality for the new pentagon, and then it will hold all the more for the old one.

But if the area of the triangles grows, what is to be done? Very simply: the vertex must be moved in the opposite direction, and the area will decrease.

How far should the vertex be moved? Evidently, as long as the pentagon remains convex. But in this limiting position one of the angles of the pentagon equals 180 degrees...
So be it, for the pentagon has become simpler! (It has become similar to a quadrilateral.)

Now we repeat this argument for the vertex with the straight angle. What happens? It coincides with one of the neighbouring vertices.

One can move the vertices further, to the limit where the pentagon turns into a triangle (with two double vertices or one triple vertex), but one can stop earlier, since the triangles EAB and BCD already cover the pentagon.

So the proof for the original pentagon has been reduced to one particular (degenerate!) case, which is quite evident.

Remark. One can move the vertices of the pentagon along an arbitrary line; then all the areas will change linearly (with constant speed), and it suffices for us to see that the difference of the areas of the triangles and of the pentagon (which also changes linearly) decreases.

A number of other problems are solved by the same means.

Exercises

7. In a convex hexagon every three adjacent vertices form a triangle. Is the sum of the areas of these triangles always greater than the area of the hexagon?

8. A triangle was cut out of a paper parallelogram. Prove that the area of the triangle does not exceed half the area of the parallelogram.

9. Prove that a convex polygon has three vertices which form a triangle of maximal area among the triangles inscribed in it.

10. A convex body "sits" in a cube, whose projection on any face of the cube covers it completely. Prove that the volume of the body is not less than a third of the volume of the cube.

11. $n$ points are marked on a segment. What is the maximum possible sum of pairwise distances between them?

12. Show that the maximum of a linear function of the coordinates of a point $f(x, y, z) = ax + by + cz + d$ inside a convex polygon is attained at one of its vertices.

13. Ali Baba came into a cave where there are gold, diamonds and a chest. A chest full of gold weighs 200 kg, and one full of diamonds 40 kg. An empty chest weighs nothing. A kilogram of gold is worth 20 diamonds, and a kilogram of diamonds 60. How much money can Ali Baba get for the treasure if he can carry no more than 100 kg?

In all these problems three ideas work well: 1) reduction of the general situation to a particular case by means

⟦folio 46⟧

---
running_head:
folio:
---

of motion, 2) the choice of a linear motion which improves the situation in one of the directions, 3) the consideration of boundary (cornerstone) cases, which are often degenerate.

The very possibility of not going into the process of motion, but looking at once at the cornerstone, is of fundamental importance: we shall meet a situation where the variants of motion are necessary, but one can make use of information about the boundary state.

Therefore in what follows we shall:
1) move the lines, bringing their arrangement to a convenient form, 2) use linear motion, that is, parallel translation with constant speed, 3) study the limiting positions of the lines.

A Plan of Action

The nearest arguments will not enter the final solution; they are nevertheless worth considering, since, first, they led to the solution, second, many well-known problems are solved by similar means, and third, it is useful to follow the "cleaning up" of a solution. As a result we shall obtain a solution at an intuitive level. Then we shall make the argument rigorous, and finally give a short formal proof.

Where Do Triangles Live?

Perhaps each atom is a Universe, where there are planets;
There is all that is here, in compressed volume, And also what is not here.

V. Bryusov

Because of the generality of the arrangement of the lines, all attempts to make sense of it have failed. Let us try to move the lines. For the sake of linearity we shall move them parallel to themselves. What can happen?

As long as the lines do not pass through the points of intersection of other lines, the picture does not change in principle. But if several points of intersection coincide, a "catastrophe" occurs:

Fig. 4. Death and division of a triangle under the motion of a dotted line.

one or several triangles disappear. After the catastrophe a "rearrangement" takes place, the result of which is unpredictable (Fig. 4).

Therefore we shall not bring matters to a catastrophe, but stop one instant before it; then the triangles neither disappear nor appear, but only become smaller. What results we call a focus of lines. A focus is thus several lines all the points of mutual intersection of which lie in a small region, almost a point, and this region does not meet the other lines (Fig. 5).

For us it is especially important that in a focus one observes a partition of the plane in miniature, but with a smaller number of lines. In other words, foci are separate "worlds" in which

Fig. 5. Foci.

⟦folio 47⟧

---
running_head:
folio:
---

their own tiny triangles live. Therefore, if we manage to "break up" the picture into foci, it will be easier to count the triangles (since for a smaller number of lines the problem may be regarded as solved by the induction hypothesis).

Back to Induction

So the induction hypothesis is that any $k$ lines with $k < n$ divide the plane into parts among which there are at least $k - 2$ triangles. Hence in a focus of $k < n$ lines there are $k - 2$ triangles.

Suppose, for example, that by moving the lines we have managed to gather them all into two foci: into one, the 1st to the $k$-th, into the other, the $k$-th to the $n$-th, the $k$-th line being common (Fig. 6). Then the foci contain $(k - 2) + (n - k + 1 - 2) = n - 3$ triangles, and for the induction step we have to find one more triangle outside the foci. This can be done (it suffices to find an uncut triangle), but shall we succeed in gathering all the lines into exactly two foci? Unfortunately not. And when there are many foci, a variety of cases arises. What is to be done?

Where Are the Limits of Motion?

Let us investigate the process of formation of foci. At first the lines may move independently, but if they restrict one another in order, first, to prevent a catastrophe, and second, to preserve the partition of the plane in miniature). The foci (almost points) may be supplemented by new lines or merge (into one point), and their preservation will restrict the freedom of motion more and more, and finally all the possibilities of moving the lines will be exhausted.

In doing so one must avoid the collapse of the whole picture into one focus (in order to apply induction on the number of lines). It suffices, for example, to fix two points of intersection (so that they do not fall into one focus).

Now let us understand how the speeds of the lines in one focus are connected. Two lines can be moved arbitrarily, and the others must adjust to them (consider the case of three lines). In other words, the preservation of a focus of $k$ lines requires $k - 2$ relations between their speeds. But in this same focus, by our hypothesis, there are $k - 2$ triangles, as many as relations. Is not the key to the solution here?

Let us try to estimate the number of triangles through the number of relations in the final state (when the lines have lost mobility). At the beginning we fixed one line and two points of intersection on it, that is, in effect, three lines. We are left with $n - 3$ free lines. We shall focus them to the limit. To preserve the foci $n - 3$ relations will be required. By the induction hypothesis the number of triangles in each focus is not less than the number of relations, hence there are in all not fewer than $n - 3$ triangles.

The Final Chord

It remains to find one more triangle. Just one, somewhere between the foci. But how to look for it is unclear...

⟦folio 48⟧

---
running_head:
folio:
---

Let us think: if we need one more triangle, why look for it? Cannot we arrange that it be there from the very beginning? For it makes no difference which three lines we fix at the start. Let us fix those which already form a triangle! The problem is solved!

Making the Solution

Our work is still far from finished: to write down the solution we must clean up our arguments, improve them and make them rigorous. It is important to understand the connection between triangles and foci, in particular why the number of triangles in a focus is not less than the number of relations needed to preserve it.

Exercise 14 (on the idea of a focus). Prove, by means of the motion of one line, that a triangle adjoins it.

So we decided first to fix one arbitrarily chosen triangle; this saved us from a general "collapse" and gave a triangle outside the foci. But might we not at once preserve all the triangles? Then under the motion of the lines no foci would appear at all (since in a focus there is a triangle which was contracting before that, that is, was not preserved).

But if the picture turns out to be non-rigid, then under some motion a focus will nevertheless appear. This will be a contradiction. Hence the preservation of all the triangles guarantees the rigidity of the picture, and it suffices for us to show that by preserving fewer than $n-2$ triangles one cannot achieve rigidity.

Recall how we preserved a focus: we allowed it to move as a whole. The simplest focus is a triangle. We shall treat an ordinary triangle in the same way: we allow it to move, but preserve its size. (Check that the complete fixing of $n/3$ triangles may lead to a loss of mobility of the lines.)

But now we have not fixed the initial triangle either, so to get rid of the uninteresting parallel translations of the whole picture, we fix two lines. (Incidentally, the position of a focus was also determined by two lines.)

Each triangle, like the simplest focus, gives one relation for the speeds of the lines. Consequently, as many triangles as we preserve, so many relations we obtain.

So we must choose $n-2$ speeds, which we call parameters. If there are few triangles (fewer than the number of parameters), preserving their sizes will not ensure rigidity (Fig. 7).

But why, if there is no rigidity, can one obtain a focus? We have, as in the problem about the pentagon, the possibility of moving the lines in the opposite direction, that is, of changing the signs of all the speeds to the opposite, so one can direct one of the lines towards the point of intersection of the fixed lines, and then a focus is obtained. (It is amusing that in making the solution the induction vanished, as scaffolding vanishes when a building is erected.)

Summing up...

First we fixed two lines, and allowed the rest to move with constant speeds so that the sizes of all the triangles were preserved. Then, if the triangles turned out fewer than $n-2$, the speeds of the lines can be chosen nonzero (this will be proved). Changing, if necessary, the directions of all the speeds, one can create a focus, in which an uncounted triangle will be found. A contradiction.

⟦folio 49⟧

---
running_head:
folio:
---

To obtain a rigorous proof it is necessary to make our intuitive arguments precise, and above all those about rigidity. Let us translate them into the language of algebra, where the speeds are unknowns and the relations are equations for them. The mobility of the lines means that the system of equations has a nonzero solution.

Everyone who has dealt with systems knows that, as a rule, if the equations are as many as the unknowns, the system has a finite set of solutions; if there are more equations than unknowns (an overdetermined system), there are no solutions; if there are fewer equations than unknowns (an underdetermined system), there are infinitely many solutions. It is the last statement that we made use of.

Unfortunately, these statements are true only "as a rule". For example, the system

$$\begin{cases} x + y + z = 1, \\ x + y + z = 2 \end{cases}$$

has no solutions, although the number of equations in it is less than the number of unknowns. However, in the particular case when all the equations are linear and homogeneous, the following holds

Theorem. An underdetermined system of m linear homogeneous equations in n unknowns (m < n)

$$\begin{cases} a_{11}x_1 + a_{12}x_2 + \dots + a_{1n}x_n = 0, \\ a_{21}x_1 + a_{22}x_2 + \dots + a_{2n}x_n = 0, \\ a_{m1}x_1 + a_{m2}x_2 + \dots + a_{mn}x_n = 0 \end{cases}$$

has infinitely many solutions.

Prove this theorem by induction, eliminating the unknowns one after another by the method of substitution. (The proof can be found in any course of linear algebra.)

Let us translate the discussion of relations for the speeds of the lines into the language of linear equations (the speed of a line is the speed of its departure from the initial position).

One can verify (by expressing coordinates or vectors) that the point of intersection of two lines moving with constant speeds also moves with constant speed, and the sides of a triangle change with constant speed, from which one deduces that the condition of preserving the size of a triangle is expressed by a linear homogeneous equation for the speeds of the lines.

Let us prove the last statement geometrically. When a triangle is cut by a parallel line, three parallelograms are formed (Fig. 8), and the area of one of them equals the sum of the areas of the others. The area of a parallelogram is the product of the side of the triangle and the amount of shift of the line.

We shall regard the direction of shift of a line as positive if the triangle grows. Then the condition of equality of the areas of the parallelograms is written as a linear homogeneous equation

$$a_1h_1 + a_2h_2 + a_3h_3 = 0,$$

where $a_1, a_2, a_3$ are the sides of the triangle and $h_1, h_2, h_3$ are the shifts of the lines. The speeds of the lines are connected by exactly the same equation.

So the condition of preserving all the triangles is a system of linear homogeneous equations. As you see, linearity has borne fruit.

Exercise 15. Show that in the coordinate system $(x, y)$ at time $t$ the equation of a line moving with speed $v$ can be written in the form:

$$x \sin a - y \cos a = c + vt,$$

where $a$ is the angle of inclination of the line to the abscissa axis.

Fig. 8. Parallelograms. $S_{AA1B1B} + S_{BB1C1C} = S_{AA1C1C}$.

⟦folio 50⟧

---
running_head:
folio:
---

In conclusion we give a rigorous proof in which, as is customary in mathematical literature, all the turns of thought are hidden. Such texts fill textbooks or computer programs without comments. Their meaning, in the words of Academician V. I. Arnold, like parables, is explained only to pupils in private.

Suppose that the number $k$ of triangles of the partition is less than $n-2$. Let $d$ be the least of the sides of the triangles; $v_1, \dots, v_n$ the speeds of the lines in the perpendicular directions, with $v_1=v_2=0$.

The condition of preserving the sizes of all the triangles is equivalent to a system of $k$ linear homogeneous equations for the speeds $v_i$ ($i=3, \dots, n$), which (by the theorem) has a nonzero solution.

We may assume (reversing the direction of time if necessary) that some line $l_i$ moves towards the point of intersection of the lines $l_1$ and $l_2$.

There is a moment (a "catastrophe") when three or more lines pass through one point. Let $t$ be the first such moment; then at the moment $t_1=t-d/(2\max v_i)$

there will be three lines forming an uncut triangle with sides less than $d$. This contradicts the preservation of the sizes of all the triangles. The statement is proved.

Remarks

1. The condition of the triangle problem generalizes to space of any number of dimensions, in particular: if $n$ planes in general position are drawn in three-dimensional space, then among the parts of the partition of space there are not fewer than $n-3$ tetrahedra. (Why are there $n-2$ triangles but $n-3$ tetrahedra? What happens in the one-dimensional case?)

2. Looking through the solution, one can verify that the requirement of general position of the lines can be weakened: if among $n$ lines in the plane any two meet, and not all the lines pass through one point, then among the parts of the partition of the plane there are $n-2$ triangles.

The main difference is that in the course of the motion points of multiple intersection may be destroyed, and then new triangles will arise. But these triangles will grow with constant speed, and they are easily distinguished from the sought triangle, which contracts to a point.

Carry out the corresponding argument yourself.

List of readers who sent correct solutions
(Beginning on p. 26)

V. Krulyak (Yasinovataya) 39; A. Kudryashov (Kanash) 29, 30, 32, 34, 35, 39, 41, 42; V. Kulyashin (Kharkov) 30; Yu. Kulik (Kanev) 30; D. Kyurchev (Berdyansk) 34, 36; R. Lazauskas (Vilnius) 29, 30, 33, 35; P. Levin (Moscow) 28—31, 33—36, 38—41; V. Leonov (Stary Oskol) 30; K. Lepesov (Alma-Ata) 30; V. Lobas (Kiev) 29—32, 34; E. Lonskaya (Moscow) 32; R. Luksha (Brest) 29, 30, 32; S. Lysenko (Stary Oskol) 30, 32; K. Mazokevich (Kiev) 30; S. Makarov (Usinsk) 33, 36; S. Malashitskaya (Kuznetsovsk) 34, 35; V. Manukyan (Yerevan) 39, 40; D. Maryenko (Kiev) 30; O. Matysik (Brest) 32; M. Makhmudov (Isfara) 30; P. Melentev (Stary Oskol) 29, 30, 32—34, 36, 37, 39—41; V. Mushik (Kuznetsovsk)

30, 32, 34—36; A. Myasoed (Stary Oskol) 29, 30; A. Navodkin (Komsomolsk) 30; T. Nazarova (Zheltye Vody) 30, 36, 37, 41; A. Nalivaiko (Stary Oskol) 29, 30, 33—36, 39—41; A. Nasonov (village of Kenzovo, Lipetsk Region) 28—33, 36, 37, 42; I. Nesterenko (Stary Oskol) 34; S. Nechaev (Borisov) 30, 35; G. Novichkov (Troitsk) 29—31; S. Nosenko (Chernogolovka, Moscow Region) 30, 32, 34, 39; K. Nurmatov (Namangan) 28, 30, 38; O. Omonov (Namangan) 30; S. Osplan (Yerevan) 39, 40; R. Ostroumov (Troitsk) 29—31; Kh. Otozhenov (Urgench) 29, 30, 40; A. Pavlik (Novaya Ushina) 29, 30, 32—37, 39—41; A. Paznuev (Stavropol) 30; D. Pastukhov (Vitebsk) 28—30, 32—34, 36, 38—42; O. Pedorenko (Vinnitsa) 30; A. Pikalov (Kanash) 29, 30, 32, 34, 39, 41, 42; E. Podornaya (Vinnitsa) 30; V. Podolsky (Chernovtsy) 30; A. Poletov (Cherepovets) 30; V. Ponkratov (Stary Oskol) 30, 33—35,

(Concluded on p. 56)
