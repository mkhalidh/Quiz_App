# Quiz App

## Overview

Quiz App is a Java-based quiz application that allows users to test their knowledge through multiple-choice questions. The application features a login system, quiz questions, a timer, and a scoring system.

## Features

- **User Authentication**: Users can enter their name before starting the quiz.
- **Multiple-Choice Questions**: A total of 10 multiple-choice questions covering Java concepts.
- **Timer**: Each question must be answered within 15 seconds.
- **Score Calculation**: The app evaluates and displays the user's final score.
- **Lifeline (Hint)**: Users can eliminate two incorrect options in certain questions.

## Technologies Used

- **Java**
- **Swing (GUI Framework)**
- **AWT (Abstract Window Toolkit)**

## Installation & Running the Application

1. Clone the repository:
   ```sh
   git clone https://github.com/mkhalidh/Quiz_App.git
   ```
2. Navigate to the project directory:
   ```sh
   cd quiz.app
   ```
3. Compile the Java files:
   ```sh
   javac -d . src/quiz/app/*.java
   ```
4. Run the application:
   ```sh
   java quiz.app.Login
   ```

## Screenshots

| Login Screen            | Rules Screen            | Quiz Screen            | Score Screen            |
| ----------------------- | ----------------------- | ---------------------- | ----------------------- |
| ![Login](src/public/S1.jpg) | ![Rules](src/public/S2.jpg) | ![Quiz](src/public/S3.jpg) | ![Score](src/public/S4.jpg) |

## File Structure

```
quiz.app/
│── src/
│   ├── quiz/app/Login.java
│   ├── quiz/app/Rules.java
│   ├── quiz/app/Quiz.java
│   ├── quiz/app/Score.java
│── icons/
│   ├── login.png
│   ├── quiz.png
│   ├── score.png
│── README.md
```

## Object-Oriented Programming (OOP) Concepts Used

This project follows Object-Oriented Programming (OOP) principles to ensure modularity, reusability, and maintainability. Below are the key OOP concepts applied:

### 1. Encapsulation (Data Hiding)

Encapsulation is used to restrict direct access to the data and protect it from unwanted modifications.

**Example:** The `User` class keeps user information private and provides a public getter method to access the data safely.

```java
public class User {
    private String name;  // Private variable

    public User(String name) {
        this.name = name;
    }

    public String getName() {  // Getter method
        return name;
    }
}
```

### 2. Inheritance (Code Reusability)

Inheritance allows a class to inherit properties and methods from another class, reducing code duplication.

**Example:** The `Quiz` class extends `JFrame`, which means it inherits features of a graphical window without rewriting all the code.

```java
public class Quiz extends JFrame {
    // Quiz class inherits JFrame properties
}
```

### 3. Polymorphism (Method Overriding & Overloading)

Polymorphism allows the same method to have multiple implementations.

- **Method Overriding**: The `Quiz` class overrides `actionPerformed()` to customize button actions.
- **Method Overloading**: A method with the same name is used with different parameters.

**Example:**

```java
// Method Overloading - Multiple versions of displayQuestion()
void displayQuestion(String question) {
    System.out.println(question);
}

void displayQuestion(String question, String hint) {
    System.out.println(question + " (Hint: " + hint + ")");
}
```

### 4. Abstraction (Hiding Implementation Details)

Abstraction is used to hide complex logic from the user and only show relevant details.

**Example:** The GUI components (Swing/AWT) abstract away low-level graphics rendering, making it easier to create UI elements without knowing their internal workings.

```java
abstract class QuizTemplate {
    abstract void startQuiz();  // Abstract method
}
```

## How to Play

1. Enter your name on the login screen and press "Next."
2. Read the quiz rules and click "Start."
3. Answer the multiple-choice questions within 15 seconds.
4. Use the hint button for help on selected questions.
5. View your final score after completing the quiz.

## Contributors

- [Your Name](https://github.com/yourusername)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---
