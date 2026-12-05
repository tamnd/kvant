---
id: 1992-11-nosov-mikroelektronika-obretaet-zrenie-7ceb0cb0
issue: kvant_1992_11
year: 1992
number: "11"
title: Microelectronics Gains Sight
authors:
  - Носов Ю. Р.
rubric: osnovnye-stati
page_first: 13
page_last: 20
page_labels: 11-18
lang: en
source: kvant_digital
extraction: vision
content_sha256: bdc782039c3f692774e590b3a9ab634696d050a58db63cc1d7fb12a951bf6857
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1992/11/articles/03_nosov-mikroelektronika-obretaet-zrenie-7ceb0cb0.md
source_content_sha256: e7cd7e8f836b2679c2f8c1ed7161269f8607ab324d97c441fa9503a35d0f78f4
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 11⟧

---
running_head:
folio:
---

Video information is next

The sign of the times is computerization. Micro-, mini-, ordinary, super- and now also personal (PC) computers have become a truly reliable and real vehicle for the leap into the intellectual-information society of the future, which is seen as a "golden age" of mankind (at least for now, while that age has not yet come). But what, in fact, do all these large and small computers compute, what information do they "digest"? If one must calculate the trajectory of a spacecraft or the strength of a truss, design a car body with the best aerodynamics, or "tie together" billions of figures of a national economic plan, here the computer has the cards in hand. Control of production processes, retrieval of needed references, sorting and comparison of varied data, analysis of the most complex chemical reactions and much, much else of the same kind: computers do all this faster, more reliably and better than a person.

But all this is help in work. And in everyday life, in the home, what information does the "personal computer" in our heads, the brain, process? The answer is simple: only what we see, hear and feel. And chiefly, for more than 90 %, what we see, since what we hear is also transformed inside us into visual images. In other words, perception, recognition and processing of pictures, images and scenes is the basis of our connection with the surrounding world. The harmonious alliance of eye and brain provides this superbly. But information is, as a rule, fed into a computer through a keyboard or some similar means that can only be called wretched. The most refined "electronic brain" is blind, a plain contradiction. And until electronic (more precisely, microelectronic) sensors appear, electronic vision first of all, truly universal computerization is impossible. The devices able to perform this delicate mission are the so-called charge-coupled devices (CCDs). They did not appear today, and most likely the reader is not learning of them for the first time from this article.

CCDs were invented in 1969 by the American scientists W. Boyle and G. Smith, by 1980 they had reached physical and technical "maturity," and our time is characterized by the fact that CCDs have rushed irresistibly into real life.

A word about the predecessors, about how image perception is (and was) carried out in electronics. The most perfect means for this are provided by television (Fig. 1). We are all "consumers" of TV and as such deal with its final, output part. For us TV is a television receiver, a television set. But there is also the input of the system, its beginning, the transmitter. Here the image is perceived, and this is done by a special electron-beam tube, the vidicon. Through a lens the image is focused on the screen (or target) of the vidicon, a glass window coated on the inside with a film of photosensitive material. Light excites free electrons in the film; the brighter a given fragment of the observed picture, the more strongly the corresponding area of the target is charged. The exposure lasts 1/25 of a second, the duration of one TV frame, and in that time the image is converted into a similar distribution of charge over the area of the target. Now it is the turn of the elect-

⟦folio 12⟧

---
running_head:
folio:
---

Fig. 1. Television is a process. a) How a singer gets from the studio onto the screens of our television sets. b) The "transformation" of the video signal.

ron beam, which, obeying the changing sweep voltage on the deflecting plates, traces the screen line after line, finally running over the whole photosensitive target. In doing so the beam "feels" the degree of discharge of the screen areas, and a corresponding electrical signal, called the video signal, is formed across the load resistor. Thus the following chain of conversions closes: bright fragment of the image → strongly discharged area of the target → surge of the video signal (and likewise "dark fragment → ..."). It is characteristic that as a result of the readout procedure (also called scanning) the two-dimensional picture is converted into a signal "stretched" along the time axis.

What follows (though it is no longer our subject) goes like this. The video signal is converted into radio waves, sent by the television tower to our antennas, and here everything goes in the reverse order: radio wave → video signal → surge of the electron beam of the picture tube → glow of the television screen.

And if there are no distortions and losses, we see the same thing that the vidicon "saw."

Note that the described algorithm of image perception is quite universal: something similar occurs in the "apparatus" of human vision. The eye's "lens," the crystalline lens, focuses the image on the retina, which consists of tens of millions of photosensitive receptors (the "target"). Here light energy gives rise to bioelectric impulses (the "video signal"), which pass along nerve fibres to the cerebral cortex (the "computer" and "memory device"). The number of fibres is considerably smaller than the number of receptors, so the principle of scanning also works somehow.

The beginning of the action

It is time, however, to turn to the subject. Outwardly the CCD is simple (Fig. 2, a): it is a silicon crystal covered with a very thin dielectric film of silicon dioxide (SiO₂), on which narrow aluminium strip electrodes, parallel to one another, are deposited,

⟦folio 13⟧

---
running_head:
folio:
---

like the pickets of a fence at a country house. Only the cross connection of these "pickets" to one another is a little more complicated: every third one.

When a light image acts on the crystal (Fig. 2, b), photons absorbed in the silicon give rise in it to free electrons (at the rate of "one photon → one electron"); the brighter and longer the illumination, the more of them there are. So as not to lose the charges that have formed, a positive voltage is applied to all the second electrodes of each triple. The electrons, of course, rush toward the pole of the power source, but on their way the dielectric film of SiO₂ rises as a blank wall. The electrons therefore collect in the near-surface zone of the crystal, forming charge "drops," or "packets," which can be kept for a fairly long time.

Thus the light picture is converted into an equivalent picture of the distribution of charge packets over the area of the crystal (Fig. 2, b). True, the brightness, which varied smoothly with the coordinate, has turned into a stepwise variation of the amplitudes of the charge packets, but when the image is later reproduced the eye does the smoothing itself. It is only necessary that the "sampling step" be small enough; here it is a fragment of three electrodes, also called the elementary cell of the CCD or the picture element. The more of them there are on the crystal and the more densely they are placed, the higher the resolving power of the CCD and the more exactly the perceived image is transmitted.

So the first act of the CCD performance, the phase of exposure, accumulation (or storage), has ended happily.

The intrigue of the second act is considerable: the charge packets must be fished out of the crystal, turning them on the way into electrical pulses. Of course, there can be no thought of connecting to each cell separately; the web of unimaginably tangled conductors needed for this would surpass all the "masterpieces" of the theatre of the absurd. But the charm of the CCD lies precisely in the fact that it works by a mechanism of internal, "built-in" self-scanning.

Let us return to the elementary cell at the moment the exposure ends (see Fig. 2, b). If a readout voltage pulse greater than the storage voltage on electrode 2 is applied to electrode 3, the charge packet flows into this new, cosier place, since the potential well is deeper there.

This is a general law: a fish seeks where it is deeper, a man where it is better, and an electron where its energy is lowest. If now the potential is removed from electrode 2 and reduced on electrode 3 to the storage voltage $U_{xp}$, then, as we see, the picture turns out to be completely similar to the original, but all of it shifted one electrode to the right. By repeating these simple two-beat trills one can draw the charge packets of the whole CCD line to the edge of the crystal. There a $p$ — $n$-junction (the simplest diode) awaits them, which, "swallowing" each successive portion of charge, forms a corresponding pulse voltage on the load resistor.

That is all: the light picture has been turned into a distribution of charges, which as a result of scanning has produced a video signal. Curtain.

Here we have considered the simplest linear CCDs, able to perceive a narrow strip "cut out" of the picture. To cover the whole picture, one must introduce a transverse mechanical scan, for example by moving the CCD (or the picture) back and forth. A large universal CCD is one in which a crystal is made with not one but many lines, placed one under another. Each element of such a matrix is given by two coordinates: the number of the line and the number in the line (or the number of the column). With a matrix CCD the scanning in both coordinates is carried out

⟦folio 14⟧

---
running_head:
folio:
---

electronically. The matrix perceives the image all at once and as a whole.
The number of elements in a matrix is usually very large, and drawing them out through one output p — n-junction takes considerable time. During this period exposure is impossible: the outflowing charges would be mixed with the generated ones, and everything would, as Tolstoy has it, "be mixed up in the house of the Oblonskys." To "decouple" these processes, two equal regions are set apart on the crystal (Fig. 2, d): a photosensitive one (the accumulation matrix) and a shaded one (the readout matrix). After the exposure of a frame ends, the charge

Fig. 2. All about the CCD. a) Is the CCD very simple?! b) Photoelectronic processes in the crystal: "conversion" of photons into electrons; localization and flow of electrons; electrons in their new place. c) In a CCD line a thread of light (hν) is converted into a chain of charges (Q), which, flowing out, form a video signal (U). d) Operation of a frame-transfer CCD matrix.

14

⟦folio 15⟧

---
running_head:
folio:
---

packets from the accumulation matrix are "dumped" down the columns into the readout matrix, and very fast, in less than 1/1000 s. During the next frame (1/25 s) each matrix does its own business: the photosensitive one accumulates new information, the shaded one empties itself of the previous frame, forming the video signal.

It is precisely this nub of the CCD that was patented by its inventors: "transfer of a localized charge by manipulation of electric potentials." Each aluminium electrode and the fragment of structure under it is an MIS capacitor ("metal — insulator — semiconductor"), and a CCD line is a chain of such capacitors with one common plate. Once, in the early 1960s, such chains were made using transistors built in between the capacitors as switching elements. They were called "bucket brigades": with proper manipulation of the switches the charge flows from cell to cell, just as a bucket of water, passing from hand to hand, travels along a human chain to a fire. Boyle and Smith brought the capacitors as close together as possible, and it turned out that one could do without special switches. With the simplification came a new quality: the charges began to move only inside the semiconductor, not flowing out into the connecting electrodes.

Possibly it was precisely these prosaic considerations that shaped the logic of the discovery, and possibly something else as well. When one pictures how, at man's will, hundreds of thousands of electron drops race purposefully along the surface of the crystal in a CCD at enormous speed (not less than that of a magnetically levitated express train), now stopping instantly, now changing direction, when one pictures this, the soul is seized by a triumph akin to that which the first bars of Beethoven's Fifth stir in it...

Through thorns to the stars

Of course, what has been described is only a scheme. A touring amateur troupe could play it out, but would a real performance result?

In the simplified treatment, many unaccounted interfering factors dropped out of the frame, each of which is capable of ruining the bright idea of the CCD.

However, it turned out that the simplest scheme is very flexible and mobile, and offers boundless scope for creativity. In time the CCD acquired its own, semiconductor, Chekhovs, Stanislavskys and Shostakoviches, who breathed real life into the scheme, and along the way introduced side intrigues into the play, reorganized the staging in a new way, and produced new arrangements...

Let us return to the beginning: "light excites electrons in the crystal." But how? Almost its whole surface is given over to the aluminium electrodes; an impenetrable metallic eyelid has been lowered over the electronic eye. There are, true, narrow gaps between the electrodes, and the first CCDs made do with these slits. The sensitivity, of course, was low, and besides, improving the "internal parameters" of the CCD requires narrowing the gaps. What was to be done? They turned the structure over and began to illuminate it from behind, where nothing is in the way, and the result was not bad. Only at first the crystal had to be turned into a very thin membrane, otherwise the electrons die before reaching the opposite surface. The construction became complicated, unreliable and very expensive. Fortunately an alternative to aluminium was found: polysilicon, finely divided polycrystalline silicon. It is easily deposited as a thin film which has high conductivity but, unlike aluminium, is transparent. The problem of photosensitivity was solved, and the CCD eye saw clearly. But this problem, alas, is not the only one. Remember that the electrons produced by light

⟦folio 16⟧

---
running_head:
folio:
---

are drawn out by the electrodes and localized at the surface. And it is just there that no worse place to store electrons can be found in the whole crystal. Who has not heard of the purity and perfection of the silicon crystals used in microelectronics? That is so as long as we speak of the bulk. To provide an ideal structure at the surface of the crystal is impossible, and here the surface is also joined to the glassy SiO₂. At the boundary of two dissimilar materials defects and mechanical stresses always form, ruinous for free electrons. Here the electron is as if in a trap, turning from mobile to bound: for the CCD it is lost. So it turns out that electrons born at the start of the exposure have by the end of the TV frame already had time to perish, with the result that the charge packets do not reach their calculated values. The charge relief proves not adequate to the light one.

It is still worse in scanning. Free traps under each following electron literally gnaw away the charge packet, like the sharks falling on the "big fish" of Hemingway's Old Man. But that is not all. Traps hinder motion: the surface mobility of electrons is several times lower than the bulk mobility.

Of course, how strongly these troubles are expressed depends on the quality of manufacture of the device. And where the technology has been brought to perfection, charge losses do not exceed 1% on traversing a chain of 100 electrodes, and the time of a single hop of a packet reaches one ten-millionth of a second. An excellent result, but not enough for the fastidious "television people."

What is to be done, when what is attainable is almost the theoretical limit? "Fortunately" (ah, how much hard work stands behind this easy, for a writer, way of solving problems), fortunately, a way out was found again.

By special doping of the near-surface zone of the crystal, people learned to "deform" the distribution of the electric field so that the maximum of the potential is displaced from the surface slightly into the depth of the crystal. Now it is here that the potential well is deepest, here the charge packets are localized, and along this plane they move. The surface, the velvet one, always ineffective, is replaced by elastic and swift underwater swimming. These CCDs with a buried, or bulk, channel (simply, bulk CCDs) gain in the reduction of charge transfer losses and in the increase of scanning speed by almost a factor of 10. CCD television became a reality.

And one more problem. CCDs appeared at a time when television everywhere had become colour, and no one would agree to lose this quality even in "exchange" for the solid-state nature of the TV transmitter. Colour vision is the greatest achievement of the self-perfection of earthly fauna, embodied most fully in its crown, man. The "ordinary person" distinguishes 150—300 colour shades, an artist up to 3000, and the most complete colour atlases contain about 10 million of them! Take this ability away from man, and he would slide down the evolutionary ladder several steps. That is why colour perception and colour reproduction are the touchstone of perfection of every new kind of information device.

The general principle of working with colour images is based on decomposition (in the transmitter) and addition (in the receiver) of spectra. It is a logical consequence of the fact that the retina of the eye contains three types of receptors, with maximum sensitivity in the red (R), green (G) and blue (B) regions of the visible spectrum. In technology these colours make up the R — G — B triple of primary colours.

In the first colour CCD cameras an input prism separated the primary components from the general light flux,

⟦folio 17⟧

---
running_head:
folio:
---

each of which was directed to its own CCD matrix. The signals obtained, having passed through the TV path, excite R — G — B triads on the screen of the picture tube and form a colour image.

Such a system provides high quality, but is complicated and bulky, and in fact suitable only for making single specimens. From the mid-1980s the technology of colour-coding film filters "began to sound." Multicoloured organic films are deposited on the surface of the silicon crystal, forming a mosaic of alternating R — G — B triads aligned with the CCD cells. Thus the whole device is as if three CCD matrices screwed into one another, each of which responds to one of the primary colours. Of course, this requires tripling the number of picture elements on the crystal and tripling the scanning speed, that is, further sleepless nights for the engineers, but for us, the consumers, these are merely "technical difficulties" which are sooner or later overcome. In return one sees in the end a fully integrated, compact, technically perfect, working device that produces a three-colour video signal: with such an electronic eye one can go straight into the 21st century.

So modern Heracleses cut off, one after another, the heads of the immortal hydra of unsolved problems and insurmountable difficulties. And here are the results.

A typical CCD today is a silicon crystal with an area of 1/6 of a postage stamp, containing 400—600 lines and altogether about 300 thousand picture elements (in record specimens this number reaches several million). The charge loss in transferring a packet along a chain of 500—1000 cells is usually less than 1%, and the scanning frequency is 20—50 MHz. The threshold photosensitivity is such that a CCD can see several tens of photons that have fallen on one elementary cell (a single flash of a room lamp 10 km away from the CCD). The "microelectronic genes" have endowed the CCD fully with such native properties as solid-state construction, miniature size, durability, reliability, and resistance to severe mechanical stress. The devices need low supply voltage (up to 30 V) and consume little power. They can technically be made in mass runs, and are potentially cheap. In comparison with vidicons the quantitative gains in each of these characteristics may amount to tens, hundreds and thousands of times.

But besides this the CCD has a number of fundamentally new qualities, altogether unknown to electron-beam tubes. One of its features is a rigid geometric raster: the position of each cell is unambiguously determined by the numbers of its row and column, and the pulse it produces is likewise strictly tied to time marks. Therefore, in processing the video signal there is no fear of confusing its elementary components or of losing some of them. The CCD raster knows no distortion, the distortion of the image at the edges. The CCD video signal by its very nature is convenient for digital representation. On the same crystal as the photosensitive matrix, integrated control and processing circuits for the video signals, and microprocessors, can be placed, and the crystal will become not only "seeing" but also "thinking," or at least a little "comprehending."

In a word, the CCD fits harmoniously into the ideology of computerization, whose universality, fruitfulness and generality no longer need proof. To call the CCD a microelectronic analogue of the vidicon, as is often done in print, is to oversimplify and impoverish this new generation of devices for perceiving and processing images.

(To be concluded)

⟦folio 18⟧

---
running_head:
folio:
---

This section has been run in every issue since the founding of the magazine. The problems published in it are non-standard, but solving them requires no knowledge beyond the school programme. The most difficult problems are marked with asterisks. After the statement of a problem we usually indicate who proposed it to us. Of course, not all these problems are published for the first time.
Solutions to the problems of this issue should be sent not later than 15 January 1993 to: 103006, Moscow, K-6, ul. 1-ya Tverskaya-Yamskaya, 2/1, "Kvant". Send solutions to problems from different issues of the magazine, or in different subjects (mathematics and physics), in separate envelopes. On the envelope, in the "To" line, write: "Kvant Problem Section No. 11—92" and the numbers of the problems whose solutions you are sending, for example "M1371" or "M1378". In the "...sender's address" line we ask you to write your surname and first name legibly. Enclose in the letter an envelope with your address written on it and the necessary set of stamps (in this envelope you will receive the results of the checking of the solutions).
Send the conditions of each original problem offered for publication in a separate envelope, in two copies, together with your solution of that problem (mark the envelope: "Kvant Problem Section, new problem in physics" or "...new problem in mathematics").
At the beginning of each letter please give the number of your school and the class in which you study.
Problems M1371—M1375 were proposed at the Interrepublic Mathematical Olympiad of 1992.
