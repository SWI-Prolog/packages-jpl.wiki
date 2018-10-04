## One-shot vs Iterator Queries

For the majority of applications the following **one-shot** Queries mechanisms will be sufficient:

* `hasSolution() : boolean`: returns true if the query can be proved true; no solution bindings are returned.
* `oneSolution() : Map<String,Term>` returning the bindings for the first solution of the query.
* `nSolution(long n) : Map<String,Term>[]`: an array (collection) of bindings for the first `n` solutions. 
* `allSolutions() : Map<String,Term>[]`: an array (collection) of bindings containing all the solutions.

These methods will basically attach to a Prolog engine, run the goal, collect the solutions and build the bindings as Java `Term` objects, and close, thus releasing the Prolog engine (for other queries to use).


