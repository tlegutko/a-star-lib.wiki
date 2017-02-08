This implementation uses given approach to solve the A* problem.

* Visited states are stored in a HashMap.
* Not visited states are stored in a custom collection (for optimal performance) which consists of HashSet and sorted Array. HashSet is used for testing elements existence, Array is used to find a state with minimum total cost.
* For optimum usage of computational power of a machine this implementation enables parallel heuristics computation. Parallel computations are performed based on akka actor system. To specify the desired number of actors one must simply pass their number to A*. For using more than one actor it is required from the user to ensure the heuristic function is thread safe.