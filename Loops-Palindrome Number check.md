## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
    - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program

num = int(input("Enter an integer: "))

if num < 0:

   print(f"{num} is not a palindrome.")
   
else:

   original = num
    
 reversed_num = 0

 while num > 0:
 
   digit = num % 10
        
 reversed_num = reversed_num * 10 + digit
        
  num //= 10

  if original == reversed_num:
    
   print(f"{original} is a palindrome.")
        
 else:
    
 print(f"{original} is not a palindrome.")


## Output

Enter an integer: 1221

1221 is a palindrome.

## Result

The program reversed the digits of 1221 using a while loop (digit = num % 10, reversed_num = reversed_num * 10 + digit, num //= 10) to get 1221, matched it with original, and printed that 1221 is a palindrome (whereas 123 reverses to 321 and is not a palindrome).
