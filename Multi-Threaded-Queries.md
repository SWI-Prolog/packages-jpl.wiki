In the past, JPL relied on a _single_ underlying Prolog engine that could only have _one query open_ at a time. This presented difficulties for multi-threaded programs in which the programmer had no control over when Queries are executed. While JPL made as much of the High-Level Interface thread-safe as it can, the user still had to make use of synchronization in a limited set of circumstances (namely when queries remained open for extended periods) to ensure that all calls to the High-Level Interface are thread safe.

Then, Jan Wielemaker implemented a much more powerful mechanism in which a **pool of underlying SWI Prolog engines** is set-up and maintained; queries can then attach, use and detach, and available engines re-used across different Queries.

In a nutshell, when a Query is activated in a given thread, an available engine is taken from the pool and _attached to a thread_. While attached, the thread can issue any number of Queries, using the engine it is attached to. When all Queries in the thread have been closed (explicitly via `Query.close()` or automatically by solution exhaustion), the engine is freed and returned to the pool (i.e., becomes available and able to attach to server another thread/queries). If no pool engine is available at the time a Query is activated in a thread, query activation (and the thread itself!) delays until one is freed. 

At this point, the pool contains ten (10) engines max (constant `JPL_MAX_POOL_ENGINES` in [`src/c/jpl.c`](https://github.com/SWI-Prolog/packages-jpl/blob/master/src/c/jpl.c). This means that there could be up to 10 "contemporaneously active queries" at any point. To handle more than that, one needs to make sure that queries are closed nicely and quickly,so that the Prolog engines can be returned to the pool and used them in other threads. We note that the first engine is "special" and once attached to a thread (the first one to issue a Query) it will remain attached to it forever; so practically one has 9 engines at disposal :-)


## Query Termination/Closure

It is worth noting that if the programmer confines use of Query methods to `hasSolution()`, `oneSolution()`, and `allSolutions()`, that subset of the Query interface will close itself immediately after completion, thus releasing the engine used. For many programmers, these methods suffice. 

However, if the `hasMoreSolutions()`, `hasMoreElements()`, `hasNext()`, `nextSolution()`, `next()`, or `nextElement()` methods are explicitly invoked, then he corresponding Query will remain open, either until all solutions have been retrieved (solution exhaustion) or the Query is explicitly closed with the `close()` method. 
This means that if one is not careful enough, the whole pool can be used and the code reach a deadlock situation because a new Query is issued and it will wait until one is freed (which may never happen!).

One way to achieve this is to process _all_ solutions, after which JPL will automatically close the query:

    Query query = // obtain Query
    while (query.hasMoreSolutions()) {
     Map<String, Term> solution = query.nextSolution();
     // process solution as quickly as possible...
     }

Another alternative is to explicitly close the Query once all required work has been done:


    Query query = // obtain Query
    int x = 0
    while (query.hasMoreSolutions() && x < 100) {
     Map<String, Term> solution = query.nextSolution();
     // process solution as quickly as possible...
     x = solution.get("X").intValue;
     }
    query.close()

Observe that we may exit the loop without exhausting all solutions, so we make sure we close the query.