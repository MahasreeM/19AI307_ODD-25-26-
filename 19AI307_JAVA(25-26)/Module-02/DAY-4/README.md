# Ex.No:2(D) VARIABLE SCOPE AND CONSTRUCTOR

## QUESTION:

<img width="691" height="192" alt="image" src="https://github.com/user-attachments/assets/2b213c98-ab9e-49f7-9ba1-ea72b691e1e7" />


## AIM:

To develop a Java program that demonstrates accessing a static variable using both the class name and an object.

## ALGORITHM :
Start the program.
Create a class with a static variable.
Read the value for the static variable from the user.
Assign the value to the static variable.
Access and print the static variable using the class name.
Create an object of the class.
Access and print the static variable using the object.
Stop the program.





## PROGRAM:
 ```
/*
Program to implement a Variable scope and Constructor using Java
Developed by: MAHA SHREE M
RegisterNumber:  212224110035
*/
```

## SOURCE CODE:

```
import java.util.Scanner;

class Demo {
    static int value;
}

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        Demo.value = sc.nextInt();

        Demo obj = new Demo();

        System.out.println("Accessing using class name: " + Demo.value);
        System.out.println("Accessing using object: " + obj.value);

        sc.close();
    }
}
```





## OUTPUT:

<img width="800" height="404" alt="image" src="https://github.com/user-attachments/assets/e7f63665-8567-4a28-a9ff-d1f481ff6e97" />



## RESULT:
Thus, the Java program to access a static variable using both the class name and an object was implemented and executed successfully.
