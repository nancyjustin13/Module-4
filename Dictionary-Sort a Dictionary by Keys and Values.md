# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
```
d = {'b': 3, 'a': 2, 'c': 1}

print("Original Dictionary:", d)

a = dict(sorted(d.items()))
print("Sorted by Keys:", a)

b = dict(sorted(d.items(), key=lambda item: item[1]))
print("Sorted by Values:", b)
```

## Sample Output
<img width="392" height="97" alt="image" src="https://github.com/user-attachments/assets/9e65960c-30df-4d95-80ec-680cac718169" />

## Result
Thus, the Python program to sort a dictionary alphabetically by keys and values was successfully executed.
