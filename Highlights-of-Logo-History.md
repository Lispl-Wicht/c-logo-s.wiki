A lack of historical awareness invites repeated astonishment: developments whose 
histories have been forgotten seem to arise out of nowhere. The "computer age," 
understood as a social movement, is particularly prone to this erosion of collective 
memory, with its relentless, marketing-driven focus on the future. Yet it is itself 
a product of history, even as it tends to forget the foundations on which it rests.

This collection aims to outline the wider context of the interdependent influences 
that have shaped Logo and its legacy, and, through them, the ways computers have been 
understood and used in classrooms. It is not intended as a comprehensive history 
of every implementation or project, but as a selective account of the people, ideas, 
technologies, and educational ambitions that intersect with the development of Logo. 
It may serve as a means of continuing this work, giving those who boarded the train 
at a later station the opportunity to take a few trains back into the past. They may 
discover valuable ideas that illuminate new approaches—and find that some gaps thought 
to have only recently been identified had already been explored by those who traveled 
before them.

For a brief overview of the broader history of artificial-intelligence research, including 
further examples of early projects and their context, see 
[MIT CSAIL's collection of AI films](https://projects.csail.mit.edu/films/aifilms/AIFilms.html).

[Jump to *Logo history in the narrower sense*](#logo-history-in-the-narrower-sense)

# Prehistory

## 1600/1700s

**1642** The mathematician and inventor [Blaise Pascal](https://www.britannica.com/biography/Blaise-Pascal) develops 
the *Pascaline*, a mechanical calculator designed to assist his father with tax calculations. The machine uses 
interconnected wheels to perform arithmetic, including addition and subtraction. It becomes an important early 
example of the mechanisation of numerical calculation ([Touretzky 2015](https://doi.org/10.1145/2676723.2691911)).

**1673 / 1703** The mathematician and philosopher 
[Gottfried Wilhelm Leibniz](https://www.britannica.com/biography/Gottfried-Wilhelm-Leibniz) demonstrates a 
calculating machine known as the 
[*Step Reckoner*](https://techhistorylab.com/leibniz-step-reckoner-mechanical-calculator/), designed to perform 
the four basic arithmetic operations. In a separate line of work, Leibniz develops and publishes an account 
of binary arithmetic, representing numbers using only two digits, 0 and 1. His work on mechanical calculation 
and binary representation anticipates two important aspects of later computing, although they would not be 
combined in electronic computers until much later 
([Weckend 2026](https://doi.org/10.1017/S1477175625100924)).

**1725-1746** *Basile Bouchon* adapts a principle associated with 
[*music automata*](https://doi.org/10.1016/j.mechmachtheory.2017.10.015) 
to the [mechanisation of weaving](https://www.historyofinformation.com/detail.php?id=4727), using perforated paper to control a loom.
*Jean-Baptiste Falcon* soon refines the control mechanism by replacing the paper strip with a chain of punched cards. Later, 
[*Jacques de Vaucanson*](https://automationhistory.com/pages/vaucanson-mechanized-silk-loom) 
develops a loom incorporating a perforated cylinder. In all inventions, the procedure embodied in the 
mechanism itself is represented in another medium distinct from the machinery to be controlled.

**1762** [*Jean-Jacques Rousseau*](https://www.britannica.com/biography/Jean-Jacques-Rousseau) publishes
his influential [*Émile, or On Education*](https://archive.org/details/rousseausemileor00rousiala/page/n5/mode/2up), 
a fictional account exploring how education might support a boy's development towards adulthood while protecting 
his natural dispositions from the corrupting influences of society.

**1773 / 1774** [*Johann Heinrich Pestalozzi*](https://www.britannica.com/biography/Johann-Heinrich-Pestalozzi) 
and his wife, *Anna Pestalozzi*, establish an educational and poor-relief project at Neuhof (Switzerland), inspired 
in part by Rousseau's work. They combine practical work with instruction for children living in poverty. Although the 
enterprise eventually fails financially, Pestalozzi's subsequent work and writings help shape influential 
approaches to child-centred education.

**1798** [*Johann Friedrich Herbart*](https://www.britannica.com/biography/Johann-Friedrich-Herbart) meets 
Pestalozzi, whose educational ideas influence his developing pedagogical thought. Herbart subsequently 
develops a systematic account of education concerned with the 
[formation](#approaches-to-self-formation-bildung-fr%C3%B6belklafki) 
of character, the development of individual interests, and the organisation of instruction. His work later 
inspires *Herbartianism*, a movement whose formalised approaches to lesson planning and instruction are often 
associated with teacher-directed schooling, and can be understood as a deviation from Herbart's intentions 
([Benner 1986](https://books.google.de/books/about/Die_P%C3%A4dagogik_Herbarts.html?id=VQ6pOXX4g0kC&redir_esc=y)).

[[Jump to *Logo history in the narrower sense*](#logo-history-in-the-narrower-sense)]

## 1800s

**1801-1805** [*Joseph-Marie Jacquard*](https://www.scienceandindustrymuseum.org.uk/objects-and-stories/jacquard-loom)
develops a commercially successful automated loom building [on earlier inventions](#16001700s) and using 
punched cards to control weaving patterns.

**1816-1817** In the Principality Schwarzburg-Rudolstadt (today, a part of Thüringen, Germany), 
[*Friedrich Fröbel*](Educational-Perspectives#fr%C3%B6bel) establishes an educational institute at Griesheim, which 
moves to Keilhau in 1817 and develops with the collaboration of fellow educators. Drawing on his practical experience 
and critical engagement with Pestalozzi's pedagogy, Fröbel develops an approach that emphasises activity, play, and 
the relationship between thought and action. His educational work subsequently leads to the establishment of the first 
*Kindergarten* in 1840, a concept that spreads internationally.

**1822 / 1834** The mathematician and engineer 
[Charles Babbage](https://www.britannica.com/biography/Charles-Babbage) proposes the 
[*Difference Engine*](https://www.printables.com/model/660789-charles-babbages-difference-engine-trialpiece-work) 
for the automatic calculation of numerical tables. He subsequently conceives the more ambitious 
[*Analytical Engine*](https://worldsfirstcomputer.blogspot.com/), a general-purpose programmable mechanical 
computer with a separate processing unit (*mill*) and store, also controlled by punched cards. Although never 
completed in his lifetime, its design anticipates important principles of later computers.

**1843** The mathematician [*Ada Lovelace*](https://www.britannica.com/biography/Ada-Lovelace) publishes her 
translation of *Luigi Menabrea*'s account of Babbage's Analytical Engine, accompanied by extensive notes 
of her own. These include a detailed procedure for calculating 
[*Bernoulli numbers*](https://archive.org/details/scientificmemoir03memo/page/n733/mode/2up) and a discussion 
of how the Engine might manipulate symbols representing entities other than numbers. Her work provides an early 
account of programming a general-purpose computing machine.

In Note A, Lovelace distinguishes the operations encoded by the punched cards from the numerical data on which 
those operations act. The same sequence of operations can be applied to different numerical values, with the 
results depending on the data supplied. She contrasts this principle with the Difference Engine, famously concluding:

> It is in this that the distinction between the two engines lies. Nothing of the sort exists in the Difference Engine. 
> We may say most aptly, that the Analytical Engine *weaves algebraical patterns* just as the 
> [Jacquard-loom](#1800s) weaves flowers and leaves.

(Lovelace 1843. In: Taylor (ed.), [p. 696](https://archive.org/details/scientificmemoir03memo/page/696/mode/2up).)

In Note G, she cautions against exaggerated expectations of the Engine's capabilities:

> The Analytical Engine has no pretensions whatever to *originate* any thing. It can do whatever we *know how to order it*
> to perform. It can *follow* analysis; but it has no power of *anticipating* any analytical relations or truths. Its 
> province is to assist us in making *available* what we are already acquainted with.

(Lovelace 1843, [p. 722](https://archive.org/details/scientificmemoir03memo/page/722/mode/2up).)

**1854** The mathematician [*George Boole*](https://www.britannica.com/biography/George-Boole) publishes 
[*An Investigation of the Laws of Thought*](https://archive.org/details/bub_gb_pFsmwHjdHSsC/mode/2up), developing 
an algebraic treatment of logic. By expressing logical relations in symbolic form, Boole helps establish a 
mathematical foundation for later work on logical circuits and digital computation.

**1859** [*Charles Darwin*](https://www.britannica.com/biography/Charles-Darwin) publishes his influential work 
[*On The Origin Of Species By Means Of Natural Selection*](https://archive.org/details/darwin-online_1859_Origin_F373/page/n7/mode/2up), presenting a theory of evolution by natural selection. Evolutionary thinking subsequently contributes to 
intellectual developments in psychology and education, including the work of 
[*John Dewey*](#1900s) and [*Jean Piaget*](#1930s).

**1874** In 
[*Über eine Eigenschaft des Inbegriffes aller reellen algebraischen Zahlen*](https://doi.org/10.1007/978-3-7091-9516-1_2) 
(On a Property of the Collection of All Real Algebraic Numbers), the mathematician 
[*Georg Cantor*](https://www.britannica.com/biography/Georg-Ferdinand-Ludwig-Philipp-Cantor) 
demonstrated that the real numbers cannot be put into a one-to-one correspondence with the natural numbers. His work 
helped establish set theory and transformed the mathematical investigation of infinity: rather than treating infinity 
merely as an unbounded process, mathematicians could begin to distinguish and compare different sizes of infinite sets.

**1879** The mathematician and logician [*Gottlob Frege*](https://archive.org/details/bub_gb_pFsmwHjdHSsC/mode/2up) 
publishes [*Begriffsschrift*](https://archive.org/details/begriffsschriftu0000freg) (Concept Script), introducing 
a formal system for representing logical relations and inferences. His work becomes a landmark in modern mathematical 
logic and the formal analysis of mathematical reasoning.

[[Jump to *Logo history in the narrower sense*](#logo-history-in-the-narrower-sense)]

## 1900s

**1896-1903** At the University of Chicago, [Dewey](Educational-Perspectives#experiential-learning-dewey) 
establishes and directs the 
[*Laboratory School*](https://doi.org/10.1007/978-3-031-65219-6), an experimental 
educational institution in which he and his collaborators investigate the implications of their educational 
ideas in practice. Drawing on and critically engaging with earlier educational thinkers, including Rousseau, 
Herbart, and Fröbel, Dewey explores how learning can be organised around experience, purposeful activity, 
social cooperation, and the relationship between thinking and doing.

**1909** [*Maria Montessori*](https://www.britannica.com/biography/Maria-Montessori) publishes 
*Il metodo della pedagogia scientifica applicato all’educazione infantile nelle Case dei Bambini*, 
translated as 
[*The Montessori Method: Scientific Pedagogy As Applied To Child Education In "The Children's Houses"*](https://archive.org/details/montessorimethod00montuoft/page/n7/mode/2up) 
in 1912. She presents an educational method developed through systematic observation of children and their activity in a 
prepared environment.

[[Jump to *Logo history in the narrower sense*](#logo-history-in-the-narrower-sense)]

## 1910s

**1910** Dewey publishes [*How We Think*](https://archive.org/details/howwethink000838mbp/page/n7/mode/2up), 
presenting an account of reflective thinking and its significance for education, informed in part by the 
educational work of the Laboratory School.

**1910–1913** The mathematicians and philosophers 
[Alfred North Whitehead](https://www.britannica.com/biography/Alfred-North-Whitehead) and 
[Bertrand Russell](https://www.britannica.com/biography/Bertrand-Russell) publish 
[*Principia Mathematica*](https://archive.org/details/cu31924001575244/mode/2up), an ambitious attempt to derive 
mathematical principles from a formal logical system. The work advances the logicist programme and becomes an 
influential reference in the development of mathematical logic and the foundations of mathematics.

**Historical note: On the effect of Cantor's work**

> Cantor's work became part of the intellectual landscape in which later foundational questions 
> about mathematics were pursued. Frege sought to ground arithmetic in logic, while Russell's 
> discovery of [a paradox in naive set theory](https://doi.org/10.1007/s10699-020-09689-7) 
> directly challenged Frege's system and contributed to the wider foundational debates taken 
> up by Russell and Whitehead in Principia Mathematica.
> 
> **Educational perspective:** Cantor's work exemplifies how mathematics can turn what initially 
> seems beyond explicit investigation into an object of systematic reasoning. Questions about 
> infinity become questions about relations between sets, mappings, and the possibility of 
> establishing a correspondence. The mathematical idea is not simply stated: it is made available 
> for examination through a precise construction and argument.

[[Jump to *Logo history in the narrower sense*](#logo-history-in-the-narrower-sense)]

## 1920s

**1920-22** [*David Hilbert*](https://www.britannica.com/biography/David-Hilbert) develops his programme 
for establishing the consistency of mathematics through formal methods 
([Sieg 1999](https://doi.org/10.2307/421139), p. 32-33).

[[Jump to *Logo history in the narrower sense*](#logo-history-in-the-narrower-sense)]

## 1930s

**1931** [*Kurt Gödel*](https://www.britannica.com/biography/Kurt-Godel),
mathematician and logician, publishes 
[his paper](https://doi.org/10.1007/BF01700692) on formally undecidable
propositions in *Principia Mathematica* and related systems, establishing his
incompleteness theorems. These show, under appropriate conditions, that 
sufficiently powerful, consistent formal systems cannot be complete and 
cannot establish their own consistency.

**1935** [*Alonzo Church*](https://www.britannica.com/biography/Alonzo-Church),
mathematician, develops and presents his lambda calculus, work that also engages
with questions raised by Gödel's incompleteness theorems ([Sieg
1996](https://doi.org/10.2307/421012), pp. 155–156). 

**1936** Church's former student [*Stephen Cole
Kleene*](https://www.britannica.com/biography/Stephen-Cole-Kleene),
mathematician, publishes 
[*General Recursive Functions of Natural
Numbers*](https://doi.org/10.1007/BF01565439), a contribution to the development
of recursion theory in the context of questions concerning formal calculability.

[*Alan M. Turing*](https://www.britannica.com/biography/Alan-Turing), also a mathematician, publishes 
[*On Computable Numbers, with an Application to the
Entscheidungsproblem*](https://doi.org/10.1112%2Fplms%2Fs2-42.1.230). He 
introduces an abstract model of computation, subsequently known as the 
*Turing machine*. Turing's model, Church's lambda calculus, and Kleene's
recursive-function approach provide equivalent accounts of
computability. Together, these approaches become foundational to theoretical
computer science and the modern understanding of computation. 

**1937** [*Jean Piaget*](Educational-Perspectives#cognitive-constructivism-piaget),
biologist and psychologist, publishes [*La construction du réel chez
l'enfant*](https://www.fondationjeanpiaget.ch/fjp/site/textes/VE/JP37_CdR_Tdm.pdf)
(*The Construction of Reality in the Child*), a study of how children construct
their understanding of the world. 

[*Howard Aiken*](https://www.britannica.com/biography/Howard-Aiken) proposes an 
[automatic computing machine](https://doi.org/10.1007/978-3-642-96145-8_5) inspired by 
[Babbage's Difference Engine](#1800s).

[[Jump to *Logo history in the narrower sense*](#logo-history-in-the-narrower-sense)]

## 1940s

**1940** [*Claude Shannon*]() submits his Master's thesis at the [Massachusetts Institute of Technology
(MIT)](https://web.mit.edu/) 
[*A Symbolic Analysis of Relay and Switching Curcuits*](http://hdl.handle.net/1721.1/11173), 
in which he demonstrates how Boolean algebra could be used to analyse and design electrical 
switching circuits.

**1942** The [Macy Foundation's](https://macyfoundation.org/) first *Cerebral Inhibition Meeting*, an
interdisciplinary conference concerned with neural systems, takes place in New York. Among
its invited participants is [*Warren
S. McCulloch*](https://direct.mit.edu/books/monograph/4062/Rebel-GeniusWarren-S-McCulloch-s-Transdisciplinary),
psychiatrist and neurophysiologist ([Edwards 1996, p. 181; Heims 1993; cited in
N.A. 2023](https://en.wikipedia.org/wiki/Macy_conferences#Cerebral_Inhibition_Meeting)). 

**1943** McCulloch and [*Walter
Pitts*](https://home.csulb.edu/~cwallis/artificialn/walter_pitts.html),
a mathematician and logician, publish [*A Logical Calculus of the Ideas Immanent
in Nervous
Activity*](https://link.springer.com/article/10.1007/BF02478259). They present a
mathematical model of neural activity in terms of propositional logic. Their
work becomes one of the foundations of research into artificial neural networks
and machine learning. The model also has a formal relationship to the Turing
machine (Edwards 1996, p. 188). 

Pitts begins his studies at the MIT under [*Norbert
Wiener*](https://www.britannica.com/biography/Norbert-Wiener), mathematician.

Together with [*Arturo Rosenblueth
Stearns*](https://www.encyclopedia.com/humanities/encyclopedias-almanacs-transcripts-and-maps/rosenblueth-arturo-stearns-1900-1970),
physiologist and electrical engineer, Wiener publishes [*Behavior, Purpose and
Teleology*](https://www.jstor.org/stable/184878). The paper examines how
goal-directed behaviour can be understood through feedback and circular causal
relations. 

**1943–45** [*Konrad Zuse*](https://history.computer.org/pioneers/zuse.html), an engineer, develops 
his [*Plankalkül*](https://github.com/Zaneham/plankalkul-compiler) (plan calculus), an ambitious formal 
language for expressing computational procedures, including assignments, conditional operations, 
iteration, function calls and structured data. Conceived independently of contemporary developments 
in the United States and remaining unimplemented at the time, Plankalkül anticipates numerous 
features of later expressive—high-level—programming languages
([Rojas 2023](https://link.springer.com/chapter/10.1007/978-3-031-39876-6_10)).  
Its subsequent influence on European programming-language development is particularly evident in the work of 
[*Heinz Rutishauser*](https://mathshistory.st-andrews.ac.uk/Biographies/Rutishauser/) 
([Knuth and Trabb Pardo 1976](https://bitsavers.retropc.se/pdf/stanford/cs_techReports/STAN-CS-76-562_EarlyDevelPgmgLang_Aug76.pdf),
pp. 8-15, 29-35; [Bauer and Wössner 1972](https://www.catb.org/esr/retro/plankalkuel/)). Between 1936 and 1945, Zuse also 
develops a binary calculating machine (Z1) from which he continues to construct general-purpose relay 
computers, Z3 and Z4 ([Rojas 2025](https://arxiv.org/pdf/1406.1886v2)).

**1944** The *Automatic Sequence Controlled Calculator (ASCC)*, later known 
as the 
[*Harvard Mark I*](https://chsi.harvard.edu/harvard-ibm-mark-1-about), is 
completed by IBM following Aiken's design and becomes operational at 
Harvard in May. It is one of the earliest large-scale, 
automatically sequenced computing machines, capable of carrying out long 
calculations under program control 
([Aiken et al. 1973](https://doi.org/10.1007/978-3-642-96145-8_5), pp. 187–188).

**1944/45** Wiener and 
[*John von Neumann*](https://www.britannica.com/biography/John-von-Neumann), 
a mathematician who is working on the Manhattan Project, participate in interdisciplinary 
discussions involving mathematicians, engineers, neuroscientists, and social scientists. These 
discussions explore common problems arising in the study of natural nervous systems and artificial 
computing machines, contributing to the intellectual foundations of cybernetics and the wider 
investigation of control and communication in natural and technical systems
(Edwards 1996, p. 189). 

**1945** [*George Pólya*](https://notablepeopleproject.org/george_polya), a mathematician at 
[*Stanford University*](https://www.stanford.edu/) publishes 
[*How to Solve It: A New Aspect of Mathematical Method*](https://ia801406.us.archive.org/3/items/polya-how-to-solve-it/Polya%20-%20How%20to%20solve%20it_text.pdf), 
presenting [heuristic](https://www.britannica.com/topic/heuristic-reasoning) strategies for mathematical 
problem solving and their implications for mathematics teaching. 
His account of understanding a problem, devising and carrying out a plan, and looking back provides an influential 
framework for reflecting on mathematical activity. Pólya's work later becomes an important point of reference for 
[*Seymour Papert's*](https://www.britannica.com/biography/Seymour-Papert) educational thinking in 
[*Mindstorms*](#1980s). 

As a consultant to the developers of the *Electronic Discrete Variable Automatic Computer (EDVAC)*, a successor 
of the [*Electronic Numerical Integrator and Computer (ENIAC)*](https://www.computerhistory.org/revolution/birth-of-the-computer/4/78) 
([O'Regan 2018](https://link.springer.com/chapter/10.1007/978-3-030-02619-6_23)), 
von Neumann drafts an influential report describing the design of a general-purpose electronic digital computer. 
The report sets out a design in which instructions and data are held in a common internal memory, and becomes 
a widely influential reference for subsequent computer architectures 
([von Neumann 1945](https://people.csail.mit.edu/brooks/idocs/JvN.pdf)).

**1946** McCulloch organises a series of conferences following the meetings with von Neumann and Wiener 
under the auspices of the Macy Foundation. Ten conferences in this series, subsequently
known as the [*Macy Conferences*](https://www.asc-cybernetics.org/foundations/history/MacyPeople.htm), 
take place in New York between 1946 and 1953 (Edwards 1996, p. 189). 

[*Heinz von Foerster*](https://doi.org/10.1007/978-1-84882-525-3_19) is invited
to participate in a conference, where he gives a much-discussed presentation on
a quantum-physical theory of memory; he is subsequently appointed editor of the
conference proceedings (Edwards 1996, p. 189). In 1967, another participant in the conferences, 
[Margaret Mead](https://www.britannica.com/biography/Margaret-Mead), calls for cybernetics to 
be applied reflexively to the practice of cybernetics itself. Her address, published in 1968 as 
*Cybernetics of Cybernetics* becomes an important reference point for the development of 
*second-order cybernetics* 
(von Foerster 2003, p. 302; Mead 1968. In: 
[von Foerster et al. (eds.)](https://archive.org/details/lccn_66056435/page/n29/mode/2up), 
p. 1-11). This epistemological orientation has affinities with 
[radical constructivism](Educational-Perspectives#radical-constructivism-von-glasersfeld).

[*Andrew D. Booth*](https://history.computer.org/pioneers/booth-ad.html), engineer, 
visits the [Institute for Advanced Study (IAS), Princeton](https://www.ias.edu/), where 
he meets von Neumann and becomes acquainted with the work of the American computer research 
groups. In 1945 he began designing an automatic digital calculating machine, later called 
the *Automatic Relay Computer (A.R.C.)*, initially conceived as a relatively specialised 
machine for Fourier synthesis.

**1947** Wiener publishes his open letter, [“A Scientist
Rebels”](https://www.theatlantic.com/magazine/archive/1947/01/a-scientist-rebels/656040/),
refusing to provide a researcher working on guided missiles with a copy of his
wartime research paper. Acknowledging that the paper could still be obtained
through other channels, Wiener describes his refusal as a *pro forma* protest
against the military use of scientific knowledge. He also declares that he will
not publish future work that might cause harm in the hands of irresponsible
militarists. He continues [to address the public](https://archivesspace.mit.edu/repositories/2/resources/600) 
about the social consequences of automation and the military use of scientific knowledge.

Booth returns to Princeton with 
[*Kathleen H. V. Britten*](https://www.computinghistory.org.uk/det/32489/Kathleen-Booth/), 
mathematician, for a six-month research visit. Having studied the reports by 
[*Arthur W. Burks*](https://history.computer.org/pioneers/burks-aw.html) (mathematician and physicist),
[*Herman H. Goldstine*](https://www.ias.edu/scholars/herman-heine-goldstine) (mathematician),
and von Neumann on the logical design of an electronic computing instrument 
([1982](doi.org/10.1007/978-3-642-61812-3_32)), 
Booth redesigns the A.R.C. as a relay-based, parallel computer following the emerging stored-program 
architecture ([Booth n.d.](https://archive.computerhistory.org/resources/access/text/2023/09/102803629-05-01-acc.pdf)). 
The revised machine is developed alongside a projected electronic successor 
([Booth/Britten 1947a](https://albert.ias.edu/server/api/core/bitstreams/3460b664-5715-421e-b601-37e019a0d359/content)).

Booth and Britten publish *Coding for A.R.C.* at the IAS. The report describes 
a systematic, human-readable symbolic coding scheme. Their work is considered one of the earliest 
documented examples of an *assembly language*, providing low-level symbolic representations of machine 
instructions and a systematic means of coding computational procedures 
([Booth/Britten 1947b](https://albert.ias.edu/20.500.12111/7941); 
[Johnson 2010](https://link.springer.com/content/pdf/10.1007/978-3-642-15199-6_4)).

**1948** Shannon, now a mathematician and engineer at 
[AT&T Bell Laboratories](https://www.britannica.com/money/Bell-Laboratories), publishes 
[*A Mathematical Theory of
Communication*](https://people.math.harvard.edu/~ctm/home/text/others/shannon/entropy/entropy.pdf),
laying the foundations of information theory. 

Wiener publishes 
[*Cybernetics: Or Control and Communication in the Animal and the
Machine*](https://archive.org/details/cyberneticsorcon0000unse), synthesising
aspects of the ongoing interdisciplinary discourse. The book becomes a major
theoretical foundation for subsequent developments in cybernetics and artificial
intelligence. Wiener derives the term *cybernetics* from the ancient Greek 
κυβερνήτης (*kybernētēs*), meaning steersman, and presents cybernetics as an 
interdisciplinary study of control and communication in animals and machines. 
His work also anticipates problems associated with these developments—problems 
that, more than seventy years later, are still sometimes presented as novel 
and unprecedented. 

[*W. Ross Ashby*](https://www.ashby.info/), psychiatrist and cybernetician,
presents the *Homeostat*, an adaptive mechanical apparatus of his own
design. The device acts as a self-regulating system and applies a principle
associated with physiological *homeostasis* 
([Wiener 2021](https://direct.mit.edu/books/oa-monograph/4581/Cybernetics-or-Control-and-Communication-in-the),
p. 190; [The Science Team
2016](https://blogs.bl.uk/science/2016/04/the-thinking-machine.html)). 

**1948–1949** [*William Grey
Walter*](https://cyberneticzoo.com/cyberneticanimals/dr-w-grey-walter/),
neurophysiologist, develops two cybernetic robots, known as
[*tortoises*](https://github.com/Lispl-Wicht/c-logo-s/wiki/Representational-shift-considerations#turtle-space),
which navigate their environment autonomously ([Marsh
2020](https://spectrum.ieee.org/meet-roombas-ancestor-cybernetic-tortoise)). 

Around the same time, Wiener and [*Henry Earl
Singleton*](https://mitmuseum.mit.edu/collections/person/18148) also construct a
robot named *Palomilla* (Spanish for “moth”). Its control system enables it to
respond autonomously to light ([Hoggett
2009](https://cyberneticzoo.com/cyberneticanimals/1949-wieners-moth-wiener-wiesner-singleton/)). 

**1949** Von Neumann begins to implement his conception of an electronic general-purpose computer 
at the IAS.

[[Jump to *Logo history in the narrower sense*](#logo-history-in-the-narrower-sense)]

## 1950s

**1950** Turing publishes his paper 
[Computer Machinery and Intelligence](https://doi.org/10.1093/mind/LIX.236.433)
in which he introduces the thought experiment of the *Imitation Game*, later 
commonly known today as the *Turing test*. He also discusses Lovelace's argument 
in Note G (see [1843](#1800s)), referring to it as *Lady Lovelace's Objection*.
    
Wiener publishes [The Human Use of Human
Beings](https://monoskop.org/images/9/90/Wiener_Norbert_The_Human_Use_of_Human_Beings_1950.pdf)
as a critical perspective on the societal effects of cybernetics.

**1951** Shannon presents a mechanic, cybernetic mouse which autonomously moves
through a maze 
([Hoggett
    2009](https://cyberneticzoo.com/mazesolvers/1951-maze-solving-mouse-claude-shannon-american/)). 

Rutishauser presents his work on *automatische Rechenplanfertigung* (automatic computation-plan production), 
developing ideas for a high-level algorithmic programming language and the automatic generation of machine 
programs. His language introduces an explicit iteration construct using the keyword `für` (for), 
anticipating the familiar `for` loop. Drawing, among other things, on Zuse's Plankalkül, this work 
contributes to the emerging European tradition of algorithmic language design 
([Rutishauser 1952](https://link.springer.com/article/10.1007/BF02009622)). 
"Automatic computation-plan production," "automatic coding," or "codification automatique" are the terms
used for what will later be called *compiler* (Knuth/Trabb Pardo 1976, p. 50).

**1951/52** The electronic computer developed under von Neumann's direction at the 
IAS since 1945/46 begins performing calculations in 1951 and is formally completed in 1952. Its design 
implements a stored-program architecture in which instructions and data are held in internal memory. 
The machine and the design reports produced by the Electronic Computer Project become influential 
models for subsequent computer development 
(Burks 1966, pp. 8–10; [Institute for Advanced Study](https://www.ias.edu/ideas/electronic-computer-project); 
[Pawson 2022](https://doi.org/10.1109/MAHC.2022.3175612)).
    
**1952** [*Grace Hopper*](https://history.computer.org/hopper.html), a mathematician and computer programmer 
working at [Remington Rand](https://www.britannica.com/topic/Remington-Rand-Inc), 
completes the *A-0* system for the *UNIVAC I*, a successor of the [EDVAC](#1940s). Often described as the 
first compiler, A-0 automatically assembles executable programs from previously written subroutines stored 
in a library, using symbolic references to retrieve and combine them. This pioneering work in automatic 
programming makes an important contribution to the development of compiler technology 
([Hopper 1980, Computer History Museum Oral History](https://archive.computerhistory.org/resources/access/text/2015/06/102702026-05-01-acc.pdf); Knuth/Trabb Pardo 1976, p. 51).

McCulloch joins MIT as a professor of electrical engineering where Wiener arguably fell out with 
Pitts and him irreconcilable ([Gefter
2015](https://nautil.us/the-man-who-tried-to-redeem-the-world-with-logic-235253/)).

**1953** Von Neumann develops a theory of self-reproducing automata
(Burks 1966. p. [xv](https://archive.org/details/theoryofselfrepr00vonn_0/page/n17/mode/2up)).

**1954** [*John
    W. Backus*](https://www.britannica.com/biography/John-Warner-Backus) and
colleagues start developing another high-level programming language, which
can be used machine-independently: *Fortran* 
([Backus 1998](https://doi.org/10.1145/367236.367262))

Around the same time, the soviet mathematician 
[*Ekaterina Yushchenko*](https://icfcst.it-museum.com/MUSEUM/theoretical.html)
and colleagues start developing the likewise machine-independent high-level
programming language Адресный язык программирования (*Address Programming Language*) 
([Mullin/Hains 2026](https://arxiv.org/pdf/2609.23854); 
[Glushkov/Yushchenko 1966/1962](https://apps.dtic.mil/sti/trecms/pdf/AD0637119.pdf);
[Fels 1962](https://doi.org/10.2307/2964665)).

**1955** [*John McCarthy*](https://www.britannica.com/biography/John-McCarthy),
mathematician, starts organising the 1956 *Dartmouth Summer Research Project*
with the mathematician [*Marvin
Minsky*](https://web.mit.edu/dxh/www/marvin/web.media.mit.edu/~minsky/index.html),
who obtained his doctoral degree with a thesis on neural networks a year before,
as well as with Shannon, and with 
[Nathaniel Rochester](https://history.computer.org/pioneers/rochester.html),
engineer, who substantially contributed to the design of the first computer
of IBM, developed for research purposes. In the proposal, McCarthy uses the term
*artificial intelligence* for the first time, meant to attract researchers in
the field and as distinction from cybernetics associated with Wiener 
([Anderson 2024](https://doi.org/10.1007/s13347-024-00731-1), p. 4;
[N.A. 2019](https://doi.org/10.1038/s42256-019-0100-x), p. 385; 
[Moore 2006](https://www.researchgate.net/publication/220605256), p. 87; 
[McCarthy 2006](https://doi.org/10.1609/aimag.v27i4.1904), p.12).

**1956** Ashby publishes 
[An Introduction to
Cybernetics](https://philarchive.org/go.pl?id=ASHAIT-6&proxyId=&u=https%3A%2F%2Fphilpapers.org%2Farchive%2FASHAIT-6.pdf),
an accessible introduction to the emerging discipline. 
    
[*Allen Newell*](https://history.computer.org/pioneers/newell.html), 
[*John Clifford Shaw*](https://history.computer.org/pioneers/shaw.html) and 
[*Herbert A. Simon*](https://history.computer.org/pioneers/simon.html), two
mathematicians and a political scientist, demonstrate their 
[*Logic
Theorist*](http://shelf1.library.cmu.edu/IMLS/MindModels/logictheorymachine.pdf) 
at Dartmouth. It is a program they developed at the 
[*RAND Corporation*](https://www.rand.org/), designed to prove theorems in
propositional logic.  Its implementation draws on IPL 
(*Information Processing Language*), an assembly-language-based programming
language developed for symbolic information processing 
([Newell/Tonge
1960](https://www.rand.org/content/dam/rand/pubs/papers/2008/P1929.pdf), p. 2). 
    
[J.C.R. Licklider](https://history.computer.org/pioneers/licklider.html), a
psychologist with interdisciplinary interests spanning psychoacoustics,
mathematics, and computing, joins 
[*Bold, Beranek and Newman
Inc.*](https://www.rtx.com/what-we-do/bbn-technologies#gdpr) (BBN), 
an engineering consultancy with close ties to MIT. His work increasingly
concerns the interaction between people and computer systems, including the use
of computers to support learning, problem-solving, and decision-making 

McCarthy moves from Dartmouth College to MIT 
([Rajamaran 2014](https://www.ias.ac.in/article/fulltext/reso/019/03/0198-0207),
p. 203).

**1957** [Frank Rosenblatt](https://www.britannica.com/biography/Frank-Rosenblatt) 
publishes his report on *Project PARA*, titled: 
[*The Perceptron: A Perceiving and Recognizing Automaton*](https://github.com/Dasin-star/computer-science-books/blob/main/ai/the-perceptron-a-perceiving-and-recognizing-automaton-rosenblatt-1957.pdf). Drawing on research in 
physiological psychology, neural-network models, and statistical approaches to 
learning and recognition, Rosenblatt proposes a system intended to model aspects 
of perception and learning. The perceptron becomes an important precursor of modern 
neural networks, although its capabilities and limitations will remain subjects of 
substantial debate.

FORTRAN I is presented at the Western Joint Computer Conference in Los
Angeles. This new language can be understood as taking the abstraction principle 
already visible in symbolic instruction codes and assembler macros considerably 
further: instead of merely giving names to machine instructions or predefined 
instruction sequences, it introduced a higher-level language whose expressions 
and control structures were translated into machine instructions by an optimising 
compiler. ([Backus 1978](https://doi.org/10.1145/800025.1198345), p. 40; 
[Backus 1957](https://softwarepreservation.computerhistory.org/FORTRAN/paper/BackusEtAl-FortranAutomaticCodingSystem-1957.pdf)).

European and American mathematicians and engineers, working through the 
[*Gesellschaft für Angewandte Mathematik und Mechanik* (GAMM)](https://www.gamm.org/) 
and the 
[*Association for Computing Machinery* (ACM)](https://www.acm.org), propose an 
international collaboration towards a common high-level algorithmic language. 
Building on earlier European and American proposals and responding to the growing 
diversity of programming languages, the collaboration seeks to establish 
a systematic, machine-independent means of expressing algorithms. The joint 
GAMM–ACM conference in Zürich in 1958 will produce the first report on 
ALGOL (ALGOrithmic Language) ([Naur 1978](https://doi.org/10.1145/800025.1198353); 
[Perlis 1978](https://dl.acm.org/doi/pdf/10.1145/800025.1198352)).

Hopper and her team at Sperry Rand develop *B-0*, later known as 
[*FLOW-MATIC*](https://archive.org/details/bitsavers_univacflowProgrammingSystem1958_9367413), 
an English-like programming language and compiler for business data processing. 
Building on her earlier work on automatic programming, Hopper pursues the idea 
that computer instructions can be formulated in terms closer to the language of 
their intended application (Knuth/Trabb Pardo 1976, p. 90): 
```flow-matic
COMPARE PART-NUMBER (A) TO PART-NUMBER (B);
IF GREATER GO TO OPERATION 13;
IF EQUAL GO TO OPERATION 4;
OTHERWISE GO TO OPERATION 2.
```
FLOW-MATIC subsequently becomes an important precursor to 
[*COBOL*](https://archive.org/details/bitsavers_codasylCOB_6843924), 
whose development Hopper also helps advance through the work of *CODASYL* 
([Hopper 1980, Computer History Museum Oral History](https://archive.computerhistory.org/resources/access/text/2015/06/102702026-05-01-acc.pdf)).

On 4 October, the Soviet Union launches Sputnik 1, the first artificial
satellite to orbit Earth. The launch intensifies concerns in the United States
and other NATO countries about scientific and technological competition known as
the [*Sputnik
crisis*](https://www.nasa.gov/history/sputnik/sputorig.html). In the
United States, it contributes to substantial changes in defence research and
science and mathematics education, including new federal funding initiatives
([Solomon et. al. 2020](https://dl.acm.org/doi/10.1145/3386329), p. 20).

**1958** In response to the perceived strategic implications of the Sputnik
launch, the US Department of Defense establishes the [*Advanced Research Projects
Agency*](https://www.darpa.mil/about-us/timeline/arpa-name-change) (ARPA) on 7
February to support research and development in areas of 
potential strategic importance 
([Dennis
2024](https://www.britannica.com/topic/Defense-Advanced-Research-Projects-Agency)).

Minsky [joins MIT](https://news.mit.edu/2016/marvin-minsky-obituary-0125) and,
together with McCarthy, establishes the institutional foundations (Artificial
Intelligence Group) of what later becomes the MIT Artificial Intelligence Laboratory 
([Winston 2016](https://www.nature.com/articles/530282a.pdf); 
[Bernstein 1981](https://www.newyorker.com/magazine/1981/12/14/a-i); 
[McCarthy 1979](http://jmc.stanford.edu/articles/lisp/lisp.pdf), p. 6).

Papert joins Piaget's *Centre International d’Épistémologie Génétique* in Geneva, 
Switzerland ([Papert 1980](https://worrydream.com/refs/Papert_1980_-_Mindstorms,_1st_ed.pdf), 
p. 208).

McCarthy develops the central ideas of LISP (LISt Processor), initially
conceived as a formal language for manipulating symbolic expressions. To his
surprise, [*Steve Russell*](https://computerhistory.org/profile/steve-russell/),
a programmer, realises that the ```eval``` procedure described in McCarthy's work
can be implemented in machine code and writes an interpreter for it. Drawing on
recursive function theory and Church's lambda calculus, and developed in the
context of contemporary programming languages such as FORTRAN and IPL, LISP thus
moves from a formal language design to an executable high-level programming
language ([Turner
2013](https://link.springer.com/chapter/10.1007/978-3-642-40447-4_1), pp. 6–7;
[Graham 2002](http://lib.store.yahoo.net/lib/paulgraham/jmc.ps), p. 4;
[Sridharan 1982](https://dl.acm.org/doi/pdf/10.1145/1056602.1056609), p. 26;
[McCarthy 1960](https://dl.acm.org/doi/pdf/10.1145/367177.367199), p. 185). 
The early LISP programming system already incorporated interactive evaluation 
through its interpreter and associated reading and printing facilities, rather 
than treating interaction as a subsequent addition to the language. This follows
naturally (in principle) from composing the three procedures ```read```, ```eval```,
and ```print``` in an infinite loop (with an abstraction introduced in later Lisp 
implementations, [n.A. 1975](https://softwarepreservation.computerhistory.org/LISP/MIT/MACLISP_Reference_Manual-Dec_17_1975.pdf), 
pp. 35-37):
```lisp
(do ()    ; no assignment
    (nil) ; no halt condition
  (print (eval (read)))) ; read an expression, evaluate it, and print the result.
                        ;; conceptually: (print ∘ eval ∘ read)(), or
                        ;;               print(eval(read()))
                        ;; where 'read' consumes the next expression
                        ;; from the input stream.
```

The name ALGOL (*ALGO*rithmic *L*anguage) is adopted for the international
programming-language project, initially known as IAL 
(*International Algebraic Language*) (Perlis 1978, p. 79). 

Von Foerster establishs the 
[*Biological Computer
Laboratory*](https://distributedmuseum.illinois.edu/exhibit/biological_computer_laboratory/)
(BCL) at the University of Illinois, Urbana-Champaign. The laboratory becomes an
interdisciplinary centre for research into cybernetics, self-organising systems,
biological processes, and the relationships between living and artificial
systems. 

**1959** [Jerome Y. Lettvin](https://archivesspace.mit.edu/repositories/2/resources/1017), 
[Humberto R. Maturana](https://onlinelibrary.wiley.com/doi/abs/10.1002/sres.3070), 
McCulloch, and Pitts publish 
[*What the Frog's Eye Tells the Frog's Brain*](https://ieeexplore.ieee.org/document/4065609).
Investigating the frog's optic nerve, they identify four functionally distinct types of nerve 
fibres that respond to different visual patterns, largely independently of overall illumination. 
Their findings challenge the view of vision as a passive registration of light intensity and 
suggest that sensory processing already involves the selective extraction of features from the 
visual field.

[[Jump to *Logo history in the narrower sense*](#logo-history-in-the-narrower-sense)]

## 1960s

**1960**  In *Some Moral and Technical Consequences of Automation: As Machines Learn They May Develop 
Unforeseen Strategies at Rates That Baffle Their Programmers*, Wiener continues to alert the public 
to the societal risks of technological advancement ([Wiener 1960](https://doi.org/10.1126/science.131.3410.1355)).

In *Man-Computer Symbiosis*, Licklider outlines a vision of human–computer cooperation. He 
envisages computers handling routine operations and preparing information for decisions, 
while people retain responsibility for setting objectives and making judgements within the 
bounds they specify ([Licklider 1960](https://groups.csail.mit.edu/medg/people/psz/Licklider.html)).

McCarthy publishes *Recursive Functions of Symbolic Expressions and Their
Computation by Machine, Part I*, presenting LISP as a programming language and
describing its computational foundations 
([McCarthy 1960](https://dl.acm.org/doi/pdf/10.1145/367177.367199)). In the same year, the
ALGOL 60 report establishes the definition of ALGOL 60 
([Backus et al., 1960](https://doi.org/10.1145/367236.367262)). 

**Historical note: ALGOL's legacy**

> Certain concepts introduced or formalised in ALGOL will also influence the
> further development of Lisp in the 1970s, notably through Scheme, a Lisp
> dialect whose design explicitly draws on ALGOL 60. The influence of ALGOL on
> Lisp is more than a matter of surface syntax: its block structure, for
> example, becomes an important element in Scheme's design ([Abelson, Sussman &
> Sussman 1996](https://web.mit.edu/6.001/6.037/sicp.pdf); [Pitman (ed.)
> 1996](https://www.lispworks.com/documentation/HyperSpec/Body/01_ab.htm);
> [Steele Jr. & Gabriel 1993](https://doi.org/10.1145/155360.155373), p. 249). 
>
> ALGOL's overall influence on the design of subsequent programming languages is
> profound. Its development was also connected with efforts to overcome
> limitations of existing languages, including FORTRAN, and to provide a more
> systematic and machine-independent means of expressing algorithms. 
>
> One possible way of distinguishing programming-language traditions, therefore,
> is to consider languages that resemble ALGOL more explicitly in their syntax
> and program structure, and those that incorporate concepts associated with
> ALGOL without displaying the same resemblance at the syntactic level. This is
> an analytical distinction rather than a strict division: language traditions
> overlap, and influences may be carried forward in ways that are not
> immediately apparent from a language's surface syntax. 
>
> ALGOL 60's influence, however, did not translate into equally widespread
> adoption as an implemented programming language. 
> [Niklaus Wirth](https://history.computer.org/pioneers/wirth.html), an engineer
> and computer scientist, collaborated with 
> [C. A. R. Hoare](https://history.computer.org/pioneers/hoare.html) on 
> *ALGOL W* (1966), a language that served as a basis for Wirth's later design of
> *Pascal* (1970). Named in tribute to 
> [Blaise Pascal](#16001700s), Pascal was designed in part for teaching 
> *structured programming*. Wirth subsequently developed languages including 
> *Modula* and *Modula-2*. Another language in the broader ALGOL tradition 
> is *Ada*, named in tribute to 
> [Ada Lovelace](#1800s), and
> designed by a team led by 
> [Jean Ichbiah](https://www.computerhope.com/people/jean_ichbiah.htm). 
> These languages may be regarded as prominent examples of the more explicitly
> ALGOL-like tradition.

**1961** Norbert Wiener expands Cybernetics: Or Control and Communication
in the Animal and the Machine with two supplementary chapters, “On Learning and
Self-Reproducing Machines” and “Brain Waves and Self-Organizing Systems.” These
chapters extend his discussion of learning and self-reproduction and revisit the
implications of such developments for society, including their potential
military uses ([Wiener
2021](https://archive.org/details/mit_press_book_9780262355902), p. vii-viii).

Minsky publishes *Steps Toward Artificial Intelligence*, surveying the field's
state of the art from his perspective 
([Minsky 1961](https://courses.csail.mit.edu/6.803/pdf/steps.pdf)).
    
Papert and Minsky begin a collaboration grounded in shared interests in intelligence, 
learning, and the work of Piaget. Their subsequent work at MIT brings questions about
children's learning and cognitive development into sustained contact with
research in artificial intelligence (Solomon et al. 2020, p. 8). 

**1962** Licklider, McCarthy and Minsky are closely involved in the development
of [*time-sharing systems*](https://www.jstor.org/stable/24931051) at BBN and
MIT, an approach that allows multiple users to interact with a computer and
share its computational resources. Later that year, McCarthy moves to Stanford
University (Solomon et al. 2020, p. 10; Swets 2011. In: 
[Walden/Nickerson
(Eds.)](https://www.walden-family.com/waterside/bbn-print2.pdf), pp. 28-29).

The *LISP 1.5 Programmer's Manual* is published, acknowledging those who contributed 
to the development of the language and the preparation of its documentation
([1962](https://www.lispmachine.net/books/LISP_1.5_Programmers_Manual.pdf), p. iii).

Licklider and [*Welden E. Clark*](), an engineer, publish
*On-Line Man-Computer Communication* describing their work on interactive
computer programs for learning and problem-solving. They present TUTOR 1, a
vocabulary-learning program, as an example of *computer-aided teaching*, and
discuss the further development of GRAPH EQUATION, a program intended to help
learners explore relationships between algebraic equations and their graphical
representations. They also present COPLANNER, an interactive program for
hospital planning and design, as an example of *computer-aided planning and
design*. Finally, PROGRAM GRAPH and MEMORY COURSE demonstrate ways of analysing
program flow for educational purposes and supporting error recovery, including
the stepwise execution of instructions—features that anticipate aspects of later
*debugging tools* 
([Licklider/Clark 1962](https://doi.org/10.1145/1460833.1460847), pp. 115-120).

**Terminological note:**
> Here, *on-line* and *off-line* refer to whether a user or process is connected
> to the main computer. The terms do not yet carry all the meanings they acquired
> later. In this historical context, direct interaction with the computer takes
> place *on-line* 
> ([Tanenbaum
2015](https://csc-knu.github.io/sys-prog/books/Andrew%20S.%20Tanenbaum%20-%20Modern%20Operating%20Systems.pdf),
> pp. 8-9). 

[*Wallace
    Feurzeig*](https://www.geni.com/people/Wallace-Feurzeig/6000000030161854212), 
a mathematician, begins working under Licklider in BBN's 
*Artificial Intelligence Department* 
(Feurzeig 2011. In: Walden/Nickerson (Eds.), pp. 282-283).
    
[*Cynthia Solomon*](https://ncwit.org/profile/cynthia-solomon/), trained as a
historian, joins Minsky's *AI Group* as a secretary, with the aim of learning to
program. She later moves to BBN, where she works on translating MENTOR, a
medical expert system developed by Feurzeig, into LISP (Solomon et al. 2020,
p. 9; Feurzeig 2011, p. 283). 
    
Steve Russell and fellow members of MIT's *Tech Model Railroad Club* (TMRC) 
develop *Spacewar!* for the PDP-1. Conceived by Russell, 
[*Martin Graetz*](https://www.mobygames.com/person/596029/martin-graetz/) and 
[*Wayne Wiitanen*](https://www.mobygames.com/person/596030/wayne-wiitanen/), the
game is expanded through contributions from other programmers. It 
becomes one of the earliest and most influential video games for a digital
computer (Solomon et al. 2020, pp. 10-11; 
[Monnens/Goldberg
2015](https://www.kinephanos.ca/Revue_files/2015_Monnens_Goldberg.pdf), p. 124).

ARPA recruits Licklider to direct its Information Processing Techniques Office
(IPTO), where he promotes the development of time-sharing systems and advances
his vision of an *Intergalactic Computer Network*, a precursor in conception to
the later ARPANET ([Pelkey
2021](https://historyofcomputercommunications.info/section/4.1/The-Intergalactic-Network-1962-1964/);
Swets 2011, pp. 29-30). 

**1963** The ARPA funded [*Project
MAC*](https://www.britannica.com/topic/Project-Mac) 
(["Multiple Access Computer and Multiple Aided
Cognition,"](https://www.csail.mit.edu/CSAIL_20_60/timeline) originally
["Mathematics and
Computation"](https://mitmuseum.mit.edu/collections/subject/159), also "Man and
Computer" though never "Macintosh") is initiated at MIT, originally targeting the
ongoing development of efficient time-sharing systems and soon integrating
Minsky's AI Group 
([Giacaglia
2022](https://www.holloway.com/g/making-things-think/sections/the-golden-years-of-ai-19561974?login_success=1)).

**1963** Shaw, co-inventor of the Logic Theorist and a contributor to the
development of IPL, begins developing JOSS (Johnniac Open-Shop System), an
interactive, high-level programming language based on FORTRAN. Its purpose is to
make the formulation and solution of numerical problems more convenient through
direct interaction with a computer 
([Shaw 1964](https://doi.org/10.1145/1464052.1464093), p. 2).

[*John G. Kemeny*](https://history.computer.org/pioneers/kemeny.html) 
and [*Thomas E. Kurtz*](https://history.computer.org/pioneers/kurtz.html), 
both mathematicians at Dartmouth college, pursue the goal of making computers and
programming accessible to university students across disciplines. They begin
developing [BASIC](https://www.dartmouth.edu/basicfifty/basic.html) 
(*Beginner's All-purpose Symbolic Instruction Code*), a language
designed for beginners and intended to support a broad range of applications,
rather than numerical problem-solving alone. Its design draws on existing
programming-language traditions, including FORTRAN and JOSS ([Kemeny/Kurtz
1964](https://www.dartmouth.edu/basicfifty/basicmanual_1964.pdf)). 
Following John McCarthy's advice, Kemeny and Kurtz also pursue the
development of a time-sharing system, involving their students in the
implementation of a multi-terminal computing environment. The resulting
Dartmouth Time-Sharing System will make interactive computing accessible to
students and faculty across the college. 
    
**Historical note: Early FORTRAN and BASIC—programming practices and their
legacy**
> BASIC will become the first programming language for many programmers,
> particularly during the personal-computing era from the 1970s onwards. 
> One of *Microsoft*'s earliest products was a 
> [BASIC
interpreter](https://applescoop.org/story/history-of-microsoft-altair-basic-windows-copilot)
> developed by *Bill Gates* and *Paul Allen* for the 
> [Altair 8800](https://www.altairmini.com/). Yet BASIC has also frequently been
> criticised for encouraging programming practices that make source code difficult
> to understand and maintain. Some of these problems are associated with the use
> of unrestricted jumps between numbered lines, a feature inherited from earlier
> programming traditions and also found in assembly languages 
> ([Backus
1998](https://www.cs.toronto.edu/~bor/199y08/backus-fortran-copy.pdf), p. 72; 
> [Dijkstra
1968](https://homepages.cwi.nl/~storm/teaching/reader/Dijkstra68.pdf), p. 147). 
> Such jumps can facilitate the development of so-called *spaghetti code*. 
>
> The *structured-programming movement* sought to address these problems by
> promoting more disciplined control structures and program organisation. Later
> languages such as Pascal incorporated these principles into their design and
> teaching, although structured programming is not reducible to the use of any
> single language 
> ([Dijkstra 1970](https://www.cs.utexas.edu/~EWD/ewd02xx/EWD249.PDF)).
> Nor is the structured-programming approach equally appropriate to every
> programming language or style of expression: languages grounded in different
> computational and mathematical traditions may offer other means of expressing
> relationships and organising programs. See Harvey
> ([1997](https://people.eecs.berkeley.edu/~bh/pdf/v1ch13.pdf),
> pp. 233-238) for a critique of treating structured programming as a universal
> paradigm. 
>
> Nevertheless, structured programming became highly influential, particularly
> as languages with an ALGOL-like syntax and explicit control structures became
> widespread in education and the software industry. These languages and their
> associated practices helped shape professional programming communities and the
> conventions through which programs were designed, taught, and maintained. 
> 
> In this broader historical landscape, the development of Logo can be
> understood as taking place in a partly different tradition. As a tentative
> heuristic, one might distinguish a more *pragmatic* or *engineering-oriented*
> tradition, often associated with explicit control structures and procedural
> organisation, from a more *mathematical* tradition, in which the expression and
> transformation of symbolic relationships play a more visible role. This is not
> a strict classification: the traditions overlap, and neither *pragmatic*
> necessarily means *undogmatic*, nor *mathematical* necessarily means
> *impractical.*

**1964** Papert joins Minsky's AI Group (Solomon 2020, p. 8; Papert 1980, p. 208).

BBN demonstrates an interactive, multi-user computer system that points towards
the practical use of time-sharing in educational settings, including public
schools ([Feurzeig 1984](https://www.atariarchives.org/deli/logo.php)). 
    
# Logo history in the narrower sense

## 1960s

**1964** At BBN, TELCOMP is developed as an implementation of JOSS. Feurzeig
subsequently extends TELCOMP with string-processing capabilities, producing
STRINGCOMP as a language intended to support mathematics education (Feurzeig
2011, p. 290). 

**1965** Feurzeig establishes the *Educational Technology Department* (ETD) at BBN
to investigate how interactive computing can support learning and teaching. The
group's focus shifts from tutorial applications towards programming languages as
educational environments. With government support, Feurzeig and his
collaborators investigate the use of STRINGCOMP in schools at elementary and
secondary levels. 

Feurzeig regards a programming language specifically designed for educational
purposes as necessary. He identifies the following requirements (Feurzeig 2011,
p. 291): 
> 1. Third-graders with very little preparation should be able to use it for
> simple tasks.
> 2. Its structure should embody mathematically important concepts with minimal
> interference from programming conventions.
> 3. It should permit the expression of mathematically rich non-numerical
> algorithms, as well as numerical one.

**1966** [Daniel
Bobrow](https://www.legacy.com/us/obituaries/nytimes/name/daniel-bobrow-obituary?id=20220750) 
a BBN employee since 1962, had completed his doctorate at MIT in 1964, working in its AI Group. 
With *D. Lucille Darley*, *Daniel L. Murphy*, Solomon, and *Warren Teitelman*, he develops the 
BBN-LISP System, documented in a report published in February 1966. BBN-LISP later advanced to 
*Interlisp* at 
[*Xerox Palo Alto Research Center (Xerox PARC)*](https://www.sri.com/research/future-concepts-division/) 
(Teitelman et al. 1974, [p. i](https://archive.org/details/bitsavers_xeroxinternceManual1974_28534016/page/n3/mode/2up)). 
The system's implementation draws on the LISP 1.5 
definition while incorporating its own design and implementation choices 
([Bobrow et al. 1966](https://softwarepreservation.computerhistory.org/LISP/bbnlisp/BBN-LISP-System_Feb1966.pdf)).

Feurzeig and his BBN group, including Solomon and Bobrow, begin developing LOGO in collaboration 
with Papert, who works with the group as a consultant. Initially conceived by the group as 
*Baby Lisp* or *Lisp without parentheses*, the new language is implemented in BBN-LISP on BBN's 
time-shared SDS 940. Feurzeig proposes the name LOGO, derived from the ancient Greek λόγος (*lógos*), 
associated with *word*, *speech*, and *thought*, reflecting the initial emphasis on manipulating words 
and sentences. The design combines this linguistic orientation with a conception of programming 
as a medium for exploring ideas.

Papert's contribution is particularly significant in shaping the direction of
the project towards a programming language designed specifically for
children. The transition from STRINGCOMP to LOGO is therefore not merely a
technical modification: it also reflects a reconsideration of what programming
might make possible in children's learning.  

(Solomon et al. 2020, pp. 9, 33; Feurzeig 2011, p. 291)

**Historical note: Natural Language Processing, ELIZA and Joseph Weizenbaum**

> In 1966, Joseph Weizenbaum publishes *ELIZA—A Computer Program for the Study of Natural Language Communication between Man and Machine* 
> in Communications of the ACM ([Weizenbaum 1966](https://doi.org/10.1145/365153.365168)). 
> Developed at MIT, *Eliza* processes textual input using keyword recognition and transformation rules. Its best-known script, *Doctor*,
> simulates a psychotherapist by reformulating a user's statements and responding with questions. Although the program does not understand its 
> interlocutors in the human sense, some users attribute a remarkable degree of understanding to it.
>
> Weizenbaum is disturbed by this response. His experience with *Eliza* contributes to his growing criticism of unreflective faith in 
> technological progress and artificial intelligence. In 
> [*Computer Power and Human Reason: From Judgment to Calculation*](https://archive.org/details/computerpowerhum0000weiz_v0i3) (1976), 
> he argues that the question of what computers can be made to do must be distinguished from the question of what they ought to be entrusted 
> with doing. His work thus offers an important critical perspective from within computer science itself, alongside the enthusiasm surrounding 
> the development of artificial intelligence and educational computing.
>
> See Harvey (1997, pp. [147 ff.](https://people.eecs.berkeley.edu/~bh/pdf/v2ch09.pdf)) for a discussion of *Eliza* in Logo, and Norvig (1992, 
> [Chapter 5](https://norvig.github.io/paip-lisp/#/chapter5)) for another implementation in Common Lisp. Both accounts are very informative 
> even for readers with little or no prior knowledge of the respective programming language.

**1967-69** Working implementations of LOGO are developed and tested with
schoolchildren. The initial work, supported by the U.S. Office of Naval
Research, includes experiments with fifth- and sixth-graders. Further research,
supported by the U.S. National Science Foundation, extends the work with
children from primary school through seventh grade, informing the continued
development of the language and its educational environment.  
(Solomon et al. 2020, pp. 33-35; Feurzeig 2011, p. 291)

The project is evaluated by mathematics and science education researchers
involved in the educational reform efforts of the 1960s: 
[Andrew
Gleason](https://www.dam.brown.edu/people/mumford/beyond/papers/2010f--ObitGleason-NC.pdf), 
[Robert
Davis](https://www.sciencedirect.com/science/article/pii/S073231239980056X?via%3Dihub), 
[Max
Beberman](https://www.nytimes.com/1971/01/26/archives/dr-max-bebermanls-dead-at-45-a-creator-of-new-mathematics.html),
and 
[Robert
Karplus](https://digitalcommons.unl.edu/cgi/viewcontent.cgi?article=1021&context=physicsfuller)
(Solomon et al. 2020, p. 10). Although these researchers are associated with the
[*New Math*](https://link.springer.com/article/10.1007/s11858-012-0393-2)
movement, LOGO was not designed within this framework. Papert later articulates
criticisms of aspects of the movement (Papert 1980, p. 53).

The BBN and MIT participants publish their collaborative project's final report,
*Programming-Languages as a Conceptual Framework for Teaching Mathematics* 
([1970](https://doi.org/10.1145/965754.965757)).

**1968** [*Douglas Engelbart*](https://www.britannica.com/biography/Douglas-Engelbart) and his team at the 
[*Stanford Research Institute*](https://www.britannica.com/place/SRI-International) (SRI) demonstrate the results of their research on 
augmenting human intellect. Their presentation showcases computer technologies that anticipate many features of interactive computing that 
became widespread during the 1980s and 1990s. The demonstration, widely known as 
[“the mother of all demos”](https://www.youtube.com/watch?v=B6rKUf9DWRI&t=2s), includes a 
computer mouse, hypertext, shared document editing, and videoconferencing. The contrast between these achievements and the 
BBC's 1967 vision of the "[home computer of tomorrow](https://www.youtube.com/watch?v=aJ6SbvrjxZA)" makes tangible the gap between 
experimental research and contemporary visions of personal computing.

**1969** BBN issues Report No. 1889, *Programming-Languages as a Conceptual Framework for Teaching Mathematics: Final Report on the First Fifteen Months of the LOGO Project* ([Feurzeig et al. 1969](https://files.eric.ed.gov/fulltext/ED038034.pdf)). It provides the first comprehensive account of the project's research into teaching mathematics through Logo.

In the summer, Cynthia Solomon leaves BBN to join Seymour Papert at MIT's AI Laboratory, where they establish the *Logo Group* within Marvin Minsky's research environment. Papert's group and Feurzeig's Educational Technology Department (ETD) at BBN subsequently continue their Logo research independently (Solomon et al. 2020, p. 36; Feurzeig 2011, p. 294).

Minsky and Papert publish 
[*Perceptrons: An Introduction to Computational Geometry*](https://direct.mit.edu/books/monograph/3132/PerceptronsAn-Introduction-to-Computational), 
in which they mathematically examine the capabilities and limitations of [Rosenblatt's perceptron 
model (1957)](#1950s). They also discuss research on biological vision, including Lettvin et al.'s study of the 
frog's visual system (1959), situating it within the wider history of cybernetics and pattern 
recognition.

At MIT, [a tethered drawing robot is invented](https://logothings.github.io/logothings/The70s.html).

**Late 1960s-early 1970s** At Xerox PARC, 
[Alan Kay](https://computerhistory.org/profile/alan-kay-2/),
software engineer and musician,
[Dan Ingalls](https://computerhistory.org/profile/dan-ingalls/), software engineer, 
[Adele Goldberg](https://computerhistory.org/profile/adele-goldberg/), computer
scientist with research focus on computer-aided learning, and further
collaborators begin developing SMALLTALK. Their work draws on several
programming language traditions, including LISP and LOGO 
([Kay 2013](https://web.archive.org/web/20190128191307/http://www.vpri.org/pdf/hc_what_Is_a_dynabook.pdf), p. 2), 
as well as SIMULA. SMALLTALK is conceived not only as a programming language but also as
part of a broader vision of interactive personal computing and educational environments
([Kay
2019](https://web.archive.org/web/20190128191307/http://www.vpri.org/pdf/hc_what_Is_a_dynabook.pdf),
p. 2;
[Kay 1970](https://tinlizzie.org/VPRIPapers/hc_pers_comp_for_children.pdf),
p. 4). Engelbart's work at SRI provides an important antecedent to this research, 
with technologies demonstrated in 1968 subsequently developed further in the interactive 
computing systems of Xerox PARC. In the early 1980s, *Apple* will incorporate design ideas 
associated with Xerox PARC's work on graphical user interfaces and interactive personal 
computing into its own computers, notably the *Lisa* and *Macintosh*.

**Historical note: On the legacy of SIMULA**
> SIMULA emerged from work on simulation and was initially developed in 1962 by
> [Ole-Johan Dahl](https://amturing.acm.org/award_winners/dahl_6917600.cfm) 
> and 
> [Kristen Nygaard](https://amturing.acm.org/award_winners/nygaard_5916220.cfm)
> as an extension of ALGOL 60. The subsequent development of SIMULA 67
> introduced the class concept, which provided a way to organise data and the
> operations associated with it into reusable structures. These ideas became
> important in the development of object-oriented programming and influenced
> later languages, including SMALLTALK.

[[Jump to *Logo history in the narrower sense* (1964)](#logo-history-in-the-narrower-sense)]

## 1970s

**1970** MIT's A.I. Group becomes institutionally independent of Project
MAC and forms the *Artificial Intelligence Laboratory* (AI Lab). The Logo Group
remains within *AI Lab* as the *Logo Lab*, continuing its research and
development under Papert's leadership. 
    
**1971** [Mike Paterson](https://grokipedia.com/page/mike_paterson), a visiting
computer scientist at MIT, contributes to the development of the LOGO-controlled
[*floor turtle*](https://cyberneticzoo.com/cyberneticanimals/1969-the-logo-turtle-seymour-papert-marvin-minsky-et-al-american/), 
a physical robot connected to the computer by a cable. Its designation draws inspiration from the 
[cybernetic
tortoises](https://github.com/Lispl-Wicht/c-logo-s/wiki/Representational-shift-considerations#turtle-space)
developed by Grey Walter. The robot's movements are controlled through Logo
instructions, extending programming into physical space. A *display turtle* 
or *screen turtle*, later also called a *light turtle*, is introduced, enabling 
the movements of an idealised turtle to be represented on a display 
([Papert/Solomon 1971](https://dailypapert.com/wp-content/uploads/2021/12/AIM-248.pdf), p. 12; 
Papert 1980, p. 56).

Papert regards the turtle as a particularly promising educational
object. Children can identify with it, imagine themselves in its place, and
reproduce its movements bodily, thereby exploring spatial relationships and
developing problem-solving strategies (Papert 1980, p. 58). This identification
can also help children distance themselves from failure: rather than
interpreting an unsuccessful result as a personal failure, they can treat it as
a mistake in the turtle's program (Solomon et al. 2020, p. 41). 

Papert outlines his vision of *A Computer Laboratory for Elementary Schools* in 
[*Logo Memo No. 1*](https://dailypapert.com/wp-content/uploads/2021/12/AIM-246.pdf). In 
[*Logo Memo No. 2*](https://dailypapert.com/wp-content/uploads/2021/12/AIM-247.pdf), 
*Teaching Children Thinking*, he makes explicit his educational position, drawing on 
[Dewey](#1900s), 
[Montessori](#1900s), and 
[Piaget](#1930s)
(see as well [*Logo Memo No. 8*](https://dailypapert.com/wp-content/uploads/2021/12/AIM-298.pdf)). Together with Solomon, he also publishes 
[*Logo Memo No. 3*](https://dailypapert.com/wp-content/uploads/2021/12/AIM-248.pdf), *Twenty Things to Do with a Computer*, 
which proposes a wide range of applications, including activities involving the turtle. 
In [*Logo Memo No. 4*](https://dailypapert.com/wp-content/uploads/2021/12/AIM-249.pdf), Papert outlines his conception of 
mathematics education, which informs the ongoing research on Logo. The 
[*Logo Memo Archive*](https://dailypapert.com/mit-logo-memos/) lists 61 memos published up to 
1981, documenting technical, conceptual, and empirical aspects of the Logo Group's research.
    
**1972** BBN engineer *Paul Wexelblat* develops 
[*Irving*](https://cyberneticzoo.com/cyberneticanimals/1969-the-logo-turtle-seymour-papert-marvin-minsky-et-al-american/), 
a wireless floor turtle controlled by Logo instructions transmitted by radio. The robot can move,
draw, sound its horn, and later detect obstacles through contact sensors. Its mobility
extends the possibilities for exploring problem-solving strategies, including
those involving algebraic relationships (Feurzeig 2011, p. 293). 

At MIT, the Logo environment develops in parallel. The computer facilities
provide interactive terminals with television-like display screens, alongside
printers for hard-copy output 
([Goldstein et
al. 1975](https://dailypapert.com/wp-content/uploads/2021/12/AIM-307a.pdf), p. 12).  

The relationship between physical and display turtles offers an opportunity to
explore isomorphism: the correspondence between the movements of a physical
object and their representation through a mathematical model. The physical
turtle can enact movements specified through Logo, while the display turtle
provides a visible representation of the corresponding geometric relationships
(Papert 1980, p. 56). This relationship between bodily experience, programming,
and visual representation becomes an important feature of the Logo educational
environment. 
    
**1973-1975** Different forms of interaction with the floor turtle are
explored. A button-based controller introduced by 
[*Radia Perlman*](https://www.invent.org/inductees/radia-perlman) 
(*TORTIS*, see [*Logo Memo No. 9*](https://dailypapert.com/wp-content/uploads/2021/12/AIM-311.pdf)) 
allows children to direct the turtle without entering commands through the conventional computer
interface. The programming of movement can thus be approached independently of
the usual Logo interaction. The physical turtle is also developed with additional 
sensory capabilities and sound output. 

**Historical note: On the optimistic ideological position in engineering and computer science**
> At Stanford, John McCarthy drafts a manuscript entitled 
> [*Technology and the Enhancement of Man (What Needs to Be Invented)*](https://stacks.stanford.edu/file/mt301nd7838/SC0524_1996-060_b03_f04_Tech_and_the_Enhancement_of_Man.pdf) (1974). 
> In this series of essays, the mathematician and AI pioneer outlines a broad vision of technology-driven societies. 
> He envisages societies with necessarily limited populations (p. 6 of the archived PDF) and argues that technological 
> advances will improve people's lives (p. 4). Economically, he maintains that "it is better to be rich than to be poor" 
> and expects technology to provide more goods and thereby sustain prosperity. He also envisages technology relieving 
> women of domestic work, including childcare (pp. 66–67).

> McCarthy favours capitalism over a socialism whose improvement he locates in an indistinct future. He further argues that 
> "the more well-off members of society" will legitimately be the first to benefit from technologies that improve society 
> (p. 55). At the same time, he regards the United States as underdeveloped in several areas, including education, health, 
> and inclusion (p. 49). He proposes that increasingly refined mathematical proofs, developed through interaction with 
> artificially intelligent computer systems, could enable objective solutions to societal problems (pp. 43–45). In his 
> discussion of education (p. 26), McCarthy questions both the effectiveness of the U.S. educational system in fostering 
> intellectual curiosity and the assumption that the knowledge it seeks to impart is necessarily beneficial to students. 
> He proposes redesigning textbooks so that students can learn directly from experts' written accounts, with computers 
> potentially monitoring their progress and their difficulties serving as feedback for revising the instructional material. 
> By advocating that textbooks bypass teachers as far as possible, McCarthy envisages an educational arrangement in which 
> much of the teacher's instructional role becomes redundant. His proposal thus exemplifies a technologically oriented 
> conception of education in which the transmission of subject knowledge and the monitoring of learning can be separated, 
> to a considerable extent, from the teacher–student relationship. For a contemporary discussion of the broader social 
> implications of machine intelligence research, see Powell ([2023](https://doi.org/10.1017/bjt.2023.8)), on the 1972 
> conference devoted to these issues.

At MIT, the Logo project continues to produce documentation and implementations. 
[*Logo Memo No. 7*](https://dailypapert.com/wp-content/uploads/2021/12/AIM-313.pdf), 
the Logo Manual, is published in 1974, co-authored
by [*Harold
Abelson*](https://ilpstex.mit.edu/content/faculty-profiles/harold-abelson) and
collaborators. Abelson, a mathematician and computer scientist, contributes to
the development and documentation of the MIT Logo system. 

The MIT implementation is written in 
[*MACLisp*](https://softwarepreservation.computerhistory.org/LISP/MIT/MACLISP_Reference_Manual-Dec_17_1975.pdf), 
the Lisp dialect widely used in
the AI Lab. Its implementation strategy is documented in *Logo Memo No. 11*, 
*[LLOGO](https://github.com/PDP-10/its/tree/master/src/llogo): An Implementation of LOGO in LISP* 
([Goldstein et al. 1974](https://dailypapert.com/wp-content/uploads/2021/12/AIM-307.pdf)). 
The report discusses design decisions in the Lisp implementation and compares it
with alternative implementations in assembly language. It also documents
facilities for character-oriented terminals, graphical turtles, and music
generation. 

Further applications of LOGO are explored across school subjects, including
mathematics—particularly geometry—language education, music, and
science. Turtle-based activities, increasingly involving the screen turtle,
become a prominent part of this work. 

Subsystems of the digital Logo environment designed to support introductory
programming, mathematical learning, and musical exploration are investigated in
learning laboratories with primary- and secondary-school-aged children. 

In [*Logo Memo No. 20*](https://dailypapert.com/wp-content/uploads/2021/12/AIM-343.pdf), Solomon describes how 
the teacher can use the Logo environment, including its anthropomorphised turtle, to lead learners towards a 
*computer culture*. She emphasises the teacher's role in fostering an inquiry-oriented learning environment 
in which learners can explore their ideas, encounter errors, and develop ways of investigating and correcting 
them. The computer culture described by Solomon was rooted in the culture of the MIT AI Group 
(Solomon et al. 2020, pp. 10–13). The aspiration to introduce children to such a culture was already present 
in the first LOGO classroom experiments (Solomon et al. 2020, p. 35).

In her subsequent [*Logo Memo No. 28*](https://dailypapert.com/wp-content/uploads/2021/12/AIM-375.pdf), 
Solomon provides another glimpse of the role of a learning assistant as a child debugs her own Logo explorations.

**1976-1977** The *Apple Computer 1 (Apple I)* is introduced in 1976 as an early
*microcomputer* aimed primarily at computer hobbyists. Its design anticipates
the growing availability of relatively affordable computers for individual
use. BASIC provides a means of interacting with the machine through a high-level
programming language, although the Apple I does not have BASIC preinstalled in
ROM. 

Apple introduces the *Apple II* in 1977, opening up further possibilities for
personal and educational computing. 

In the same year, [Terrapin Software](https://weblogo.terrapinlogo.com/) is
founded to distribute floor turtles. The company subsequently licenses and
develops the MIT Logo implementation for the Apple II, helping bring Logo to a
wider market.

**Historical note: The microcomputer and home-computer era**
> During the late 1970s and especially the 1980s, increasingly affordable
> microcomputers bring computing within reach of a much broader public. This
> development is sometimes described as the *home-computer revolution*. 

> The growing availability of personal computers also facilitates the
> distribution of Logo beyond specialised research environments. Apple becomes
> an important platform for Logo, and Atari subsequently markets its own Logo
> implementation. Other systems and software environments follow different
> paths, with BASIC remaining prominent in many home-computer settings. 

> The BBN researchers *John Seely Brown* and *Richard R. Burton* publish their
> work on computer-aided diagnosis of errors in arithmetic problem-solving. Their
> research investigates how a computer can identify patterns in learners'
> mistakes and use them to support learning ([Brown/Burton
> 1978](https://www.sciencedirect.com/science/article/pii/S0364021378800044)).

[[Jump to *Logo history in the narrower sense* (1964)](#logo-history-in-the-narrower-sense)]

## 1980s

**1980** With *[Mindstorms: Children, Computers, and Powerful
Ideas](https://worrydream.com/refs/Papert_1980_-_Mindstorms,_1st_ed.pdf)*,
Papert presents the work of BBN's Educational Technology Department and MIT's
Logo Group to a wider audience. The book develops an educational argument around 
Logo and the computer as a medium for learning, advancing an emancipatory 
conception of *computer literacy* that resonates with 
[Weizenbaum's concerns](#1960s-1), and articulating a conception of 
*computational thinking* grounded in the expansion of human ways of 
knowing (Papert 1980, pp. 155, 182, see also pp. 25-27; for earlier uses of the term 
"computational thinking," 
see [Childs 2015](https://csed.phd/2015/12/29/the-origins-of-computational-thinking-part-1/); 
for later interpretations, see 
[Lodi/Martini 2021](https://doi.org/10.1007/s11191-021-00202-5)). 
Among *Mindstorm's* central themes are the screen turtle, turtle geometry, and the 
idea that children can learn by constructing and exploring computational models. 

Abelson and [*Andrea diSessa*](https://bse.berkeley.edu/andrea-disessa), a
physicist and education researcher, publish *[Turtle Geometry: The Computer as a
Medium for Exploring
Mathematics](https://direct.mit.edu/books/oa-monograph/4663/Turtle-GeometryThe-Computer-as-a-Medium-for)*,
which focuses on the mathematical ideas that can be explored through turtle
geometry. They describe 
[*TURTLE TALK*](Insights-about-the-target-language#insight-3-turtle-talk-is-a-small-subset-of-logo) 
as a set of commands that can be implemented as an extension of Logo or adapted 
to other programming languages. 

*Smalltalk-80* becomes an influential expression of object-oriented
programming and an integrated programming environment. Its approach organises
computation around objects that communicate by sending messages. The development
of Smalltalk draws on several influences, including Simula, whose class and
object concepts also inform other approaches to object-oriented
programming. Kay 
[develops the term
*object-oriented*](https://www.purl.org/stefan_ram/pub/doc_kay_oop_en) in the
course of this work. 

**Historical note: Different interpretations of object-orientation**

> Simula's influence also continues along another path. In 1979, the Danish
> computer scientist [Bjarne Stroustrup](https://stroustrup.com/bio.html),
> working at [AT&T Bell
> Laboratories](https://www.nokia.com/bell-labs/about/history/innovation-stories/rise-c-plus-plus/),
> begins developing *C with Classes*, the language that will become C++
> in 1984. His aim is to combine facilities for organising programs inspired by
> Simula with the efficiency and flexibility of C. The resulting language
> develops along a different path from Smalltalk, reflecting different
> priorities in programming-language design. 

**1980** Papert and several colleagues establish [Logo Computer Systems,
Inc. (LCSI)](https://el.media.mit.edu/logo-foundation/what_is_logo/history.html)
to develop and commercialise Logo. Papert becomes chairman, and his former
student [Brian
Silverman](https://discover.research.utoronto.ca/21307-brian-silverman) becomes 
director of research. LCSI subsequently develops *Apple Logo* and versions for
other computers, helping Logo reach a wider audience. 
 
**Historical note: Another trajectory in the commercialisation of computer
technology** 

> In 1976, Bill Gates publishes [*An Open Letter to
> Hobbyists*](https://web.archive.org/web/20120323162213/http://startup.nmnaturalhistory.org/gallery/notesViewer.php?ii=76_2&p=3),
> arguing that unauthorised copying of commercial software undermines the
> economic basis for its development. Microsoft, founded by Gates and Allen
> in 1975, had begun by selling BASIC for the Altair 8800. 
>
> In 1980, Microsoft enters into an agreement with IBM concerning software for
> its forthcoming personal computer. Microsoft acquires rights to 86-DOS from
> Seattle Computer Products in 1981, adapts the system for the IBM PC, and
> licenses it to IBM as PC DOS. Microsoft also distributes its own version as
> MS-DOS. 
>
> 86-DOS was strongly influenced by Digital Research's 
> [CP/M](https://www.digitalresearch.biz/CPM.HTM), an established
> operating system for earlier microcomputers, but adapted to the 
> [Intel 8086
> processor](https://www.intel.com/content/www/us/en/history/virtual-vault/articles/the-8086-and-the-ibm-pc.html).
> DOS subsequently develops through successive versions, while 
> compatibility with existing software becomes an important concern as
> IBM-compatible PCs spread. 
>
> During the 1980s, IBM-compatible PCs running DOS become increasingly common in
> German workplaces. Microsoft's software ecosystem, including its later Windows
> operating systems and Office applications, becomes an important part of this
> development. This is one strand of a broader transition in which personal
> computing moves beyond hobbyist and specialist settings into offices and
> homes. 
> 
> The development differed across national markets. Apple II had a
> substantial presence in the United States and an established market in France,
> whereas Commodore became particularly prominent in West Germany's
> home-computer market. France also developed a distinctive market shaped by
> domestic manufacturers, including Thomson, and by the success of Amstrad
> computers distributed by Schneider. Thus, the spread of personal computing did
> not follow a uniform international trajectory. 
>
> Microsoft's rise was not simply a story of successful products in a diverse
> and competitive market. As its position strengthened, the company also used
> aggressive tactics to undermine competing products and reinforce dependence on
> its own software. A notorious example was the concealed AARD code in beta
> versions of Windows 3.1, which detected DR-DOS and generated misleading error
> messages that could lead users to believe that their system was
> incompatible. DR-DOS was Digital Research's competing operating system,
> designed to be compatible with MS-DOS and its applications. Internal
> correspondence revealed that creating uncertainty about DR-DOS was an explicit
> concern. The episode became part of the legal controversy surrounding
> Microsoft's competitive practices ([*Caldera, Inc. v. Microsoft Corp.*, 72
> F. Supp. 2d 1295 (D. Utah
> 1999)](https://law.justia.com/cases/federal/district-courts/FSupp2/72/1295/2336233/)). 

**1982** *Robert G. Dromey*, educator and computer scientist, publishes 
[*How to Solve It by Computer*](https://archive.org/details/howtosolveitbyco0000drom/mode/2up), 
a [Pólya](#1940s)-inspired textbook on computer problem-solving and algorithm design. It presents 
*top-down design*, employing [*stepwise refinement*](https://doi.org/10.1145/362575.362577), and 
demonstrates the development, implementation, and verification of algorithms using [Pascal](#1960s), 
drawing on the principles of structured programming.

**1982–1984** Cynthia Solomon leads the newly established [*Atari Cambridge
Research
Lab*](https://www.youtube.com/watch?v=CR2CwKculBU&list=PL10mbgMrTE5pkm2HLO2IJmozTHVct6kOg). This
group brings together many former members of MIT's Logo Lab and developers from
other groups concerned with educational and gaming programming. The lab explores
new forms of computer-supported play and learning, combining Logo-based research
with ideas drawn from other programming languages, particularly Smalltalk. Its
projects include experiments with gesture, music, puppetry, movement, and
object-oriented programming. 

The [*St. Paul Logo
Project*](https://www.microworlds.com/support/logo-philosophy-saint-paul.html),
begun in 1980 in the public schools of St. Paul, Minnesota, continues to
investigate the use of Logo in education. Its observations and intermediate
findings are published in subsequent reports, including [a study published in
1985](https://eric.ed.gov/?id=EJ323685). 

[*Brian Harvey*](https://www2.eecs.berkeley.edu/Faculty/Homepages/harvey.html), a
computer science educator at the University of California, Berkeley, and a
former member of MIT's Logo Group, publishes the [first
volume](https://archive.org/details/computersciencel0000harv) of his series
*Computer Science Logo Style*. Addressed to secondary-school pupils and
beginning computer science students, the book introduces programming through
symbolic computation, placing the emphasis on programming principles rather than
turtle geometry. 

[*Sherry Turkle*](https://sherryturkle.mit.edu/), a sociologist at MIT, publishes the first edition of 
[*The Second Self: Computers and the Human Spirit*](https://direct.mit.edu/books/monograph/2327/The-Second-SelfComputers-and-the-Human-Spirit). Drawing on interviews with children, students, engineers, and computer enthusiasts, 
Turkle examines how people experience computers and how their encounters with them shape their 
thinking, their understanding of themselves, and their relationship with the world.

**1985–1989** Following 
[the closure of the Atari Cambridge Research Lab](https://atarionline.org/video-game-crash-1983) 
in 1984, Cynthia Solomon, Margaret Minsky, and Brian Harvey publish 
[*LogoWorks: Challenging Programs in 
Logo*](https://logothings.github.io/logothings/logoworks/Home.html) in 1985. The
collection brings together projects developed by Logo enthusiasts associated
with the lab. Its activities range from wordplay, stories, and games to turtle
geometry, music, and more advanced programming ideas. 

Abelson and diSessa develop
[*Boxer*](https://www.youtube.com/watch?v=J6htVJiJg94), an experimental
computational environment described in their 1986 paper, [*Boxer: A
Reconstructible Computational
Medium*](https://web.media.mit.edu/~mres/papers/boxer.pdf). In Boxer, semantically 
meaningful boxes can contain program text, data, and graphical
output. Their spatial and hierarchical relationships are part of the
computational structure, allowing users to work with programs and their results
within an integrated environment rather than treating programming as an activity
separate from the interface in which it is carried out. 

Logo implementations also explore new ways of representing and controlling
multiple turtles. Sprite Logo, developed for the Texas Instruments computers in
the late 1970s, had already introduced this possibility. Other implementations
extend Logo in different directions. *ObjectLOGO*, for example, introduces
object-oriented programming facilities and lexical scoping, changing how
variables and their visibility are handled. 

**Historical note: On institutionalising free software**

> *Richard Stallman*, a programmer at MIT's AI Lab, recalls the upheaval of the late 1970s 
> and early 1980s, when the commercialisation of 
> [*Lisp machines*](https://pqnelson.github.io/org-notes/comp-sci/lisp/machine.html) transformed 
> the laboratory's established culture of software sharing. 
> The emergence of two competing companies, 
> [*Symbolics*](https://smbx.org/) and 
> [*Lisp Machines, Inc. (LMI)*](https://fare.tunes.org/tmp/emergent/kmachine.htm), 
> and their recruitment of laboratory personnel eventually undermined the collaborative 
> development of the laboratory's Lisp system 
> ([Stallman 1983](https://www.gnu.org/gnu/road-to-gnu.html)).
>
> Stallman concluded that preserving software freedom required more than individual goodwill: 
> it called for collective action and a legal framework that would protect users' rights to run, 
> study, modify, and share software. He announced the 
> [GNU Project](https://www.gnu.org/) in 1983 to develop a free, Unix-compatible operating system, 
> and founded the [Free Software Foundation (FSF)](https://www.fsf.org/) in 1985 to support this 
> effort and promote software freedom. The 
> [*GNU General Public License* (GPL)](https://www.gnu.org/licenses/gpl-3.0.en.html), first published 
> in 1989, subsequently provided a legal mechanism for protecting these freedoms through 
> [*copyleft*](https://www.gnu.org/licenses/copyleft.html.en) licensing,  alongside older permissive 
> licensing traditions, exemplified by the [*MIT License*](https://mit-license.org/).
>
> The GNU Project's history intersects with, but is distinct from, another struggle over the freedom to 
> develop and distribute operating-system software: the legal dispute between 
> *Unix System Laboratories* (USL) and *Berkeley Software Design, Inc.* (BSDI), which began in 1992 and 
> concerned alleged use of AT&T-copyrighted code in BSD-related software. The litigation hindered the 
> distribution and development of [BSD systems](https://www.freebsd.org/) at a crucial time. Meanwhile, 
> *Linus Torvalds* began developing the [*Linux kernel*](https://www.kernel.org/) in 1991 as a computer 
> science student. Combined with GNU software, Linux subsequently became the kernel of a widely used 
> free, Unix-like operating system, commonly known as 
> [GNU/Linux](https://www.gnu.org/gnu/linux-and-gnu.html).
> 
> In 1998, the term *open source* was adopted as a label for an approach to software development 
> that substantially overlaps with the free-software movement but places greater emphasis on the 
> practical benefits of source text availability and collaborative development. The 
> [*Open Source Initiative* (OSI)](https://opensource.org/about/history-of-the-open-source-initiative), 
> founded that year, helped establish and promote the term, which encompasses software distributed 
> under a [variety of licences](https://opensource.org/licenses) 
> meeting the [*Open Source Definition*](https://opensource.org/osd).

In 1985, the [MIT Media Lab](https://www.media.mit.edu/) is established,
incorporating Papert's research into the *Epistemology and Learning* group. The
group develops the educational and theoretical programme of 
[constructionism](Educational-Perspectives#paperts-constructionism),
investigating how children learn by designing, building, and reflecting on
computational objects and environments ([Papert 
1986](https://dailypapert.com/wp-content/uploads/2021/02/Constructionism-NSF-Proposal.pdf)). 

In 1986, 
[LogoWriter](https://archive.org/details/logowriter_reference_guide/mode/2up) 
is released and demonstrated by Papert in a 
[video series](https://www.youtube.com/watch?v=oqjCl95Wavs). This Logo version
extends the dynamic capabilities of the Logo environment text processing,
programming and drawing through turtle control.

The LEGO Group's collaboration with the Media Lab grows out of an encounter in
1984 between LEGO owner *Kjeld Kirk Kristiansen* and Papert, whose ideas about
learning through experimentation and play resonate with LEGO's own approach to
construction. Beginning in 1985, the collaboration explores how children can
program physical constructions using Logo. 

Among the participants are [Stephen (Steve)
Ocko](https://dailypapert.com/lego-logo-and-design/), an educator, filmmaker,
and toy developer, and [Mitchel (Mitch)
Resnick](https://www.media.mit.edu/people/mres/overview/), a computer scientist
and doctoral student supervised by Papert, together with other Media Lab
colleagues. The resulting LEGO/Logo environment connects Logo programs to
constructions made from LEGO elements, including motors and sensors. Children
can thus design machines and program their behaviour, extending computational
exploration beyond the screen. 

Resnick also develops *MultiLogo*, an agent-based extension of Logo in which
multiple turtles can operate independently. The implementation is tested with
pupils who already have experience with Logo, providing a setting for exploring
programming in terms of interacting agents rather than a single sequence of
instructions. 

At BBN, Wally Feurzeig and colleagues develop *Function Machines*, a program
that enables the graphical and interactive composition of mathematical functions
(Feurzeig, 2011, pp. 298–303). Feurzeig and BBN programmer *Karl Troeller* also
develop the *Algebra Workbench*, designed to support problem-solving strategies
and their symbolic representation. By separating the choice of mathematical
operations from the execution of symbolic manipulations, the system allows
learners to concentrate on deciding how to proceed while receiving computational
assistance with the associated algebraic transformations (Feurzeig, 2011,
p. 294). 

At Xerox PARC, computer scientists *David Ungar* and *Randall B. Smith* develop
*Self*, a programming language that explores another interpretation of
object-orientation. Drawing on Smalltalk but adopting a prototype-based object
model, Self dispenses with the conventional distinction between classes and
instances. Smith's earlier [*Alternate Reality Kit*
(ARK)](https://www.youtube.com/watch?v=I9LZ6TnSP40) explores related
possibilities for constructing and interacting with graphical, programmable
worlds. 

Work on the [*Programmable Brick*](https://www.youtube.com/watch?v=vLbEh1Sik2M)
begins at the Media Lab in 1986. The initial design team includes *Brian
Silverman*, *Fred G. Martin*, *Allan Toft*, who 
joins the project from LEGO, Ocko, Resnick, and Papert. A first breadboard prototype is
built in 1987. Unlike earlier LEGO/Logo systems, which connect physical
constructions to a separate computer, the Programmable Brick aims to incorporate
the computer itself into the construction. 

The St. Paul Logo Project continues to document and publish its observations of
Logo-based learning in schools. 

*Paul E. Goldenberg* and Feurzeig publish 
[*Exploring Language with Logo*](https://archive.org/details/exploringlanguag00gold/mode/2up) 
in 1987, exploring how Logo can be used to investigate and work with linguistic structures of 
natural languages.

In Costa Rica, the *Programa Nacional de Informática Educativa* develops an
extensive programme of educational computing in public schools. Beginning in the
late 1980s, Logo becomes an important tool within the initiative. Teacher
education, the preparation of local tutors, and continuing support for
participating schools form essential parts of the programme. 

In 1988, LEGO introduces *LEGO TC Logo*, an educational product developed
through the collaboration with the Media Lab. 

In 1989, LEGO endows a chair at the Media Lab, and Papert becomes the first 
*LEGO Professor of Learning Research*.  

[[Jump to *Logo history in the narrower sense* (1964)](#logo-history-in-the-narrower-sense)]

## 1990s

**1990** The *Self* programming environment, developed at Xerox PARC, explores
prototype-based object-oriented programming and direct manipulation. Its Morphic
construction environment, developed by *Randall B. Smith*, *John Maloney*, and
colleagues, allows graphical objects and programming elements to be arranged and
manipulated flexibly. Source text and interface components can be treated as
objects within the environment 
([Smith/Maloney/Ungar 1995a](https://doi.org/10.1145/217839.217843);
[Maloney/Smith 1995b](https://doi.org/10.1145/215585.215636)). Self's
prototype-based approach would later be among the influences on
JavaScript. Morphic also develops ideas of directness, liveness, and live
editing that are relevant to the history of graphical programming environments. 

*Philip G. Lewis* publishes 
[*Approaching Precalculus Mathematics Discretely*](https://archive.org/details/approachingpreca0000lewi/mode/2up),
using Logo to explore a broad range of secondary-school mathematics topics through 
discrete approaches. The book is complemented by 
[*Investigations in Algebra*](https://mitpress.mit.edu/9780262031448/investigations-in-algebra/) 
by *Albert A. Cuoco*, which explores "combinatorics, number theory, the study of discrete functions, 
and other topics that are not on the traditional path to calculus."

**1992** Harvey releases 
[*Berkeley Logo*](https://github.com/jrincayc/ucblogo-code), a GNU
implementation developed in conjunction with his textbook series, *Computer
Science Logo Style*. In its reference manual, Harvey describes its design as
combining “Terrapin-style tokenization” with “LCSI-style syntax,” calling this
“the best of both worlds” 
([Harvey 2020](https://github.com/jrincayc/ucblogo-code), p. 2). Berkeley Logo
thus draws selectively on two established Logo traditions while retaining its own
design. It provides a freely available implementation for study, teaching, and
further development, but deliberately omits features such as robotics, music,
animation, parallelism, and multimedia, which Harvey directs users to commercial
implementations for. Berkeley Logo therefore occupies an intermediate position
between Terrapin and LCSI in some respects, while all three share a substantial
common foundation as Logo implementations. 

*Peter Norvig*, a computer scientist, publishes 
[*Paradigms of Artificial Intelligence Programming: Case Studies in Common Lisp*](https://norvig.github.io/paip-lisp/#/) 
(PAIP), a comprehensive introduction to symbolic artificial intelligence programming through case studies in Common Lisp. 
As Norvig puts it in the preface, the book presents "a course in 'the great programs' that define the AI culture" 
([Norvig 1992](https://norvig.github.io/paip-lisp/#/preface))—established between 1960 and 1990.

**1993** LCSI releases *MicroWorlds Project Builder*, the first product in its 
*MicroWorlds* family. It extends the Logo environment with drawing tools, graphics, 
sound, and animation, supporting the creation of multimedia projects, games, and 
simulations. The environment builds on the educational ambitions of 
LogoWriter while taking advantage of more capable personal computers. 
([LCSI's history of Logo](https://el.media.mit.edu/logo-foundation/what_is_logo/history.html).) 

Based on Berkeley Logo, *George Mills* develops *MSWLogo* for Microsoft
Windows. It makes a textual Logo environment with turtle graphics available on a
widely used desktop operating system. 

Harvey and *Matthew Wright*, a researcher in computer music, publish
[*Simply Scheme*](https://ccrma.stanford.edu/~matt/). The book introduces the
Lisp dialect [*Scheme*](https://www.scheme.org/) using a structure and
vocabulary adapted from the first two volumes of Harvey's *Computer Science Logo
Style*. It prepares readers for the more advanced treatment of programming in
*Structure and Interpretation of Computer Programs* (SICP), by Abelson,
*Gerald Jay Sussman*, and *Julie Sussman* (second edition, 1996; [online
edition](https://web.mit.edu/6.001/6.037/sicp.pdf)). Sussman had been associated
with Project MAC and developed Scheme with *Guy L. Steele Jr.* at MIT. Steele
later played a leading role in the development of [*Common
Lisp*](https://lisp-lang.org/) ([Steele et
al. 1990](https://archive.org/details/commonlisplangua0000stee/mode/2up)), 
drawing on various Lisp implementations such as MacLisp, 
[Lisp Machine Lisp](https://hanshuebner.github.io/lmman/frontpage.html), 
Interlisp, and also Scheme 
([LispWorks Ltd. (ed.) 1996](https://www.lispworks.com/documentation/HyperSpec/Body/01_ab.htm)). 

*Paul Graham*, computer scientist, publishes [*On Lisp*](https://paulgraham.com/onlisp.html), an 
influential study of advanced programming techniques in Common Lisp. In 
[*Programming Bottom-Up*](https://paulgraham.com/progbot.html), he describes an approach in 
which the programming language is progressively extended to accommodate the problem, 
complementing the conventional top-down design approach.

**1994** Resnick advances his work on MultiLogo into *StarLogo*, a
massively parallel version of Logo designed to explore decentralised systems. It
enables large numbers of turtles to act independently and interact with one
another and with the environment, making it possible to investigate collective
behaviour and emergent phenomena ([MIT Logo Foundation
history](https://el.media.mit.edu/logo-foundation/what_is_logo/history.html)). 

In collaboration with mathematics education researchers *Douglas H. Clements*
and *Julie Sarama*, LCSI develops *Turtle Math*, a version of Logo whose
interface and activities are designed to support elementary mathematics
learning. Their account of the redesign is published in 1996 ([Clements/Sarama
1996](https://www.researchgate.net/publication/262675927_Clements_D_H_Sarama_J_1996_Turtle_Math_Redesigning_Logo_for_elementary_mathematics_Learning_and_Leading_with_Technology_237_10-15)). 

**1995** The project
[*LogoBlocks*](https://www.media.mit.edu/projects/logo-blocks/overview/) is
started at the MIT Media Lab in connection with the programmable-brick
project. LogoBlocks exemplifies a different way of writing programs: 
users assemble graphical blocks into executable sequences instead of typing
lines of textual code. Work associated with *Bakhtiar Mikhak*, *Robby Berg*,
Martin, and Resnick contributes to this development. The distinction between
textual and graphical programming becomes a central question for subsequent
educational environments.

*Stuart J. Russell*, a computer scientist, and Norvig publish the first edition of 
[Artificial Intelligence: A Modern Approach](https://aima.cs.berkeley.edu/global-index.html) 
(AIMA), a comprehensive textbook introducing the field of artificial intelligence. Its 
[programming examples]([examples](https://github.com/aimacode/aima-lisp)) are implemented 
in Common Lisp, reflecting the language's prominent role in AI at the time. Subsequent 
editions shift their principal code examples to Java and Python. AIMA becomes one of the 
field's widely adopted university textbooks.

**1996** [*Squeak*](https://squeak.org/), a new Smalltalk implementation, is
released by a team including Ingalls, Kay, *Ted Kaehler*, *Scott Wallace*, and
Maloney. Its development begins at Apple and continues at Walt Disney
Imagineering. Squeak incorporates the Morphic environment, supporting direct
manipulation and the creation of interactive objects.

Within this developing ecosystem, [*Etoys*](https://wiki.squeak.org/squeak/5580)
provides a media-rich environment in which learners can draw and animate
objects, assign them behaviour, and construct programs through graphical
interactions. Its development draws on ideas from Logo and other educational
environments. The connections between Squeak, Etoys, and the MIT Media Lab form
an important part of the network from which later visual programming
environments, including Scratch, develop.

**1997** The second edition of *Computer Science Logo Style* by *Brian Harvey*
appears ([contents of Volume
1](https://people.eecs.berkeley.edu/~bh/v1-toc2.html)). The series continues to
treat Logo as a language for exploring computer science concepts, including
symbolic computation, recursion, higher-order procedures, and programming
techniques.  

*Jim Muller*, a Logo enthusiast since 1979, publishes [*The Great Logo
Adventure*](https://archive.org/details/greatlogoadventu0000mull). The textbook
presents graphically oriented teaching activities for primary-school children
using MSWLogo and its graphical interface. In its emphasis on visual activities
and classroom use, it complements Harvey's more computer-science-oriented
treatment of Logo. 

**1998** *Seymour Papert* becomes emeritus at MIT. *Mitchel Resnick* succeeds
him as the *LEGO Papert Professor of Learning Research* at the Media
Lab. Drawing inspiration from 
[Fröbel](#1800s) and the idea of kindergarten as a model for lifelong learning, 
Resnick will develop the 
[*Lifelong Kindergarten*](https://doi.org/10.7551/mitpress/11017.001.0001), a 
[naturalistically oriented approach](Educational-Perspectives#naturalistic-and-rationalistic-orientations-in-education) 
to creative learning. 

**1999** LEGO launches the *LEGO Mindstorms Robotics Invention System*,
featuring the programmable *RCX* (*Robotic Command eXplorer*). The product
brings programmable robotics, developed through the long-running collaboration
between LEGO and the MIT Media Lab, to a much wider audience. The name
*Mindstorms* recalls Papert's influential 1980 book. 

*Uri Wilensky* releases [*NetLogo*](https://www.netlogo.org/), an agent-based
modelling environment drawing on StarLogo. It enables users to simulate complex
systems through the interactions of many individual agents. Its applications
extend beyond elementary programming education to the modelling of phenomena in
the natural and social sciences. 

[[Jump to *Logo history in the narrower sense* (1964)](#logo-history-in-the-narrower-sense)]

## 2000s

**2001** *Larry Cuban*, historian of education, publishes 
[*Oversold and Underused: Computers in the Classroom*](https://www.hup.harvard.edu/books/9780674008603). 
Drawing on research into classroom practice, he examines the gap between the promises made for educational 
technology and its actual use in schools. Challenging the expectation that computers will transform schooling 
through technological progress alone, Cuban highlights the persistence of established teaching practices and 
the institutional conditions that shape how teachers use computers.

A further version of StarLogo brings the environment to personal
computers, continuing the effort to make agent-based modelling accessible beyond
specialised research hardware. Subsequent development includes 
[*StarLogo TNG*](https://education.mit.edu/project/starlogo-tng/),
which introduces three-dimensional graphics and a block-based programming
interface for creating games and simulations. The last approach will be 
[*StarLogo Nova*](https://www.slnova.org/).

**2003** Building on earlier work in graphical programming, including LogoBlocks
and Etoys, the MIT Media Lab's Lifelong Kindergarten group develops the first
prototype of [*Scratch*](https://scratch.mit.edu/), implemented in Squeak under
Resnick's supervision. The development involves Maloney, *Jens Mönig*, and
others. Scratch combines a graphical programming interface with the 
creation and sharing of interactive stories, games, animations, and other
media. Its development brings together ideas and practices from several strands
of Logo's history and from related educational computing environments. 

**2004** *David Costanzo* continues MSWLogo as the open-source project
[*FMSLogo*](https://fmslogo.sourceforge.io/), extending the life of a textual
Logo implementation for Windows. 

The [*Bee-Bot*](https://www.tts-international.com/programmable-robots/bee-bot/) is 
introduced by TTS as a programmable floor robot for young learners. Its onboard 
buttons allow learners to enter and store sequences of directional commands for 
the robot to execute. Bee-Bot thus implements the concept of *Turtle Talk* in a 
compact electronic device, integrating command input, sequence storage, and 
movement in a single unit. Its button-based interface recalls Perlman's 
[button boxes](Highlights-of-Logo-History/#1970s)

**2006** *Jeannette M. Wing*, a computer scientist at Carnegie Mellon University
in Pittsburgh, publishes [“Computational
Thinking”](https://doi.org/10.1145/1118178.1118215) in *Communications of the
ACM*. Her article gives influential expression to the idea that concepts and
approaches from computer science can inform problem-solving and system design
across disciplines. Although Papert had already used the term *computational
thinking* in *Mindstorms* ([1980](#1980s)), Wing's formulation gives it a renewed and
distinctive prominence in computer science education and public debate. (Wing completed 
her bachelor's and master's degrees in electrical engineering and
computer science at MIT in 1979 and earned her PhD there in 1983.)

[[Jump to *Logo history in the narrower sense* (1964)](#logo-history-in-the-narrower-sense)]

## 2010s

**2011** Mönig and Harvey develop *BYOB* (*Build Your Own Blocks*), an extension
of Scratch that brings features associated with more advanced programming
languages into a graphical environment. These include user-defined blocks,
recursion, and first-class procedures and data structures. BYOB's development
eventually leads to [*Snap!*](https://snap.berkeley.edu/), which retains
Scratch's accessible visual interface while supporting more advanced computer
science concepts. *Snap!* is subsequently reimplemented in JavaScript and develops
into an independent project.

Turkle publishes 
[*Alone Together: Why We Expect More From Technology And Less From Each Other*](https://sts-program.mit.edu/book/alone-together-expect-technology-less-eachother/). Drawing on 15 years of research and hundreds of 
interviews with children and adults, she examines how mobile communication, 
online social networking, and sociable robots shape human relationships, exploring 
the tensions between technological connectivity and the need for intimacy, 
solitude, and genuine human connection.

**2015** The *MIT Scratch Team* starts 
[*Project Microworlds*](https://www.media.mit.edu/projects/microworlds/overview/) 
to explore [Papert's microworld
concept](https://github.com/Lispl-Wicht/c-logo-s/wiki/Educational-Perspectives#logo-microworlds-as-shared-objects-of-inquiry)
in Scratch. 

TTS releases the [*Blue-Bot*](https://www.tts-international.com/tts-blue-bot-bluetooth-programmable-floor-robot/1015269.html), 
adding Bluetooth connectivity and further commands to the Bee-Bot, and providing an additional 
[visual-syntactic programming](Representational-shift-considerations#visual-syntactic-register-august-2026) 
interface through a dedicated app. TTS presents the app as a bridge between screen-free programming and 
"block-based coding" ([TTS 2015](https://www.tts-group.co.uk/blog/2015/02/18/blue-bot-story-tts-robot.html)).

*Andrea Mair-Stalder* and *Michael Aschauer* release [*TurtleStitch*](https://www.turtlestitch.org/), an environment 
based on *Snap!* that combines [Turtle Geometry](#1980s) with embroidery design.

**2017** [*KUBO*](https://www.robot-advance.com/EN/actualite-the-kubo-robot-from-3-years-old-code-and-programming-163.htm) 
is presented at [CES](https://www.ces.tech/), introducing another approach to screen-free programming. Its tangible 
programming language, *TagTile*, consists of interlocking tiles bearing symbols that represent Turtle-Talk commands. 
The robot reads the physically arranged command sequence using RFID technology and then executes it. The arrangement thus 
provides a tangible representation of the program, connecting the manipulation of physical objects with the execution 
of instructions by a mobile robot. Thereby the route itself becomes the program.

[Matatalab](https://matatalab.com/en/about-us) is established, developing another floor-turtle environment in which 
learners construct programs by arranging physical command blocks on a programming board. A separate command tower reads 
the arrangement and transmits the instructions to a mobile robot. Matatalab thus implements Turtle Talk through a tangible 
programming interface: the commands are not entered on the robot itself, or on its route, but represented as manipulable 
objects that learners can arrange, inspect, and rearrange before execution on the tangible programming interface.

## 2020s

**2021** Maloney and Mönig are associated with the development of
[*MicroBlocks*](https://microblocks.fun/), a Scratch-like visual programming
environment for physical computing. It extends the tradition of accessible
graphical programming to microcontrollers and tangible devices, allowing
programs to interact directly with sensors, motors, and other hardware. 

[[Jump to *Logo history in the narrower sense* (1964)](#logo-history-in-the-narrower-sense)]