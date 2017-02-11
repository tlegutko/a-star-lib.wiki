Api for A* agorithm consists of several simple methods which define the problem to solve ([link](https://github.com/tlegutko/a-star-lib/blob/master/src/main/scala/astarlib/AStar.scala#L5)). They provide sufficient description of a problem, its heuristic and state-space model. Method signatures contain symbol 'State' which aliases a generic type T representing a state in A* algorithm.

* **State start()** - Returns start state for the algorithm to start with.
* **boolean isEnd(State)** - Tests if a given state is an ending state for the problem.
* **List[State] neighbors(State)** - Returns neighbour states reachable from the given state.
* **double heuristic(State)** - Returns heuristic for given state. Heuristic function must be admissible.
* **double cost(State, State)** - Returns a cost of traveling between two states. This implementation guarantees to call this function only on two states that are neighbours.