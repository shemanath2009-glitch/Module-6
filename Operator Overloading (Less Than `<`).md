# 🐍 Python OOP: Operator Overloading (Less Than `<`)

## 🎯 AIM

To write a Python program that demonstrates **operator overloading** by overloading the **less than (`<`)** operator using a custom class.

---

## 🧠 ALGORITHM

1. **Create Class `A`**:
   - Define the `__init__()` method to initialize the object with a value `a`.

2. **Overload the `<` Operator**:
   - Define the `__lt__()` method with logic:
     - If `self.a < o.a`, return `"ob1 is less than ob2"`
     - Else, return `"ob2 is less than ob1"`

3. **Create Objects**:
   - Instantiate two objects `ob1` and `ob2` with values.

4. **Use `<` Operator**:
   - Use `print(ob1 < ob2)` to trigger the overloaded behavior.

---

## 💻 Program

```python
class A:
    def __init__(self, a):
        self.a = a

    def __lt__(self, o):
        if self.a < o.a:
            return "ob1 is less than ob2"
        else:
            return "ob2 is less than ob1"


ob1 = A(5)
ob2 = A(10)

print(ob1 < ob2)
```

## Output

<img width="1342" height="125" alt="image" src="https://github.com/user-attachments/assets/c2a3acdd-a848-4b36-97c4-133098832870" />


## Result
The Python program demonstrating operator overloading of the `<` operator was executed successfully. The `__lt__` method was called when `ob1 < ob2` was evaluated. Since 5 is less than 10, the method returned "ob1 is less than ob2", which was printed.
