## Q1
### a) Define an algorithm. Explain its properties. 
- An algorithm is a finite sequential unambiguous step by step procedure from which a problem is solved and the task is fulfilled. Algorithm helps by providing a simplified instructions to reach to the end of the result.
- Some of its properties are as follows:
1. Finiteness: This indicates that the problem must be completed after the execution of the finite number of instructions.
2. Definiteness: Each step the algorithm must be unambiguous and precisely defined.
3. Input: An algorithm has zero or more inputs.
4. Output: An algorithm has one or more outputs.
5. Efficiency: An algorithm can be determined as efficient if it's running time is polynomial. 
6. Feasibility: It must be able to perform each instructions.
### b) Consider a problem in people’s daily life which has been solved by an algorithm. Explain the problem and the algorithm used to solve the problem. 
- There are so many examples of daily life problems that has been solved by the algorithm. For example the simple problem of how to do a skin routine can be solved with sequential order of instructions to get a glowy and healthy skin. 
- Algorithm
1. Start
2. Take 1 or 2 pumps of cleanser on your hand and apply to your face gently.
3. Wash your face with water nicely.
4. Take 2 to 3 drops of toner on your hand and apply by tapping motion all around your face.
5. Take 2 to 3 drops of serum on your hand and gently massage all around your face.
6. Take a small amount of moisturiser on your hand and apply to your face.
7. Take a small amount of sunscreen on your hand and apply to your face.
8. Stop
## Q2
## Consider the following addition problem: Given an integer list (an array) of size n, we want to add up all numbers in the list and display the result. 
### (a) Define an instance of a problem in general.
- An instance of a problem is obtained by specifying particular values for all the problem parameters.
### (b) Specify two different instances of the addition problem defined above. 
- Let's take the first instance which has size 5 with array list of 1 3 6 8 9
- Let's take the second instance which has the size of 7 with array list of 2 6 8 4 5 3 1
### (c) What is the solution for each instance in part (b).
- The solution for first instance of size 5 is 27.
- The solution for the second instance of size 7 is 29.
## Q3.
### (a) Given an integer list (an array) of size n, write an algorithm in C++/Java that adds up all values in the list and displays the result of the summation on screen.
Algorithm of c++.
1. start
2. Write a function that takes array and the size of array n as a parameter.
3. declare and initialize the integer sum as zero.
4. Use for loop to iterate through all the elements from i = 0 to i>n and i++. 
5. Add all of them to sum.
6. Return the total sum.
7. stop.
### (b) Count the number of basic operations in your algorithm. Explain and show all your work (Do similar to what we had for linear search in the video lectures). Write the function f(n) expressing the time complexity of your algorithm correspondingly.
- following is the c++ code for this operation
### int sum(int arr[], int n) ----> c1
### {
    int sum = 0;------> c2 
    for (int i = 0 (c3); i < n (c4); i++ (c5))
    sum += arr[i];---->c6
    return sum;---->c7
### }
- cost.       Times
- c1.          1
- c2.          1
- c3.          1
- c4.          n+1
- c5.          n
- c6.          n
- c7.          1
- f(n) = (c4+c5+c6)n + c1+c2+c3+c4+c7 = C.n +C'
- here the smaller factor is ignorable as n grows faster so, the worse case complexity is O(n). 
Since, the whole list of integers needs to be added to give a summation of the result so that means it must go through all the numbers which gives both best and worse time complexity of O(n). 

   