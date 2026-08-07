# Visual syntactic register

The following proposals are inspired from [Scratch](https://scratch.mit.edu/)—as well as from 
former [Matatalb's](https://www.matatastudio.com/) tangible material, regarding the item connectors 
for operations. 

These inspirations are transformed into the line-based Logo design. The colours are not yet decided. 
They merely demonstrate their purpose of highlighting semantic familiarities.

![```increment``` procedure definition](https://github.com/Lispl-Wicht/c-logo-s/blob/development/conceptual-work/Logo-visualisation-1.png)

It may become worthwhile to consider icons as symbols for the procedures where possible. But the written names (adapted to the user's chosen language) are not meant to be completely suppressed. The display of names or icons should remain a deliberate choice. Here, the names of the *frames* ```TO```, ```MAKE```, ```SUM```, and ```THING``` are labeled in textform. These names shall be typeset in small caps. The chosen name for the procedure defined within the ```TO``` frame (here: ```INCREMENT```) is likewise typeset in small caps, as well as the variable name ```VARIABLE```. As another representation of the same underlying definition, it is intended that the textual input can be displayed in 
visual-syntactic form, and vice versa. 

The differences between a command and an operation become immediately apparent: the command encloses the operations, which are in turn linked together in a linear plug-in system of connectors. A command has no external connector. If commands take other commands as input—such as
```TO``` takes ```MAKE```—the input quasi "slides into" the outer command. A command pushed into another is also recognisable by protruding 
from the other.

The custom inputs defined in the ```TO``` frame can be interactively chosen, for example through a right click action. As with the 
bindings in a custom procedure in Scratch, these inputs of a definition with ```TO``` can be dragged and dropped into an item that 
takes a variable name.

The idea to adopt the shorthand ```:variable``` with a corresponding shorthand item might survive the planning stage. It is equivalent
with ```thing "variable```. It could be possible that during visual syntactic programming the user drags and drops the ```THING``` frame with the ```QUOTE``` frame (here: green) in which she enters a word, or drops a variable. And then this combination will conflate to the shorthand item (here: purple).

The following three drawings show a continuing story of that procedure definition.

![variable definition](https://github.com/Lispl-Wicht/c-logo-s/blob/development/conceptual-work/Logo-visualisation-2.png)

![```increment``` call with variable name](https://github.com/Lispl-Wicht/c-logo-s/blob/development/conceptual-work/Logo-visualisation-3.png)

![```show``` the current variable value](https://github.com/Lispl-Wicht/c-logo-s/blob/development/conceptual-work/Logo-visualisation-4.png)

The next drawing demonstrates the line-orientation of this register in the input list of the ```repeat frame```. This way of visualisation
requires the items to dynamically grow acoording to their input. A complex procedure definition with ```TO``` will stack complete Logo instructions in the same way.

![```repeat``` ```increment```](https://github.com/Lispl-Wicht/c-logo-s/blob/development/conceptual-work/Logo-visualisation-5.png)

A command frame will adapt to its input. If its input is an operation it will provide connectors, otherwise it stays straight. Unquoted names which are no procedure names are variable names. For using them, explicit variable items are also provided (here: blue):

![```to``` ```doeble```](https://github.com/Lispl-Wicht/c-logo-s/blob/development/conceptual-work/Logo-visualisation-6.png)

Logo is generous with combinations. The former defintion of ```DOUBLE``` woth the ```OPERATION``` frame is correct. But the following alternative can also be defined without a message. 

![```to``` ```doeble2```](https://github.com/Lispl-Wicht/c-logo-s/blob/development/conceptual-work/Logo-visualisation-7.png)

However, once called for instance with ```5```, Logo will gently point out:
```
You don't say what to do with 10  in double
```

The visual-syntactic form of ```TO``` indicates this problem by *not* adapting visually to the input.

The last drawing shows the same visually adapting behaviour within a list frame:

![```to``` ```doeble2```](https://github.com/Lispl-Wicht/c-logo-s/blob/development/conceptual-work/Logo-visualisation-8.png)

In the left part of the frames there remains enough room for meta-informations such as the default number of inputs. 