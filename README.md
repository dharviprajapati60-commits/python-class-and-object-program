# 🐍 Python Inheritance Examples (OOP)

This project demonstrates different types of **inheritance in Python** using simple and real-life examples.

Inheritance is an Object-Oriented Programming (OOP) concept where a class (child class) derives properties and behavior from another class (parent class).

---

## 📌 Types of Inheritance Covered

1. Single Inheritance
2. Multiple Inheritance
3. Multilevel Inheritance
4. Hierarchical Inheritance
5. Hybrid Inheritance

---

# 1️⃣ Single Inheritance

### 🏠 Real-life Example: Animal → Dog

A Dog is an Animal, so it inherits general animal behavior.

```python
class Animal:
    def speak(self):
        return "Animals make sound"

class Dog(Animal):
    def bark(self):
        return "Dog barks"

dog = Dog()
print(dog.speak())
print(dog.bark())
## Acknowledgements

 - [Awesome Readme Templates](https://awesomeopensource.com/project/elangosundar/awesome-README-templates)
 - [Awesome README](https://github.com/matiassingers/awesome-readme)
 - [How to write a Good readme](https://bulldogjob.com/news/449-how-to-write-a-good-readme-for-your-github-project)

