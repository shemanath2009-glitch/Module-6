# 🐍 Python OOP: Abstract Class & Method Example

## 🎯 AIM

To create an **abstract class** named `Shape` with an **abstract method** `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.

---

## 🧠 ALGORITHM

1. **Import ABC module**:
   - Use `from abc import ABC, abstractmethod` to define abstract classes and methods.

2. **Create Abstract Class `Shape`**:
   - Define an abstract method `calculate_area()` with `@abstractmethod`.

3. **Create Subclass `Rectangle`**:
   - Set default values for `length` and `breadth`.
   - Override `calculate_area()` to compute the rectangle area.

4. **Create Subclass `Circle`**:
   - Set default value for `radius`.
   - Override `calculate_area()` to compute the circle area.

5. **Create Objects & Call Methods**:
   - Instantiate `Rectangle` and `Circle`.
   - Call their `calculate_area()` methods.

---

## 💻 Program

```python
from abc import ABC, abstractmethod
import math


class Shape(ABC):
    @abstractmethod
    def calculate_area(self):
        pass


class Rectangle(Shape):
    def __init__(self, length=5, breadth=3):
        self.length = length
        self.breadth = breadth

    def calculate_area(self):
        return self.length * self.breadth


class Circle(Shape):
    def __init__(self, radius=2):
        self.radius = radius

    def calculate_area(self):
        return math.pi * self.radius ** 2


rect = Rectangle()
circle = Circle()

print("Rectangle area:", rect.calculate_area())
print("Circle area:", circle.calculate_area())
```

## Output

<img width="1342" height="141" alt="image" src="https://github.com/user-attachments/assets/54734efc-8f99-4973-8970-532467b6c67a" />


## Result
The Python program using an abstract class `Shape` with the abstract method `calculate_area` was executed successfully. The `Rectangle` and `Circle` subclasses each implemented the method using their default values. The rectangle with length 5 and breadth 3 had an area of 15, and the circle with radius 2 had an area of 12.566370614359172.
