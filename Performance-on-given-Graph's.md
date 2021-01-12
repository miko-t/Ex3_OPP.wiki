### We have compared our algorithms from this project and the previous project in java. Here are graphs with the results:

* we compare out python Code between Java from Ex2, and the networkX library. 
* we run comparison test for each implementation and took the average time for each function

##### note : we run each test multiple times and take the average time
>  #####  each test between the implementations calculating on the same pair of nodes, for paths, and the same nodes for the SCC.
##### see the end result in the plots below

##### NetworkX would return an object in 0 time for all scenarios, for SCC, we transform the object into list, as we want a list of all SCC's this transformation is what essentially what getting us runtime higher then 0.00sec.

![Shortest_path](https://user-images.githubusercontent.com/74137570/104340787-ba11f780-5501-11eb-8678-ca6c6f430896.png)

![Sccs](https://user-images.githubusercontent.com/74137570/104340831-c302c900-5501-11eb-97f4-a702f404a71c.png)

![Scc](https://user-images.githubusercontent.com/74137570/104340851-cb5b0400-5501-11eb-8aaa-9950bf0c8106.png)

#### for more comparisons over big custom graph's [here](https://github.com/miko-t/Ex3_OPP/wiki/More-comparison-tests)

## Evaluation
* We can clearly see that java is the fastest in all of our comparisons.
* NetworkX comes second.
* At last comes our project in python.

#### it was expected that the python result would be the worst, as pure python isn't very efficient, especially on big calculations.

#### Specs of the computer 
* i-5 7400
* 8-gb ram
* GTX 1060