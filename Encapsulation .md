# 🐍 Python OOP: Encapsulation with Private Members

## 🎯 AIM

To implement **Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.

---

## 🧠 ALGORITHM

1. **Define the Class**:
   - Create a class `Rectangle` with two private attributes: `__length` and `__breadth`.

2. **Initialize Variables**:
   - Use the `__init__()` constructor to set initial values for `__length` and `__breadth`.

3. **Print Values**:
   - Display the private variables from within the class to demonstrate access.

4. **Instantiate the Object**:
   - Create an object of the `Rectangle` class to trigger the constructor.

---

## 💻 Program

```python
class Rectangle:
    def __init__(self, length=5, breadth=3):
        self.__length = length
        self.__breadth = breadth

    def display(self):
        print("Length:", self.__length)
        print("Breadth:", self.__breadth)


rect = Rectangle()
rect.display()
```

## Output

<img width="1345" height="165" alt="image" src="https://github.com/user-attachments/assets/4059dc02-c146-4c87-b8fa-e33c30302d08" />


## Result
The Python program implementing encapsulation with the private attributes `__length` and `__breadth` was executed successfully. The constructor set the values, and the `display` method accessed them from inside the class, showing Length: 5 and Breadth: 3.
