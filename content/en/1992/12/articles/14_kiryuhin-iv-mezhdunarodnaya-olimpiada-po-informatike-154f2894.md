---
id: 1992-12-kiryuhin-iv-mezhdunarodnaya-olimpiada-po-informatike-154f2894
issue: kvant_1992_12
year: 1992
number: "12"
title: The Fourth International Olympiad in Informatics
authors:
  - Кирюхин В. М.
rubric: olimpiady
rubric_sub: Олимпиады
page_first: 58
page_last: 63
page_labels: 56-61
lang: en
source: kvant_digital
extraction: vision
content_sha256: 6d36ac4591e92a1bd2ce8b86b1b3638e28c29df6809ccbda62a91082a96bcd6b
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1992/12/articles/14_kiryuhin-iv-mezhdunarodnaya-olimpiada-po-informatike-154f2894.md
source_content_sha256: ca957c24f985a0ec0e1382e81a5a7ac215fd2d49333ca96f52108f7c3f01151c
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 56⟧

The Fourth International Olympiad in Informatics

Candidate of Technical Sciences
V. KIRYUKHIN

This year the International Olympiad in Informatics (IOI-92) was hosted by Germany. The Olympiad was held from 12 to 21 July in Bonn and drew a great many participants. In all, representatives of 50 countries from every continent took part. In the contests themselves 166 schoolchildren from 45 countries competed, each team being allowed no more than four members.

The drawing of so many participants into the Olympiad indicates the continuing growth in popularity of the International Olympiad in Informatics, and the attention that many countries pay to finding and training young talent in informatics and computer technology. The participation of teams from the USA, South Korea, Australia and South Africa in IOI-92 considerably increased the already high competition for the right to be a winner of the Olympiad.

At this Olympiad Russia, Ukraine, Belarus and the Baltic states were represented by separate teams. The Russian team, chosen on the results of the national olympiad, the olympiad of the CIS and Baltic countries, and training camps, consisted of Sergei Yoffe, a graduate of School No. 82 in Chernogolovka, Moscow Region, Dmitry Zhukov and Evgeny Kuz-

⟦folio 57⟧

---
running_head:
folio:
---

and Dmitry Davydok, a graduate of School No. 239 in St. Petersburg.

The national preparatory committee of IOI-92, headed by Professor F. Krieckebert and Dr. P. Heiderhof, did everything possible to ensure a successful Olympiad. On the occasion of the opening of IOI-92 the mayor of Bonn gave a formal reception in the city town hall. The opening itself took place at the residence of the board of directors of the national research centre for informatics and information technology (GMD). Many kind words and good wishes were addressed to the contestants at the opening ceremony, but all their thoughts were on the coming contests. Each tried to answer the question of whether he would become a winner of the Olympiad or not.

As is traditional, IOI-92 was held in two rounds. Compared with earlier international olympiads, the length of each round at this one was increased to five hours. In both rounds the participants were given one problem each, chosen by the members of the international jury immediately before the round from a set of problems prepared by the scientific committee. The following problems were chosen by vote.

Problem of Round I, "Islands in the Sea"

The layout of islands in a sea is represented by a grid of size $N \times N$. Each island is marked by the symbol "*" at a node of this grid. The task is to reconstruct the map of the sea islands from encoded information about the distribution of islands along the rows and columns. To illustrate the principle of encoding, consider the following map and its corresponding codes:

* * * 1 2
* * * * 3 1
* * * * 1 1 1
* * * * * 5
* * * * * 2 1 1
* * 1

The numbers to the right of the map in this figure are the codes and give the order and size of the groups of islands in the corresponding rows of the grid. For example, the digits "1 2" in the first row mean that the first row contains a group of one island, followed by a group of two islands.

To the left and right of each group of islands there is sea of arbitrary extent. Similarly, the sequence "1 1 1" in the first column under the map of islands means that the first column contains three groups of islands, each of one island, and so on.

Statement of the problem

Write a program that performs the following actions (steps) until the given input file, containing several independent blocks of information, has been read completely:

1. Reads the next block of information from the input ASCII file (the structure of this file is given in Example 1) and displays it on the screen.

Example 1

6
1 2 0 ← line for the first row
3 1 0
1 1 1 0
5 0
2 1 1 0
1 0
1 1 1 0 ← line for the first column
1 2 0
4 0
2 3 0
2 0
1 2 0

Example 2

Block of input information
4 Columns 1 2 3 4
0 Row 1
1 0 Row 2 *
2 0 Row 3 * *
0 Row 4
0
1 0
2 0
0

Example 3

2
0
0
2 0
2 0

For these data no map exists.

Example 4

2
1 0
1 0
1 0
1 0

These data are satisfied by two different maps.

Each block of information begins with the size of the square grid, followed by the group of two islands.

⟦folio 58⟧

---
running_head:
folio:
---

the code information on the horizontal and vertical distribution of islands. The code for each individual row and column is a separate line of the file and consists of a sequence of numbers separated by spaces. Each line ends with a zero. The information on all the rows comes first, then that on the columns.

2. Reconstructs the map (or all the maps, if the solution is not unique, as in Example 4) and displays it (them) on the screen.

3. Appends the map (maps) to the end of the output ASCII file. Each empty place in the grid must be represented by two spaces, and each island by the symbol "*" (an asterisk and a space). If the solution is ambiguous, the different maps must be separated from one another by an empty line. If the map cannot be reconstructed, write "no map" in the corresponding second line of the output file. Solutions belonging to different blocks of information in the input file must be separated in the output file by a line reading "next problem".

Technical restrictions

1. N must be at least 1 and at most 8.

2. The resulting program must be placed in a text ASCII file named "C:\IOI\DAY-1\413-PROG.xxx". The extension .xxx is .PAS for PASCAL, .C for C, .BAS for BASIC, .LOG for LOGO.

3. The name of the input ASCII file must be "C:\IOI\DAY-1\413-SEAS.IN".

Problem of Round II, "Conquering the Summit"

A mountaineering club consists of P members, numbered from 1 to P. Every climber ascends the mountain at the same speed, and the speed of ascent does not differ from the speed of descent. Climber number i consumes C(i) units of resources per day both on the ascent and on the descent, and can carry at any moment no more than S(i) such units.

It is assumed that a climber can reach the summit in N days if fully supplied with resources for both ascent and descent. The mountain may be so high that a single climber cannot carry from the start all the resources necessary for the ascent and descent. Therefore a group of climbers starts at the same place and at the same time in order to make the ascent possible. A climber may begin to descend without having reached the summit, giving all the resources he does not need for the descent to other climbers, who must be able to take them. The climbers do not separate during the expedition.

The task is to draw up the schedule of the ascent for the mountaineering club.

At least one climber must reach the summit, and all climbers included in the ascending group must return to the starting point, having used up all their resources.

Statement of the problem

Write a program that does the following:

1. Reads from the keyboard the number of days N required to reach the summit, the number P of club members, and the numbers S(i), C(i) for all i from 1 to P.

All input data are integers; real data will not be entered. Repeat the request for input data that make no sense.

2. Determines the schedule for the ascent, the numbers of the climbers a(1), a(2), ... a(k) forming the ascending group, and the numbers M(j) (for all j from 1 to k) giving the number of units of resources taken by each climber at the start.

Reports if no such schedule can be drawn up for the given N, S(i) and C(i).

3. Outputs the following information to the screen:

a) the number k of climbers taking part in the ascent (the size of the ascending group);

b) the total amount of resources required for this;

b) the numbers of the climbers taking part in the ascent a(1), a(2), ..., a(k);

г) for each a(j), how many units of resources he brings back from the start;

d) for each a(j), the number of days after which he begins to descend.

4. The schedule found should be close to optimal. A schedule is optimal if:

a) the number of climbers taking part in the ascent, needed for one of them to reach the summit, is minimal;

b) the average [sic] for the group, the total number of units of resources taken from the start, is minimal.

Technical restrictions

1. Place your resulting program in a text ASCII file named "C:\IOI\DAY-2\422-PROG.xxx". The extension .xxx is .PAS for PASCAL, .C for C, .BAS for BASIC, .LOG for LOGO.

2. The program must not accept input data if N<1 or N>100, or if P<1 or P>20.

Example:

The following dialogue with your program is possible:

Number of days required to reach the summit — 4

Number of climbers in the club — 5

Maximum resources for climber 1 — 7

⟦folio 59⟧

---
running_head:
folio:
---

Daily resource consumption for climber 1 — 1
Maximum resources for climber 2 — 8
Daily resource consumption for climber 2 — 2
Maximum resources for climber 3 — 12
Daily resource consumption for climber 3 — 2
Maximum resources for climber 4 — 15
Daily resource consumption for climber 4 — 3
Maximum resources for climber 5 — 7
Daily resource consumption for climber 5 — 1
2 climbers are required to conquer the summit.
10 units of resources in all are necessary for this.
Climbers 1, 5 will climb.
Climber 1 will take 7 units of resources and will begin to descend after 4 days.
Climber 5 will take 3 units of resources and will begin to descend after 1 day.
Do you want to plan an ascent for another mountaineering club? (Y/N) —↓.
Number of days required to reach the summit — 2
Number of climbers in the club — 1
Maximum resources for climber 1 — 3
Daily resource consumption for climber 1 — 1
The ascent is impossible.
Do you want to plan an ascent for another mountaineering club (Y/N) — N. Goodbye.

For the duration of the Olympiad each participant was assigned a personal IBM PC AT (286) computer. All the computers were joined in a local network. To solve the problems set, only one of the programming systems installed on the computer could be used: Turbo Pascal v. 5.5 and v. 6.0, Borland C++ v. 2.0 and Microsoft C v. 5, Quick C, Quick Basic v. 4.5 and GWBasic, LCN Logo v. 2.

Most of the participants chose Turbo Pascal from the systems offered, 69 using version 6.0 and 42 version 5.5. Fourteen people worked in the C++ environment. Eleven contestants used Quick Basic. The remaining systems accounted for a negligible number of participants.

All programs were submitted to the international jury and the coordinating committee in executable form. The correctness of their operation was assessed by tests, taking into account the input-output specifications given in the statements of the problems. The assessment criteria were also contained in the problem statements, and checking was carried out in strict accordance with them. Tables 1 and 2 give the scoring for each problem.

The problems of both rounds proved about equal in difficulty for the contestants, although the second problem contained a few more difficult points. The results of the Olympiad say the same. Many participants solved the problems of both rounds completely, scoring the maximum number of points.

As a result twelve contestants received 200 points each. The international jury deliberated for a long time over how to distribute the prizes among them, since the main prizes, computers of various types (including notebooks), were fewer than this number. In the end it was decided to determine the actual owners of the expensive prizes by lot. In addition, all of them received gold medals. Among them were three schoolchildren from China, two each from the USA and Thailand, and one each from Hungary, Vietnam, Czechoslovakia, Sweden and South Korea. The participant from Sweden, who scored 198 points, was also awarded a gold medal.

Table 1

Solutions assessed Points

1. Reading a block of information from the input file and displaying it on the screen
2. Processing all blocks of information one after another until the input file has been read completely
3. Reconstructing one map for each block of information (if a solution exists) and displaying it on the screen
4. Writing the solution map to the output file
5. Reconstructing all possible maps (if the solution is not unique) and displaying them on the screen
6. Writing correctly separated solution maps to the output file
7. Identifying blocks of information for which no solution exists
8. Meeting all the technical requirements

⟦folio 60⟧

---
running_head:
folio:
---

Silver medals went to all who scored 175-195 points. Among them were Dmitry Zhukov (187 points) of the Russian team, Aleksei Skovortsov (185 points) of Ukraine, Girts Karnitis (185 points) of Latvia and Vladimir Bely (185 points) of Belarus.

Bronze medals were awarded to schoolchildren who scored 123-172 points. The largest number of bronze medals, three each, went to the teams of Russia, Germany, Ukraine and Lithuania. They were won by Sergei Yoffe (170 points), Evgeny Kuznetsov (165 points) and Dmitry Davydok (131 points) of the Russian team, Pavel Matlash (158 points), Denis Filipenko (155 points) and Vitaly Bondarenko (124 points) of the Ukrainian team, Gidrius Meinorus (170 points), Valdas Ambazusha (160 points) and Maris Alburga (140 points) of the Lithuanian team. Among the countries of the near abroad, bronze medals also went to Sergei Gafurov (150 points) of Belarus, Andris Galans (139 points) of Latvia and Peter Laud (125 points) of Estonia.

The best results at this Olympiad were shown by the schoolchildren of China. They received three gold medals and one silver, scoring 785 points in all. Next came the teams of Thailand (743 points), Sweden (731 points) and South Korea (728 points).

The increase in the number of participants considerably sharpened the struggle for places. It is gratifying that, despite the existing difficulties, the Russian team confirmed its high standing. In the number of medals won our team took sixth place (652 points), losing by a small margin to the hosts of the Olympiad, the German team (671 points), and ahead of the very strong teams of Czechoslovakia, the USA, Bulgaria, Argentina, Poland, Romania and Great Britain.

Our boys fell a little short of winning gold medals. As in previous years, despite a high level of theoretical preparation, the lack of firm skills in the technique of programming told. One can of course speak of the lack of experience in international competition and of the boys' excessive nervousness. However, the small technical slips that were made might not have occurred had the participants had more programming practice. Unfortunately, short training camps are clearly not enough here. Nor is it possible in a few weeks to make the required skills "automatic". That takes a long time and intensive work at the computer under experienced mentors. Only constant work with gifted schoolchildren can lead to higher results, and this is what we must aim at.

It is also interesting to note the results of the competition among the teams from the former Soviet republics: Belarus, Latvia, Lithuania, Russia, Ukraine and Estonia. First place here went to the Russian team. The strong Ukrainian team trailed the Russian team by 31 points. After them came the teams of Lithuania and Belarus. Had the states named performed as a single team, as before, then, scoring 742 points, this team would have taken third place after China and Thailand, and would have had four silver medals, as in the previous year.

The days of IOI-92 passed quickly. Besides the contests, the participants had the opportunity to see the sights of Germany, to become acquainted with the newest developments in information technology and to meet leading specialists in this field. In the foyer of the hotel an interesting exhibition was set up by Siemens Nixdorf, the sponsor of IOI-92, which did much for the successful holding of these contests. Meetings with representatives of various computer firms at the publishing hou-

⟦folio 61⟧

---
running_head:
folio:
---

se Springer-Verlag in Heidelberg and a visit to the television centre in Cologne were memorable. Particular interest was aroused by the lecture of Dr. N. Thalmann on the synthesis of computer films on the basis of a three-dimensional representation of an actor, after which one such film was shown, and all the participants received as gifts books of similar content with the authors' autographs.

The closing of IOI-92 took place likewise at the residence of the GMD firm. The winners received the prizes and medals they had won in hard competition. Gifts were presented to the defeated as a keepsake. And although most of the participants were left without medals, a smile did not leave the faces of either group. As Professor R. Ortleb, the Federal Minister of Education and Science of Germany, aptly remarked in his speech, "IOI-92 is only one competition, though a hard one, and in life there will be many such competitions, and the one who wins them will be the one who can distribute his strength properly and learn to overcome the difficulties that arise."

The next International Olympiad in Informatics will be held in Argentina in October 1993. The international committee has in the main kept the rules of the competition for next year. The changes concern only the working programming systems, for which Turbo Pascal v. 6.0, Borland C++ v. 2.0, and also Quick Basic or GWBasic have been approved.

As the experience of IOI-92 has shown, to achieve success in such competitions one must be equally good at the technique of programming and at the methods of solving non-standard problems, such as olympiad problems are. One hopes that the next generation of olympiad contestants will be able to take account of the experience of their predecessors and worthily represent our country in Argentina.
