---
id: 1992-12-kotova-vokrug-tetrisa-f28a25eb
issue: kvant_1992_12
year: 1992
number: "12"
title: Around "Tetris"
authors:
  - Котова А. Ю.
rubric: raznoe
rubric_sub: Разное
page_first: 51
page_last: 52
page_labels: 49-50
lang: en
source: kvant_digital
extraction: vision
content_sha256: 3a8f7d89d6b38f915551e3cbcc9fdfd5dc5124d671184d51eeee7e249d85af5b
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1992/12/articles/12_kotova-vokrug-tetrisa-f28a25eb.md
source_content_sha256: 287b70417ea9f3d6819978303839d612aae479f0669e008bd44d7818c433974d
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 49⟧

---
running_head:
folio:
---

Around
"Tetris"
It seems there is no one now who has not heard of one of the most popular computer games in the world, "Tetris". They say that the Moscow programmer Alexey Pazhitnov invented it with the rather old puzzle "Pentomino" in his hands. In that puzzle one has to assemble various figures from a given set of flat pieces, which are all possible configurations of 5 identical small squares. This puzzle, meant for unhurried, thoughtful solving, turned into a dynamic game played "against the clock", first two-dimensional ("Tetris" itself), then three-dimensional (for example, "Blockout"); then came a variety of versions: younger brothers, nephews and even grandchildren of "Tetris".
For those who have never been lucky enough to sit down at a computer with this game, we describe it.
Small figures fall one at a time into a flat "glass" (all possible constructions of four identical unit squares; incidentally, this is why the game is called "Tetris", from the word "tetra", "four" in Greek). The player can rotate the falling figure and shift it to the left or to the right. When one figure has landed, the machine drops the next. Your task is to lay these figures so as to fill some horizontal row. If you manage to do this without leaving empty cells in the row, the whole filled row disappears with a cheerful grunt. The game ends in a victory for the machine if the whole glass turns out to be filled to the top with figures, so that every horizontal row has gaps left and not a single row can disappear any more. A "win" for the player means an endless game. In reality the game always ends, since a human is prone to error, and a mischievous imp somewhere inside the computer grows ever more inventive, throwing faster and faster exactly those figures that do not want to be laid the way you would like.
Since "Tetris" has existed for more than 10 years, it has had time to raise many questions among its most devoted admirers. Thus, in the MIPT newspaper "Za nauku" we found the following purely mathematical problem, formulated by G. Georgdzhev:
"Players of "Tetris" often complain of bad luck. But is there "fatal" bad luck in "Tetris"? Specifically:
a) Is there a sequence of "Tetris" figures that cannot be laid by any actions whatsoever according to the rules?
b) If the answer to part a) is negative, then perhaps "weak" bad luck is possible? Imagine that someone chooses the figures depending on the player's actions with the aim of "burying" him. Will he always succeed?"
We came across the answer to these questions... in the English magazine "Eureka".
It is unlikely that the English researchers read the small-circulation newspaper of the Moscow physicists, so the conclusion suggests itself: the need to study "Tetris" arises always!
This is what Richard Tucker writes in "Eureka": "We demonstrate here that in fact the imp can announce in advance the sequence of falling figures, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game, allowing the game,弥补 ... beginning with a "brick", then a hole, and then anything at all; a 01-row begins

⟦folio 50⟧

---
running_head:
folio:
---

with an empty cell, then comes a "brick", then anything at all; in a 00-row both first cells are empty," writes R. Tucker. As you see, the approach is scientific. And the proof of the above statement is absolutely rigorous.

Suppose that in the middle of the game the imp begins to throw only the figures S and Z. Then the number of 01-rows cannot decrease, since the only way to get rid of such a row is to put Z' at the left edge; but then a new 01-row arises in place of the old one. If we suppose that the player knows a winning strategy, that is, can play indefinitely, there must come a moment after which the number of 01-rows remains constant.

Consider now the next row above this one that is not a 00-row. If it is a 01-row, the only figure that can be put in the leftmost column is Z'; so a "Z'-tower" will have to be built in the two left columns. If it is an 11-row, nothing can be put in the left columns without creating a new 01-row; if it is a 10-row, the only way not to create new 01-rows is to put the figure S' here, and then an "S'-tower" is possible.

It turns out that the two columns of the left wall of the glass will be filled with a tower of one of these two types. Considering the next two columns, we see that in them too only S'- or Z'-towers can be built. By induction, the whole width of the glass will have to be built up with such towers; and one can avoid losing only if the width of the glass is an even number (in cells) and if the towers grow evenly.

"Now I can give a winning strategy for the imp," R. Tucker reports in conclusion. It is as follows.

Having chosen some irrational number between 0 and 1, the imp tries to throw the figures S and Z so that the ratio of the number of figures S to the number of figures Z approaches this irrational number. The player can do nothing, since the towers then grow unevenly and horizontal rows accumulate...

Having answered part of the questions, R. Tucker at once posed new ones: 1) For a given width of the glass, for what n will the imp force the game to end by making the player fill more than n lines? 2) For which other subsets of the set of "Tetris" figures can the imp win using only the figures of that subset?

And here is one more problem, apparently one that never arose for the Western "Tetris scholars", since they are provided with good personal computers. What is a person to do who wants to play "Tetris" but has access only to a programmable microcalculator?

A very simplified "Tetris" was implemented on the MK-85 by D. Demidov. Here the moving elements of the game are sticks, that is, "—" signs, which move across the screen from right to left. After the program is started it first asks what difficulty of game you choose: "How many lines?" In reply one must enter a number from 5 to 10. Then horizontal sticks begin to appear one after another and move to the left. Their flight can be controlled with the keys "1" (up) and "2" (down). One must build a vertical "stack" from the sticks, and a point is scored for each placed stick. When you build at the left edge of the display a full stack of seven sticks, it disappears, and everything that remains to the right of it on the display shifts one position to the left. If, however, a row comes to contain as many sticks in a row as the number of lines you chose at the start of the game, you have lost.

The microcalculator must work in the high-speed mode.

Of course, it is enough that the sticks do not rotate, and that there are no squiggles (like the letter "L", for example); they would complicate the game and make it more interesting. So there is greater scope here for imagination.
