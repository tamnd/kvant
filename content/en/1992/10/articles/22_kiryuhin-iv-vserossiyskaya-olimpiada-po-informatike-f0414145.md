---
id: 1992-10-kiryuhin-iv-vserossiyskaya-olimpiada-po-informatike-f0414145
issue: kvant_1992_10
year: 1992
number: "10"
title: IV All-Russian Olympiad in Informatics
authors:
  - Кирюхин В. М.
rubric: raznoe
rubric_sub: Разное
page_first: 68
page_last: 68
page_labels: "66"
lang: en
source: kvant_digital
extraction: vision
content_sha256: ce3d3992fdd2121891c79ee7bcdac6e01144e845c726a9429c4b371dea1115e7
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1992/10/articles/22_kiryuhin-iv-vserossiyskaya-olimpiada-po-informatike-f0414145.md
source_content_sha256: 77b3e9690db1ea883a1614fb17b478049f5168b8ee837f06643586bca6fb448d
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 66⟧

---
running_head:
folio:
---

IV All-Russian
Olympiad
in Informatics

One consequence of the turbulent political events that have taken place since the previous All-Russian Olympiad in informatics was its rise to the level of an olympiad of general significance. To correspond to the new status, the organisation of this olympiad had in many respects to be reworked. This year teams of Moscow, St Petersburg and the specialised boarding schools, which had traditionally achieved high results at the former All-Union competitions, took part in it. As a result, 102 schoolchildren from more than 70 territories of Russia gathered in Troitsk, a town near Moscow, from 22 to 27 March.

The holding of the olympiad was complicated by organisational and financial problems, so that less than a month before it began it could not be said definitely where it would take place. In this difficult situation all the cares of holding the IV All-Russian Olympiad in informatics were taken on by the Committee for Public Education of the administration of the Moscow region, headed by its chairman V. Egorov. Thanks to his efforts and the enthusiasm of the staff of the Troitsk informatics centre «Baytik», the olympiad took place and, by the accounts of all the participants, was held at a level worthy of such olympiads.

As at all the past international and all-Union olympiads in informatics, both rounds were of equal standing here. In each round the participants were offered one problem, and four hours were allotted for its solution. Any literature might be used; only the use of diskettes with non-standard software was forbidden.

The approach to forming the olympiad problems also changed. Whereas formerly several problems of different kinds were offered, this time in each round the problem was of a multi-level character and contained several parts of differing difficulty, united by a common idea.

After careful discussion of the proposed problems, the jury, headed by the remarkable director of the Troitsk Institute of Innovation and Thermonuclear Research D. Sobolenko, selected the following two.

Problem of the first round
(author V. Prozhorov)

Let $W$ be the set of all closed simply connected broken lines on the coordinate plane $xOy$ satisfying the conditions:

a) any two adjacent links of the broken line are mutually perpendicular;
b) each link of the broken line is parallel to one of the coordinate axes;
c) the broken line has no self-intersections or self-tangencies;
d) $(x1, y1), \dots, (xN, yN)$ are the integer coordinates of all the points where the broken line has a bend (the order of numbering is arbitrary and unknown), $N$ is the number of bends.

Required:
A. To write, if possible, optimal (in execution time) programs (with justification of the algorithms) which, from given $N$ and $(x1, y1), \dots, (xN, yN)$, would produce and display on the monitor screen:

1) some broken line from the set $W$;
2) a broken line from the set $W$ having the greatest length, and the value of this length;
3) a broken line from the set $W$ enclosing the greatest area, and the value of this area;
4) the number of broken lines in the set $W$.

B. To solve problem A with item 6) removed from the definition of $W$.

Note. A broken line is called simply connected if from any point of it one can get to any other point of it by moving along this broken line.

Problem of the second round
(authors E. Andreeva and A. Marchenko)

On a passenger's ticket more holes were punched than there are prongs in the punch. The passenger claimed that he had used only one punch, but several times. The inspector needs to determine whether the given arrangement of holes could have been obtained with one and the same punch, if it may be used from both sides an unlimited number of times and arbitrarily moved and turned relative to the ticket. The holes do not go beyond the edges of the ticket. $N$ ($N<10$) holes were punched in the ticket.

Required:
A. For a punch with two prongs ($S=2$), to write a program which:

1) Determines whether the given arrangement of holes in the ticket can be obtained with the punch. If it is possible, the appearance of the ticket after each press of the punch is displayed. Otherwise it outputs a corresponding message.

2) Determines the number $K$ of different punches, each of which can punch the given configuration.

3) For $K=0$ (see item 2) finds a punch with which the given configuration can be punched.

4) Finds the minimum number of presses required to punch the given configuration
