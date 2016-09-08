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

### Transformations used are:
1.**map: **

**val stripped_data = main_filter.map(e => e.stripPrefix(",").stripSuffix(",").stripPrefix(".").stripSuffix(".").trim)**

this strips of the comma or period appended/prepended to the output

2.**flatMap:**

**val fil_input = input.flatMap((line=>{line.split(" ").filter(_.nonEmpty)}))**

this takes the input file and goes line by line and splits the tokens using " "(space) as a delimiter. It also filters out the empty tokens

3.**filter:**

**val main_filter = (fil_input.filter(e => e.stripPrefix(",").stripSuffix(",").trim.length%2==0))**

In this step the filtering takes place such that only the words with even length are stored in our main_filter

### Actions used are:
1.**collect:**

**val console_data = stripped_data.collect()**

in order to view the content of the RDD, in other words to output on the console we use collect()

2.**saveAsTextFile:**

**stripped_data.saveAsTextFile("output")**

this saves the output in the output folder in part files.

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
 

 