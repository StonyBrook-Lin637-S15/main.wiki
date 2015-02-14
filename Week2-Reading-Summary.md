What/why is algorithm?
-Algorithm is a step by step codes or instruction written to solve a particular problem in computer.
-Every person use some sorts of technology based algorithm directly or indirectly. 
-Though accuracy is important in application of algorithm, but all algorithms may not give correct output/result.  
-Absolute algorithm running time doesn’t depend of hardwares.  Whereas, the relative efficiency of algorithm depends on hardware and other resources. Therefore, the different algorithm run on the same type of computer might give completely different result depending upon the algorithms.  
-Every algorithm follows certain steps: input, procedure, and output.

Linear Search 
Searching a target item in a list or array(problem):
-Input variables: Array (A), number/size of items in the array(n), and the target item(x).
-Process: functions, algorithms
-Output variables: result(the target item (A[i]=x or all the target items, NOT-FOUND)
-‘BETTER-LINEAR-SEARCH’ (algorithm) will terminate the loop once the target item is found instead of iterating the loop to the limit (i> or = n). 
Some cases of linear search:
-Best case O(1): if the target item is in the starting position in forward iteration or if there is only one item in the array.
-Worst case O(n): if the target item is the last item or not in the array at all.

Run-time Characterization
-Depending upon the size and nature of data in the array, some algorithm might run faster than others. 
-Though the steps or iteration of loop vary in Linear-Search, Better-Linear-Search, or Sentinel-Linear-Search the time taken for particular step is independent of the size of data in the algorithm. Therefore, the time taken for a step is fixed amount of time. But the iteration of steps differs.  For instance, in the Linear Search of a target in a array, the initial step (1) and the value returning step (3) occur only one time.  Whereas, the second step (2) may repeat many times depending on the condition.  
