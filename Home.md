Welcome to the OOP-Ex3 wiki!

here we gonna make comparasion between the java assigment(EX2) to the python assigment(EX3) pefromances

Currectness - tests to check which graph gives a better results (or the same if there is one absolute solution):

currectness java						

|**graphname**|**loadGraph**|**saveGraph**      |**isConnected**   |**shortestPath from node 1 to 12**|  **center**     |**TSP [0,2,4,6,8]**|
|-------------|-------------|-------------------|------------------|----------------------------------|-----------------|---------------------|----------------------|
|    G1.json  |    22 ms    |4 ms               |TRUE, 6 ms        | dist 9.52, 13 ms                 | node 8, 129 ms  |dist 13.379, [0, 1, 2, 6, 7, 8, 7, 6, 5, 4], 93 ms     |
| G2.json     |  52 ms      | 7 ms              | TRUE, 7 ms       | dist 8.52, 14ms                  | node 0, 40 ms   |dist 13.379, [0, 1, 2, 6, 7, 8, 7, 6, 5, 4], 87 m|
| G3.json     | 78 ms       |12  ms             |TRUE, 9 ms        | dist 2.13, 28 ms                 | node 40,  151 ms|dist 9.12, [0, 8, 7, 6, 11, 9, 2, 3, 4], 99 ms|

						




Performance - tests on the same graphs and check ONLY running time, <br> this category goal is to compare running time on bigger graph than the standart:

|**jsonFile **  |**load**              |**savegraph**   |**isConnected**   |**shortestPath**  | **center**          | **tsp for 20 nodes** |
|---------------|----------------------|----------------|------------------|----------------------------------------|----------------------|
|100performance | 30 ms                |9 ms            |13 ms             |107 ms            | 259 ms              | 12 ms                |
|1Kperformance  |  31 ms               | 11 ms          | 43 ms            | 150 ms           | 1 second            | 62 ms                | 
|10Kperformance | 121 ms               |44 ms           |less than 1 second| 532 ms           | 337 seconds         |    2 seconds         |
|100Kperformance| 8 sec                |3 sec           | 1 second         | 2 seconds        |timeout(apx 84 hours)| 34 seconds           |
|1M nodes graph |18sec create(no load) |heap_outofmemory|   23 seconds     | 28 seconds       |timeout(apx 10 years)| 577 seconds          |

