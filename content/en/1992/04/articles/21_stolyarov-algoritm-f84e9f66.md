---
id: 1992-4-stolyarov-algoritm-f84e9f66
issue: kvant_1992_4
year: 1992
number: "4"
title: Algorithm
authors:
  - Столяров Л.
rubric: raznoe
rubric_sub: Разное
page_first: 62
page_last: 64
page_labels: 60-62
lang: en
source: kvant_digital
extraction: vision
content_sha256: 1f77cb260ecfe77f7de58dc46fbbce43d823f36b477c7375e0121fccc9c13163
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1992/04/articles/21_stolyarov-algoritm-f84e9f66.md
source_content_sha256: 34bf444ca7672c47fa5fab384520eea11085ffe2e06dc99f013aa036e490c23a
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 60⟧

---
running_head:
folio:
---

Algorithm

Doctor of Physical and Mathematical Sciences
L. STOLYAROV

The word «algorithm» entered our lexicon firmly with the appearance of electronic computers, as a name for a collection of actions making up some process. And although what we usually have in mind here is the process of solving some problem, a culinary recipe, the instructions for using a washing machine, and many other rules often unconnected with mathematics are also algorithms. In mathematics, too, purely geometric problems such as construction problems contain algorithms in their solutions.

The term «algorithm» derives from the name of the scholar of the eighth and ninth centuries al-Khwarizmi. His name tells us that he was born in the city of Khorezm (which is now part of Uzbekistan). Al-Khwarizmi spent most of his life at the courts of two Baghdad caliphs. With his name is connected the creation in Baghdad of the «House of Wisdom» — the Baghdad repository of manuscripts. Of al-Khwarizmi's mathematical works only two have come down to us — an algebraic one and an arithmetical one. The algebraic work is called «Al-jabr wal-muqabala», which means «Restoration and Opposition». By restoration he meant the transfer of negative terms to the other side of an equation, and by opposition the cancellation of equal terms on different sides of an equation. From the title of this book the word algebra was born. The second book, long considered lost, was found in 1857 in the library of Cambridge University. More precisely, its translation into Latin was found. In this book clear rules for arithmetical operations are given, practically the same as those used now. The first lines of this book were translated thus: «Algoritmi said. Let us render due praise to God, our leader and defender». So the name al-Khwarizmi became Algoritmi, whence the word algorithm appeared. It was brought into use by the German mathematician Ernst Schröder (1841—1902) to denote computational procedures of a mechanical character.

The intuitive notion of an algorithm as a system of prescriptions for actions could not satisfy mathematicians already in the last century, to say nothing of the present one, when informatics has firmly entered all spheres of human activity.

In the twenties of our century the task of defining the concept of an algorithm precisely became one of the central problems of mathematics. The point is that at that time there were two points of view on mathematical problems:

1. All problems are algorithmically solvable, but for some of them an algorithm has not yet been found, since the corresponding branches of mathematics have not yet been developed.

⟦folio 61⟧

---
running_head:
folio:
---

2. There are problems for the solution of which no algorithm can exist at all.

The supporters of the second point of view turned out to be right, but in order to substantiate it a precise definition of an algorithm was necessary. This was done by the labours of a whole galaxy of mathematicians, among whom were K. Gödel, A. Church, S. Kleene, A. Turing, E. Post, A. Markov, A. Kolmogorov and many others.

The precise definition of the concept of an algorithm has made it possible by now to prove the algorithmic unsolvability of more than ten mathematical problems. Among them is the well-known tenth problem of D. Hilbert, the outstanding German mathematician of the end of the last and the beginning of the present century, who formulated a list of the most important problems of mathematics of his time.

Hilbert's tenth problem is connected with the solution of so-called «Diophantine equations», that is, equations of the form $P(x_1, x_2, \dots, x_n) = 0$, where $P$ is a polynomial with integer coefficients, for example $x + y + z = 1$ or $x^n + y^n = z^n$. Hilbert formulated it thus:

«Given an arbitrary Diophantine equation with any number of unknowns..., it is required to indicate a general method by which one could determine in a finite number of steps whether the given equation has a solution in integers or not».

There is reason to think that Hilbert was convinced of the existence of a general method and wanted to stimulate the search for it. The algorithmic unsolvability of this problem was proved in 1970 by the Soviet mathematician Yu. Matiyasevich, whose talent had shown itself already in his school years at mathematical olympiads.

We shall try to acquaint the reader with various views on the concept of an algorithm in later issues of the magazine, and now we formulate the modern intuitive notions of algorithms for data-processing procedures adopted in computing practice.

1. Data

The objects with which one has to operate are customarily called constructive objects. An algorithm transforms initial constructive objects into resulting constructive objects.

1.1. Identification of data

Each constructive object must be identified (distinguished) among other constructive objects in one way or another. Thus, for example, digits are distinguished by their writing, chess pieces by their designation, colour and the coordinates of their position on the chessboard.

1.2. Structure of data

Among the collection of constructive objects, those that are given initially are singled out. They are called elementary, and their collection is called the alphabet. The remaining constructive objects are called complex and are created from the elements by means of one operation or another. For example, natural numbers are represented by strings of digits.

1.3. Finiteness of data

The alphabet must always contain a finite number of elements. At the same time an infinite number of complex constructive objects can be formed from the elements of the alphabet. Thus from an alphabet containing only the ten digits the set of natural numbers can be formed, which is infinite, but the set of natural numbers cannot belong to the alphabet.

2. Process

An algorithmic process is divided into separate steps. Each step transforms the state that arose before this step into another, subsequent state. States are described as a set of constructive objects. The transformation is performed by one operation from a finite list of operations specially introduced for each constructive object.

⟦folio 62⟧

---
running_head:
folio:
---

3. Processor

The processor performs the actions of transforming a state and of recording and storing information about the state. The actions are performed in accordance with a given order of selection of commands. The recording of the commands in some language, together with the convention on the order of their execution, constitutes a concrete algorithm. This language may be a programming language (Basic, Pascal, Fortran), the language of Turing machines, or the ordinary human language in which, for example, the rules of addition of numbers are written in al-Khwarizmi's book.

Of course, not every process of transforming one state into another can be called an algorithm. Thus the physical process of converting the energy of falling water into electrical energy is not customarily called an algorithm.

Algorithmic processes must satisfy a number of requirements.

Determinacy

When an algorithm is applied to the same initial data the same result must always be obtained, therefore, say, the process of transforming one state into another must satisfy a number of requirements.

List of readers who sent correct solutions

(Beginning on p. 33)

ko (Mukachevo) 08,10; S. Makarov (Usinsk) 08—11; S. Malatskaya (Kuznetsovsk) 09,11; Yu. Maravin (Evpatoriya) 98,99,02—12; A. Matrunichi (Uzhgorod) 98—06,08,10,11; M. Makhmudov (Isfara) 03—06,08—11; P. Melentyev (Stary Oskol) 98,06,08,11; V. Mushik (Kuznetsovsk) 11; A. Myasoyed (Stary Oskol) 08,11; A. Nemurenko (Kiev) 98—01,03—12; M. Nemirovsky (Odessa) 98,02,04,06,08,10—12; A. Nosikov (Vinnitsa) 08,11; A. Ovsyannikov (Stary Oskol) 08; A. Olkhovets (Kiev) 98,99,02—06,08—11; A. Ordabaev (Alma-Ata) 03—06,08,10,11; D. Ostrovsky (St. Petersburg) 98,01,02,08,10—12; Kh. Otzhenev (Urgench) 08; D. Pastukhov (Vitebsk) 98,00,02,04—11; D. Petraitis (Volsk) 04,06,08,11; Ya. Pikaev (Vladivostok) 03; A. Pikaov (Kanash) 98,02; M. Pletokhov (Brest) 00,02—06,08—11; V. Ponkratov (Stary Oskol) 08,11; S. Rassadin (Minsk) 03,04,08,09,11,12; E. Rosly (Omsk) 05,06,11; D. Ruzmetov (Urgench) 08; Sh. Ruzmetov (Khiva district, Khorezm region) 03,08,11; V. Rybauk (Vinnitsa) 00,03,08,11; S. Samsonov (Stary Oskol) 08,11; I. Sikharuldze (Tbilisi) 11; D. Smirnov (Kuznetsovsk) 03,04; A. Soklakov (Brest) 04,08,11; A. Terentyev (Kanash) 98,00,02,04—06,08,11; S. Timoshuk (village of Chernitsa, Rovno region) 08,09,11; V. Tolpekin (Odessa) 99,03,04,06,09,11; S. Tumachka (Kiev) 08,09,11; A. Faizuldze (Shavat district, Khorezm region) 03,04,08,10,11; D. Fedorets (Kharkov) 04; R. Khapkov (Stary Oskol) 08,11; A. Khatskevich (Brest) 98,02; D. Chizsheev (St. Petersburg) 03,04,06,08—11; D. Chirkin (Grozny) 00,02—04,07; A. Chisty (Brest) 00,02—06,08,10,11; D. Chuchkan (Baranovichi) 06,07,10—12; I. Shirev (Kuznetsovsk) 03,04,09,11; A. Shpazin (Mariupol) 98—00,02,04—06,08—12; O. Shyrko (Kiev) 98—12; I. Shumovich (Nikolaev) 08,09,12; T. Shutenko (Mariupol) 98—12; D. Yudin (Samsonov) 98,02,04,05,08—11; R. Yakunov (Kuznetsovsk) 98,99,01—04,06,08—11; R. Yachenko (Kuznetsovsk) 03,04,08,09,11.
