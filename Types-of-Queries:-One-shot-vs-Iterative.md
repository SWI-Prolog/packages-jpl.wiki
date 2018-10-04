## One-shot vs Iterator Queries

For the majority of applications the following **one-shot** Queries mechanisms will be sufficient:

* `hasSolution() : boolean`: returns true if the query can be proved true; no solution bindings are returned.
* `oneSolution() : Map<String,Term>` returning the bindings for the first solution of the query.
* `nSolution(long n) : Map<String,Term>[]`: an array (collection) of bindings for the first `n` solutions. 
* `allSolutions() : Map<String,Term>[]`: an array (collection) of bindings containing all the solutions.

These methods will basically attach to a Prolog engine, run the goal, collect the solutions and build the bindings as Java `Term` objects, and close, thus releasing the Prolog engine (for other queries to use).

The second type of queries one can issue via JPL is the iterative type of query. This is useful when there are potentially infinite or too many number of solutions available, but one needs to process up to some solution and how many is unknown at the outset (otherwise one could use `nSolutions(n)`. For example, take a query of the sort "find an open shop in the city whose distance is not more than 10km", for which Prolog has all the information about shops, their locations and open hours, but Java has the information on distance between locations (e.g., via Google Maps API). Since there could be too many shops to consider and part of the task needs to be computed in Java, an iterative query would be the solution:

     Query query = Query("shop(ShopId, ShopLong, ShopLat, open)"); // get an open shop and its geo location
     boolean found = false;
     Map<String, Term> solution = new HashMap<String,Term>;
     while (query.hasMoreSolutions() && !found) { // process all query2: open, process fully, close
         solution = query.nextSolution();
         float distance = GoogleDistance(ShopLong, ShopLat, myLong, myLat) // call to external tool
         if (distance < 10km) found = true
     }
     query.close() // we close the query to release the prolog engine







