# Ex.No:2(B) METHODS

## QUESTION:

<img width="1202" height="531" alt="image" src="https://github.com/user-attachments/assets/77d72a93-6a38-48b9-80c6-45a6dc59c11e" />

## AIM:
To develop a Java program that uses an instance method calculateSum() to calculate and return the sum of elements in an integer array.


## ALGORITHM :
Start the program.
Read the size of the array from the user.
Create an integer array of the given size.
Read the array elements.
Create an object of the ArrayOps class.
Call the calculateSum() method and pass the array as an argument.
Inside the method, initialize sum to 0.
Traverse the array and add each element to sum.
Return the value of sum.
Print the returned result.
Stop the program.




## PROGRAM:
 ```
/*
Program to implement a Methods using Java
Developed by: MAHA SHREE M
RegisterNumber:  212224110035
*/
```

## SOURCE CODE:

```
import java.util.Scanner;

public class ArrayOps {

    
    public int calculateSum(int[] arr) {
        int sum = 0;
        for (int num : arr) {
            sum += num;
        }
        return sum;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int[] arr = new int[n];
        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        ArrayOps obj = new ArrayOps();
        int result = obj.calculateSum(arr);
        System.out.println(result);

        sc.close();
    }
}
```





## OUTPUT:
<img width="580" height="300" alt="image" src="https://github.com/user-attachments/assets/9a6f0728-e848-4f8a-b4dc-520de8995a4d" />



## RESULT:
Thus, the Java program to find the sum of elements in an integer array using an instance method was implemented and executed successfully.
