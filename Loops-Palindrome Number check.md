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
    print(num, "is a palindrome.")
else:
    print(num, "is not a palindrome.")
```
## Output

<img width="1431" height="498" alt="{546E7508-42F3-40A8-B0D9-01DD89F85922}" src="https://github.com/user-attachments/assets/7125a55e-c9cc-4fef-b75d-184e5b2ea43a" />

<img width="1487" height="558" alt="{63625125-63DA-4F64-8EA6-206A7BB35B1C}" src="https://github.com/user-attachments/assets/2c4172d1-091e-4444-bc95-ace97eba7827" />


## Result
Thus, the Python program to check whether a given number is a palindrome was successfully executed, and the output was verified.
