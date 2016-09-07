## Lab 2 Assignment

For this tutorial, we learned about the different transforms and actions in Spark.  For the assignment we had to implement at least two transforms and two actions on a data set of strings.

For my use case, I wanted to look at the Shakespeare data again and look at his word choice given that a line started with a particular letter and how it compared to others. 

I also wanted to make a "newShakespeare" part where it emits random common (shared between the different lettered lines) Shakespeare words.  [mostly because of the "if you give enough monkeys typewriters, you'll eventually get Shakespeare" joke]

The code for this assignment can be found here:
https://github.com/Feronis/RTBigData/blob/master/Tutorial2/src/main/scala/sparkTransformsAndActions.scala

The output of the same shared between the lines can be found here:
https://github.com/Feronis/RTBigData/blob/master/Tutorial2/src/output/SameWords/part-00000
https://github.com/Feronis/RTBigData/blob/master/Tutorial2/src/output/SameWords/part-00001

The output for counting the distinct words can be found here:
https://github.com/Feronis/RTBigData/blob/master/Tutorial2/src/output/Counts.txt

The output for creating new Shakespeare can be found here:
https://github.com/Feronis/RTBigData/blob/master/Tutorial2/src/output/newShakespeare.txt

The figure of the map reduction framework of these actions and transforms can be found here:
<<>>