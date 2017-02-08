Testing environment for this implementation of A* consists of two problems: finding the shortest path on a plane and finding the shortest path for a car to go through labirynth while moving using specific rules (described below).

**Plane tests**

These are simple tests in which a labirynth is given, and a time step is a move in one of possible directions, choosing to move +1, 0 or -1 through each of x and y axes. In these tests a number of steps is being minimized. Specification for such tests contains start position, target position and a labirynth walls positions. These tests are used to test are used to perform sanity chceck after code changes rather than for performance profiling.

**Cars tests**

These complex tests are used for checking performacne of the algorithm. A specification for such tests contains of car(s) starting position(s), target position and 2D labirynth description. A time step (number of which are being minimized) represents a single move of all cars. A state of a car is represented by its position on the labirynth as well as by its speed [vx, vy] which can be regarded to represent car inertia. A move of a car is modifying each component of speed vector by +1, 0 or -1 and them moving a car by a number of steps equal by value with its speed vector.