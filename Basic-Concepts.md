# Basic concepts
A Void module is collection of text files that contain declarations and may contain additional preprocessing information.

A Void program is collection of modules. It can be converted to executable program or library by the compiler.

Spetial words, also known as keywords have spetial meaning in Void syntax and cannot be used as entity identifiers.

The entities in Void are: values, references, direct references, objects, functions, types, members, enumerators and namespaces.

Declarations may introduce entities, associate them with names and define their properties. The declarations that define all information necessary to use an entity are definitions. A program must contain only one definition for every function or variable. Every used function or variable require a definition.

Definitions of functions consist of potentially empty sequences of statements that specify actions performed by the function.
Definitions of types consist of members. They may contain member variables, member functions and type definitions.

Names encountered in a program are associated with the declarations that introduced them using name lookup. Each name is only valid within a part of the program called its scope. Some names have linkage which makes them refer to the same entities when they appear in different scopes.

Each object, reference, function, expression in Void is associated with a type.

Declared objects and declared references are variables.