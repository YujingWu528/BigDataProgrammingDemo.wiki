# Module 2 - ICP 2: Apache Spark II
## Topic
Apache Spark Practice
## Tasks
### Task 1: Merge Sort Algorithm
Create a Map-Reduce Program to perform Merge-Sort Algorithm in Spark. 
### Task 2: DepthFirst Search
Implement Depth First Search in Graph in Apache Spark. 
## Configurations
1. IntelliJ
2. Apache Spark
## Features
### 1. Task 1
I created a list of unsorted integers first, Parallelized it using RDD. Created two functions which will sort and merge a list and called it using RDD. 

Merge Sort:

![](https://github.com/YujingWu528/BigDataProgrammingDemo/blob/master/ICP%209/1-1.png)
![](https://github.com/YujingWu528/BigDataProgrammingDemo/blob/master/ICP%209/1-2.png)

Output: 

![](https://github.com/YujingWu528/BigDataProgrammingDemo/blob/master/ICP%209/1-3.png)
### 2. Task 2
For DFS we had a graph and had to perform DFS by visiting each node. DFS starts at the root node (selecting some arbitrary node as the root node in the case of a graph) and explores as far as possible along each branch before backtracking. 

DFS: 

![](https://github.com/YujingWu528/BigDataProgrammingDemo/blob/master/ICP%209/2-1.jpg)
![](https://github.com/YujingWu528/BigDataProgrammingDemo/blob/master/ICP%209/2-2.jpg)

Output: 

![](https://github.com/YujingWu528/BigDataProgrammingDemo/blob/master/ICP%209/2-3.jpg)
## Reference
https://medium.com/basecs/deep-dive-through-a-graph-dfs-traversal-8177df5d0f13