# Ex.No:1(E) STRINGS AND MATH FUNCTION

## QUESTION:
<img width="479" height="163" alt="image" src="https://github.com/user-attachments/assets/4815d75a-e032-4a70-9db8-9e50e3e2cdd2" />


## AIM:
To develop a Java program that reverses a given string and displays the reversed string.

## ALGORITHM :
Start the program.
Read the input string from the user.
Initialize an empty string to store the reversed string.
Traverse the original string from the last character to the first character.
Append each character to the reversed string.
Display the reversed string.
Stop the program.




## PROGRAM:
 ```
/*
Program to implement a Strings and Math Function using Java
Developed by: MAHA SHREE M
RegisterNumber:  212224110035
*/
```

## SOURCE CODE:

```
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        String str = sc.nextLine();
        String rev = "";

        for (int i = str.length() - 1; i >= 0; i--) {
            rev += str.charAt(i);
        }

        System.out.println("Reversed string: " + rev);

        sc.close();
    }
}
```





## OUTPUT:

<img width="756" height="337" alt="image" src="https://github.com/user-attachments/assets/c6ee4597-54a7-4f98-9d5f-ea8d20983450" />


## RESULT:
Thus, the Java program to reverse a given string was implemented and executed successfully.
