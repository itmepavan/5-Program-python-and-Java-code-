✅ *Programming Basics – Part 5* 📚🧠
  
✅ *Lists / Arrays*  

➊ *What is a List/Array?*  
A list or array is a *collection of elements* stored in a single variable.

➋ *How to Create a List/Array*

📍 *Python*  
```python
fruits = ["apple", "banana", "cherry"]
```

📍 *Java*  
```java
String[] fruits = {"apple", "banana", "cherry"};
```

➌ *Access Elements*

📍 All Languages  
`fruits[0]` → *"apple"*

➍ *Change Value*

📍 *Python:* `fruits[1] = "mango"`  
📍 *Java:* `fruits[1] = "mango";`  `

➎ *Loop Through List/Array*

📍 *Python*  
```python
for fruit in fruits:
    print(fruit)
```

📍 *Java*  
```java
for(String fruit : fruits) {
    System.out.println(fruit);
}
```

➏ *Length of List/Array*

📍 *Python:* `len(fruits)`  
📍 *Java:* `fruits.length`  

➐ *Add Element (Python Only)*  
```python
fruits.append("grape")
```

✅ *Why Do We Need Lists/Arrays?*

Imagine you want to store the marks of 5 students:

Without a list:
```python
mark1 = 85
mark2 = 90
mark3 = 78
mark4 = 92
mark5 = 88
```

This becomes messy and hard to manage.

With a *list*:
```python
marks = [85, 90, 78, 92, 88]
```

Now you can:
- Access any mark: `marks[2]` → 78  
- Loop through all marks:  
  ```python
  for m in marks:
      print(m)
  ```
- Find average, max, etc. easily.


✅ *Where Are Lists/Arrays Used?*

1. *Store multiple values in one place*  
   Like names, marks, tasks, products, etc.

2. *Loop through data*  
   Example: Show all items in your shopping cart.

3. *Dynamic operations*  
   Add/remove/search items anytime.

4. *Real-world examples:*  
   - Music playlist  
   - Cart items in an app  
   - Scores in a game  
   - Sensor data in robotics

