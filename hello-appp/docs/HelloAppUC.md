# HelloApp Use Cases

## Project Overview

Hello App starts with Hello World, progresses to displaying a user name, then names from command-line args and standard input. It then manages names in a collection with list/remove options, refactors into methods and classes, adds persistence across runs, and finally displays names in banner format.

## Use Case Roadmap

The Hello App evolves step by step from a fixed console message to a modular, persistent, and extensible application.

| UC   | Title                          | Description                                                       |
|------|--------------------------------|-------------------------------------------------------------------|
| UC1  | Display Hello World            | Print a basic greeting in the console                             |
| UC2  | Greet a User                   | Accept one name via command-line input and greet that user         |
| UC3  | Optional Argument Handling     | Support optional argument handling with a default greeting path   |
| UC4  | Multiple Command-Line Names    | Handle multiple command-line names in one execution               |
| UC5  | Single Name from Stdin         | Read a single name from standard input                            |
| UC6  | Multiple Names from Stdin      | Read and process multiple names from standard input               |
| UC7  | Name Collection & Listing      | Store entered names in memory and list them on request            |
| UC8  | Name Removal                   | Add removal support for stored names                              |
| UC9  | Method Extraction              | Extract input-processing logic into dedicated methods             |
| UC10 | Class Separation               | Move name-management responsibilities into a separate class       |
| UC11 | Persistence                    | Persist names to storage and reload them across runs              |
| UC12 | Banner Display                 | Render greeting text in banner-style output for enhanced display  |

This sequence demonstrates progression from core syntax and I/O to collection handling, clean architecture, and persistence.

---

## UC1: Display Hello World

### Description

The first use case introduces the most fundamental operation in any programming language — printing output to the console. The application will display the message **"Hello, World!"** when executed.

This use case establishes the basic project structure, verifies that the development environment is set up correctly, and ensures that the build tool (Maven) compiles and runs Java code successfully.

### Disadvantages of Previous Use Case

_None_ — This is the first use case in the roadmap.

### Preconditions

1. **Java JDK 17+** is installed and the `java` and `javac` commands are available on the system PATH.
2. **Apache Maven 3.6+** is installed and the `mvn` command is available on the system PATH.
3. The project has been cloned from the GitHub repository and the Maven project structure is in place.
4. The `pom.xml` file is configured with the correct Java source and target versions.

### Main Flow

1. The user opens a terminal and navigates to the project root directory.
2. The user compiles the project using Maven:
   ```bash
   mvn clean install
   ```
3. The user runs the application:
   ```bash
   java -cp target/classes HelloApp
   ```
4. The application prints `Hello, World!` to the console.
5. The application exits.

### Post Conditions

- The message `Hello, World!` is displayed on the console.
- The application terminates successfully with exit code 0.
- The compiled `.class` file is generated in `target/classes/`.

### Hints

- Use the `System.out.println()` method to print text to the console.
- The `main` method is the entry point of any Java application — it must have the exact signature: `public static void main(String[] args)`.
- The class name must match the filename (e.g., `HelloApp.java` contains `class HelloApp`).

### Code Snippet Examples

**Basic Hello World:**
```java
public class HelloApp {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```

**Understanding the structure:**
```java
// public       → accessible from anywhere
// class        → defines a class (blueprint)
// HelloApp     → name of the class (must match filename)
// static       → belongs to the class, not an instance
// void         → returns nothing
// main         → entry point method name
// String[] args → command-line arguments (used in later UCs)

public class HelloApp {
    public static void main(String[] args) {
        System.out.println("Hello, World!");  // prints text + newline
    }
}
```

### Concepts Learned

| Concept                  | Description                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| **Java Class**           | The fundamental building block of a Java program                            |
| **`main` Method**        | The entry point of a Java application; JVM looks for this to start execution|
| **`System.out.println`** | Prints a line of text to the standard output (console)                      |
| **Compilation**          | Java source (`.java`) is compiled to bytecode (`.class`) by `javac`         |
| **Maven Build**          | `mvn clean install` compiles, tests, and packages the project               |
| **Project Structure**    | Maven convention: source code in `src/main/java/`                           |
| **Access Modifiers**     | `public` keyword makes the class and method accessible from outside         |
| **`static` Keyword**     | Allows calling the method without creating an object                        |
| **`void` Return Type**   | Indicates the method does not return any value                              |
| **String Literals**      | Text enclosed in double quotes (e.g., `"Hello, World!"`)                    |
