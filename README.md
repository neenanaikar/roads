# Greedy-Driven Algorithm for Snow Plow Route Optimization

### A case study in Powell, OH

A high school project to plan an efficient snow plow route that covers every road in a district. I met with city officials and collaborated with the Qin Lab at The Ohio State University. In my hometown, it cut the distance driven by 31% compared with a simulated driver.

I pitched it to the city and presented it at the 2023 Interdisciplinary Research Fall Forum, hosted by Ohio State's Translational Data Analytics Institute.

**[See the poster (PDF)](poster.pdf)**

![Number of times each road is driven: a typical driver's route on the left, the optimized route on the right](results.png)

*How many times each road gets driven. Left: a simulated driver. Right: the optimized route. Darker means fewer repeat passes.*

## The problem

While I was learning to drive, I noticed how inconsistently the roads were plowed on my way to school. I investigated this, met with my city planner, and learned that route selection within districts was left up to the driver's discretion, with no explicit procedure. This led to an inconsistent and less efficient process: some main roads weren't plowed urgently enough, while other roads got driven three or four times.

Winter road preparation is difficult, in both timely implementation and cost-efficiency to the taxpayer. Currently the City of Powell has separated the city into districts, with each district assigned to a driver. The roads are assigned priorities ranging from 1-4 (4 being the highest), ideally the driver would choose a road with a higher priority over a road with a lower priority, but it is not a requirement.

The goal is one planned route that covers every road at least once, favors the important ones, and wastes as little driving as possible.

## Result

On District 1, the optimized route cut the total distance driven by **31.25%** compared with a simulated driver who follows road priority first and distance second.

## How it works

1. The district is loaded as a graph: intersections are nodes and roads are edges.
2. Each road gets a weight of `distance / priority`, so important roads look "cheaper" and tend to get plowed sooner.
3. From the current intersection, the program finds a nearby unplowed road. When there are several to choose from, it tries each one, simulates finishing the rest of the district with quick random choices, and keeps the best.
4. It repeats the whole search with different random seeds and remembers the best route found so far.

## Files

| File | What it does |
| --- | --- |
| `weightedwoprio.cpp` | The optimizer. Uses the combined distance and priority weights. |
| `INDEXweightedwoprio.cpp` | The same optimizer, but also prints each road's ID, for drawing the route on a map. |
| `unweightedwprio.cpp` | The simulated driver used for comparison: highest priority first, then distance. |
| `weightedwprio.cpp` | A mix of the two: weighted roads, plowed strictly in priority order. |
| `district1data(4).txt` | District 1 roads: `from to distance priority` |
| `district1data(5).txt` | The same roads with the weight added: `from to distance priority weight` |

## Running it

The programs are written in C++ for Windows, since they use `windows.h` to listen for a key press.

1. Open one of the `.cpp` files in Visual Studio and build it.
2. Put the matching data file in the folder you run it from.
3. Let it search. It prints the best result so far as it goes.
4. Press `X` to stop. It then prints the full route, one road at a time.

To try another district, make a data file in the same format and change `FILE_NAME` at the top of the program.

## What's next

- Try reinforcement learning (Q-learning) to shorten the route further
- Cover the whole city, then the county
- Build the road graph from map data automatically, instead of by hand

## Credits

By Neena Naikar, with Shuang Song and Rongjun Qin of The Ohio State University. From our poster, [*Greedy-Driven Algorithm for Snow Plow Route Optimization: A case study in Powell, OH*](poster.pdf).
