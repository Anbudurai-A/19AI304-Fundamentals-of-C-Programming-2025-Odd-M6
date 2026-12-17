# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
## 11. Implementation of the concept of pointer to function.
## 12. Implementation of programs using structure and union.
## 13. Implementation of programs for different storage classes.
# Ex.No:26
  Develop a C program using static storage class in function with parameter and without return to display the incremental float values as indicated in the following output.
| Input | Output                                       |
|-------|----------------------------------------------|
| 1     | 101.25&nbsp;&nbsp;201.50&nbsp;&nbsp;301.75&nbsp;&nbsp;402.00&nbsp;&nbsp;502.75 |

# Aim:
To develop a C program using the static storage class in a function with a parameter and without a return value to display the required output.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  a. Declare an integer variable `input` to store the user’s number.  
  b. Inside the function `display(int n)`, declare a static float variable `base` and initialize it to 100.25.
### Step 4:
  Read an integer from the user and store it in `input`.
### Step 5:
  Call the function `display(input)` five times.
### Step 6:
  Inside the `display` function, for each call:  
  a. Calculate the sum of `base` and `n`.  
  b. Display the value.  
  c. Increase the value of `base` by 100.25.
### Step 7:
  Repeat Step 6 for all function calls.
### Step 8:
  Stop
# Program:
```
#include <stdio.h>
void display(int n) {
    static float base = 100.25;  
    float sum;
    sum = base + n;
    printf("%.2f\t", sum);
    base += 100.25;
}

int main() {
    int input;
    printf("Enter an integer: ");
    scanf("%d", &input);
    for (int i = 0; i < 5; i++) {
        display(input);
    }
    printf("\n");
    return 0;
}
```
# Output:
<img width="580" height="255" alt="image" src="https://github.com/user-attachments/assets/6567fda9-30af-4cfe-b4b7-8be0a65d21d6" />
# Result: 

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:30
  Build a C program to demonstrate the use of a pointer to a union. Store an integer value in a union, access it using a union pointer, and display it as both an integer and a character.
# Aim:
  To build a program in C that uses a pointer to a union to store an integer value and display it in both integer and character format.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a union `abc` with the following members:  
  - `int a`  
  - `char b`
### Step 4:
  Declare a union variable `var` of type `abc`.
### Step 5:
  Declare a pointer `ptr` of type `union abc*`.
### Step 6:
  Assign the address of `var` to `ptr`.
### Step 7:
  Store an integer value (e.g., 90) in `var.a`.
### Step 8:
  Access and print the value of `a` using the pointer `ptr` in integer format.
### Step 9:
  Access and print the same value using the pointer `ptr` in character format.
### Step 10:
  Stop
# Program:
```
#include <stdio.h>
union abc {
    int a;
    char b;
};

int main() {
    union abc var;          
    union abc *ptr;         
    ptr = &var;             
    var.a = 67;             
    printf("Integer format: %d\n", ptr->a);
    printf("Character format: %c\n", ptr->b);
    return 0;
}
```
# Output:
<img width="494" height="263" alt="image" src="https://github.com/user-attachments/assets/dcd0bc8e-cd92-4e30-895e-b105480c8d67" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.
