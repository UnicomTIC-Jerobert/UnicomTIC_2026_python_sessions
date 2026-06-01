### **Activity 1: Environment Setup & The First Code (Topics 1, 2, 3)**
**Task:** 
1. Open your chosen Python editor.
2. Write a program that prints "Hello, World!".
3. Add a second line that prints your name and your excitement about learning Python.

**Answer / Code:**
```python
# Activity 1: Hello World
print("Hello, World!")
print("My name is Alex, and I am excited to learn Python today!")
```

---

### **Activity 2: Personal Profile & Addition Calculator (Topics 4, 5, 6)**
**Task:**
Write a program that asks the user for their name, their age, and two numbers they want to add together. The program should greet them by name, display their age, and show the result of the addition.
*(Hint: Remember that `input()` always takes data as a string, so you will need to convert the numbers to integers or floats!)*

**Answer / Code:**
```python
# Activity 2: User Input, Variables, and Addition
name = input("Enter your name: ")
age = input("Enter your age: ")

# Getting numbers and converting them to integers
num1 = int(input("Enter the first number: "))
num2 = int(input("Enter the second number: "))

total = num1 + num2

print("\n--- Profile & Calculation ---")
print("Hello", name, "!")
print("You are", age, "years old.")
print("The sum of", num1, "and", num2, "is:", total)
```

---

### **Activity 3: Temperature Converter (Topic 7)**
**Task:**
Write a program that asks the user for a temperature in Celsius. Convert this temperature to Fahrenheit and print the result. 
*Formula:* `Fahrenheit = (Celsius * 9/5) + 32`

**Answer / Code:**
```python
# Activity 3: Temperature Converter
celsius = float(input("Enter temperature in Celsius: "))

# Applying the formula
fahrenheit = (celsius * 9/5) + 32

print(celsius, "degrees Celsius is equal to", fahrenheit, "degrees Fahrenheit.")
```

---

### **Activity 4: Flowchart & BMI Calculator with Conditions (Topics 8, 9, 10)**
**Task Part 1 (Flowchart - Paper Activity):**
Before coding, take a piece of paper and draw a flowchart for the BMI calculator. 
*Start -> Input Weight & Height -> Calculate BMI -> Check Condition (BMI < 18.5?) -> Print Category -> End.*

**Task Part 2 (Coding):**
Write a program that asks the user for their weight (in kg) and height (in meters). Calculate their BMI. Use `if-elif-else` statements to tell them their health category.
*   Formula: `BMI = weight / (height * height)`
*   Under 18.5: Underweight
*   18.5 to 24.9: Normal weight
*   25 to 29.9: Overweight
*   30 or greater: Obese

**Answer / Code:**
```python
# Activity 4: BMI Calculator with If Conditions
weight = float(input("Enter your weight in kg: "))
height = float(input("Enter your height in meters (e.g., 1.75): "))

# Calculating BMI
bmi = weight / (height * height)

print("Your BMI is:", round(bmi, 2))

# Checking conditions
if bmi < 18.5:
    print("Category: Underweight")
elif bmi >= 18.5 and bmi < 25:
    print("Category: Normal weight")
elif bmi >= 25 and bmi < 30:
    print("Category: Overweight")
else:
    print("Category: Obese")
```

---

### **Activity 5: Multiplication Table Generator (Topic 11, 12)**
**Task:**
Write a program that asks the user for a number. Use a `for` loop to generate and print the multiplication table for that number from 1 to 10.

**Answer / Code:**
```python
# Activity 5: Looping - Multiplication Table
number = int(input("Enter a number to see its multiplication table: "))

print("\n--- Multiplication Table for", number, "---")

# Looping from 1 to 10
for i in range(1, 11):
    result = number * i
    print(number, "x", i, "=", result)
```

---

### **Activity 6: Star Pattern Printing (Topic 13)**
**Task:**
Use a loop to print a right-angled triangle pattern made of stars (`*`). Ask the user how many rows they want the triangle to be.

**Answer / Code (Method 1: The Pythonic Way):**
```python
# Activity 6: Star Pattern Printing
rows = int(input("Enter the number of rows for your star pattern: "))

for i in range(1, rows + 1):
    # In Python, you can multiply a string to repeat it!
    print("*" * i)
```

**Alternative Answer / Code (Method 2: Nested Loops - Better for explaining raw logic):**
```python
# Activity 6: Star Pattern using Nested Loops
rows = int(input("Enter the number of rows for your star pattern: "))

for i in range(1, rows + 1):     # Outer loop handles the rows
    for j in range(1, i + 1):    # Inner loop handles the columns/stars
        print("*", end="")       # end="" prevents moving to a new line
    print()                      # Moves to the next line after inner loop finishes
```

---

### **Bonus Challenge (If time permits): The "All-in-One" Menu**
**Task:** Combine what you've learned! Create a `while` loop that acts as a main menu. Ask the user to type `1` for Calculator, `2` for Temp Converter, or `3` to Quit. 

**Answer / Code:**
```python
while True:
    print("\n--- Main Menu ---")
    print("1. Addition Calculator")
    print("2. Temperature Converter")
    print("3. Quit")
    
    choice = input("Enter your choice (1/2/3): ")
    
    if choice == '1':
        n1 = int(input("Number 1: "))
        n2 = int(input("Number 2: "))
        print("Result:", n1 + n2)
    elif choice == '2':
        c = float(input("Celsius: "))
        print("Fahrenheit:", (c * 9/5) + 32)
    elif choice == '3':
        print("Goodbye!")
        break # Exits the loop
    else:
        print("Invalid choice. Please try again.")
```

### **Activity 7: Geometry Calculator (Area & Perimeter)**
**Task:**
Write a program that asks the user to choose a shape: a **Rectangle** or a **Circle**. 
* If they choose Rectangle, ask for the length and width, then calculate and print the Area and Perimeter.
* If they choose Circle, ask for the radius, then calculate and print the Area and Circumference (use `3.14` for Pi).

**Answer / Code:**
```python
# Activity 7: Area and Perimeter Calculations
print("Which shape do you want to calculate?")
print("1. Rectangle")
print("2. Circle")

choice = input("Enter 1 or 2: ")

if choice == '1':
    length = float(input("Enter the length: "))
    width = float(input("Enter the width: "))
    
    area = length * width
    perimeter = 2 * (length + width)
    
    print("\n--- Rectangle Results ---")
    print("Area:", area)
    print("Perimeter:", perimeter)

elif choice == '2':
    radius = float(input("Enter the radius: "))
    pi = 3.14159
    
    area = pi * (radius * radius) # or radius ** 2
    circumference = 2 * pi * radius
    
    print("\n--- Circle Results ---")
    print("Area:", round(area, 2))
    print("Circumference:", round(circumference, 2))

else:
    print("Invalid choice!")
```

---

### **Activity 8: Simple Interest Calculator (Formula-based)**
**Task:**
Write a program that calculates Simple Interest. Ask the user for the **Principal amount** (starting money), the **Interest Rate** (as a percentage), and the **Time** (in years). 
* *Formula:* `Simple Interest = (Principal * Rate * Time) / 100`
* Print the interest earned and the total final amount.

**Answer / Code:**
```python
# Activity 8: Simple Interest Formula
principal = float(input("Enter the principal amount (e.g., 1000): "))
rate = float(input("Enter the annual interest rate (e.g., 5 for 5%): "))
time = float(input("Enter the time in years: "))

# Calculate simple interest
interest = (principal * rate * time) / 100
total_amount = principal + interest

print("\n--- Simple Interest Results ---")
print("Interest Earned: $", round(interest, 2))
print("Total Amount after", time, "years: $", round(total_amount, 2))
```

---

### **Activity 9: Compound Interest (Using Loops)**
**Task:**
Instead of using a complex math formula, we will calculate Compound Interest using a `for` loop to simulate time passing. 
Ask the user for the **Principal**, **Rate**, and **Time** (in years). Use a loop to calculate the interest *year by year*, adding the interest to the principal at the end of each year. Print the balance at the end of each year.

*This is a great exercise to show how variables can be updated inside a loop!*

**Answer / Code:**
```python
# Activity 9: Compound Interest using Loops
balance = float(input("Enter the starting principal amount: "))
rate = float(input("Enter the annual interest rate (e.g., 5 for 5%): "))
years = int(input("Enter the number of years: "))

print("\n--- Year-by-Year Growth ---")

for year in range(1, years + 1):
    # Calculate interest for just this year
    yearly_interest = balance * (rate / 100)
    
    # Add interest to the balance (Compounding!)
    balance = balance + yearly_interest
    
    # Print the result for the current year
    print("End of Year", year, "- New Balance: $", round(balance, 2))

print("\nFinal Amount after", years, "years: $", round(balance, 2))
```

---

### **Activity 10: Advanced Star Pattern Printing**
**Task:**
Write three separate small loops to print different types of star patterns based on a number of rows provided by the user.
1. **A Square Pattern** (e.g., 5x5 stars)
2. **An Inverted Right-Angled Triangle** (Starts with 5 stars, ends with 1)
3. **A Pyramid Pattern** (Centered stars)

**Answer / Code:**
```python
# Activity 10: Different Star Patterns
rows = int(input("Enter the number of rows: "))

print("\n--- 1. Square Pattern ---")
for i in range(rows):
    # Prints a row of stars equal to the number of rows
    print("*" * rows)

print("\n--- 2. Inverted Right-Angled Triangle ---")
# Loop counts backwards (e.g., from 5 down to 1)
# range(start, stop, step)
for i in range(rows, 0, -1):
    print("*" * i)

print("\n--- 3. Pyramid Pattern ---")
for i in range(1, rows + 1):
    # Calculate how many spaces we need before the stars
    spaces = " " * (rows - i)
    
    # Calculate how many stars we need (odd numbers: 1, 3, 5, 7...)
    stars = "*" * (2 * i - 1)
    
    # Print spaces followed by stars
    print(spaces + stars)
```

### **Alternative for Pattern 3 (If String Multiplication is too confusing):**
If you want the students to practice **nested loops** strictly without using Python's `*` string multiplication shortcut, here is how you do the Pyramid:

```python
print("\n--- 3. Pyramid Pattern (Nested Loops) ---")
for i in range(1, rows + 1):
    
    # Inner loop 1: Print spaces
    for j in range(rows - i):
        print(" ", end="")
        
    # Inner loop 2: Print stars
    for k in range(2 * i - 1):
        print("*", end="")
        
    # Move to the next line after finishing the row
    print()
```
