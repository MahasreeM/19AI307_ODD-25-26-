# Ex.No:2(E) ACCESS MODIFIERS

## QUESTION:

<img width="1269" height="613" alt="image" src="https://github.com/user-attachments/assets/2f31a866-1b89-4804-a891-67ee0ff8f9d5" />


## AIM:
To develop a Java program that demonstrates the use of static and non-static methods by creating a Calculator class with an info() method and an add() method.

## ALGORITHM :
Start the program.

Create a class Calculator.

Define a static method info() that prints "Calculator is ready".

Define a non-static method add(int a, int b) that returns the sum of two integers.

Read two integer values from the user.

Call the static method using the class name.

Create an object of the Calculator class.

Call the add() method using the object.

Display the sum.

Stop the program.
	





## PROGRAM:
 ```
/*
Program to implement a Access Modifiers using Java
Developed by: MAHA SHREE M
RegisterNumber:  212224110035
*/
```

## SOURCE CODE:

```
import java.util.Scanner;

class Calculator {
    
    int add(int a, int b) {
        return a + b;
    }

    static void info() {
        System.out.println("Calculator is ready");
    }
}

class prog {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        int a = scanner.nextInt();
        int b = scanner.nextInt();

        Calculator.info();

        Calculator obj = new Calculator();
        int sum = obj.add(a, b);

        System.out.println("Sum: " + sum);

        scanner.close();
    }
}
```





## OUTPUT:

<img width="713" height="407" alt="image" src="https://github.com/user-attachments/assets/c99d8841-4a53-4347-b704-6f0443d1832b" />



## RESULT:

Thus, the Java program demonstrating the use of static and non-static methods in a Calculator class was implemented and executed successfully.
