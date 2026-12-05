---
id: 2025-1-ashkinazi-problemyi-elektrovakuumnyih-28983064
issue: kvant_2025_1
year: 2025
number: "1"
title: Problems of Electrovacuum Devices
authors:
  - Ашкинази Л. А.
rubric: osnovnye-stati
page_first: 4
page_last: 12
page_labels: 5, 5, 7, 9, 10
lang: en
source: kvant_digital
content_sha256: 582d1c8abae556cf4146f1cf4a96a80ca48e5030d784824ba4f20ee6fe58da68
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/2025/01/articles/03_ashkinazi-problemyi-elektrovakuumnyih-28983064.md
source_content_sha256: 8260d8df7ee0ed3db7cd9d7a4f50261545d5d247d0acee6338fb70bb6bdb5d87
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio none⟧

---
running_head:
folio:
---

Problems of Electrovacuum Devices
L. ASHKINAZI

THIS ARTICLE IS DEVOTED MAINLY
to the problems of electrovacuum devices, since a discussion of them
makes it possible to show how very different physical laws act and how they are connected with one another.

Physics is not just a list of formulas, it is a system of parameters of objects (for example, mass, acceleration, velocity, force) and of laws that connect these parameters (for example, Newton's laws, conservation of momentum). Moreover, each law has its own domain of applicability and its own accuracy, and knowing the domain of effective applicability makes it possible to apply the laws consciously to new problems. Not to school problems, for each of which it is known at once which law it is about, but to real problems, that is, situations in the world around us.

Articles in Kvant have already described the laws and problems of our close neighbours: capacitors, resistors, switches and fuses. All of them live next to us, in our pockets, in our flats. With electrovacuum devices (hereafter electron tubes, or simply tubes) the situation is somewhat different. For almost a century they surrounded people: they lived in every television, radio receiver, tape recorder and record player. Today they no longer surround us at home; in most household appliances they have given way to semiconductor devices, but they remain in three areas. First, this is technical history, physics, technology and the microwave oven, with its warmth and, we hope, tasty food. And third, X-ray tubes, the heart of generators of X-ray

radiation, which is very widely used in physics (various methods of studying substances), in engineering (flaw detection) and in medicine (you are probably familiar with this yourselves).

Outside everyday life, the main areas of application of electron tubes today are radar, space communications and accelerator technology, that is, areas where a combination of high power and high signal frequency is needed. Figure 1 shows the ranges of frequency and power mastered by vacuum and semiconductor devices in different years. Here average power is meant; pulsed power may be substantially greater, and we shall discuss this later. For now, let us consider in turn the principles of operation of electron tubes and their problems.

10 MW
2000
1 MW
1985
100 kW
1970
Vacuum devices
10 kW
Solid-state devices
100 W
1985
2000
10 W
1970
1 W
1 GHz
10 GHz
100 GHz
500 GHz
Frequency

Fig. 1. Attainable levels of average power at different frequencies

DOI: https://doi.org/10.4213/kvant20250101

⟦folio 5⟧

PROBLEMS

OF ELECTROVACUUM DEVICES

a similar problem is met: why sausages burst lengthwise and not across when boiled. There, it is true, the pressure is not outside but inside, but the problem is still similar. When a tube operates, its glass envelope heats up, and with some faults the heating can be so strong that atmospheric pressure can deform the envelope (Fig. 3).

⟦figure⟧

Fig. 3. This is what happens when glass softens

But this is a rare and, one might say, criminal case. For the tube to work, voltage must be applied to the cathode, the anode and the grid (or several grids). In other words, the envelope must be either dielectric (glass, ceramic) or metal, but then the leads must be insulated. One could insulate all but one, but in practice all are insulated, since it is inconvenient to have a metal envelope at the potential of one of the electrodes. Accordingly, both technological problems (how to make it) and physical problems arise. A vacuum-tight joint, that is, one without gaps, between metal and glass (or ceramic) is a well-known design and technological problem. Under what conditions red-hot glass sticks to metal is no longer a simple question, and not a very well studied one. But what happens next? The joint is made at high temperature, then the object must be cooled, and what do substances do when the temperature changes? In particular, they change their dimensions, and if they are joined and the mechanical stresses that arise exceed the strength of the joined materials or the strength of the joint itself (these are three different strengths), the joint will fail. The mechanical stresses can in some cases

⟦column⟧

be calculated if the parameters of the joined materials are known. For example, you can obtain this result if a cylinder and a rod with known coefficients of thermal expansion and Young's moduli are joined coaxially. Incidentally, why must a system with axial symmetry be taken as the model for calculating the stresses? Not only because it resembles the real construction. Also because a construction made of two plates may find it energetically more favourable to bend, and that would be harder to calculate. In practice, one tries to use as leads materials with the same expansion as the envelope material. But these are alloys, which usually have higher resistance, and we intended to pass currents through the leads. Therefore the first physical problem is that the leads must have sufficient cross-section so that they are not heated by the current flowing through them, and the second is that the distance between the leads must be large enough to avoid breakdown along the surface of the envelope (surface breakdown occurs at lower voltages than breakdown through the volume). As for breakdown in solids, whether through the volume or along the surface,

Fig. 4. High-voltage leads at the top

⟦folio 5⟧

---
running_head:
folio:
---

the physics is partly known, but not to the extent that one could speak of calculating the breakdown field. There are, of course, experimental data, and in practice in tubes that use high voltages, the lead for that voltage is placed farther from the others (Fig. 4).

Problems of the grid

It was explained above why an important parameter is the current in the grid circuit. This current depends on three factors: on the voltage applied between the grid and the cathode, on the resistance of the glass, and on the interception by the grid of electrons flying from the cathode. Ideal dielectrics do not exist at all; glass is not the best dielectric, and here it is in addition heated (why, we shall discuss later), which reduces its resistance. In this respect dielectrics behave like semiconductors and not like conductors (this difference is described in the textbook). In tubes designed specially for operation with small currents in the grid circuit (electrometer tubes), the grid lead (not the anode lead!) is moved away from the other leads (Fig. 5).

Besides the current through the glass caused by the applied voltage, there is another cause of current in the grid circuit. Some of the electrons flying from the cathode are intercepted by the grid. This depends on how the grid is made: on the diameter of the wires, on whether they are wires or ribbons (Fig. 6) and on how they are arranged. The trajectories of the electrons and the fraction intercepted can be calculated, but this is not a school problem. Incidentally, about a grid made not of wires but of ribbons. How, do you think, should the ribbons be placed: with their plane across the electron flow or along it?

Accumulation of electrons on the grid cannot be allowed: the grid would charge negatively to a potential at which current from the cathode ceases to reach it (the tube is cut off). In old circuits the grid was connected to the cathode through a resistance (the leak resistance), which, to ensure stable operation, was in addition made substantially smaller than the resistance of the grid (which depends on humidity, on temperature, and on whether you had taken hold of the envelope with bare fingers). Now the voltage on the grid relative to the cathode is maintained by a source independent of the intercepted current.

Interception of current by the grid is bad for several reasons; in particular, it heats the grid and thermionic emission may start from it, that is, the grid begins to behave like a cathode (there is another reason for this, which we shall come to). But the grid will no longer control this current, and the tube will stop working. In some more powerful tubes, to reduce interception, the cathode is made so that electrons leave it not uniformly over the whole area but only from the areas located under the openings in the grid (Fig. 7). This is almost the case of several cathodes. Almost, because the cathodes, in the sense of the elements that emit, are here really separate (these are disc-shaped inserts of lanthanum hexaboride LaB₆ set into a graphite matrix), but the heater, which stands behind and is not visible, is one. To avoid arguing whether there is one cathode or many, one says "cathode-heater assembly".

⟦folio 7⟧

---
running_head:
folio:
---

Fig. 7. Multi-emitter cathode-heater assembly

Problems of the cathode

So we have reached the cathode. To leave the cathode and fly out into vacuum, an electron has two ways: to obtain additional energy greater than the work function, or to use quantum properties that allow it to overcome a thin (that is, spatially localized) potential barrier.

As for additional energy, the textbook again mentions two possible ways: to heat the cathode and to irradiate it with photons. These are, respectively, thermionic emission and photoemission. In fact there are other ways too, for example to direct a flow of electrons or ions at the cathode and obtain, respectively, secondary electron emission and ion-electron emission. For all kinds of emission there are both theories and experimental data, and in places in electrovacuum devices these processes occur.

For example, at the anode, which electrons reach with relatively large energies, secondary electron emission arises, and this is a harmful process.

Electron-optical converters (image intensifier tubes), which are what night-vision devices "see" with, use photoemission and secondary electron emission, and they are necessary for their operation. Photoemission exchanges quanta of light for electrons, secondary

⟦folio none⟧

---
running_head:
folio:
---

temperature, shortening the service life, will never be done; it is set so as to provide the necessary current (with a small margin for drift of parameters). And the electrons that fly out are those that had only just enough energy for it.

The cathodes of the very first electron tubes were simply tungsten wires, heated by passing a current through them (directly heated cathodes). Accordingly, the service life of the tubes is determined by the rate of evaporation of tungsten, and the greater the emission current needed, the higher the temperature had to be raised and the shorter the service life became. The whole further century-long evolution of tubes was the result of the work of physicists and engineers, designers and technologists on increasing emission and service life, in the combination required for a given device. One of the directions of work was the search for and creation of materials for cathodes with a low work function (this quantity is even mentioned in the textbook).

But as the work function was lowered, two accompanying problems arose. First, a material with a low work function contained elements of groups I and II, and of periods V and VI, that is, the most chemically active. This meant a very high vacuum was required, since otherwise the material interacted with residual gases and the work function increased. Second, this material, evaporating, settled on insulators and on the inside of the envelope. Therefore the grids were coated with materials that dissolved what was deposited on them. Figure 8 shows the grid of a powerful electron tube, coated with gold. The white surface behind it is the coating of the so-called oxide cathode, a thin layer of ternary oxide (BaSrCa)O. After heating in vacuum it becomes a semiconductor with a low work function. In operation it evaporates barium, which settles on the grid. One means of protection is a thin film of gold; it dissolves barium well and does not let it lower the work function of the grid. The oxide itself is applied to a substrate, usually of nickel, and behind that is the heater, which heats the oxide to the temperature at which it can emit the necessary current. This is an indirectly heated cathode.

Incidentally, the developers of electrovacuum devices, of course, solved all the other problems: they increased voltage, current, power, resistance to vibration and shock, and reduced dimensions, weight and cost, each separately and in any combination. And each of these problems ran up against physics, and the solution of engineering problems required significant parts of it. And the newer and more interesting the engineering problem was, the broader the part of physics required to solve it.

The first three principles considered above concerned electricity, more precisely the interaction of charge and field. They are not specific to vacuum devices; under certain conditions they "work" in solids too, although that is so far the forefront of physics. But the fourth principle is much more general: it is the law of conservation of energy. Let us see how it works for electronic devices.

Problems of efficiency

Electrovacuum devices have a power source from which they receive energy. One can imagine two types

⟦folio 9⟧

PROBLEMS

OF ELECTROVACUUM DEVICES

of electrovacuum devices without a power source: the spark gap (there are many different kinds) and the diode with a field-emission cathode (details can be found on the internet). But all the others consume energy and power. And what do they deliver? Tubes operating at high frequencies deliver an electromagnetic wave, that is, energy and power. For tubes operating at relatively low frequencies one cannot say "deliver"; one can say "can deliver". For that a load must be connected to them, and without a load there is a voltage at their output (or a current in the anode circuit) but no power. True, there are subtleties here. For example, there are high-frequency tubes for which operating without a load is harmful. Thus a microwave oven is not supposed to be switched on without a load. But now we are discussing simpler situations. So, one way or another, the efficiency is never 100 %. Accordingly, two questions arise: how the efficiency can be increased, and where the "remainder" goes. The remainder goes mainly into heat: electrons arrive at the anode with energy and almost all of it is converted into heat (of the order of 1 % goes into X-ray radiation). This heat causes much trouble; for example, the anode material may evaporate or melt. Cooling takes place from the outside, but the anode is heated from the inside. On heating, the anode material expands, but the outer layers do not let it, and mechanical stresses arise in the material. As a result the anode material cracks. These processes are hard to calculate, but experimental data and operating experience exist. At the very beginning of the article, the average power and its difference from the pulsed power were mentioned in passing. Imagine that a tube operates in continuous mode; part of the energy it consumes is in one way or another converted into heat and goes to the electrodes. In the end all this heat is carried away to the surroundings. Whether cooling is natural or artificial, by water or by air, is not so important; what matters is that the heat is carried away to the surroundings. But all parts of the tube (both the electrodes and the envelope) heat

⟦column⟧

up, and to what temperature depends on how the cooling works. If some element is heated, it means that it evaporates more strongly, changes its dimensions, loses strength, increases its emission, and may even melt completely. The thermal regime can partly be calculated, the equations are not too complicated, but still not school-level. Therefore calculation is needed, but experimental verification is obligatory. But here is what must be understood about average and pulsed power. Electrovacuum devices of all types often work in pulsed mode. Consider the simplest case, when these are rectangular pulses of duration t following with period T. (Just in case: in books and articles you may meet the terms "duty factor", which is $равен^{t} T$, and "duty ratio", which is T t .) Let the power during a pulse be N. Then, obviously, the average power is $равна^{tN} T$. Attention, a question: what is the heating of some particular element of the tube? Is it equal to the heating in continuous operation with power equal to the average, that is $т.е^{tN} T$ (which seems natural), or to the heating in continuous operation with power equal to the peak, that is N (which seems foolish)? A hint: both cases are possible, and all the intermediate ones as well. In fact this is only the smallest, initial piece of an enormous piece of physics and engineering, one that has to do with far more than electron tubes. But in any case, all these processes are harmful. How can they be avoided? There are many answers to this question, and for each type of device the answers are different, but two general answers, and correct ones, you can give at once, based on what you already know. The electrons must be slowed down before they arrive at the anode. This is actually done, and it is called recuperation. At your leisure you can think about whether this method has limitations and what they are (there are at least two). Another way is to "fluff out" the electron beam that falls on the anode, to widen it, to reduce the power density (the ratio of power

⟦folio 10⟧

---
running_head:
folio:
---

to area). However, this method too has a limitation (which?).

With the remaining principles the situation is more complicated: they themselves are simple and the problems that arise are known, but within the school course it will hardly be possible to connect them as was done above. Nevertheless, we shall name the principles themselves (two of them, to be exact) and the problems that arise.

The principle "gather into a clump"

This principle uses simple kinematics. Suppose we have a bunch of electrons and it is flying, that is, all the electrons at a given moment have the same velocities. Incidentally, is it clear that only in this case can one say "it flies with such-and-such a velocity"? If so, why do we say: "the Earth moves with such-and-such a velocity"? After all, different points of the Earth have different velocities. However, let us return to the electrons.

If there is empty space around them and no electric or magnetic fields in it, then the electrons will go on flying, but the bunch will gradually spread because of Coulomb's law. If we are going to do anything with this bunch at all, we will most likely need it not to spread. This is done as follows: along the direction of flight a constant magnetic field is created by a solenoid or permanent magnets. Recall the corresponding formulas and say how the electrons will behave. In many cases this will solve the problem, although creating such a field is an additional expenditure of energy (if a solenoid) and in all cases it increases the weight, dimensions and cost of the installation.

Now imagine that the electrons in front, in the direction of motion, have slightly reduced their velocities, or those behind have slightly increased theirs. The bunch begins to shorten, and if we distribute the velocity changes correctly along it (incidentally, how exactly?), then the bunch is in general squeezed into a pancake. The problem here will be this very correct change of velocity. But why did we gather the electrons into a pancake at all?

The answer to this question is the last principle that we shall name here, namely interaction with the electromagnetic field.

The principle "interact with the field"

But was there not this interaction in grid tubes? The answer is: there was, but so weak that it did not need to be taken into account in analysing the operation of the tubes. Of course, an electromagnetic field arises whenever there is a varying electric or magnetic field. But what arises depends on how fast the changing quantity changes. And the range of frequencies in which grid tubes are used is such that these effects need to be taken into account not very often. For operation at high frequencies, tubes were created that used precisely the interaction with the field.

As for the problems that arise here, there are several. The electron flow must be "tidy": the velocities of the electrons must be equal, and their trajectories must not cross. But the electromagnetic field depends both on coordinates in space and on time, and in different places and at different moments it is different. Therefore, as soon as we admitted interaction, we admitted untidiness of the flow. This means that both the theory of the tubes and their design will be complicated.

To improve the interaction one wants to make the electron bunch denser, but Charles Coulomb (from his eighteenth century) stands in the way, and nothing could be done about it. Introducing positive ions into the interaction region to compensate the charge did not succeed, and you already know why. Besides, the "correct change" of velocity (linear) mentioned above in the text cannot be obtained in practice. The action on the electrons will be produced by an electromagnetic field, and it depends on time not as we would like but sinusoidally. All this means that whoever deals with the theory and practice of these devices solves difficult problems.

As is sometimes joked, "the simple problems were solved before us". But this means that the satisfaction from solving will be greater than for those who solved these problems earlier, and theirs was not small.
