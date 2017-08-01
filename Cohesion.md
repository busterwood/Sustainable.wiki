Namespaces group related things (classes, structs, enums).  Assemblies group related things.

What is the best grouping should be (cohesive)[https://en.wikipedia.org/wiki/Cohesion_(computer_science)], which to remind your means:

1. *Functional cohesion* (best) is when parts are grouped things because they all contribute to a well defined task
1. *Sequential cohesion* (good) is when parts are grouped because the output from one part is the input to another part like an assembly line.
1. *Communicational cohesion* (good) is when parts are grouped because they operate on the same data, for example a instance of a data structure
1. *Procedural cohesion* is when parts of a module are grouped because they always follow a certain sequence of execution, e.g. do X then Y
1. *Temporal cohesion* is when parts of a module are grouped by when they are processed, i.e things that happen around the same time
1. *Logical cohesion* (bad) is when parts of a module are grouped because they are logically categorized to do the same thing even though they are different by nature, e.g. grouping all data access code
1. *Coincidental cohesion* is when parts of a module are grouped arbitrarily, i.e. "common" code

Studies have shown the first three are the best and the last two are worst.

# So why do we keep grouping things into "layers" (logical cohesion)?