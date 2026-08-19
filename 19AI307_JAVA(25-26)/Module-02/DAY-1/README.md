# Ex.No:2(A) CLASS AND OBJECT

## QUESTION:
<img width="825" height="223" alt="image" src="https://github.com/user-attachments/assets/df6cd2d2-dd71-4b70-b7af-9e1640f5842d" />


## AIM:

To create a Java class Car with attributes brand, model, and year, create two objects of the class, and print their details.

## ALGORITHM :

Start the program.
Create a class named Car.
Declare the attributes brand, model, and year.
Create a constructor to initialize these attributes.
Create two Car objects with different values.
Access the attributes of each object.
Print the details of both cars.
Stop the program.



## PROGRAM:
 ```
/*
Program to implement a Class and Objects using Java
Developed by: MAHA SHREE M
RegisterNumber: 212224110035 
*/
```

## SOURCE CODE:

```
class Car{
        String brand;
        String model;
        int year;
    }
public class prog {
    public static void main(String[] args) {
        Car car1 = new Car();
        car1.brand = "Toyota";
        car1.model = "Innova";
        car1.year = 2022;

        Car car2 = new Car();
        car2.brand = "Hyundai";
        car2.model = "i20";
        car2.year = 2021;

        System.out.println("Car 1: " + car1.brand + " " + car1.model + " " + car1.year);
        System.out.println("Car 2: " + car2.brand + " " + car2.model + " " + car2.year);
    }
}
```





## OUTPUT:

<img width="670" height="272" alt="image" src="https://github.com/user-attachments/assets/dd19b0b7-4be8-4cef-8a0f-655633735d0a" />


## RESULT:
Thus, the Java program to create a Car class, instantiate two objects, and print their details was implemented and executed successfully.
