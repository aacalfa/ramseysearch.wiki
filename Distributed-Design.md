# Server

The purpose of the server is to hold counterexamples/hints, and to collect them from workers and distribute them to workers as needed.


## Server Design
struct scheduler
       

       int *currCE; /* Current best counter example found */
       int currCEsize; /* Current best counter example size */
  
       int *currIN; /* Current best intermediate graph found */
       int currINsize; /* Current best intermediate graph size */
       int currINclcount; /* Current best intermediate result clique count */
  
       Dllist clients; /* List of all clients currently connected */

## something unsure
What should we deal with the intermediate result? Which intermediate result should be saved? How to decide this.
 


# Worker

The purpose of the worker is to explore the search of the Ramsey problem.  A worker follows one series of moves to try and find counterexamples from a starting graph.  When a worker gets "stuck", it will try to find a new starting point by asking the server for a hint.  When a worker succeeds, it reports its success to the server.

## Worker Design