---
id: 1992-8-shternberg-evm-perebiraet-variantyi-32e1330f
issue: kvant_1992_8
year: 1992
number: "8"
title: The Computer Goes Through the Options
authors:
  - Штернберг Л. Ф.
rubric: raznoe
rubric_sub: Разное
page_first: 64
page_last: 68
page_labels: 62-66
lang: en
source: kvant_digital
extraction: vision
content_sha256: 05f8c781a0f64fefd81aad71b669205ce4ae60b263396875035a9cc63181656d
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1992/08/articles/19_shternberg-evm-perebiraet-variantyi-32e1330f.md
source_content_sha256: dccbd396bc235d828149f713f5bf9101de212ad2a011bf7f7826b0a278711a19
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 62⟧

---
running_head:
folio:
---

The Computer Goes Through the Options
L. SHTERNBERG
point 6
SOKI·VOAY
Vasya was here
Vasya was here
point 4
point 2
point 5
Vasya was here
point 3
CAMPSITE 1
62

⟦folio 63⟧

---
running_head:
folio:
---

"In a few seconds the computer analysed a huge number of possible options and produced the best one" — one can see such a phrase, or something like it, in a newspaper when the wide possibilities of computers are described. But to go through options, a computer must have a suitable program. Which one?

If one has to scan a table and pick the largest (smallest, ...) element, a simple loop is enough. If one has to go through all combinations of pairs of elements, one taken from one table and the other from a second table, a nested loop is needed:

...tab A [1:M], ...tab B [1:N]
for i from 1 to M loop
for j from 1 to N loop process the pair (A[i], B[j])
end

But what if one has to look through all combinations of 10 elements — what then: 10 nested loops? And for 100 elements? And if the number of elements is not known in advance and differs from option to option — what then?

Suppose, for example, that we must find the shortest route from point A to point B, which can be reached in various ways. For this we must look through all routes, some of which contain only one change and others 5 or 6 changes.

How should the loops that go through the possible options be organised? And how many of them should there be? A simple nested loop will not help here; clearly some other idea is needed.

So we are faced with a typical element of programmers' practice — a search (enumeration) problem. But it turns out that two loops and one magazine are always enough to solve it. The magazine we need is not the kind where one buys something, but the kind found in a rifle or an automatic, or rather its program analogue. The peculiarity of a magazine is that a cartridge can be put into it only at one end (through the window of the magazine), and the cartridges lying there are pushed deeper. And a cartridge can be taken out only through the window, at the same end, and then a new cartridge from the depth of the magazine appears in the window. It is easy to see that cartridges can be taken out only in the order opposite to that in which they were put in — this is the property of the magazine that we need. Programmers also call a magazine a stack (from the English stack — a pile: things are put on top of the pile and taken from the top).

The program analogue of a magazine is an array and an index variable showing how far this array is filled:

...tab MAG [1:K] int

The value im shows the first free cell of the magazine.*) Writing a value E into the magazine is done like this (Fig. 1):

MAG [im]:=E; im:=im+1,

and taking it out like this (Figs. 2, 3):

im:=im-1; E:=MAG [im].

Let us try to work through the simplest search problem. Suppose that Vasya, a tourism instructor, is given the task of surveying all N-day routes (we shall take N=3) starting from Vasya's campsite, checking the passability of the trails, equipping the stopping places and so on — that is, simply speaking, of walking all the routes in turn. They can be walked in any order, and Vasya, without overthinking it, always starts with the leftmost road. The first route is very simple: 1—2—4—6. But there were forks along the way. So he has to go back and walk the forks. From point 2 one can go further to 5, then to 1, or to 6, or to 4. The route 1—2—5—1 is walked, and we re-

*)There are variants of the magazine in which im points to the last occupied cell.

⟦folio 64⟧

---
running_head:
folio:
---

turn to 5; but where did we come to 5 from: from 1, 2 or 3? And how many days are we into the trip: if we came by 1—2—5, then 2 days, and if by 1—5, then one? That is it, Vasya is completely lost. (And so are we.) Of course, the routes are written down, but in complete disorder, and it is quite hard to find one already walked and to determine which one is needed next.

And then Vasya remembered that he had a magazine in his rucksack, and decided that on leaving a point he would write the number of the point on a slip of paper, put the slip into a cartridge, and the cartridge into the magazine: then the route would accumulate in the magazine, and the number of cartridges would determine its length. For convenience (so as not to forget where the home campsite is) a red cartridge marked "1" was put at the bottom of the magazine. On the third day Vasya reached point 5 and wrote the first route in his diary: 1—2—4—5.

In the morning there was no need to recall where he had come from when he reached 5: in the window of the magazine there was a cartridge marked "point 4" — so one must return to point 4. Having processed the route 1—2—4—6 and returned again to point 4, Vasya found that from point 4 there was nowhere further to go. One must go back, but where to? And then he took the cartridge out of the magazine, and in the window of the magazine he saw a cartridge marked "point 2". Having returned to point 2, he went from the fork to the right — to point 5 — and studied the routes 1—2—5—1, 1—2—5—6.

Having gone through all routes of the form 1—2—..., he took out of the magazine the cartridge marked "point 2" as well, returned to point 1, and walked the routes along the next road to the right: 1—3—2—4, 1—3—2—5, 1—3—5—1 and so on, up to the rightmost: 1—5—... and, finally, exhausted all the ways out of point 1. Now one must throw away the red cartridge and step back, but there is nowhere to step back to: the magazine is empty, and so all routes are exhausted. And they turned out to be gone through in lexicographic order (that is, ordered as in a dictionary: first the words beginning with "A", then those with "B", and so on, and the word "AB..." comes earlier than "AC...").

Let us write down the algorithm that Vasya used.

Preparation
Mark the 1st option (the left road) at the starting point
while the magazine is not empty loop
look for the next option of the path (a road not yet taken)
if there is no road
then throw a cartridge out of the magazine;
return to the point written in the window of the magazine
else if the route is complete
then process the route (write it down)
else put into the magazine a cartridge with the number of the point we left; go to the new point; mark at this point the 1st (left) road

⟦folio 65⟧

---
running_head:
folio:
---

But this is an algorithm for Vasya, and how is it to be written for a computer? From the mathematical point of view, a network of roads is a graph, that is, a set of $M$ points joined by arcs (or edges), which is given by means of a table of size $M \times M$ called the adjacency matrix. Its element $c_{ij}$ equals 1 if there is a path (that is, an arc) from point $i$ to point $j$, and equals 0 if there is no path. A graph may be directed — an edge can be traversed in one direction only — or undirected, if every edge can be traversed in both directions. In this case the matrix is symmetric, that is, $c_{ij} = c_{ji}$ (it is the same as joining the vertices by a pair of directed arcs: one arc there, the other back). If we suppose that tourists can be led along Vasya's trails only in the direction shown by the arrow (for some reason), then this network is given by the graph:

$$C = \begin{pmatrix}
0 & 1 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 & 0 \\
0 & 1 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 & 1 \\
1 & 0 & 1 & 0 & 0 \\
0 & 0 & 0 & 1 & 0
\end{pmatrix}$$

The preparation consists in putting a red cartridge into the magazine. Strictly speaking, it need not be put in: the starting point is easy to remember, but with it programming is more convenient, and without it the return to the starting point would have to be programmed differently from the other points. Therefore we provide in the magazine also a zeroth cell for the red cartridge. We shall choose roads as follows: since they must be gone through in some order, and which of them is further left cannot be determined from the matrix, we shall simply go through the points in increasing order of their numbers and take the point to which there is a road. That is, the "more left" road is the one to the point with the smaller number. The variable Np will determine the number of the point where we want to go. As the mark of the 1st option we shall assign Np the value 0, that is, show that we have not yet checked a path to any point. The check for completion of the route is simple: if there are $N$ elements in the magazine, the route is finished. We get the following program:

int tab MAG [0: $N$], int $i$, $j$, Np; $N$;
MAG [0] := number of the starting point; im := 1
Np := 0; {no path has been checked yet}
Np := im + 1

while $im > 0$ loop {the magazine is not empty}
while Np ≤ $M$ and C[MAG[im - 1], Np] = 0
while Np := $M$ and C[MAG[im - 1], Np] = 0
else if $im = N$ {the route is complete}
then print (MAG[0]...MAG[im - 1], Np)
else MAG[im] := Np; im := im + 1 {put into the magazine a cartridge with the number of the point we are leaving}
Np := 0 {nothing has been checked from here yet}

Note that the inner loop finishes its work in two cases: a) either Np > $M$, that is, all roads have been looked through and nothing found, or b) C[MAG[im - 1], Np] = 1, that is, from the point that we recorded in the magazine as being left there is a path to point Np. In the second case we go to point Np and at once write Np into the magazine, since now we are about to leave this point. Only the last point of the route there is no sense in writing into the magazine, since it would have to be taken out again at once. Thus, when printing the points of the route they must be taken from the magazine, and the last point from Np. On returning to some point from the magazine, a cartridge is thrown out, but its contents go into Np, that is, Np contains the number of the point we returned from, and we can check the path to points with larger numbers.

Now let us complicate the conditions of the problem. Let us forbid ring and self-intersecting routes, that is, a route must not pass-

⟦folio 66⟧

---
running_head:
folio:
---

What changes in the algorithm? Almost nothing. Only the inner loop becomes more complicated: if before it looked for any point to which there is a road from the current point, now it must check whether it was already on our path, that is, look through the contents of the magazine.

Problem 1. Write a program giving all routes of length $N$ without self-intersections starting from a given point.

Let us change the problem: now we need all routes, not of a given length, but leading from point $A$ to point $B$. What changes in the algorithm? Only the check for the end of the route: it looks like this:

if $H_1 = B$ then...

But we do not always need all routes. Suppose we want to find the shortest path from $A$ to $B$. What changes? Again, not much: only the processing block. If before we simply printed the next route, now we must store the first route in another table, and if the next route turns out shorter, store that one. (Here, however, additional assignments in the preparation will also be needed.)

Problem 2. Write out the algorithm for finding the shortest route in full.

So far we have worked with a graph that resembles not a road network but a telephone network: the transition from point to point always takes the same time. To specify a road network the matrix $C$ must be changed somewhat: its elements will take arbitrary positive values giving the lengths of the paths (or the time of travel). Now the length of a path (the travel time) must be computed not by the number of points passed, but by summing the weight of the arc (that is, the numerical value of the element $c_{ij}$) on moving to the next point and subtracting it on returning.

Problem 3 (a problem on locating locomotive depots).

Given a weighted graph (that is, a graph on whose arcs numbers, weights, are given) describing a railway network. At point $A$ there is a locomotive depot. Determine the points where depots for changing locomotives must be built, given that a locomotive (more precisely its crew) must be on the road no more than $T$ hours.

In search problems the magazine sometimes consists of several arrays, and sometimes additional arrays are needed for various purposes. We saw the use of additional arrays in the problem of finding the minimal path. An example of a two-array magazine is given by the following

Problem 4. Let the same weighted graph specify a pipeline network: the numbers on the arcs determine the thickness (capacity). The thickness of a route is determined by the minimal thickness of the arcs in it. One must find the thickest route from $A$ to $B$.

Here it is convenient to take a magazine of two arrays: MAG and THK (an element of the array THK shows the current thickness of the route). Writing into the magazine looks like this:

$$\begin{array}{l}
MAГ [im] := H_1; \\
TOЛ [im] := \min \{TOЛ [im-1], C[MAГ [im-1], H_1]\};
\end{array}$$

(if the arc from the point with number MAG [im-1] to Np is thin, it reduces the thickness of the whole route), and taking out of the magazine does not change. The window of the magazine now consists of two values: THK [im-1] shows the current thickness of the route.

Problem 5. Write out the search for the thickest path in full.

In conclusion we note that learning to program search problems allows us to shift onto the shoulders of machines exactly the work in which machines are irreplaceable: when mathematical methods are powerless to find the optimum, the calculations are simple, but options must be checked, options, options,
