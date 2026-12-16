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
~~~
class Rectangle:
    def __init__(self,length,breadth):
        self.__length=length
        self.__breadth=breadth
    def display(self):
        print("Length:",self.__length)
        print("Breadth:",self.__breadth)
r=Rectangle(10,5)
r.display()
~~~
## Output
<img width="806" height="227" alt="image" src="https://github.com/user-attachments/assets/9094a3cd-41e2-4cec-b2fa-1dc9d5e01a6d" />


## Result
Thus, the Python program was executed successfully, and the expected output was obtained.
