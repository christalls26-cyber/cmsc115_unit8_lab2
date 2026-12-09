# Reflection – AI Number Program Lab

##  Student Name:
 Keon Morris

##  GitHub Repository Link:
https://github.com/christalls26-cyber/cmsc115_unit8_lab2

## Iteration 1

## What the AI code does:
- The AI-generated code adds all the integers in the array and returns the total.

## Tests passed/failed:
- One test passed and three tests failed. The method returned the sum instead of the largest integer.

## What surprised you:
- I was surprised that the AI generated code that compiled successfully but did not return the expected results. This showed me the importance of providing clear and specific instructions to AI.

## Commit message:
- Iteration 1: AI-generated implementation

---

## Iteration 2

## What changed:
- The method was changed from calculating the sum of the array to finding and returning the largest integer.

## What improved:
- Three out of four tests passed compared to only one test passing in the first iteration. The method now correctly finds the largest value in a nonempty array.

## What still failed and why:
- The empty array test failed because the method attempts to access the first element of an array that contains no elements. This caused an ArrayIndexOutOfBoundsException.

## Commit message:
- Iteration 2: largest value implementation

---

## Iteration 3

## Final behavior:
- The method returns the largest integer in an array. If the array is empty, it returns Integer.MIN_VALUE. All four JUnit tests passed.

## What was fixed:
- I added a condition to check whether the array is empty before accessing the first element. This prevented the ArrayIndexOutOfBoundsException

## What you learned:
- I learned that handling special cases is important when writing code. I also learned how specific AI prompts and JUnit tests can help improve a program through multiple iterations

## Commit message:
- Iteration 3: final version passing all tests

---

## Final Reflection

- How did AI responses change across prompts?
- The AI responses became more accurate as the prompts became more specific. The first response calculated the sum, the second found the largest integer, and the final response handled empty arrays correctly.

- How did testing affect your changes?
- JUnit testing helped me identify errors and determine what needed to be improved. Each iteration increased the number of passing tests until all four tests passed.

- What did version control help you understand?
- Version control helped me understand how to track changes, document my progress, and maintain different versions of my code. Git commits allowed me to see how the program improved throughout each iteration.