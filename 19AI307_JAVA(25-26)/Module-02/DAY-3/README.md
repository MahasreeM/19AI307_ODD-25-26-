# Ex.No:2(C) ACCESS SPECIFIERS

## QUESTION:
```
Write a Java program to create a class called Smartphone with private instance variables brand, model, and storageCapacity. Provide public getter and setter methods to access and modify these variables. Add a method called increaseStorage() that takes an integer value and increases the storageCapacity by that value.

import java.util.Scanner;

class Smartphone {
    private String brand;
    private String model;
    private int storageCapacity;

    
    public String getBrand() {
        return brand;
    }

    public String getModel() {
        return model;
    }

    public int getStorageCapacity() {
        return storageCapacity;
    }

    
    public void setBrand(String brand) {
        this.brand = brand;
    }

    public void setModel(String model) {
        this.model = model;
    }

    public void setStorageCapacity(int storageCapacity) {
        this.storageCapacity = storageCapacity;
    }

   
    public void increaseStorage(int value) {
        if (value > 0) {
            this.storageCapacity += value;
        }
    }

    
    public void display() {
        System.out.println("Brand: " + brand);
        System.out.println("Model: " + model);
        System.out.println("Updated Storage Capacity: " + storageCapacity + " GB");
        System.out.println("------------------------------");
    }
}

//continue your code here
```

## AIM:
To develop a Java program that demonstrates Encapsulation by creating a Smartphone class with private data members, public getter and setter methods, and a method to increase the storage capacity.

## ALGORITHM :
Start the program.
Create a class Smartphone with private variables brand, model, and storageCapacity.
Provide public getter and setter methods for all variables.
Create a method increaseStorage(int value) to increase the storage capacity.
Read the smartphone details and storage increment value from the user.
Create a Smartphone object.
Set the values using setter methods.
Call increaseStorage() with the given value.
Display the updated smartphone details.
Stop the program.




## PROGRAM:
 ```
/*
Program to implement a Access Specifiers using Java
Developed by: MAHA SHREE M
RegisterNumber:  212224110035
*/
```

## SOURCE CODE:

```
import java.util.Scanner;

class Smartphone {
    private String brand;
    private String model;
    private int storageCapacity;

    public String getBrand() {
        return brand;
    }

    public String getModel() {
        return model;
    }

    public int getStorageCapacity() {
        return storageCapacity;
    }

    public void setBrand(String brand) {
        this.brand = brand;
    }

    public void setModel(String model) {
        this.model = model;
    }

    public void setStorageCapacity(int storageCapacity) {
        this.storageCapacity = storageCapacity;
    }

    public void increaseStorage(int value) {
        storageCapacity += value;
    }

    public void display() {
        System.out.println("Brand: " + brand);
        System.out.println("Model: " + model);
        System.out.println("Updated Storage Capacity: " + storageCapacity + " GB");
        System.out.println("------------------------------");
    }
}

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        Smartphone phone = new Smartphone();

        phone.setBrand(sc.nextLine());
        phone.setModel(sc.nextLine());
        phone.setStorageCapacity(sc.nextInt());

        int value = sc.nextInt();
        phone.increaseStorage(value);

        phone.display();
    }
}
```





## OUTPUT:

<img width="1057" height="531" alt="image" src="https://github.com/user-attachments/assets/bfb924ef-79d3-4f73-beee-fc8bdeb1e14f" />


## RESULT:
Thus, the Java program to demonstrate encapsulation using a Smartphone class with getter, setter, and storage increment methods was implemented and executed successfully.
