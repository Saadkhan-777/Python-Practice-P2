# 02 - Object-Oriented Programming (OOP)

## Overview
This notebook documents my introduction to Object-Oriented Programming in Python, practice by **MY SELF**. It progresses from the basics of classes and objects through to constructors, attributes, methods, and the different types of inheritance, including how Python resolves the diamond problem via MRO.

## Topics Covered
- Introduction to Classes & Objects
- Constructors (`__init__`) — default and parameterized
- Attributes (instance variables)
- Methods (built-in, user-defined, dunder methods)
- Practice: Calculator and Student classes
- Inheritance
  - Single Level Inheritance
  - Multiple Inheritance
  - Multilevel Inheritance
  - Hierarchical Inheritance
  - The Diamond Problem & Method Resolution Order (MRO)
- Using `super()` to access parent class behavior
- Conceptual notes on Encapsulation, Polymorphism, and Abstraction

## Learning Objectives
By working through this notebook, the goal was to:
- Understand how classes act as blueprints for creating objects.
- Learn how constructors initialize object state.
- Practice defining and calling instance methods.
- Understand how inheritance enables code reuse between classes.
- Learn to distinguish between the different types of inheritance and how Python resolves conflicts using MRO.

## How to Run the Notebook
1. Make sure Python 3 and Jupyter are installed:
   ```bash
   pip install notebook
   ```
2. Launch Jupyter from the repository folder:
   ```bash
   jupyter notebook
   ```
3. Open `02_Object_Oriented_Programming.ipynb` and run the cells from top to bottom.

## Skills Demonstrated
- Object-oriented design fundamentals (classes, objects, constructors)
- Encapsulating data and behavior together
- Code reuse through inheritance
- Understanding and resolving Method Resolution Order (MRO) conflicts
- Applying `super()` to extend parent class behavior
