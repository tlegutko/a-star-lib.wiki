***([Test Repository](https://github.com/tlegutko/a-star-tests))***

Testing environment for this implementation of A* consists of two problems: finding the shortest path on a plane and finding the shortest path for a car to go through labirynth while moving using specific rules (described below).

**Plane tests**

These are simple tests in which a labyrinth is given, and a time step is a move in one of possible directions, choosing to move +1, 0 or -1 along each of x and y axes. In these tests a number of steps is being minimized. Specification for such tests contains start position, target position and a labirynth walls positions. These tests purpose is to perform sanity check after code changes rather than to profile performance.

**Cars tests**

These complex tests are used for checking performance of the algorithm. A specification for such tests consists of car(s) starting position(s), target position and 2D labirynth description. A time step (number of which is to be minimized) represents a single move of all cars. A state of a car is represented by its position on the labyrinth as well as by its speed [vx, vy] which can be regarded to represent car inertia. A move of a car is modifying each component of speed vector by +1, 0 or -1 and them moving a car by a number of steps equal by value with its speed vector.

***Cars tests - heuristic calculation***

Cars test, as a complex A* related problems, require a well designed admissible heuristic function in order to enable A* algorithm to find solution fast. First approach was to create a simple heuristic function calculating distance to target using manhattan norm and calculating number of steps left based on current car speed (sum of vx and vy) and optimum car acceleration/decelleration. This approach used a fact, that calculating hauristic function value on a plane with no obstacle would result in admissible heuristic value. Second approach was to separate a car movement along x and y axes, calculate number of steps required to reach a target along an axis and caompute maximum value of both results. Calculation of heuristic value along single axis was performed based on complex function ([link](https://github.com/tlegutko/a-star-lib/blob/master/src/main/scala/astarclient/AStarCars.scala#L105)) taking in consideration both initial speed along the axis, and a distance to the target point (along the axis).

***Heuristic calculation for multiple cars examples***

In case of multiple cars examples hauristic value was firstly calculated as a maximum value of a single car heuristic calculation where the single car hauristic calculation was the one described above. Alternative approach was to calculate heuristic function value as a maximum of results of whole A* algorithm evaluation on a single car. This second approach resulted in much slower problem solving. However, counting heuristic function calls showed that calculating A* inside of hauristic function resulted in much less hauristic function calculations.

***Parallel heuristic calculation test results***

All tests were performed using two appraches. In one of them heuristic function was calculated sequentially, in the second apprach heuristic function calls were performed in parallel using 8 actors. Result of parallelization were poor. Sequential part of the algorithm occeured to be so big, that using 8 parallel actors resulted in only 10-20% time reduction. During development process all tests were also performed in parallel using Java threads which resulted in time reduction similar to actors approach.
