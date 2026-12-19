# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program

<img width="597" height="266" alt="image" src="https://github.com/user-attachments/assets/308ec03d-2e1d-487f-84eb-896f6d804ce8" />

## Output

<img width="401" height="128" alt="image" src="https://github.com/user-attachments/assets/0f25c848-68c8-4775-99cf-7b5d37324a6f" />


## Result

Thus the code is written and executed successfully
