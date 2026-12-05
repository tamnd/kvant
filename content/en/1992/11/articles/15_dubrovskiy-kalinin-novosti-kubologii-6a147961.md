---
id: 1992-11-dubrovskiy-kalinin-novosti-kubologii-6a147961
issue: kvant_1992_11
year: 1992
number: "11"
title: News from Cubology
authors:
  - Дубровский В. Н.
  - Калинин А. Т.
rubric: raznoe
rubric_sub: Разное
page_first: 54
page_last: 58
page_labels: 52-56
lang: en
source: kvant_digital
extraction: vision
content_sha256: 2d68cbbae2974a8441c28701fbff176c9ce81c86f96cd6479cfb41e8b4aa4a44
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1992/11/articles/15_dubrovskiy-kalinin-novosti-kubologii-6a147961.md
source_content_sha256: a26a2ad4201d492767d4eca24785e9624bc27bb7ab510074f343803a9349cb8b
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 52⟧

---
running_head:
folio:
---

News from Cubology
Candidate of Physical and Mathematical Sciences
V. DUBROVSKY,
A. KALININ

The best puzzle of the twentieth century, invented 13 years ago by the Hungarian design teacher Ernő Rubik, stubbornly resists attempts to discover all its secrets. Immediately after the invention of Rubik's cube the search began for the shortest route to its solution. The first algorithms developed required 200–300 moves (face turns) to return the cube to its initial state.

Gradually the length of the algorithms (that is, the minimum number of moves guaranteeing a solution) was reduced. This came about through changing the order in which the different parts of the puzzle are assembled (improved strategy) and through using shorter operations for permuting and correctly orienting the small cubes (improved tactics). The most popular "last" algorithm for Rubik's cube («Kvant», 1983, No. 9) completes the assembly in no more than 108 moves). By perfecting it, it proved possible to reduce this number to 86 moves. Further improvements require a sharp increase in the number of formulas that must be kept in the head or on paper during the assembly. In the period of universal enthusiasm for the cube (1981–1983) the editors of «Kvant» received no fewer than ten bulky studies whose authors, having carried out a gigantic labour of searching for new operations, obtained algorithms that solve the puzzle in 50–60 moves on average*). The most thorough work was done by the Moscow engineer A. Karasev, who developed tables for assembling the cube consisting of 5412 operations divided into 22 groups of 246 formulas each!

At the same time as the amateurs who solved the puzzle with it in their hands, programs also stormed the impregnable cube. Success came first to the less "mad" of them, those that took on the Small Cube of size 2×2×2. They solved the problem from the end: starting from the correct state of the cube, the program begins to "destroy" it, obtaining and recording the results of all possible face turns. If some colouring of the cube appears again, the corresponding operation is ignored, so that only the shortest formulas remain in the computer's memory. The result was a list of all possible states of the Small Cube, with an indication of after which face turns each first appeared. This list has never been published or printed in even a single copy. The reason is not so much its enormous size as the fact that, because of that size, it is too hard to find in the list the operation you need at a given moment.

If we count the number of states of the Small Cube after a given number of face turns, we obtain the following table:

1 colouring — after 0 face turns,
9 colourings — after 1 face turn,
54 colourings — after 2 face turns,
321 colourings — after 3 face turns,
1 847 colourings — after 4 face turns,
9 992 colourings — after 5 face turns,
50 136 colourings — after 6 face turns,
227 536 colourings — after 7 face turns,
870 072 colourings — after 8 face turns,

*) We stress that what is meant here is precisely the average number of moves, or more exactly the number of moves that the algorithms themselves usually required to assemble the cube by their method.

⟦folio 53⟧

---
running_head:
folio:
---

After turning the faces 12 times, the computer found no new state of the Small Cube. Consequently, to solve the puzzle of 8 small cubes it is always enough to make no more than 11 moves. Most often 10 moves will suffice.

The Small Cube is nothing other than the 8 corner cubes of the classical Rubik's cube. But the latter has 26 cubes, and this makes the search problem enormously harder. Rubik's cube can have $N \approx 4,3 \times 10^{19}$ different colourings. If your program spends only 1 microsecond on obtaining and analysing one colouring, it will take 1.4 million years to finish all the work. This is why at the beginning we called "mad" those programmers who undertook to solve this problem.

Among these programmers the first to achieve an impressive success was the English mathematician M. Thistlethwaite, who developed a completely new algorithm that always puts Rubik's cube in order in no more than 52 moves («The Mathematics of the Magic Cube», «Kvant», 1982, No. 8). Although in principle this algorithm can be used to assemble the cube by hand, in practice only a computer can carry it out. Later this algorithm was somewhat improved: first by Thistlethwaite himself, and a couple of years ago H. Kloosterman of Holland brought the length of the algorithm down to 42 moves. It is important to note that this bound is established rigorously (and not empirically), that is, it is proved that from any state of Rubik's cube it can be returned to the correct one in no more than 42 moves, although this record algorithm cannot guarantee a better result. (This does not mean that another algorithm cannot turn out to be shorter.) Of course, this proof makes essential use of a computer (as, for example, does the relatively recent solution of the famous "four colour problem"): for each of the stages of the assembly a complete search of the variants was carried out, and the number of moves met in the worst case was taken as the "length" of that stage.

Quite recently a new achievement was added by the German mathematician Herbert Kotzemba. He was among those "less mad" who 10 years ago conquered the Small Cube, but then moved on to the "maddest" of all and, possibly, has remained the only one who has continued to this day to storm the puzzle of the century. Now deserved success has come to him. He developed an algorithm and wrote a program that solves Rubik's puzzle in fewer than 21 moves! We say at once that this estimate of length, unlike the previous one, is empirical: all the states of the cube that were offered to Kotzemba's program were put in order in no more than 21 moves. In particular, the program found shorter solutions for many problems of composing patterns on the cube (or patience puzzles), so popular in the "golden age" of the cube. There is no guarantee, however, that states requiring more than 21 turns by Kotzemba's program do not exist at all. Moreover, such a guarantee could be given only by a complete search of the variants for each stage of the program (there are two), and that is as yet beyond even Kotzemba's program and his computer, which is more powerful than those of his predecessors.

The idea of Herbert Kotzemba's algorithm

Strictly speaking, what Kotzemba devised is not an "algorithm for assembling the cube" in the sense in which it is conventionally understood in "cubology".

Ordinary assembly algorithms are sets of rules that allow one, for any given state of the cube, to set some nearby goal and to reach it by performing the sequence of face turns

⟦folio 54⟧

---
running_head:
folio:
---

Fig. 1. An intermediate state of Rubik's cube.

prescribed by the rules in the given situation. In this way the cube is brought into a new state, closer to the correct one (at least from the point of view of the given algorithm). For example, the goal may be to find a wrongly placed corner cube and move it to its own corner without disturbing the other corner cubes. And very many such small steps have to be taken.

In Kotzemba's algorithm only one intermediate goal is set: the cube must be brought into one of the states that are called intermediate. They are characterised by the fact that any intermediate state can be obtained from the correct one (and hence, conversely, can be turned into the correct one) by turning the four side faces only through 180°, and the top and bottom faces through an arbitrary angle (naturally, a multiple of 90°). A more visual description of the family of intermediate states is given by a special colouring of the cube, shown in Figure 1: the top and bottom faces are painted one colour, and on each of the edge cubes of the horizontal middle layer one of the two squares is painted a second colour; the rest of the surface of the cube need not be painted at all. The first goal (the task of the first stage) of Kotzemba's algorithm is to restore such a colouring from a chaotic initial state. Here, of course, any turns may be used. At the second stage the program is interested not in the complete description of the given state of the cube (that is, not in all the 4,3·10$^{19}$ possible variants), but only in the initial arrangement of the colours of the auxiliary colouring, which has to be brought to the standard form (Fig. 1). In other words, what matter here are the orientations of all the cubes and the places occupied by the four cubes of the middle layer. Thus the number $N_1$ of variants considered at the first stage is equal to

(number of admissible orientations of the 8 corner cubes)×(number of admissible orientations of the 12 edge cubes)×(number of arrangements of the cubes of the horizontal layer)=$3^7 \cdot 2^{11} \cdot C_{12}^4 \approx 2,217 \cdot 10^9$

⟦folio 55⟧

---
running_head:
folio:
---

(why $3^7$ and $2^{11}$ and not $3^8$ and $2^{12}$ is explained in the "Mathematics of the Magic Cube" mentioned above).

Naturally, $N_1 N_2$ is the total number of admissible states of the cube, and it is 9 orders of magnitude greater than the number $N_1 + N_2$ of variants covered by the program. Nevertheless, even this reduced number is still too large for an exhaustive search of cases to be carried out and its results stored. Therefore the machine does not know in advance what solution it will give for the initial state of the cube entered into it. It looks for the solution "in the presence of the customer" and produces a variant that is perhaps not the shortest but is short enough.

Note that Kotzemba's method also goes back to Thistlethwaite's algorithm. However, the latter uses not one but three classes of intermediate states nested one within another, corresponding to successive narrowing of the set of permitted turns; the second of these three classes is made up of Kotzemba's intermediate states. It is clear that if you need to get from point $A$ (the initial state) to point $B$ (the correct state) and on the way must visit point $C$ (an intermediate state), then such a path $ACB$ may turn out longer than the direct path $AB$, even if its segments $AC$ and $CB$ are traversed optimally. And if on the way from $A$ to $C$ one must also call at $D$, and from $C$ to $B$ at an additional intermediate state $E$, the path $ADCEB$ will be longer still. But each of the segments of this path is shortened so much that a complete search of cases becomes possible. This is how the record results of Thistlethwaite and Kloosterman came about.

How Kotzemba's program works

Roughly speaking, Kotzemba makes the machine look through all possible chains of turns permitted at the corresponding stage, until the moment when the goal of that stage is reached. However, with such a brute-force approach the number of variants to be looked through would be too large. Thus the first move can be made in $6 \times 3=18$ ways (any of the six faces can be turned through one of three angles: $180^\circ$, $\pm 90^\circ$), and on the second and each following move the number of ways is 15, since there is no point in turning the same face twice in a row. Thus a "tree of variants" arises, from each branch of which five further branches spring. (In fact, from a certain moment some branches will merge, because different chains of moves can produce identical transformations of the cube.) The number of chains of moves of length not exceeding $n$ is equal to the sum of the geometric progression $18(1+15+\dots+15^{n-1})$.

Incidentally, only at $n=18$ does this number exceed the total number $N$ of states of the cube, and hence there are certainly states that cannot be put in order in fewer than 18 moves. In reality, because of the merging of branches of the tree of variants, the number 18 can be increased still further. (At one time a report appeared that the existence of states not solvable in fewer than 21 moves had been proved; however, it may not have been entirely reliable.) As we see, the results shown by Kotzemba's program are close to the best possible.

Herbert Kotzemba achieved the reduction of the search by means of a special filtering program. It stores certain information about all chains of, say, no more than 8 moves, and makes it possible to detect states that such chains certainly will not put in order (in the sense of the 1st or 2nd stage of the algorithm). Having begun the "assembly", the computer sets itself to complete the first stage in 10 moves. It generates the first two moves and switches on the filter for 8 moves; if the resulting state is not rejected, it applies the filter for 7 moves, and so on. If at some step a rejection occurs, the previously made move must be changed. So far all positions offered to the program

⟦folio 56⟧

---
running_head:
folio:
---

Fig. 2. The patience puzzle "reverse": flip all the edge cubes over in their places.

have allowed the first stage to be carried out in no more than 10 moves, and the second in no more than 14.

To implement his algorithm Kotzemba used an Atari ST personal computer with 1 Mbyte of memory and a clock frequency of 8 MHz. The core of the program, a generator of operations with a checking block, is written in Assembler. The size of this core is less than 500 bytes! The remaining parts of the program, which have no significant effect on speed, are written in Basic. As a result the average time to find one solution is 1.5 minutes (10 seconds for the first stage and 85 seconds for the second). The work is organised as follows: a description of the particular cube (the position and orientation of all the cubes) is entered into the computer. After this the machine searches for and stores the best paths (of no more than 13 moves) to reach an intermediate state, and then the second stage is run for the shortest of them. If the total length of the operation obtained is then greater than 21 moves, the computer returns to stage 1 and tries to find a shorter solution based on another intermediate state, possibly increasing the length of the first stage. Presenting the computer with various variants of a scrambled cube, Kotzemba always managed to find an operation of no more than 21 moves, even if it took many hours of the program's work.

Herbert Kotzemba has appealed to all lovers of the cube with a proposal to write to him with variants of a scrambled cube for which no operations shorter than 21 moves can be found by hand. In 1982–83 we held a competition among the readers of the popular weekly «Sobesednik» for the best patterns (patience puzzles) on the faces of Rubik's cube. The winners then found operations shorter than 21 moves for all the patterns except one (see Fig. 2), and we have now sent this problem to Darmstadt, where the author of the record algorithm lives.

List of readers who sent correct solutions
(Beginning on p. 26)

39; E. Postnikov (Kursk) 34; V. Redelman (Baku) 30, 32, 39, 40; N. Rozachev (Alma-Ata) 29, 30, 32—36, 39, 40; I. Rybakov (Oktyabrsky) 30; V. Rybachuk (Vinnitsa) 29, 30, 32; A. Rybkin (Tashkent) 33, 34, 36; D. Savin (Moscow) 30; S. Samsonov (Stary Oskol) 30, 34; V. Svirdenko (Troitsk) 29—31; A. Serafimovich (Borisov) 29, 30, 32, 33, 35, 39; S. Simakin (Nizhny Tagil) 29; A. Slisarenko (Kiev) 29, 30, 32, 34, 35; D. Smirnov (Kuznetsov) 32; D. Sokolov (Kosmodemyansk) 30; A. Solodushki (Stepnogorsk) 30; A. Sorokin (Moscow) 29, 30; L. Stenyukin (Michurinsk) 30; A. Stekhnovich (Lvov) 29, 30; A. Tarasov (Pyatigorsk) 36; O. Teitelbom (Chernogolovka, Moscow Region) 29, 30, 32; S. Timoshuk (Chernitsa, Rovno Region) 30, 31; A. Timchenko (Alma-Ata) 30; V. Tkachenko (Zaporozhye) 30, 35, 36, 39; V. Tolpekin (Odessa) 30, 32, 36; S. Tumakha (Kiev) 28—32, 34—37, 39—41; D. Fedorets (Kharkov) 28, 30, 40, 42; D. Fedotov (Alma-Ata) 34, 36, 39, 40; S. Filin (Voronezh) 30, 32; A. Khamkhidko (Stary Oskol) 30; R. Khapkov (Stary Oskol) 29, 30, 33—35, 39, 42; M. Khimchits (Kuznetsovsk) 30, 32; A. Khrenov (Moscow) 29, 30; P. Khrutts (Brest) 30, 32; E. Tsyplin (Severodvinsk) 30; A. Cherny (Moscow) 29, 30; A. Chesnokov (Volsk) 30; A. Chuiz (Brest) 30, 32; S. Shaev (Kulyasov, Atyshevo District) 30; I. Shirlev (Kuznetsovsk) 30, 32, 34—36, 38, 39, 42; A. Shkurenko (Dnepropetrovsk) 29, 30, 32, 35, 37, 39; S. Sholdan (Falesty) 30; V. Shorin (Obninsk) 30, 32, 34, 35; O. Shyrko (Kiev) 30, 34—37, 39—42; I. Shumovich (Nikolaev) 28—31; D. Shumsky (Brest) 30, 32; D. Yudin (Samara) 28—30, 32; R. Yakunov (Kuznetsovsk) 39, 41, 42; R. Yachenko (Kuznetsovsk) 29, 30, 32, 34—37, 39, 41, 42; D. Yarotsky (Borisov) 29, 30, 32, 34, 35.
