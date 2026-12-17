# 🧮 Datatypes-Complex Number Creation in Python

## 🎯 Aim
To write a Python program that reads two integers, creates a complex number using them, and then prints the complex number along with its real and imaginary parts.

## 🧠 Algorithm
1. Read an integer input from the user and assign it to the variable `a` (real part).
2. Read another integer input from the user and assign it to the variable `b` (imaginary part).
3. Create a complex number `x` using the `complex(a, b)` function.
4. Print the complex number `x`.
5. Print the real part of `x` using `x.real`.
6. Print the imaginary part of `x` using `x.imag`.

## 💻 Program
```
a = int(input("Enter the real part: "))
b = int(input("Enter the imaginary part: "))

x = complex(a, b)

print(x)
print(x.real)
print(x.imag)
```

## Output
<img width="869" height="165" alt="image" src="https://github.com/user-attachments/assets/8f968c54-57c6-4137-b132-c8f91b38de68" />

## Result
Thus, the Python program to read two integers, create a complex number using complex(a, b), and print the complex number along with its real (x.real) and imaginary (x.imag) parts was successfully executed and verified.
