---
id: 1992-10-sprent-zachem-nuzhna-statistika-eab1e150
issue: kvant_1992_10
year: 1992
number: "10"
title: What Is Statistics For?
authors:
  - Спрент П.
rubric: osnovnye-stati
page_first: 22
page_last: 29
page_labels: 20-27
lang: en
source: kvant_digital
extraction: vision
content_sha256: 31cbd665cbbe825faf57b7ac6d42aa7127b990d6ea0561bd849cd77c3ca5b27a
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1992/10/articles/06_sprent-zachem-nuzhna-statistika-eab1e150.md
source_content_sha256: c6403a59e44109e87a86cabce2cdd354e704f813936399a1f82427ac3f3ec1e3
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 20⟧

WHAT IS STATISTICS FOR?

P. SPRENT

Beginning

In January 1976 the trade deficit of Great Britain was 275 million pounds sterling. On St Patrick's Day of that year one pound sterling cost 2.42 American dollars. A few days later an experimenter found that the weekly weight gain of six piglets varied from 1218 to 1314 grams. These figures, or statistical data, may be of interest to someone, and they certainly have a definite meaning.

Opposite my window hangs a notice that reads: «Don't take risks! Use the pedestrian crossing, it is five times safer!» Of course, the notice contains some information: it tells us that it is sensible to use the pedestrian crossing to cross the street. One can believe that, but what do the words «five times safer» mean? They hardly mean that my safety would increase fivefold if I spent the whole day walking back and forth over the crossing instead of writing a book. More likely they mean that in some sense it is far

⟦folio 21⟧

---
running_head:
folio:
---

safer to use the crossing than to cross the street elsewhere, but even this statement needs qualifying. Pedestrian crossings are usually located at the same kinds of places. If one can cross the road where traffic is light, it is unlikely to be safer to walk several hundred metres to the next intersection just to use a crossing. However, using a convenient crossing is safer than making one's way through a dense stream of cars. Where, after all, did this «five times» come from? Did anyone compare the number of accidents among people who cross at the crossing with those who cross the street, say, 200 metres from it? We probably know nothing about that, but there is no need to worry about it, since the notice hangs right over the crossing. So in the end «five times» does not signify very much.

When data carry a greater load, we cannot treat their numerical values so freely. Disappointing figures for the monthly trade balance (like the January ones of 1975) can lead to a multimillion fall in share prices, while a sharp rise in the cost-of-living index can bring a demand for higher wages with far-reaching economic consequences. The question is how to extract the maximum possible information contained in numerical data.

In everyday life the word «statistics» has two meanings. First, it denotes the numbers or data themselves; second, the science or art of extracting useful information from sets of numbers.

We shall use the word «statistics» in both senses, but more often in the second. Our aim is to find out how data should be handled in order to obtain conclusions with a wide area of application.

We have already mentioned the weekly weight gain of piglets, varying from 1218 to 1314 grams. These data reflect a general phenomenon: even if the piglets come to us alike and are kept in identical conditions, they will not all have the same weekly gain. Moreover, we can be quite sure that another group of piglets in the same week, or the same group in another week, will have a different gain. The problem is to separate such natural, uncontrollable differences between individuals (here, piglets) from differences that arise from controlled changes in external conditions. For example, we may keep one group of six piglets on one diet and another group of six piglets on a different diet, other conditions being equal. We would like to find out whether the diet affects the piglets' weight gain. If the weekly gain on one diet varies from 1218 to 1314 grams, and on the other from 893 to 947 grams, it is clear which diet is better. But if the gains on the second diet range from 1198 to 1283 grams, statistics is needed to decide which of the diets to choose.

What Hides Behind the Figures

The work of a statistician is a remarkable mixture of art and science: when mathematical models reflecting observed phenomena are being developed, it is art, and when conclusions are drawn within the framework of strict mathematical logic, it is science.

The mathematics underlying statistics gives it enormous power: one mathematical model can describe equally well phenomena occurring in the most varied areas of human activity, for example in politics, industry, medicine and agriculture.

Often data are the result of measurements. An example is the weight gain of piglets kept on different diets.

⟦folio 22⟧

---
running_head:
folio:
---

The cause is the natural variation among piglets, even if at the start of the experiment they were alike and kept in equal conditions. Statistics everywhere deals precisely with such natural variation; it is the most essential, primary subject of statistics and goes under many names. The general name for it is error or deviation, but this is not quite convenient, at least in biology. From the fact that Joe is taller than Bill one cannot conclude that someone's height is in error. A more modern name for some natural deviations is noise, a term that came into statistics from communication theory, where it is known as background noise.

In giving the example with piglets first, we follow the historical course of events, since statistical methods often originate in agricultural experiments. Although statistics uses many long-established mathematical concepts, in particular the concept of probability, it is a child of the twentieth century. The founder of modern methods of experimental design and analysis, R. A. Fisher (1890—1962), did his fundamental work processing the data of agricultural experiments at the Rothamsted Experimental Station in Hertfordshire. Many of the methods developed then are now used, with small modifications, in such different fields of human activity as industry, medicine and the social sciences.

Getting Acquainted with Errors

The deviations (or noise), which in the piglet example showed up as differences in weight, are unpredictable in nature. With completely identical feeding, some piglets gain slightly better than average and others slightly worse. Such undesirable deviations can in many cases be reduced by choosing piglets as alike as possible and placing them in equal conditions. Precautions of this kind can be expensive, and still they do not remove the noise entirely, since no precautions can eliminate differences rooted in heredity.

Noise means that another group of piglets would have brought our experiment to different results. The error caused by noise is called «random sampling error», or in the case of a process, «random or sampling error». The word «random» reflects its unpredictability, and «sampling» means that different samples (in our example, piglets) lead to different results.

An experiment is set up to decide whether some diet is better on average, and if so, by how much. We obtain exact figures for the gain only for a particular sample of piglets, but statistics gives us a tool with which we can establish something more important and interesting, namely, that the results of applying either diet to the whole population (the whole set) of piglets will be the same as in the experiment.

In this case we are interested in the systematic errors due to the particular diet, but the presence of noise makes it difficult to determine their true size.

The work of a statistician is not only to separate systematic errors from noise, or random deviations. There are many systems whose behaviour over a short period is unpredictable, that is, determined mainly by random factors, while over a long period it becomes regular and predictable. The behaviour of a system in which random factors play the chief role is called a «stochastic process»; this somewhat high-flown name is given to everything that develops in a random manner.

⟦folio 23⟧

---
running_head:
folio:
---

A city post office is a fairly good model for studying such phenomena as queues. Usually a certain number of counters, or service points, carry out a series of operations at the clients' request: at one end counter an elderly lady needs just one stamp for a postcard, at the next a courier from some office is going to buy several expensive postage and insurance stamps of various denominations. Besides these, the queues contain people who want to send money orders, collect a pension, pay a telephone bill, inquire about postal rates, and so on.

On the basis of experience the post office staff can predict with sufficient accuracy how many people they will have to serve on a particular day. They also have a good idea how much time on average is needed to serve one client, and can say in general terms how it depends on the client. But greater uncertainty arises when it comes to the time of arrival of the next customer and the time needed to serve him.

The system is also complicated by the impossibility of predicting the customer's behaviour: whether he (or she) will join the shortest queue, take the queue nearest the entrance, or the queue served by a good-looking clerk; whether he will choose a queue by trying to «guess» the time needed for service; if in one queue he sees a crowd of people with forms for registering documents, he probably will not join it, since he knows that this is a long business; he apparently will not join a queue where several people stand, each with a pile of papers in his hands. A perceptive customer, who can quickly estimate how long each queue will take, will join the queue, not necessarily the smallest, that in his opinion moves fast. The system becomes still more complicated if people, seeing that the neighbouring queue is moving fast, move over into it.

In regulating a system of queues one aims at stability of its behaviour, in the sense that a long queue, like long «idle times» of an operator, should be rare. However, even a stable system can be wrecked by a slight change of conditions. A system with three operators may work normally if clients arrive on average one person a minute, but if the average interval between arrivals falls to 57 seconds, the system turns into chaos. And if service does not speed up, the queue will grow and grow.

In queues there stand not only people but also ships arriving in port, and lorries that deliver goods to a factory or collect them, or carry them round to shops.

Statistical theory is used to study stochastic processes, in particular systems of queues. Electronic computers help to build (play out) a model and, literally in a matter of seconds, reproduce the behaviour of a system in which one has to stand in a queue for, say, several weeks or even years. Simulation helps to investigate the effect of such changes as the introduction of an additional service point or the speeding up of service.

Saving Resources

In our age, when more than ever before we are aware of the need to save natural resources and money, we have learned to value data collection properly. Not only in scientific experiments but also in industry and trade, the collection and analysis of data is sometimes the only means of getting answers to important questions. The solution of a technical problem can save a company thousands of dollars. Experiments must be planned so as to obtain the right information (often in

⟦folio 24⟧

---
running_head:
folio:
---

very complicated situations) as quickly as possible.

For example, a plant producing organic fertilisers may turn out different amounts of product if one or several external factors, such as the purity of the reagents, temperature, pressure, humidity, or the duration of the process, change. These factors are interrelated, and to find their best combination one sometimes has to proceed by trial and error. A statistician, however, is able to reduce the element of chance to a minimum and quickly obtain the right answer.

To show how a statistician can help, suppose that the amount of product is determined by only two factors, pressure and temperature. In the experiment we measure the yield at given pressure and temperature. Our aim is to find the combination of them at which the yield will be greatest.

To explain how this problem is solved, let us use an analogy. Suppose we have a contour map on which the height of any point can be determined from its latitude and longitude. Imagine now that temperature is latitude, pressure is longitude, and yield is height. We are thus looking on the map for the highest peak.

Suppose the map is not shown to us, but we are allowed to choose four points by giving their latitude and longitude, and then we are told the height of each of the four points. Knowing these values, we can get some idea of the character of the terrain. In searching for the peak we obtain further information by choosing four more points in the direction which, relative to our first points, goes «uphill». This process can be formalised mathematically, and it is known as the method of «steepest ascent»*).

*) In our literature the descent into a ravine is usually considered, and the method is called the method of steepest descent. (Translator's note.)

Using this analogy, the experimenter chooses four combinations of temperature and pressure (corresponding to latitude and longitude) and determines the yield experimentally for each of them. Then he chooses four more in the direction of most useful growth and continues in the same spirit until he reaches the peak.

On the whole this resembles the way one climbs a mountain. Unless there are obvious obstacles on the way, we choose the path leading straight up. In the experimental situation there are two differences: first, we have no continuous picture, we know the heights only at the chosen points (corresponding to our experimental points); second, if we repeat the experiment at the same temperature and the same pressure, then as a rule, because of noise or sampling errors, we shall not get the same yield. This is analogous to reading latitude and longitude from the map correctly but making small random errors in determining the height.

If There Are Several Characteristics

If we know two or more characteristics of one person, can these characteristics help to tell apart individuals belonging to two different races? Most people can tell a Chinese from a Nigerian at first glance, but are less likely to tell a Tanzanian from a Nigerian unless they know these two countries well enough.

People of different nationalities differ not only in qualitative characteristics such as the colour of skin and hair and the cut of clothes, but may also differ in build and height, which admits a quantitative description.

One can ask: how many different races are represented among some individuals? Another question is formulated thus: we have data on some number of individuals of two or more races; how can these data be used to

⟦folio 25⟧

---
running_head:
folio:
---

Fig. 1. Length and thickness of the femur of man (●) and ape (○).

distinguish the race of one group of individuals from another? A problem of the first type is known as a classification problem, of the second as a discrimination problem. Here is a simple example of discrimination. An anthropologist has several specimens of the femur belonging to an anthropoid ape and several belonging to primitive man. He measures the length and thickness of each bone and plots their values on a diagram, as shown in Figure 1.

The figure shows that the lengths and thicknesses of bones belonging to the two species overlap. However, if we look at the circles corresponding to man and those relating to the ape, we see that they fall into two groups, and their overlap is not large. The straight line joining, in the figure, the point 40 on the length axis and the point 5 on the thickness axis gives a reasonable boundary between the two groups. With some exceptions, the points relating to man lie above this boundary, and those relating to the ape lie below it.

Clearly, for any point lying exactly on the line, the expression «length + 8 × thickness» equals 40. For a point above the line this expression is greater than 40, and for a point below the line it is less than 40.

Since the points corresponding to man lie mostly above the line and those of the ape below it, we can classify other bones of unknown origin as follows: they belong to man if the expression

«length + 8 × thickness» is greater than 40, and belong to the ape if it is less than 40. Here we assume that all bones belong either to man or to the ape. In doing so we shall sometimes be wrong, but we hope not too often. The statistician has formal ways of determining the «best» line, a boundary of the kind that we drew by eye in Figure 1. In this case we include in the word «best» the sense that the expected number of wrong classifications will be as small as possible. We can also estimate the degree of accuracy achieved.

The function

length + 8 × thickness

is called a discriminant function, since it is on the basis of its values that the bones of men and apes can be told apart.

Often more than two measurements have to be made for each specimen, and then plotting points on a sheet of paper is not enough. Statisticians know methods that reduce the possibility of wrong classification to a minimum. What has been said applies also to the case when there are more than two groups: for example, a collection of fossil bones may belong to several species of animals.

Classification and discrimination problems are by no means exhausted by the range of problems connected with several characteristics. A biologist, for example, may set a trap for insects moving in the direction of the prevailing wind. Each day he will record the number of insects of each species caught in the trap, and vary the wind speed, in order to test the theory that insects fly in the direction of the wind or are carried by it. His experimental data confirm the theory if, with a strong wind of the corresponding direction, more insects fall into the trap, and fewer with a weak wind, or with a strong wind that does not blow onto the trap.

⟦folio 26⟧

---
running_head:
folio:
---

The observed data can be represented graphically by plotting the wind strength along one axis and the number of insects caught per day along the other.

Let the results of the experiment form the picture shown in Figure 2. The experimental data, showing large numbers of insects caught in a strong wind and small numbers in a weak one, confirm the theory that insects fly in the direction of the wind or are carried by it.

One warning must be made here. Relations between variables, especially more or less directly proportional ones, are often taken for cause and effect. In the case of the wind and the insects it is quite reasonable to assume that the catch of insects is affected by the strength of the wind. This explanation is natural, and it is determined by our ideas of the nature of things. We would not conclude that the number of insects caught affects the strength of the wind. That would contradict common sense and conflict with our knowledge of physical and biological laws. We know enough about the principles that cause wind, and about its dynamic effect on insects.

On the other hand, if a strictly directly proportional relation is found between the number of portions of ice cream sold in some year and the number of pairs of sunglasses sold, these events should not be regarded as cause and effect: both quantities were influenced by the climate, and there is no evidence that eating ice cream changes the light sensitivity of the eyes, or that wearing sunglasses produces a passionate desire to eat ice cream.

From the Point of View of Trade

Statistics is finding ever wider application in industry and trade. The owner of a chain of greengrocer's shops is concerned that the produce in all branches should be of good quality and that this quality should be kept high.

Most supply contracts stipulate that the substandard or defective items in each consignment must not exceed a certain small proportion. If some consignment does not meet this requirement, the supplier is obliged either to replace the substandard items, or to agree to the sale of the consignment at reduced prices, or to replace the whole consignment. The difficulty in meeting this requirement is that checking every item may prove excessively expensive (or even impossible, if it involves destroying the item). The conclusion whether a consignment of goods is acceptable is made on the basis of inspecting only some selected part of the goods, or sample.

The manager of a greengrocer's shop buys several thousand boxes of grapefruit and specifically stipulates that he will pay the full price if, in a sample of 20 boxes, more than 98 % of the fruit is of high quality. Such an approach does not guarantee that the whole consignment contains more than 98 % good produce, but it at least indicates that the number of spoiled fruit is not large. Checks of this type are an example of quality control.

Further, even accountants, people closely attached to figures, use statistical methods in order to save money. For example, a certain firm receives 5123 delivery notes for parts, each of which

(Continued on p. 52)

⟦folio 27⟧

---
running_head:
folio:
---

This section has appeared in every issue since the magazine was founded. The problems published in it are non-standard, but solving them requires no knowledge beyond the school curriculum. The most difficult problems are marked with an asterisk. After the statement of a problem we usually indicate who proposed it to us. Of course, not all these problems are published for the first time.

Solutions to the problems in this issue should be sent no later than 15 December 1992 to the address: 103006, Moscow, K-6, ul. 1-ya Tverskaya-Yamskaya, 2/1, «Kvant». Solutions to problems from different issues of the magazine, or in different subjects (mathematics and physics), are sent in separate envelopes. On the envelope, in the «To» box, write: «Kvant Problem Section No. 10—92» and the numbers of the problems whose solutions you are sending, for example «M1366» or «F1373». In the «sender's address» box please write your surname and first name legibly. Enclose in the letter an envelope with your address written on it and the necessary stamps (in this envelope you will receive the result of the check of your solutions).

The statement of each original problem proposed for publication is sent in a separate envelope in two copies together with your solution of this problem (mark the envelope: «Kvant Problem Section, new problem in physics» or «... new problem in mathematics»).

At the beginning of each letter please state the number of your school and the class you are in.

Problems M1366—M1370 were proposed at the All-Russian Mathematics Olympiad in 1992.
