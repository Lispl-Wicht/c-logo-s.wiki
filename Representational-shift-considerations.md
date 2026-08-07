# Visual syntactic register

The following proposals are inspired by [Scratch](https://scratch.mit.edu/) as well as by
[Matatalab's](https://www.matatastudio.com/) tangible materials, particularly their
use of item connectors.

These inspirations are transformed into the line-based Logo design proposed here. The colours
are not yet decided; they merely demonstrate their intended purpose of highlighting semantic
relationships.

![```increment``` procedure definition](https://github.com/Lispl-Wicht/c-logo-s/blob/development/conceptual-work/Logo-visualisation-1.png)

It may be worthwhile to consider icons as symbols for procedures where possible. However, the
written names (adapted to the user's chosen language) are not intended to be suppressed
completely. The display of names or icons should remain a deliberate choice. Here, the names of
the frames ```TO```, ```MAKE```, ```SUM```, and ```THING``` are displayed in textual form. These 
names shall be typeset in small caps. The chosen name for the procedure defined within the ```TO``` 
frame (here: ```INCREMENT```) is likewise typeset in small caps, as is the variable name ```VARIABLE```. 
As another representation of the same underlying definition, textual input can be displayed in visual
syntactic form, and vice versa.

The differences between a command and an operation become immediately apparent: a command
encloses operations, which are in turn linked together in a linear plug-in system of connectors.
A command has no external connector. If commands take other commands as input—such as ```TO```
taking ```MAKE```—the input quasi "slides into" the outer command. A command pushed into another
is also recognisable by protruding from it.

The custom inputs defined in the ```TO``` frame can be selected interactively, for example through
a right-click action. As with bindings in a custom procedure in Scratch, these inputs of a
definition with TO can be dragged and dropped onto an item that takes a variable name.

The idea of adopting the shorthand ```:variable``` through a corresponding shorthand item,
may survive the planning stage. It is equivalent to ```THING "variable```. During visual-syntactic
programming, it could be possible to drag and drop the ```THING``` frame together with the 
```QUOTE``` frame (shown here in green), into which a word can be entered or a variable dropped. 
This combination would then conflate into the shorthand item (shown here in purple).

The following three drawings show a continuing story of that procedure definition.

![variable definition](https://github.com/Lispl-Wicht/c-logo-s/blob/development/conceptual-work/Logo-visualisation-2.png)

![```increment``` call with variable name](https://github.com/Lispl-Wicht/c-logo-s/blob/development/conceptual-work/Logo-visualisation-3.png)

![```show``` the current variable value](https://github.com/Lispl-Wicht/c-logo-s/blob/development/conceptual-work/Logo-visualisation-4.png)

The next drawing demonstrates the line-oriented nature of this register in the input list of
the ```REPEAT``` frame. This form of visualisation requires items to grow dynamically according to
their input. A complex procedure definition with ```TO``` will likewise stack complete Logo
instructions.

![```repeat``` ```increment```](https://github.com/Lispl-Wicht/c-logo-s/blob/development/conceptual-work/Logo-visualisation-5.png)

A frame like ```TO``` always expects complete Logo instructions as inputs thus it remains straight. 

Unquoted names that are not procedure names are interpreted as variable names. Explicit variable items are provided 
for using them in the visual-syntactic register (shown here in blue). 

![```to``` ```double```](https://github.com/Lispl-Wicht/c-logo-s/blob/development/conceptual-work/Logo-visualisation-6.png)

Logo is generous with combinations. The former definition of ```DOUBLE``` using the ```OUTPUT```
frame is correct. However, the following alternative can also be defined without producing an
immediate error message.

![```to``` ```doeble2```](https://github.com/Lispl-Wicht/c-logo-s/blob/development/conceptual-work/Logo-visualisation-7.png)

Once called, for instance with 5, however, Logo will gently point out:
```
You don't say what to do with 10  in double
```
The visual-syntactic form of TO indicates this problem by *not* adapting visually to the input.

By contrast, the last drawing shows how a list frame adapts to data instead of instructions.

![```to``` ```doeble2```](https://github.com/Lispl-Wicht/c-logo-s/blob/development/conceptual-work/Logo-visualisation-8.png)

The left side of the frames retains sufficient space for meta-information, such as the default
number of inputs. 