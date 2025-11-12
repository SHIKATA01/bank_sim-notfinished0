# Bank Simulator (Console App)

A simple C# console banking simulator that allows users to perform basic transactions such as withdrawing, depositing, and checking their balance. The program includes input validation to prevent invalid or negative entries.

---

## Features

- Menu system with three main options:
  - Withdraw (`w`)
  - Deposit (`d`)
  - Show balance (`b`)
- Input validation:
  - Prevents entering numbers where text is expected
  - Rejects negative numbers for money operations
  - Displays clear error messages for invalid input
- Continuous loop that keeps running until the user chooses to exit (`y`)
- Console clearing for a cleaner user experience

---

## How It Works

1. The program displays a welcome message and a list of available transaction options.
2. The user enters their choice (`w`, `d`, or `b`).  
   - If a number is entered, the program displays an error and asks again.
3. The user provides an initial balance.
4. Depending on the user’s choice:
   - **Withdraw:** Subtracts an entered amount from the balance.
   - **Deposit:** Adds an entered amount to the balance.
   - **Show balance:** Displays the current balance.
5. After completing an action, the program asks whether the user wants to exit.

---

## Example Output

Welcome to this bank sim
What type of transaction would you like to do?
---options----
Withdraw(w)
Deposit(d)
Show balance(b)
Enter your choice
Enter something: w
Good choice
Please enter your initial balance:
Enter a number: 1000
You entered: 1000
you chose withdraw
Enter a number: 300
You entered: 300
your new balance is: 700
do you want to exit? y/n


---

## Concepts Used

- `while` loops  
- `switch` statements  
- Conditional logic (`if`, `else`)  
- `Console.ReadLine()` and `Console.WriteLine()`  
- `int.TryParse()` for safe number conversion  
- Program control flow and validation

---

## Possible Improvements

- Keep the balance between transactions instead of resetting each time  
- Support uppercase input (`W`, `D`, `B`)  
- Add better formatting for balance (e.g., currency)  
- Include error handling for large inputs or invalid states
