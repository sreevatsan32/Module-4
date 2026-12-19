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
d = {'banana': 3, 'apple': 4, 'cherry': 2}

keys_sorted = dict(sorted(d.items()))
values_sorted = dict(sorted(d.items(), key=lambda item: item[1]))

print("Original dictionary:", d)
print("Sorted by keys:", keys_sorted)
print("Sorted by values:", values_sorted)
```

## Sample Output
```
Original dictionary: {'banana': 3, 'apple': 4, 'cherry': 2}
Sorted by keys: {'apple': 4, 'banana': 3, 'cherry': 2}
Sorted by values: {'cherry': 2, 'banana': 3, 'apple': 4}
```

## Result
Hence the program sorts the dictionary alphabetically by keys and by values and displays the original and sorted dictionaries.

