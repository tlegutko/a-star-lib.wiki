This implementation uses given approach to solve the A* problem.

* Visited states are stored in a HashMap.
* Not visited states are stored in a custom collection (for optimal performance) which consists of HashSet and sorted Array. HashSet is used for testing elements existence, Array is used to find a state with minimum total cost.
