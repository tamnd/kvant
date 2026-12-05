---
id: 1992-9-holidey-oshelomlyayuschee-vpechatlenie-64a2463a
issue: kvant_1992_9
year: 1992
number: "9"
title: A Staggering Impression
authors:
  - Холидей Д.
rubric: kvant-dlya-mladshih-shkolnikov
rubric_sub: «Квант» для младших школьников
page_first: 44
page_last: 46
page_labels: 42-44
lang: en
source: kvant_digital
extraction: vision
content_sha256: f9d691ad191c72a643bd1e993fa4a75660b497c802c5519320a4ede97c5cc598
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1992/09/articles/08_holidey-oshelomlyayuschee-vpechatlenie-64a2463a.md
source_content_sha256: 49d9a3626189ba0f9fa2e000e0f2abacac7c8c877f691570c84d2fe008ca9ab7
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 42⟧

---
running_head:
folio:
---

D. HOLIDAY

The solution of some physics problems requires calculations of the highest accuracy. However, the solution of many other problems may be approximate. Physicists are proud that they can answer rigorously questions that require an answer "to within an order of magnitude", making approximate estimates based on common sense. Here is a typical example:

How many atoms of rubber are worn off the tyre of an automobile wheel in each revolution?

Problems of this kind are usually called Fermi problems, after the great physicist Enrico Fermi, who possessed the supreme art not only of posing such problems but also of solving them quickly and elegantly.

No doubt several questions have already occurred to you.

Yes, of course. First of all, does this problem have any practical significance?

Possibly it does not, but the statement of the problem shows a curious link between the world of the infinitely small (atoms) and the macroworld (the automobile). In fact, the purpose of this problem is to help you understand how estimates should be made.

There are no numerical data in the statement of this problem. Where to begin?

We must supply the initial data ourselves — the radius of the tyre, the total mass of rubber, and so on.

But these are invented data. How, then, can you get an exact answer?

The article is borrowed from the Russian-American journal "Quantum". The author of the article, written in the form of a dialogue with the reader, is an emeritus professor of physics of the University of Pittsburgh. Translated from the English by I. Vakhurina.

42

⟦folio 43⟧

---
running_head:
folio:
---

All the same, I do not see how to determine the volume of rubber that is worn off the tyre in each revolution of the wheel.

It can be found by determining the volume of rubber worn off the tyre over the whole time of its use, and the number of revolutions of the wheel in that time. Dividing one by the other, we shall find the volume of rubber worn off in one revolution of the wheel.

Let $R$ be the outer radius of the tyre, $d$ its width, $h$ the depth of wear of the rubber and $L$ the distance the wheel has travelled over the whole time of its use. The number of revolutions of the wheel $N$ is equal to the distance travelled by the wheel divided by the circumference of the rim of the tyre:

$$N = \frac{L}{2\pi R}.$$

The volume of all the rubber $V$ is the volume of a cylinder of thickness $h$:

$$V = 2\pi Rdh.$$

Then the volume of rubber worn off the tyre in one revolution of the wheel is equal to

$$V_0 = \frac{V}{N} = \frac{2\pi Rdh}{L/(2\pi R)} = \frac{40R^2dh}{L}.$$

Note that we have replaced $\pi^2$ by 10, which is quite permissible if one takes into account the aims we are pursuing.

But there is no need at all to replace $\pi^2$ by 10. My calculator shows 9.87.

Does it seem to you that if you do not make this replacement the answer will be more accurate? Probably. However, our subsequent calculations will be so approximate that such a loss of accuracy can be freely neglected. Besides, it is much more pleasant to deal with the number 10.

Very well, suppose so. What next?

We have already made great progress, having reduced the solution of the problem to operating with quantities that can be determined. We shall soon do that. Meanwhile let us think a little about atoms.

I keep being troubled by the question of what an "atom of rubber" is. I suppose we shall not find such an element in the periodic table.

You are, of course, right. Rubber consists of molecules, which are long chains of atoms of hydrogen, carbon and oxygen. However, in this problem we are interested in certain abstract atoms, whose radius we denote by $r$.

I see. So the volume $V_a$ of such an abstract atom is the volume of a sphere of radius $r$, that is, $V_a = (4\pi/3)r^3$. Right?

One can say so. However, it is better (and simpler) to put $V_a = (2r)^3$. This assumption means that we regard atoms as tiny cubes, and this makes it possible to take account of the interatomic distances as well.

So, to get the answer we only have to divide one already known quantity by another. Right?

Right. The number of atoms of rubber worn off the tyre in one revolution of the wheel is equal to

$$n = \frac{V_0}{V_a} = \frac{40R^2dh}{L(2r)^3} = \frac{5R^2dh}{Lr^3}.$$

Now we are ready for the calculations.

Let $R = 1$ foot $\approx 30$ cm $= 3/10$ m, $d = 4$ inches $\approx 10$ cm $= 1/10$ m, $h = 1/6$ inch $\approx 4$ mm $= 4/1000$ m, $L = 50000$ mm $= 8 \cdot 10^7$ m, $r = 10^{-10}$ m$^*$). Substituting these values into the obtained expression for $n$, we must remember that all quantities must be expressed in the same units, for example in metres. Then we get

$$n = \frac{5 \cdot 3 \cdot 4}{10 \cdot 10 \cdot 1000 \cdot 8 \cdot 10^7 \cdot 10^{-30}}.$$

Do you want me to compute this expression on my calculator?

No. To manage without a calculator when solving a Fermi problem is a matter of honour. Let us rewrite the obtained expression, collecting together all the whole numbers and all the powers of 10:

$$n = \left( \frac{5 \cdot 3 \cdot 4}{8} \right) 10^{17}.$$

*) Physicists usually take the radius of an atom to be exactly $10^{-10}$ m. It is useful to remember this number. (Incidentally, the radius of a nucleus is usually taken to be $10^{-15}$ m.) (Editor's note.)

⟦folio 44⟧

---
running_head:
folio:
---

It is easy to notice that the expression in brackets is approximately equal to 20. Thus the number of atoms of rubber worn off the tyre in one revolution of the wheel is $n=2 \cdot 10^{18}$.

Should we not drop the two and round this number to $10^{18}$?

Yes, of course. The absence of the two will not affect the accuracy of our estimate.

So if someone at a party asks you "the wheel question" (and believe me, someone will!), you can look meaningfully at the ceiling and after a couple of minutes announce: "About... $10^{18}$ atoms per revolution." This is exactly how Fermi himself answered such questions.

I suggest that you practise and solve two more Fermi problems:

1. In 1980 the population of the city of Boston was 560 000 people.

How many schoolteachers were there in the city that year?

2. How many gallons of gasoline do all the private automobiles in the USA burn each year?

Big or small?

What do you think: are $10^{18}$ atoms worn off the tyre in each revolution of the wheel many or few? This question cannot be answered until you answer another question: "Many or few relative to what?" If one regards $10^{18}$ simply as a number, it is certainly large. For example, it is 10 000 000 times greater than the number of stars in the Milky Way.

However, we are speaking not simply of the number $10^{18}$ but of a number of atoms. And this is about 10 000 000 times less than the number of atoms in a glass of water.

Contest "Mathematics 6—8"

We begin the third problem-solving contest "Mathematics 6—8". The results of the previous contest will be published in the next issue of the magazine.

Conditions of the contest: pupils of grades 6—8 may take part in it; they will be offered 24 problems, 3 in each issue of the magazine. The winners will be awarded prizes and diplomas.

Send solutions of the problems of this issue by 1 December 1992 to the address: 103006, Moscow, K-6, 1-ya Tverskaya-Yamskaya ul., 2/1, "Kvant", marked: "Contest "Mathematics 6—8"". Do not forget to give your surname, first name, school, class and home address.
