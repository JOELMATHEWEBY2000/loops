# Python Loops and Control Flow – Practical Exercises

## Project Overview

This project contains beginner-friendly Python programming exercises covering loops, conditional statements, exception handling, list operations, and control flow.

The exercises are implemented step by step using practical real-world examples such as order management, discount calculations, tax calculations, and daily sales tracking.

## Technologies Used

- Python 3.x
- VS Code
- Git and GitHub

---

# Exercise 1: Read Order Amount Using input()

### Objective
Read an integer order amount from the user using `input()`.

### Code

```python
# Read order amount from user
order_amount = int(input("Enter order amount: "))

# Display order amount
print("Order Amount:", order_amount)
```

### Example Output

```text
Enter order amount: 1500
Order Amount: 1500
```

---

# Exercise 2: Apply Discount Based on Order Amount

### Objective
Apply different discount rates depending on the order amount.

### Discount Conditions

| Order Amount | Discount |
|---|---:|
| 2000 or above | 15% |
| 1500–1999 | 10% |
| 1000–1499 | 7% |
| Below 1000 | 0% |

### Code

```python
# Read order amount
order_amount = int(input("Enter order amount: "))

# Apply discount
if order_amount >= 2000:
    discount_rate = 0.15
elif order_amount >= 1500:
    discount_rate = 0.10
elif order_amount >= 1000:
    discount_rate = 0.07
else:
    discount_rate = 0.0

# Calculate discount
discount_amount = order_amount * discount_rate

# Calculate final amount
final_amount = order_amount - discount_amount

# Display results
print("Order Amount:", order_amount)
print("Discount Rate:", discount_rate * 100, "%")
print("Discount Amount:", discount_amount)
print("Final Amount:", final_amount)
```

---

# Exercise 3: Handle Non-Numeric Input Using try-except

### Objective
Convert user input into an integer and handle invalid input using exception handling.

### Code

```python
# Read order amount
try:
    order_amount = int(input("Enter order amount: "))

except ValueError:
    print("Error: Please enter a valid numeric amount.")
    exit()

# Apply discount
if order_amount >= 2000:
    discount_rate = 0.15
elif order_amount >= 1500:
    discount_rate = 0.10
elif order_amount >= 1000:
    discount_rate = 0.07
else:
    discount_rate = 0.0

# Calculate discount
discount_amount = order_amount * discount_rate

# Calculate final amount
final_amount = order_amount - discount_amount

# Display results
print("Order Amount:", order_amount)
print("Discount Amount:", discount_amount)
print("Final Amount:", final_amount)
```

### Example Invalid Input

```text
Enter order amount: hello
Error: Please enter a valid numeric amount.
```

---

# Exercise 4: Add 5% Tax After Discount

### Objective
Calculate tax after applying the discount and display subtotal, tax, and final total.

### Calculation Flow

1. Calculate discount amount.
2. Subtract discount from order amount.
3. Calculate 5% tax on subtotal.
4. Add tax to subtotal.

### Code

```python
# Read order amount
try:
    order_amount = int(input("Enter order amount: "))
except ValueError:
    print("Invalid numeric input!")
    exit()

# Apply discount
if order_amount >= 2000:
    discount_rate = 0.15
elif order_amount >= 1500:
    discount_rate = 0.10
elif order_amount >= 1000:
    discount_rate = 0.07
else:
    discount_rate = 0.0

# Calculate discount
discount_amount = order_amount * discount_rate

# Calculate subtotal
subtotal = order_amount - discount_amount

# Calculate tax
tax_rate = 0.05
tax_amount = subtotal * tax_rate

# Calculate final total
final_total = subtotal + tax_amount

# Display bill
print("\n----- Order Summary -----")
print("Order Amount:", order_amount)
print("Discount:", discount_amount)
print("Subtotal:", subtotal)
print("Tax (5%):", tax_amount)
print("Final Total:", round(final_total, 2))
```

---

# Exercise 5: Process Multiple Orders Using For Loop

### Objective
Use a `for` loop to process multiple order amounts stored in a list and display a summary table.

### Code

```python
# List of orders
orders = [1200, 2500, 800, 1750, 3000]

# Tax rate
tax_rate = 0.05

# Display table header
print("-" * 55)
print(f"{'Order Amount':<15} {'Discount %':<15} {'Final Amount':<15}")
print("-" * 55)

# Iterate through orders
for order_amount in orders:

    # Apply discount
    if order_amount >= 2000:
        discount_rate = 0.15
    elif order_amount >= 1500:
        discount_rate = 0.10
    elif order_amount >= 1000:
        discount_rate = 0.07
    else:
        discount_rate = 0.0

    # Calculate discount
    discount_amount = order_amount * discount_rate

    # Calculate subtotal
    subtotal = order_amount - discount_amount

    # Calculate tax
    tax_amount = subtotal * tax_rate

    # Calculate final amount
    final_amount = subtotal + tax_amount

    # Display order summary
    print(f"{order_amount:<15} {discount_rate * 100:<15.0f} {final_amount:<15.2f}")

print("-" * 55)
```

### Expected Output

```text
-------------------------------------------------------
Order Amount    Discount %      Final Amount
-------------------------------------------------------
1200            7               1171.80
2500            15              2231.25
800             0               840.00
1750            10              1653.75
3000            15              2677.50
-------------------------------------------------------
```

---

# Exercise 6: Calculate Total Revenue After Discounts

### Objective
Use an accumulator variable to calculate total revenue after applying discounts.

### Code

```python
# List of orders
orders = [1200, 2500, 800, 1750, 3000]

# Initialize total revenue
total_revenue = 0

# Process each order
for order_amount in orders:

    # Apply discount
    if order_amount >= 2000:
        discount_rate = 0.15
    elif order_amount >= 1500:
        discount_rate = 0.10
    elif order_amount >= 1000:
        discount_rate = 0.07
    else:
        discount_rate = 0.0

    # Calculate discount
    discount_amount = order_amount * discount_rate

    # Calculate subtotal
    subtotal = order_amount - discount_amount

    # Accumulate revenue after discount
    total_revenue += subtotal

# Display total revenue
print("Total Revenue After Discounts:", round(total_revenue, 2))
```

### Expected Output

```text
Total Revenue After Discounts: 7905.0
```

Note: This calculation excludes tax.

---

# Exercise 7: Menu-Driven Order Management Using While Loop

### Objective
Create a menu-driven application that continues running until the user chooses to quit.

### Menu Options

| Choice | Action |
|---|---|
| 1 | Add order amount |
| 2 | Show all orders after applying discounts |
| q | Quit |

### Code

```python
# Initialize order list
orders = []

# Start menu loop
while True:

    # Display menu
    print("\n===== ORDER MANAGEMENT MENU =====")
    print("1 - Add Order Amount")
    print("2 - Show All Orders")
    print("q - Quit")

    # Get user choice
    choice = input("Choose an action: ").lower()

    # Add order
    if choice == "1":

        try:
            order_amount = int(input("Enter order amount: "))

            if order_amount <= 0:
                print("Order amount must be positive.")
                continue

            orders.append(order_amount)
            print("Order added successfully!")

        except ValueError:
            print("Please enter a valid numeric amount.")
            continue

    # Display orders
    elif choice == "2":

        if not orders:
            print("No orders available.")
            continue

        total_revenue = 0

        print("\nOrder Summary")
        print(f"{'Order Amount':<15} {'Discount %':<15} {'Final Amount':<15}")

        for order_amount in orders:

            if order_amount >= 2000:
                discount_rate = 0.15
            elif order_amount >= 1500:
                discount_rate = 0.10
            elif order_amount >= 1000:
                discount_rate = 0.07
            else:
                discount_rate = 0.0

            discount_amount = order_amount * discount_rate
            subtotal = order_amount - discount_amount

            tax_amount = subtotal * 0.05
            final_amount = subtotal + tax_amount

            total_revenue += final_amount

            print(
                f"{order_amount:<15} "
                f"{discount_rate * 100:<15.0f} "
                f"{final_amount:<15.2f}"
            )

        print("Total Revenue Including Tax:", round(total_revenue, 2))

    # Quit program
    elif choice == "q":
        print("Thank you! Exiting Order Management System.")
        break

    # Invalid choice
    else:
        print("Invalid choice! Please select 1, 2, or q.")
        continue
```

---

# Exercise 8: Daily Sales Processing Using For Loop, Break and Continue

### Objective
Process daily sales and calculate the running total.

Conditions:

- If sales equal `-1`, treat the data as corrupted and stop the loop using `break`.
- If sales equal `0`, skip that day using `continue`.
- If sales are positive, add them to total sales.
- Print the running total after every valid positive sales entry.
- Print the final total after the loop completes or stops.

### Code

```python
# Daily sales list
daily_sales = [200, 150, 0, 400, 50, -1, 300]

# Initialize total sales
total_sales = 0

# Iterate through daily sales
for sales in daily_sales:

    # Detect corrupted data
    if sales == -1:
        print("Corrupted data detected! Stopping the loop.")
        break

    # Skip zero sales
    if sales == 0:
        print("No sales today. Skipping this day.")
        continue

    # Add positive sales
    if sales > 0:
        total_sales += sales

    # Display running total
    print("Daily Sales:", sales)
    print("Running Total:", total_sales)

# Display final total outside the loop
print("\nFinal Total Sales:", total_sales)
```

### Expected Output

```text
Daily Sales: 200
Running Total: 200

Daily Sales: 150
Running Total: 350

No sales today. Skipping this day.

Daily Sales: 400
Running Total: 750

Daily Sales: 50
Running Total: 800

Corrupted data detected! Stopping the loop.

Final Total Sales: 800
```

---




# Conclusion

These exercises provide practical experience with Python loops and control flow using real-world order management and daily sales examples.

They form a foundation for learning Python full-stack development, problem-solving, and technical interviews.

**Author:** Python Programming Practice  
**Language:** Python