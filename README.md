# Higher Computability Theory: Coherent Search and Realizability

This manuscript develops a higher-categorical generalization of computability theory. It studies machines with writable memory in an ∞-topos. A search asks for an execution over a diagram of inputs and outputs that extends a prescribed execution on its boundary. The solutions form a space. Its points are coherent executions, its paths are homotopies that fix the boundary, and its higher paths compare those homotopies in turn.

Consider the identity program on the circle, with a fixed basepoint as the prescribed output for every input. A witness that the output agrees with the basepoint is a path from the input to the basepoint. Every point on the circle admits such a path. A coherent choice of paths over the whole circle, however, would contract it to a point. This is a search with a solution at each input and no global solution.

The manuscript shows how a later search can depend on the execution returned by an earlier one. It proves higher versions of the *s–m–n* theorem and Kleene’s second recursion theorem and recovers both classical results in the binary case. It also constructs two realizability models of univalent type theory. One retains the space of witnesses that a name realizes a value. The other records whether such a witness exists.

This repository contains the manuscript’s LaTeX source and compiled PDF.
