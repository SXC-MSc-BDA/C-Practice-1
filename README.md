### Problem 1: ATM PIN Verification & Withdrawal System
Write a C++ program that simulates an ATM interface with the following requirements:
* Set a fixed 4-digit PIN (e.g., `4321`) and an initial account balance of `$5000.0`.
* Give the user a maximum of **3 attempts** to enter the correct PIN. After each failed attempt, display how many attempts remain. If all 3 attempts fail, display a card-blocked message and terminate the program.
* Once authenticated, display a repeating menu until the user chooses to exit:
  1. **Check Balance:** Display the current balance.
  2. **Withdraw:** Prompt for a withdrawal amount. Reject amounts that are zero, negative, or greater than the available balance with appropriate error messages; otherwise, deduct the amount and print the new balance.
  3. **Exit:** End the session with a goodbye message.

---

### Problem 2: Number Guessing Game with Proximity Hints
Write a C++ program for an interactive number guessing game:
* Generate a random secret number between **1 and 100**.
* Repeatedly prompt the user to guess the number until they guess correctly, keeping track of the total number of valid attempts.
* If the guess is outside the `1–100` range, warn the user and ask again without ending the game.
* For every incorrect guess, tell the user whether their guess is **Too high** or **Too low**, followed by a proximity hint based on the absolute difference between the guess and the secret number:
  * Difference of `5` or less: **Scorching hot!**
  * Difference of `6` to `15`: **Warm**
  * Difference greater than `15`: **Cold**
* Once guessed correctly, congratulate the user and display how many tries it took.

---

### Problem 3: Smart Classroom Grade Analyzer
Write a C++ program that processes exam marks for a class:
* Ask the user for the total number of students (`N`).
* Loop through each student to read their exam score (out of 100). If a score is less than `0` or greater than `100`, repeatedly prompt the user until a valid score is entered.
* Track and compute:
  * Total number of students who **passed** (score of `40` or higher) and **failed** (below `40`).
  * The **highest score** in the class.
  * The **class average**.
* After all scores are entered, print a summary report and classify the class performance based on the average:
  * `75` or above: **Distinction Class**
  * `50` to `74.99`: **Average Performance**
  * Below `50`: **Needs Improvement**
