# Visual syntactic register

The following proposals are inspired from [Scratch](https://scratch.mit.edu/)—as well as from 
former [Matatalb's](https://www.matatastudio.com/) tangible material, regarding the item connectors 
for operations. 

These inspirations are transformed into the line-based Logo design. The colours are not yet decided. 
They merely demonstrate their purpose of highlighting semantic familiarities.

![```increment``` procedure definition](https://github.com/Lispl-Wicht/c-logo-s/blob/development/conceptual-work/Logo-visualisation-1.png)

It may become worthwhile to consider icons as symbols for the procedures where possible. But the written names (adapted to the user's chosen language) are not meant to be completely suppressed. The display of names or icons should remain a deliberate choice. Here, the names of the *frames* ```TO```, ```MAKE```, ```SUM```, and ```THING``` are labeled in textform. These names shall be typeset in small caps. The chosen name for the procedure defined within the ```TO``` frame (here: ```INCREMENT```) is likewise typeset in small caps, as well as the variable name ```VARIABLE```. As another representation of the same underlying definition, it is intended that the textual input can be displayed in 
visual-syntactic form, and vice versa. 

The differences between a command and an operation become immediately apparent: the command encloses the operations, which are in turn linked together in a linear plug-in system of connectors. A command has external no connector. If commands take other commands as input—such as
```TO``` takes ```MAKE```—the input quasi "slides into" the outer command.

The custom inputs defined in the ```TO``` frame can be interactively chosen, for example through a right click action. As with the 
bindings in a custom procedure in Scratch, these inputs of a definition with ```TO``` can be dragged and dropped into an item that 
takes a variable name.

The idea to adopt the shorthand ```:variable``` with a corresponding shorthand item might survive the planning stage. It is equivalent
with ```thing "variable```. It could be possible that during visual syntactic programming the user drags and drops the ```THING``` frame with the ```QUOTE``` frame (here: green) in which she enters a word, or drops a variable. And then this combination will conflate to the shorthand item (here: purple).