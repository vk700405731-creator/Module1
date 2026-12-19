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
~~~python
# Program to create a complex number from two integers
# and display its real and imaginary parts

def get_integer(prompt):
    """Reads an integer from the user with validation."""
    while True:
        try:
            return int(input(prompt))
        except ValueError:
            print("❌ Invalid input. Please enter an integer.")

def main():
    # Step 1: Read real part
    a = get_integer("Enter the real part (integer): ")

    # Step 2: Read imaginary part
    b = get_integer("Enter the imaginary part (integer): ")

    # Step 3: Create complex number
    x = complex(a, b)

    # Step 4: Display results
    print("\n✅ Complex number:", x)
    print("📌 Real part:", x.real)
    print("📌 Imaginary part:", x.imag)

if __name__ == "__main__":
    main()
~~~

## Output
<img width="472" height="277" alt="image" src="https://github.com/user-attachments/assets/d72be1b1-3117-4b61-8c0a-7058e8e0d65e" />

## Result
a Python program that reads two integers, creates a complex number using them, and then prints the complex number along with its real and imaginary parts.
