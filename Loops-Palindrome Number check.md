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
```
num = int(input("Enter a number: "))

temp = num
rev = 0

while temp > 0:
    rev = (10 * rev) + temp % 10
    temp = temp // 10

if rev == num:
    print("Palindrome")
else:
    print("Not a Palindrome")
```
## Output
<img width="192" height="62" alt="image" src="https://github.com/user-attachments/assets/c16b6498-fe14-4e48-9288-916c72577cb1" />
<br>
<img width="212" height="68" alt="image" src="https://github.com/user-attachments/assets/011ef1af-8e63-405e-a4f7-d8434af9f6c4" />

## Result
Thus, the Python program to check whether a given number is a palindrome using a while loop was successfully executed and verified.
