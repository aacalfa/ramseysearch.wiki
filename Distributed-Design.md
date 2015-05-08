# Server

The purpose of the server is to hold counterexamples/hints, and to collect them from workers and distribute them to workers as needed.

## Server Design

# Worker

The purpose of the worker is to explore the search of the Ramsey problem.  A worker follows one series of moves to try and find counterexamples from a starting graph.  When a worker gets "stuck", it will try to find a new starting point by asking the server for a hint.  When a worker succeeds, it reports its success to the server.

## Client Design