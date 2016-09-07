## Lab 2 Assignment

For this tutorial, we learned about the different transforms and actions in Spark.  For the assignment we had to implement at least two transforms and two actions on a data set of strings.

For my use case, I wanted to look at the Shakespeare data again and look at his word choice given that a line started with a particular letter and how it compared to others. 

I also wanted to make a "newShakespeare" part where it emits random common (shared between the different lettered lines) Shakespeare words.  [mostly because of the "if you give enough monkeys typewriters, you'll eventually get Shakespeare" joke]

The code for this assignment can be found here:
https://github.com/Feronis/RTBigData/blob/master/Tutorial2/src/main/scala/sparkTransformsAndActions.scala

The input is the same as last tutorial and can be found here:
https://github.com/Feronis/RTBigData/blob/master/Tutorial1/documentation/pg100.txt

The output of the same shared between the lines can be found here:
https://github.com/Feronis/RTBigData/blob/master/Tutorial2/src/output/SameWords/part-00000
https://github.com/Feronis/RTBigData/blob/master/Tutorial2/src/output/SameWords/part-00001

The output for counting the distinct words can be found here:
https://github.com/Feronis/RTBigData/blob/master/Tutorial2/src/output/Counts.txt

The output for creating new Shakespeare can be found here:
https://github.com/Feronis/RTBigData/blob/master/Tutorial2/src/output/newShakespeare.txt

The figure of the map reduction framework of these actions and transforms can be found here:
https://github.com/Feronis/RTBigData/blob/master/Tutorial2/MapReductionGraph/MapReductionSchema.pdf

The graph is split up into 4 components as it was pretty big.
We take in the data, and split it up into lines, we then apply a filter to each partition that either lets it through or not to make the aLines RDD. (image 1)

This is then split up and have a word count performed on it, mapping each word to a value, shuffling the values around, and then reducing them. (image 2)

This RDD is then run through an intersection that either lets the partition continue or not creating the SameWords RDD.
This is then counted for one part of our program (image 3)

And also applied a sample action is applied to pick some of the words for the newShakespeare array<string> which is outputed. (image 4)