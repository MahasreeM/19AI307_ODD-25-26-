# Ex.No:1(C) LOOPING STATEMENT

## QUESTION:

<img width="1263" height="509" alt="image" src="https://github.com/user-attachments/assets/dfe9dc69-c3ea-4595-af12-58c632a0f7c8" />

## AIM:
To develop a Java program that calculates the factorial of a non-negative integer using a for loop and displays the result.

## ALGORITHM :

Start the program.
Read a non-negative integer n from the user.
Initialize a variable factorial to 1.
Check if n is 0.
If yes, set factorial as 1.
Otherwise, use a for loop from 1 to n.
Multiply factorial by each number in the loop.
Store the final product in factorial.
Display the factorial of the given number.
Stop the program.



## PROGRAM:
 ```
/*
Program to implement a Looping Statement using Java
Developed by: MAHA SHREE M
RegisterNumber:  212224110035
*/
```

## SOURCE CODE:
```
import java.util.Scanner;
public class Main{
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        long factorial = 1;
        if(n<0){
            System.out.println("please give me valid number");
        }
        else{
            for(int i=1;i<=n;i++){
                factorial *= i;
            }
            System.out.println("Factorial of "+n+" is: "+factorial);
        }
    }
}
```






## OUTPUT:

<img width="811" height="340" alt="image" src="https://github.com/user-attachments/assets/f22256af-4d8d-4700-b9d3-1d1e62f516c7" />


## RESULT:

Thus, the Java program to calculate the factorial of a non-negative integer using a for loop was implemented and executed successfully.
