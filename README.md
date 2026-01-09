# Laundry Folding Simulator

## Task

Imagine you're creating a program to simulate folding laundry.

Write a Python script that uses a `while` loop to simulate folding five (5) shirts. Your code should:

* Initialize a variable to keep track of the number of shirts folded.
* Use a `while` loop to "fold" shirts until 5 are folded.
* Print a message for each shirt folded.
* Print a final message when all shirts are folded.

## Implementation

```python
# laundry-folding-simulator.py

current_shirts_folded = 0
number_shirts_folded_goal = 5

while current_shirts_folded < number_shirts_folded_goal:
    current_shirts_folded += 1
    print(f'{current_shirts_folded} shirts folded!')

print(f'Congrats! 🎉 🥳 -- You have reached your shirt folding goal!')
```

### A brief explanation of the implementation choices

I created two variables (current_shirts_folded and number_shirts_folded_goal) to store the values used in the while loop. This makes it easy to adjust the goal or the starting count without modifying the loop logic itself. Avoiding hardcoded values ensures the code is more readable and maintainable for other developers.