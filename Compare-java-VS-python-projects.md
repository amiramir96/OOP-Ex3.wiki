Welcome to the OOP-Ex3 wiki!

here we gonna make comparasion between the java assigment(EX2) to the python assigment(EX3) pefromances <br>

PC for the test details: <br>
- the pc is 4 (or 5) years old. <br>
- cpu - intel 7700 i7 <br>
- 16 GB RAM <br>
- used same PC for both projects (jave, python)

Correctness - tests to check which graph gives a better results (or the same if there is one absolute solution):

correctness java: (https://prnt.sc/24o7y5f)	<br>					
correctness python: (https://prnt.sc/24op5ce) <br>
<br>
                                            correctness compare:
both of the projects, in java and in python codes - gave the same results at all of the functions in measure of correctness.<br>
the only diffrence is at the TSP algorithm which we implemented it in another way so the results is abit diff and better for the python programme. <br>

<img src="https://github.com/amiramir96/OOP-Ex3/blob/main/wiki%20images/currectness%20compare.png" width="400" height="250">
<img src="https://github.com/amiramir96/OOP-Ex3/blob/main/wiki%20images/correctness%20compare%20-%20TSP.png" width="400" height"250">
<br>
the conclusion is - TSP of python works better, but both of the programmes grants correct results at all of the categories. <br>
<br>
Performance - tests on the same graphs and check ONLY running time, <br> this category goal is to compare running time between both of the programme. <br>

Performance java: (https://prnt.sc/24o7sqf) <br>
Performance python: (https://prnt.sc/24t0kbb) <br>
                                            performance compare:<br>
<img src="https://github.com/amiramir96/OOP-Ex3/blob/main/wiki%20images/performance%20compare%20small%20graphs.png" width="400" height="250">
<img src="https://github.com/amiramir96/OOP-Ex3/blob/main/wiki%20images/performance%20compare%20big%20graphs.png" width="400" height="250"> <br>
<img src="https://github.com/amiramir96/OOP-Ex3/blob/main/wiki%20images/1M%20nodes%20compare%20performance.png" width="400" height="250">
<img src="https://github.com/amiramir96/OOP-Ex3/blob/main/wiki%20images/center%20compare.png" width="400" height="250">
<br>
little note - blank fields at center compare is because there was timeout (more than hour and half for running the algorithm) <br>
<br>
the conclusion is - python programme runs slower than java, and we can see that brightly in the big graphs, at algorithms like shortestPath, TSP and center whereas the running time for that algos is polynomial. <br>
but in another hand, python programme allows the user to load and save from json files bigger graphs since there is no strictions on the heap_memory capacity (which is the whole free RAM on the computer)