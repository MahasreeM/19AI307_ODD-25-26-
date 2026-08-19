# Ex.No:1(A) INTRODUCTION TO JAVA PROGRAMMING, DATA TYPES, VARIABLES AND OPERATORS

## QUESTION:

<img width="1259" height="872" alt="image" src="https://github.com/user-attachments/assets/6d78deb8-b0fc-44b4-a45e-f850f83bcca3" />


## AIM:
To develop a Java program that accepts values of different data types from the user and displays them using appropriate Java data types.

## ALGORITHM :
Start the program.
Create a Scanner object to read input from the user.
Read a value of type byte.
Read a value of type short.
Read a value of type int.
Read a value of type long.
Read a value of type float.
Read a value of type double.
Read a value of type boolean.
Read a value of type char.
Read a value of type String.
Display a heading message.
Print all the values along with their respective data type names.
Stop the program.



## PROGRAM:
 ```
/*
Program to implement variables and Operators using Java
Developed by: Maha shree M
RegisterNumber:  212224110035
*/
```

## Sourcecode.java:

```
import java.util.Scanner;

public class main{
    public static void main(String args[])
    {
        Scanner sc = new Scanner(System.in);
        byte b = sc.nextByte();
        short s = sc.nextShort();
        int i = sc.nextInt();
        long l = sc.nextLong();
        float f = sc.nextFloat();
        double d = sc.nextDouble();
        boolean bool = sc.nextBoolean();
        char c = sc.next().charAt(0);
        sc.nextLine();
        String str = sc.nextLine();

        System.out.println("Hey Lovely, let's print all types of data received from user using different data types");
        System.out.println("This is byte datatype " + b);
        System.out.println("This is short datatype " + s);
        System.out.println("This is int datatype " + i);
        System.out.println("This is long datatype " + l);
        System.out.println("This is float datatype " + f);
        System.out.println("This is double datatype " + d);
        System.out.println("This is boolean datatype " + bool);
        System.out.println("This is char datatype " + c);
        System.out.println("This is string datatype " + str);
        
    }
}
```





## OUTPUT:

<img width="1329" height="560" alt="image" src="https://github.com/user-attachments/assets/d0e9a8f3-742f-4cf2-86da-d6b4f81a858f" />


## RESULT:
Thus, the Java program to accept and display values of different data types was implemented and executed successfully.
