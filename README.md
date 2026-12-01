## Cherriots Trip Planner
An algorithms course project comparing Dijkstra and RAPTOR for earliest-arrival routing on Salem's Cherriots bus network.

Given an origin stop, destination stop, service date, and earliest departure time, the goal is to find a journey that arrives as early as possible, including time spent waiting for buses and making same-stop connections.

## Setup and build

Use Python 3.10 or newer. The routing algorithms and tests use the Python standard library. Plot generation also requires Matplotlib and NumPy. No compilation or separate build step is required.

## Feed Handling Before Running

The repository includes salem_cherriots_GTFS.zip; leave it zipped. It contains stops, trips, stop times, service calendars, and date exceptions.

Current code behavior: the demonstration block at the bottom of salem_transit_data.py runs on import. It downloads a feed, overwrites the bundled ZIP, and prints the prepared schedule. This also happens when running tests, the planner, or benchmarks. A download failure can stop those commands, and a successful download can change their inputs.

## How the Algorithms Work

# Dijkstra

transit_dijkstra.py builds a directed time-expanded graph. Vehicle arrival and departure nodes preserve trip identity; platform nodes represent a stop at a particular time. Edges represent riding, waiting, boarding, and alighting, with nonnegative weights in seconds. A query source connects to the first available origin platform event, and destination platform events connect to a query target. dijkstra.py uses a binary heap to explore the smallest known elapsed time, update better connections, and reconstruct the shortest path. Adding that duration to the requested departure gives the earliest arrival within the modeled schedule.

# RAPTOR

raptor.py groups trips by ordered stop sequence and indexes the routes serving each stop. It scans relevant routes in rounds, where each additional round permits another bus boarding. It updates earliest arrivals and retains parent information without constructing a time-expanded graph.

# Preprocessing

salem_transit_data.py selects active services using calendars and exceptions, converts times to seconds, and sorts each trip by stop sequence. Both algorithms use this prepared schedule.

## Comparison Plots

The script selects a reference trip and includes it in every nested trip subset, keeping the same origin, destination, and departure reachable. Both algorithms receive the same subset at each size. A trip is one scheduled bus run, not a distinct route or passenger journey.

Each algorithm receives one warm-up query per size, followed by ten measured queries by default. Graph or route/index construction happens before query measurement; its time is recorded separately as build_ms.

The comparison script times queries while tracemalloc is active. The CSV field memory_used is the peak traced Python allocation during a query, in bytes. It excludes the already-built graph or route indexes and does not measure total program memory. Query timings include tracing overhead.

The reference-trip check verifies reachability and an arrival no later than that trip's endpoint arrival. It does not independently prove optimality or compare both algorithms' answers for equality. The preliminary experiment covers one reference query across increasing subsets.

Rerunning overwrites matching output filenames. Use another --output folder to preserve a run. At least two repetitions and two distinct effective input sizes are required.

## Implementation

- salem_transit_data.py: GTFS loading, date filtering, time conversion, and schedule preparation.
- dijkstra.py: General shortest-path search using heapq.
- transit_dijkstra.py: Graph construction, earliest-arrival query, and command-line itinerary.
- raptor.py: Route grouping, stop-to-route index, and round-based routing.
- test_transit_dijkstra.py: Five Dijkstra/preprocessing tests.
- test_raptor.py: Three RAPTOR tests, including the two time-input issues above.
- preliminary_scaling.py: Dijkstra/RAPTOR timing and memory comparison.
- preliminary_dijkstra_scaling.py: Dijkstra-only timing experiment.
- matplotlib_requirements.txt: Matplotlib and NumPy plotting dependencies.
- salem_cherriots_GTFS.zip: Bundled Cherriots schedule.
- results/: Generated CSV files, plots, and experiment metadata.
