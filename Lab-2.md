### Lab Assignment 2:

### Question:   
Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions. 

### Use Case: 
Displaying the words with even length from a given text input file.

### Implementation: 

•In this lab we are going to display the words with even length from a given input file.
 
•The program for accomplishing the above has been written in scala using IntelliJ IDEA  

•The input is a random text file containing formatted and non-formatted text. The input has the words appended with comma or period or there are multiple spaces between the words. The sentences are not consistent. So this is truly a random text data.  

•Our program goes line by line and extracts the words from the line. In addition to that it filters out the empty strings and also the words that are of odd length. So now we have the even length words but they have extra attributes like there might be a comma or period or spaces appended or prepended to them.

•In the mapping stage we map each word to its word minus the extra attributes mentioned above.

•The reduce and the shuffling phase doesn’t do much in our program but it is essential part of map reduce paradigm.

•Finally, the output from the reducers is combined and we get our final output data that is the words with even length.

•Once the program is run Spark generates two output part files.  

•You can see that only the words with even length are displayed.

### Screenshots: 
•Map Reduce Diagram
![](https://github.com/praneethiyyapu/CS5543-Real-Time-Big-Data-Analytics/blob/master/Documentation/Lab%202/Screenshots/MapReduceDiagram.jpg)

•Input
![](https://github.com/praneethiyyapu/CS5543-Real-Time-Big-Data-Analytics/blob/master/Documentation/Lab%202/Screenshots/input.JPG)

•Console Output
![](https://github.com/praneethiyyapu/CS5543-Real-Time-Big-Data-Analytics/blob/master/Documentation/Lab%202/Screenshots/console_output.JPG)

•Output partfile 0

![](https://github.com/praneethiyyapu/CS5543-Real-Time-Big-Data-Analytics/blob/master/Documentation/Lab%202/Screenshots/part0_outputfile.JPG)

•Output partfile 1

![](https://github.com/praneethiyyapu/CS5543-Real-Time-Big-Data-Analytics/blob/master/Documentation/Lab%202/Screenshots/part1_outputfile.JPG)
 

 