# Higher Computability Theory: Coherent Search and Realizability

This manuscript studies programs that act on diagrams of inputs and outputs. A search problem specifies part of an execution and asks how it can be extended across the diagram. The extensions form a space. Its points are solutions, and its paths compare executions while keeping the prescribed boundary fixed. For the identity program, paths can exist from every input to its prescribed output even when they cannot be chosen coherently across the whole diagram.

The manuscript constructs machines with writable memory and shows how to compose searches when the next computation depends on which solution the first one returns. When specialized to programs encoded as binary words, the construction recovers Kleene’s classical recursion theorem. It then uses these programs to build two realizability models of univalent type theory. One keeps the full space of witnesses that a program name realizes a value. The other records whether such a witness exists.

This repository contains the LaTeX source and compiled PDF of the manuscript.
