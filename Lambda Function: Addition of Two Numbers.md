# Lambda Function in Python: Addition of Two Numbers

## 🎯 Aim
To write a Python program that defines a **lambda function** which takes two arguments `a` and `b`, and returns their sum.

## 🧠 Algorithm
1. Get two integer inputs from the user.
2. Use a **lambda function** to define a function `f` that returns `a + b`.
3. Call the function with the user inputs and print the result.

## 🧾 Program

add = lambda a, b: a + b

num1 = int(input("Enter first number: "))

num2 = int(input("Enter second number: "))

total = add(num1, num2)

print("Sum:", total)


## Output

Enter first number: 12

Enter second number: 8

Sum: 20


## Result
The program created an anonymous function lambda a, b: a + b, assigned it to add, computed 12 + 8 = 20 for the given inputs, and printed the sum.
