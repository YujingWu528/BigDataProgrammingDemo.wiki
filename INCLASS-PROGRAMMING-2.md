# INCLASS PROGRAMMING 2: Hadoop MapReduce and Hadoop Distributed File System (HDFS)
## Topic
Hadoop MapReduce and Hadoop Distributed File System (HDFS)
## Tasks
### Task 1: 
Counting the frequency of words in the given input with MapReduce algorithm. 
Use the following text file to count the frequency of words. 
https://umkc.box.com/s/r4jtmjnoip7g0q8tzyqb2naa78u50t3c
### Task 2: 
Counting the frequency of words in given text file that starts with letter ‘a’. 
Use the text file as input.
https://umkc.box.com/s/r4jtmjnoip7g0q8tzyqb2naa78u50t3c
### Bonus: 
Determine the prime number in input and print number only once. 
## Configurations
1. Oracle VM VirtualBox
2. Cloudera
3. Eclipse
4. Hadoop MapReduce and HDFS
## Features
### 1. Preparations
Download 2 given input files to local. Create a directory in HDFS for these 2 input files. And then load these 2 files in hadoop HDFS. 
![](https://github.com/YujingWu528/BigDataProgrammingDemo/blob/master/ICP%202/0.jpg)
### 2. Task 1
Use the given code to run "WordCount" function to perform word count. 
Run WordCount class from terminal. Word count class takes input file and calls "map" function first and then "reduce" function. Final output the results. 
![](https://github.com/YujingWu528/BigDataProgrammingDemo/blob/master/ICP%202/1.jpg)
### 3. Task 2
Make changes to map function by adding logic which will only map words which starts with leading "a". 

![](https://github.com/YujingWu528/BigDataProgrammingDemo/blob/master/ICP%202/2.jpg)

View the output file. 

![](https://github.com/YujingWu528/BigDataProgrammingDemo/blob/master/ICP%202/3.jpg)
### 4. Bonus
For the Bonus part, we need to check and determine the prime number. Print "1" for Prime and "0" for not Prime. 
![](https://github.com/YujingWu528/BigDataProgrammingDemo/blob/master/ICP%202/b-1.jpg)
![](https://github.com/YujingWu528/BigDataProgrammingDemo/blob/master/ICP%202/b-2.jpg)
## Limitations
It takes a long time for system to run. 
## Reference
1. https://github.com/chenmiao/Big_Data_Analytics_Web_Text/wiki/Hadoop-with-Cloudera-VM-(the-Word-Count-Example)
2. https://umkc.box.com/s/x89szyb48chr4r1zm0fp0plafczi6ogx