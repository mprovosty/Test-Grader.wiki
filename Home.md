Welcome to the Test-Grader wiki!
MAIN FILE SKELETON

1. Asks user what type of test they would like to grade (multiple choice/fill in the blank/both)
2. Decide which method to send the main to based on the users response (multiple choice/fill in the blank/both) and run the rest of the methods from there
3. Ask for an input file
4. Send that input file to the proper array(assignment class) filler 
5. Filler runs through each line of the input file and makes an assignment object named “key” that acts as the test key for all student test files input after that
6. After key is made, continually ask user for a student test answer file until they are done grading tests
7. When file in input, make a new assignment object, then compare it to the key.
8. During this process, make a new assignment object again holding values of true or false for right or wrong answers, this being the students graded test
9. Make an array filled with students graded tests (assignment objects) then send a pointer to this array to the appropriate grading class for weighting/omitting questions/etc
10. Send this array to the grading function and make a new array filled with the integer values of each students grades
11. Send this array to the statistics method
12. After this, calculate class statistics in the respective methods and print it out 
13. Make sure to print out each student’s grades as well after each run of the while loop




rough outline of the main:

#include <string>
#include <iostream>
#include “header.h”
Using namespace std;

Int main () {
String input = “”;

while(input.ignoreCase() != “exit”) {
Cout << “Enter a number for what you would like to do: \n 1. Enter Key\n 2. Enter Test\n 3. Grade Current Tests\n 4. Calculate Statistics\n 5. Omit a Question\n 6. Add a Curve\n 7. Print Grades and Statistics\n exit”;

Cin >> input;

Switch (input) {
Case “1”: //key
//ask for number of questions, assignment name, and send the data in the //file they choose to the key method/variable in the assignment class
Break;

Case “2”: //enter tests
    //enter the name of the test files
    //add the new test file to an array of all of the tests
    //send the values of each line of a test file to an array of chars
Break;

Case “3”: //grader
//go through the array of tests, pull the values from the test object (the //lines from the test file) and check each answer
//send the overall grade to a new array, would also need a binary way to //say whether a specific answer is right or wrong
Break;

Case “4”: //calculator
//add up the values of the int array of grades and find a high, mean, low, //median, percentiles, etc.
Break;

Case “5”: //omitter
//this should be able to ignore a specific questions weight on a grade, //ideally not by just deleting the index at that point on the key/tests, then //send the tests back through the grader code above
Break;

Case “6”: //curver
//ask for what you want the median/mean/percentiles you want the test to //be at. Then add points to all the tests (every indices in the array) //accordingly
Break;

Case “7”: //printer
//call all the .print methods for the class functions or just cout with pointers //and arrays
Break;
}
}
}
