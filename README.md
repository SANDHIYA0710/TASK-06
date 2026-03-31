# TASK-06

Overview:

This project demonstrates the implementation of Object-Oriented Programming (OOP) concepts in Python through five practical tasks.
Each task focuses on a key concept such as encapsulation, inheritance, method overriding, method chaining, and a combined real-time system.

Task 1: Encapsulation (User Class)

Description:

Encapsulation is used to hide sensitive data inside a class and restrict direct access.

Implementation:

Private variables:

__user_name

__pwd

Methods:

set_user() → assign values

get_user() → returns username only

register() → displays registration message

login() → displays login message

Concept:

Data is protected and accessed only through methods, ensuring data security.


Task 2: Inheritance (User → Student, Faculty)

Description:

Inheritance allows one class to reuse properties and methods of another class.

Implementation:

Parent class: User

Child classes:

Student

Faculty

TempFaculty (multilevel inheritance)

Concept:

Child classes can access parent methods (register(), login())

Demonstrates code reusability


Task 3: Method Overriding

Description:

Method overriding allows a child class to modify the behavior of a parent class method.

Implementation:

Parent method: greet()

Overridden in:

Student

Faculty

Concept:

Each class provides its own version of the same method → Polymorphism


Task 4: Method Chaining

Description:

Method chaining allows calling multiple methods in a single statement.

Implementation:

Methods return self

Example:

user.login().greet().register()

Concept:

Improves code readability and reduces multiple lines of code.


Task 5: Combined Real-Time Mini System

Description:

This task combines all OOP concepts into a mini user management system.

Features:

Encapsulation → private user data (__name, __pwd)

Inheritance → Student, Faculty from User

Method Overriding → customized greet() method

Method Chaining → multiple operations in one line

Class Variable → users_count tracks total users

Concept:

Simulates a real-world system using structured and reusable code.
