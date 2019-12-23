# Module 2 - ICP 4: Apache Spark Streaming
## Topic
Apache Spark Streaming
## Tasks
### Task 1: Spark Streamingusing Log File Generator
Spark Streaming using log file generator. Use the instructions in the slides. 
### Task 2: Spark Streamingfor TCP Socket
Write a spark word count program of Spark Streaming received from a data server listening on a TCP socket. 
## Configurations
1. IntelliJ
2. Apache Spark
3. Terminal
## Features
### 1. Task 1
For following task we had to write two classes, first for generating log files from given text file and second one is to read stream of logs and preform word count. 

First we need to run stream reader class and then log generator class, so stream reader can read files while they are getting generated.

Log file generation, which reads text file line by line and generated log file to desired "log" folder. 
![](https://github.com/YujingWu528/BigDataProgrammingDemo/blob/master/ICP%2011/1-1.png)
![](https://github.com/YujingWu528/BigDataProgrammingDemo/blob/master/ICP%2011/1-2.png)

Stream log reader and word counting. 
![](https://github.com/YujingWu528/BigDataProgrammingDemo/blob/master/ICP%2011/1-3.png)
![](https://github.com/YujingWu528/BigDataProgrammingDemo/blob/master/ICP%2011/1-4.png)
### 2. Task 2
Perform word count of a text received from server. 
![](https://github.com/YujingWu528/BigDataProgrammingDemo/blob/master/ICP%2011/2-1-1.png)
![](https://github.com/YujingWu528/BigDataProgrammingDemo/blob/master/ICP%2011/2-1-2.png)
![](https://github.com/YujingWu528/BigDataProgrammingDemo/blob/master/ICP%2011/2-2-1.png)
![](https://github.com/YujingWu528/BigDataProgrammingDemo/blob/master/ICP%2011/2-2-2.png)
## Reference
https://github.com/rsanchez-wsu/jfiles/wiki/Windows-10-Telnet-&-NetCat