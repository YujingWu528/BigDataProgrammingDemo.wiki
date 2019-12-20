# Module 2 - ICP 1: Apache Spark
## Topic
Apache Spark Introduction
## Tasks
### Task 1: Spark Programming
Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions. Present your use case in map reduce paradigm as shown below (for word count). 
### Task 2: Secondary Sorting in Map Reduce
Secondary sorting is used to sort the values in the reducer phase. Take any input of your interest and perform secondary sorting on it. 
## Configurations
1. IntelliJ
2. Apache Spark
## Features
### 1. Task 1
Read input file. 

![](https://github.com/YujingWu528/BigDataProgrammingDemo/blob/master/ICP%208/1-1.jpg)

Split line by space and map each word inside Map. Perform Reduce part to count number of words. 

![](https://github.com/YujingWu528/BigDataProgrammingDemo/blob/master/ICP%208/1-2.jpg)

Output file. 

![](https://github.com/YujingWu528/BigDataProgrammingDemo/blob/master/ICP%208/1-3.jpg)

### 2. Task 2
Read input file. 

![](https://github.com/YujingWu528/BigDataProgrammingDemo/blob/master/ICP%208/2-1.jpg)

Separate file by comma and map two values. And them group it by key and map it. 

![](https://github.com/YujingWu528/BigDataProgrammingDemo/blob/master/ICP%208/2-2.jpg)

Output file. 

![](https://github.com/YujingWu528/BigDataProgrammingDemo/blob/master/ICP%208/2-3.jpg)

![](https://github.com/YujingWu528/BigDataProgrammingDemo/blob/master/ICP%208/2-4.jpg)

## Reference
1. https://stdatalabs.com/2017/02/mapreduce-vs-spark-secondary-sor/
2. https://www.quora.com/What-is-secondary-sort-in-Hadoop-and-how-does-it-work
3. https://www.oreilly.com/library/view/data-algorithms/9781491906170/ch01.html