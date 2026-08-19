# Ex.No:1(B) CONDITIONAL STATEMENT

## QUESTION:
<img width="641" height="389" alt="image" src="https://github.com/user-attachments/assets/257b7645-6e5c-41c4-b492-98ca6f8b747c" />


## AIM:
To study and implement conditional statements in Java (if, if-else, else-if ladder, and switch) for decision-making based on given conditions.

## ALGORITHM :
Start the program.
Declare the required variables.
Accept input values from the user.
Evaluate the given condition using a conditional statement.
If the condition is true, execute the corresponding block of statements.
If the condition is false, execute the alternative block of statements.
For multiple conditions, use an else-if ladder or switch statement.
Display the appropriate result based on the evaluated condition.
Stop the program.




## PROGRAM:
 ```
/*
Program to implement a conditional statement using Java
Developed by: Maha shree M
RegisterNumber:  212224110035
*/
```

## SOURCE CODE:

```
import java.util.Scanner;
public class Main{
    public static void main(String[] args){
        Scanner sc= new Scanner(System.in);
        int n = sc.nextInt();
        if(n%2==0){
            if(n<100){
                System.out.println("Weak Code");
            }
            else if(n>=100 && n<=999){
                System.out.println("Strong Code");
            }
            else{
                System.out.println("Access Denied");
            }
        }
        else{
            System.out.println("Access Denied");
        }
    }
}
```





## OUTPUT:
<img width="1141" height="443" alt="image" src="https://github.com/user-attachments/assets/29c6f5b5-663e-4d6f-8b3b-1689ef0dfc11" />



## RESULT:
Thus, the Java program using conditional statements was implemented and executed successfully, and the desired output was obtained based on the given conditions.
