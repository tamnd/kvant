---
id: 1992-10-pahomov-demokratiya-s-tochki-zreniya-matematiki-0e30cacc
issue: kvant_1992_10
year: 1992
number: "10"
title: Democracy from the Point of View of Mathematics
authors:
  - Пахомов В.
rubric: osnovnye-stati
page_first: 4
page_last: 9
page_labels: 2-7
lang: en
source: kvant_digital
extraction: vision
content_sha256: e542666dc50dd666e2d4e8466f45455704b260f2802b2b4c85b1890f8f5d8f23
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1992/10/articles/03_pahomov-demokratiya-s-tochki-zreniya-matematiki-0e30cacc.md
source_content_sha256: faf0398654ef874c1a18785ee78a8353206acaab52e34f62cec6548d25110cdd
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 2⟧

---
running_head:
folio:
---

FROM THE POINT OF VIEW
OF MATHEMATICS

V. PAKHOMOV

One could cite a great many more voting rules and paradoxes to be convinced that an absolutely good democratic system does not exist. All this suggests a thought that is sad for many: that democracy as the expression of the will of the majority does not exist, or else that the very notion of «the opinion of the majority», as we have seen, does not exist...

The collective preference function

Let us pose a somewhat more general problem. Let $n$ members of a parliament determine a system of priorities for state financing of $m$ different programs. Say, first of all funds are allocated to public health, from the remaining part of the budget to the education program, then from the remainder to the housing construction program, and so on. Each member of parliament has his own opinion about the ordering of these items of expenditure. We must construct an ordering that reflects the opinion of the parliament as a whole.

Since there is no difference from the mathematical point of view between ordering state programs and ordering candidates, we shall for convenience continue to speak of voters and candidates instead of parliaments and programs. So there are $n$ voters and $m$ candidates. We are required

Conclusion. For the beginning see «Kvant» No. 9.

⟦folio 3⟧

---
running_head:
folio:
---

to construct a function that determines a collective order on the set of candidates, that is, a rule which for any given orders $>$, $>^2$, ..., $>^n$ determines a collective order $>$:

$$>^s = f(>^1, >^2, ..., >^n).$$

Here we assume three possibilities in pairwise comparisons of candidates, say, $a$ and $b$:

$$a >^s b \text{ (a is better than } b),$$
$$a =^s b \text{ (a and } b \text{ are equal),}$$
$$a <^s b \text{ (a is worse than } b),$$
and combinations of them of the type

$$a >^s b \text{ (a is not worse than } b).$$

There may be many such functions. For example, $f$ may declare all candidates equal. Therefore some restrictions must be imposed on $f$. First of all, it must be defined for any (finite) number of candidates. For example, for two candidates all the voting rules listed coincide, so the function $f$ in this case is easily constructed: either one of the two candidates wins and thus takes first place (and his opponent second), or it turns out that they are equal. For example, for the profile

| Voter | 1 | 2 | 3 | 4 | 5 | 6 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Candidates | $a$ | $a$ | $b$ | $a$ | $b$ | $a$ |
| | $b$ | $b$ | $a$ | $b$ | $a$ | $b$ |

of the equivalent profile

| Group of voters | {1, 2, 4, 6} | {3, 5} |
| :--- | :--- | :--- |
| Candidates | $a$ | $b$ |
| | $b$ | $a$ |

we have $a >^s b$ by any of the voting rules. For the profile

none of our rules gives a winner, so we must take $a =^s b$.

However, these rules must be supplemented for the case when there are more than two candidates. The simplest way is the following.

Let $M$ be the set of candidates and $p$ a voting rule. Denote the winner (there may be several) by the symbol $p(M)$. They take first place. Then we exclude these winners from $M$, obtaining a new set $M_1 = M \setminus p(M)$. Applying the rule $p(M_1)$ to it, we find the winners from $M_1$; they take second place. Excluding the winners from $M_1$, we obtain a new set $M_2 = M_1 \setminus p(M_1)$, and so on. As a result we obtain the function $f$.

Let us go through several examples.

Let $p$ be the plurality rule. Consider the profile $H (n=3, M=\{a, b, c, d\})$:

| Profile $H$ |
| :--- |
| Voter | 1 | 2 | 3 |
| Candidates | $a$ | $d$ | $b$ |
| | $b$ | $a$ | $c$ |
| | $c$ | $b$ | $d$ |
| | $d$ | $c$ | $a$ |

The plurality rule gives one vote each to $a, d, b$, hence $p(M) = \{a, b, d\}$. They take first place, and the remaining candidate $c$ takes second. Thus $f$ assigns to the profile $H$ the order

$$a =^s b =^s c.$$

Let us consider the same function on the profile $A$. We have $p(A) = \{a\}, A_1 = \{b, c, d\}$, and the corresponding pro-

⟦folio 4⟧

---
running_head:
folio:
---

file $A_1$ gives $p(A_1) = \{d\}$ and $A_2 = \{b, c\}$:

Profile $A_1$
Number of votes 5 3 5 4
Candidates $d$ $d$ $b$ $c$
$c$ $b$ $c$ $d$
$b$ $c$ $d$ $b$

Profile $A_2$
Number of votes 5 3 5 4
Candidates $c$ $b$ $b$ $c$
$b$ $c$ $c$ $b$

Finally, from the profile $A_2$ we see that $p(A_2) = \{c\}$, that is, $f$ gives the order $a > s > d > s > b$.

The absolute majority rule generates its own function $f$, which, however, is not defined for all profiles (for example, for the profile $H$), and for the profile $A$ gives (check this!) the order $b > s > c > d > s > a$, exactly opposite to the order given by the plurality rule.

The Condorcet rule is also not defined for all profiles, but for the profile $A$ gives (check this!) the order $c > s > d > s > a$.

Finally, the Borda rule, by our method, defines a function $f$ which assigns to the profile $A$ the order $d > s > c > s > b > s > a$.

Note that the Borda rule can also define the function $f$ directly: it suffices to arrange the candidates in decreasing order of their scores. This gives for the profile $A$ the order $d > s > c > s > b > s$.

As you see, with this definition of the order $b$ turned out worst.

So all the rules are reasonable enough, but lead to completely different results, up to opposite ones. In order to obtain a unique result, let us try to impose some requirements on the collective preference function, which we formulate as axioms. For convenience denote the set of voters by $S$.

Axiom 1 (completeness). For any candidates $a$ and $b$ the collective order establishes that either $a > s > b$, or $a = b$, or $a < s > b$.

Axiom 2 (transitivity). If $a > b$ and $b > c$, then $a > c$.

The first axiom says that we can compare any two candidates, and the second is natural for any order; without it a situation may arise in which $a$ is better than $b$, $b$ is better than $c$ and $c$ is better than $a$.

Axiom 3 (unanimity). If all voters consider that $a$ is better than $b$, then $u$ in the collective preference $a$ is better than $b$.

This axiom raises no doubt and does not allow us to construct a rule under which «all are equal».

Axiom 4 (independence). The position of any two candidates $a$ and $b$ depends only on their relative position in the individual preferences of the voters and does not depend on the position of the other candidates.

For example, the profiles

Voters 1 2 3 4
Candidates $a$ $c$ $b$ $a$
$b$ $a$ $c$ $b$
$c$ $b$ $a$ $c$

Voters 1 2 3 4
Candidates $a$ $a$ $b$ $c$
$c$ $c$ $a$ $a$
$b$ $b$ $c$ $b$

are, one might say, different, but the relative position of $a$ and $b$ is the same for all voters: voters 1, 2 and 4 consider $a$ better than $b$, and only the third voter considers $b$ better than $a$. In this case the collective

⟦folio 5⟧

---
running_head:
folio:
---

preference function must place $a$ and $b$ in the same way for both profiles. These may be, say, the orders $a > b > c$ and $a > c > b$ respectively (they are given here by the Borda rule). Rejecting the axiom of independence leads to the possibility of manipulation: as we have already seen, by withdrawing (and hence also by introducing) a candidate one can change the relative position of the other candidates under the Borda rule (compare the profiles $D$ and $E$).

Let us give one example of a collective preference function satisfying all these axioms:

$$f(\geqslant 1, \geqslant 2, \dots, \geqslant n) = \geqslant 1.$$

This function gives the *dictator rule*: regardless of the preferences of the other voters it establishes the order determined by the first voter. Of course, instead of the first one could take the second, the third, the $n$-th voter; the essence does not change. Only the dictator changes.

**Arrow's theorem**

The result of Arrow, unexpected for many, is that, for all the reasonableness of our axioms, the *only rule* that satisfies them is the dictator rule.

To prove this theorem we introduce several important notions. A subset $A$ of the set of voters $S$ we call a *coalition*. We shall call a coalition $f$-decisive for the candidate $a$ against the candidate $b$ if and only if, from the fact that all members of the coalition put $a$ above $b$ and all those not in it put $b$ above $a$, it follows that $a > b$. In other words, for profiles of the form

| Group of voters | Candidates |
| :--- | :--- |
| $A$ | ... $a...b...$ |
| $S \setminus A$ | ... $b...a...$ |

where the dots denote an arbitrary arrangement of the other candidates, the function $f$ determines an order of the type

$$... > a > ... > b > ...$$

We shall write this fact briefly as: $A = f(a, b)$. Note that $A$ depends on the particular candidates $a$ and $b$ and is not necessarily f-decisive for $c$ against $d$. Finally, if for any two candidates $x$ and $y$ the coalition $A$ is f-decisive for $x$ against $y$, we shall call it f-decisive.

For an f-decisive coalition the names of the candidates no longer matter: if the members of the coalition put one candidate above another, and all the other voters arrange these candidates in exactly the opposite way (and not in some other way!), then in the group preference the one whom the coalition put higher stands higher.

Note that the whole set of voters $S$ is a «limiting» case of an f-decisive coalition, since for it this definition is certainly true by virtue of the axiom of unanimity.

For the same reason the empty set cannot be f-decisive for $a$ against $b$ for any $a$ and $b$: if nobody puts $a$ above $b$, that is, everyone puts $b$ above $a$, then by the axiom of unanimity $a < b$, and so $a > b$ cannot hold.

**Lemma 1. There exists a pair $(a, b)$ for which there is a coalition $D$ consisting of one voter $\{d\}$, such that $d$ is f-decisive for $a$ against $b$.

Proof. Denote by $F$ the set of those coalitions $A$ for each of which there exists a pair $(a, b)$ such that $A = f(a, b)$ (for each coalition of $F$ its own pair).

The set $F$ is not empty, since it includes the set of all voters $S$. Take a coalition $D$ from the set $F$ containing the least number of voters. Since $F$ is not empty, $D$ contains at least one voter. We must prove that there is exactly one there.

⟦folio 6⟧

---
running_head:
folio:
---

Thus, if the assumption that there are at least two there leads to a contradiction, the lemma will be proved.

So suppose that $D$ can be divided into two disjoint nonempty subsets: one $\{d\}$, consisting of a single element, and the other $E$ of all the rest.

Now consider the profile

Group of voters $\{d\} E S\backslash D$
Candidates $a c b b a c c$
Since the coalition $D - f$-decisive for $a, b$, we have $a > b$. If $c > b$, this means that the coalition $E$ is $f$-decisive for $c$ against $b$. But $E$ has fewer voters than $D$, which by definition is minimal. The contradiction obtained shows that $c$ cannot be not worse than $b$. Hence, by the axiom of completeness, $b$ is better than $c$.

Now we have $a > b, b > c$, and so, by the axiom of transitivity, we obtain $a > c$. But this means that $\{d\}$ is $f$-decisive for $a$ against $c$, which also contradicts the minimality of $D$.

Thus we have arrived at a contradiction, and the lemma is proved.

Lemma 2. The coalition $D = \{d\}$, whose existence was proved in the preceding lemma, is $f$-decisive.

Proof. Let $c$ be an arbitrary candidate. Consider the profile

Group of voters Candidates $\{d\} \dots a \dots b \dots c$
$S\backslash \{d\} (S \text{ without } d)$ $\dots b \dots c \dots a$

($d$ puts $a$ above $b$, and $b$ above $c$; all the others put $b$ above $c$, and $c$ above $a$). Since $\{d\} = f(a, b)$, we have $a > b$; by the axiom of unanimity we have $b > c$, and hence, by the axiom of transitivity, $a > c$. In accordance with the axiom of independence our result does not depend on $b$, that is, for any profile of the form

Group of voters Candidates $\{d\} \dots a \dots c$
$S\backslash \{d\} \dots c \dots a$

we have $a > c$, hence $\{d\} = f(a, c)$, where the candidate $c$ is now arbitrary.

Similarly, for an arbitrary candidate $e$, taking profiles of the form

Group of voters Candidates $\{d\} \dots e \dots a \dots c$
$S\backslash \{d\} (S \text{ without } d)$ $\dots c \dots e \dots a$

and repeating all the arguments, we obtain that $e > c$. In the end, $\{d\} = f(c, e)$ for arbitrary $e$ and $c$, that is, it is $f$-decisive.

Lemma 3. The voter $d$ described above is a dictator.

By this point we have obtained that $d$ can impose his opinion about any two candidates $a$ and $b$ provided that the opinion of the other voters is opposite. This shows a dependence on the opinion of the others as well. We must prove that, however the other voters vote, the collective opinion coincides with the opinion of $d$.

Proof of Lemma 3. Consider voting profiles in which the voter $d$ has an order of the form $\dots a > d \dots c > d \dots b > d \dots$, all the other voters put $c$ above $a$ and $b$, and the arrangement of the candidates is otherwise arbitrary.

⟦folio 7⟧

---
running_head:
folio:
---

Since the coalition $\{d\} — f$-decisive, we have $a > s$; by the axiom of unanimity, $c > b$, hence, by the axiom of transitivity, $a > b$. Excluding $c$ from consideration (by virtue of the axiom of independence), we obtain that if $d$ prefers to the candidate $b$ the candidate $a$, then the collective preference will be the same:

$$a > d \Rightarrow a > b$$

(regardless of the position of $a$ and $b$ among the other voters!).

Interchanging the roles of $a$ and $b$, we obtain

$$a < d \Rightarrow a < b$$.

So the orders $> d$ and $> s$ coincide:

$$a > d \Leftrightarrow a > b$$.

Thus Arrow's theorem is completely proved.

Some practical conclusions from Arrow's theorem

What have we obtained in the end? It turns out that by introducing clear and reasonable rules ensuring, at first glance, the choice of precisely that candidate whom the majority prefers, we have obtained ... a dictatorship. Precise axiomatics has ruined democracy.

So dictatorship is a sufficiently clear notion, satisfying simple principles, whereas the notion of democracy cannot be formulated otherwise than as an «alternative to dictatorship».
In spite of this, democracy attracts people, being the natural political environment for the development of society. Only in it can there occur a natural selection of the «strongest» and «wisest», though winning elections or carrying through one's decision often requires, besides the ability to persuade, the ability to calculate. But this is also its scourge. By means of calculation the results can far too often be manipulated.

A consistent, self-sufficient system of dictatorship, on the other hand, is dead: it has nowhere to develop.

And one more practical conclusion. Have you wondered why the two-party system is so popular in many democratic states? We have mentioned one of the reasons: for two candidates the different voting rules give one and the same result, and the problem of the majority is thereby removed.

And finally, a commentary...

Three people are mentioned in this article, about whom we wish to say a few words.

The information about Jean Charles Borda that we have is as follows. Born in 1733, died in 1799. Consequently he lived through the French Revolution and saw the rise of Bonaparte. He was a physicist and geodesist, a member of the French Academy. He took part in working out the metric system of measures. In 1792 he determined the length of the seconds pendulum in Paris and found a method of determining the period of oscillation of a pendulum exactly. He also worked on hydraulics; he proved the theorem now bearing his name, on the impact of a jet of liquid or gas. He left mathematical works on differential equations and the calculus of variations. He took up politics during the revolution; it was then that a real need arose to work out democratic procedures, and Borda proposed his voting system.

Much better known is Jean Antoine Nicolas de Condorcet (1745—1794), marquis, encyclopedist, philosopher, mathematician, sociologist, politician. A friend of d'Alembert and Voltaire. Of course, a member of the French Academy. In 1776 he was elected a member of the Petersburg Academy of Sciences, but in 1792 he was expelled by order of Catherine II, who did not approve (to put it mildly) of his political views. Condorcet died more tragically. The guillotine, which cut down so many of his political like-minded companions, missed him, but, forced to hide from it, Condorcet at an unlucky hour met wolves in a forest.

Another name you have met is Kenneth Arrow. He is our contemporary, a well-known American economist, Nobel laureate of 1972 in economics. He works in the fields of econometrics, the theory of general economic equilibrium, the economic theory of welfare, and control theory.
