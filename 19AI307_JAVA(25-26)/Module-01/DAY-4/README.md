# Ex.No:1(D) ARRAYS

## QUESTION:
<img width="554" height="336" alt="image" src="https://github.com/user-attachments/assets/09806bad-eede-4a63-82f6-ad91006d3d95" />


## AIM:
To develop a Java program that calculates the average of the elements in an array and displays the result.

## ALGORITHM :
Start the program.
Read the number of elements n in the array.
Declare an array of size n.
Initialize a variable sum to 0.
Read the array elements from the user.
Add each element to sum.



## PROGRAM:
 ```
/*
Program to implement a Array concept using Java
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

        int n = sc.nextInt();
        int[] arr = new int[n];
        int sum = 0;

        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
            sum += arr[i];
        }

        double average = (double) sum / n;

        System.out.printf("The average of elements is %.2f", average);

        sc.close();
    }
}
```





## OUTPUT:
<img width="978" height="592" alt="image" src="https://github.com/user-attachments/assets/604413fa-6737-4b57-95f5-71b4dd753748" />



## RESULT:
Thus, the Java program to find the average of array elements was implemented and executed successfully.
