### Introduction:

### Title : Basics of Python

### Question 1:
Input the string “Python” as a list of characters from console, delete at least 2 characters, reverse the resultant          string and print it.

Solution steps:
1. replaced first three characters of a input string using indexes values and then reversed it.

    strValue = input('enter string:')

print(strValue.replace(strValue[0:3],"")[::-1])

### Question 2:
–Take two numbers from user and perform arithmetic operations on them.

Solution steps:
1. User will be giving two input numbers for the addition
2. Using + operator, the sum will be computed and shown in the console.
3. Handled exception if user enters any other character apart from integer, console shows a message saying enter only integer.

num1 = input('enter first number for additon:')

num2 = input('enter second number for additon:')

try:

 fNum = int(num1)

 sNum = int(num2)

 print('sum is :' + str(fNum + sNum))

except ValueError:

 print('Please enter an integer')

### Question 3:
 Write a program that accepts a sentence and replace each occurrence of ‘python’ with ‘pythons’ without using regex

Solution steps:
1. Taken input sentence from user and used replace method to replace the occurrence of "python" with "pythons"

inputString = input('enter a sentense:')

print(inputString.replace('python','pythons'))

![](https://github.com/JagadeeshMaroju/Python/blob/master/ICP_1/Documentation/Screenshot.png)