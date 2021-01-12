### run the test in python

#### this test would print the performance and stats for networkX library and the python implementation for each test on the given graphs.
> #### for python simply run the main function in the file  ![ptest](https://user-images.githubusercontent.com/48411662/104355651-abccd700-5513-11eb-80c6-4d1dee15c6b5.png) 
> ##### see [here](https://github.com/miko-t/Ex3_OPP/blob/main/Tests/RuntimeCompare.py) the test file
![ptclass](https://user-images.githubusercontent.com/48411662/104355656-a7082300-5513-11eb-8704-62285f8548b0.png)
##### the test would run on all the graph's in the **directory** with the given names in **arr**

##### Python output screenshot
![outputP](https://user-images.githubusercontent.com/48411662/104356973-45e14f00-5515-11eb-9004-b9671443a5b3.png)

### run the test in java
#### this test would print the Java performance and stats for each test on the given graphs.
>#### simply run the jar **JavaGraphTest.jar** that you can find in the main directory of the github project
![javajar](https://user-images.githubusercontent.com/48411662/104355655-a66f8c80-5513-11eb-928b-65be64ab93c4.png)
##### you can run the test by typing ** java -jar JavaGraphTest.jar graph_filename1 graph_filename2 ... **
> ##### in case no filename's were given the test would run on the default graph's 
>> ##### **"G_10_80_0.json", "G_100_800_0.json", "G_1000_8000_0.json", "G_10000_80000_0.json", "G_20000_160000_0.json", "G_30000_240000_0.json"**
> ##### note the graph's would load from **"data"** folder so make sure you have it.

>>> ##### you can find the .jar [here](https://github.com/miko-t/Ex3_OPP/blob/main/JavaGraphTest.jar)


##### Java output screenshot
![outputj](https://user-images.githubusercontent.com/48411662/104356983-48dc3f80-5515-11eb-8bd6-46b791cbeaad.png)