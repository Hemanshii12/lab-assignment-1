# 🧑‍🎓 Student Record Management System

A simple Java-based console application to manage student records using Object-Oriented Programming principles. This project was developed as part of **Java Lab Assignment 1**.

## 📚 Features

- Add student details (roll number, name, course, marks)
- Automatically calculate grade based on marks
- Display individual and all student records
- Menu-driven interface for easy interaction

## 🛠️ Technologies Used

- Java (JDK 8+)
- Console-based I/O using `Scanner`
- Object-Oriented Programming (Classes, Methods, Encapsulation)

## 🧩 Class Structure

### 1. `Student` Class
Handles individual student data.

- **Variables**: `rollNo`, `name`, `course`, `marks`, `grade`
- **Methods**:
  - `inputStudent()` – Takes input from user
  - `calculateGrade()` – Computes grade based on marks
  - `displayStudent()` – Displays student details

### 2. `StudentManagementSystem` Class
Manages multiple student records.

- **Variables**: `students[]`, `studentCount`
- **Methods**:
  - `initializeSystem(int size)` – Initializes student array
  - `addStudent()` – Adds a new student
  - `displayAllStudents()` – Displays all student records

### 3. `Main` Class
Provides a menu-driven interface to interact with the system.

- Options:
  - `1. Add Student`
  - `2. Display All Students`
  - `3. Exit`

## 🚀 How to Run

1. Clone the repository:
 ```
git clone https://github.com/your-username/java-student-m
```
2.Navigate to the project directory:
```
cd java-student-management
```
3.Compile the code:
```
javac Main.java
```
4.Run the program:
```
java Main
```
## 📈 Grade Calculation Logic

| Marks Range | Grade |
|-------------|-------|
| 90 and above | A+    |
| 80–89        | A     |
| 70–79        | B     |
| 60–69        | C     |
| 50–59        | D     |
| Below 50     | F     |

## 📌 Notes

- The system uses a fixed-size array. Make sure to specify the maximum number of students at the start.
- Input validation is minimal for simplicity.

## 🙌 Acknowledgments

This project was completed as part of the **Java Lab curriculum**. Special thanks to faculty and peers for guidance and feedback.

---

Feel free to fork, modify, or contribute to improve this system!
```
