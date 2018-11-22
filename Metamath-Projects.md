Here are some things I would like to see added to the [Metamath](http://metamath.org/) ecosystem.

- A common standard to work with structured expressions / parse trees, in addition to the standard linear "string of tokens" view.

- Support for a 'calculational' proof format which can easily be converted to a real Metamath proof.  (Hopefully we can attach metadata -- special comments -- to the real proof so that the calculation can be reconstructed.)

- A common mechanism for handling abbreviations.  Probably part of a mechanism that allows one to say, "Metamath file ST.mm shows that statements T can be proved from statements S, assuming abbreviations A."

- A site / Web service that can store all complete and partial valid Metamath proofs that anyone ever created.  And importantly, efficiently query.  With the possibility to give names to statement sets and theorems, and their own syntax, so that people can build their own "tower of mathematics". (Preferably distributed, so that multiple people can collaborate without requiring central infrastructure.)

- A website that allows browsing the above site / distributed database, in a way that clearly shows not only the structure of each proof, but also the way theories (i.e., sets of statements) are connected.  Using the user-specified names and syntax.

- A website that allows anyone to create Metamath proofs, either in calculation or standard format, or both.  (Uses the above Web service / database as a backend.)

- A editor mode (like Idris-mode for Vim/Emacs/Atom, or like Language Server based ones) for creating and editing Metamath proofs, either in calculation or standard format, or both.  (Uses the above Web service / database as a backend.)

----

One idea for implementing the 'calculational proof' part, and for manipulating and verifying .mm files, is to use DrRacket as an IDE.  That could use the following features:

- Create a new language for .mm files, and a new language for .mmcalc files.

- Plain Racket code can be used to automate proof building.

- 'Holes' in .mmcalc files, and perhaps in .mm files, can be used to find/design/write proofs interactively.  (See https://github.com/david-christiansen/todo-list and https://docs.racket-lang.org/todo-list/index.html.)