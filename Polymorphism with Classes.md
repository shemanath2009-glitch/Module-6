# 🐍 Python OOP: Polymorphism with Classes

## 🎯 AIM

To create two specific classes — `Beans` and `Mango`. Then, create a **generic function** that can accept any object and determine its **type** (Fruit or Vegetable) and **color**, using polymorphism.

---

## 🧠 ALGORITHM

1. **Create Class `Beans`**:
   - Define `type()` method that prints `"Vegetable"`.
   - Define `color()` method that prints `"Green"`.

2. **Create Class `Mango`**:
   - Define `type()` method that prints `"Fruit"`.
   - Define `color()` method that prints `"Yellow"`.

3. **Define Generic Function `func(obj)`**:
   - Call `obj.type()` and `obj.color()` — this works with both `Beans` and `Mango` objects, showcasing **polymorphism**.

4. **Create Objects**:
   - Instantiate `Beans` and `Mango`.
   - Pass them to `func()` and execute the program.

---

## 💻 Program

```python
class Beans:
    def type(self):
        print("Vegetable")

    def color(self):
        print("Green")


class Mango:
    def type(self):
        print("Fruit")

    def color(self):
        print("Yellow")


def func(obj):
    obj.type()
    obj.color()


b = Beans()
m = Mango()

func(b)
func(m)
```

## Output
<img width="1347" height="191" alt="image" src="https://github.com/user-attachments/assets/253cfe7a-ebf5-455e-a212-8c264f916052" />

## Result
The Python program demonstrating polymorphism was executed successfully. The generic function `func` accepted a `Beans` object and a `Mango` object and called their `type` and `color` methods without knowing the class in advance. For Beans, the output was Vegetable and Green, and for Mango, the output was Fruit and Yellow.
