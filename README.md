# EX-01 Program to Perform Bitwise AND and OR Operations

## AIM:
To write a C program that performs bitwise AND and bitwise OR operations on two integer values entered by the user.

## ALGORITHM:
1. Start
2. Declare two integer variables num1 and num2.
3. Read two integer values from the user using scanf().
4. Perform bitwise AND operation using the operator & → num1 & num2.
5. Display the result of the bitwise AND operation.
6. Perform bitwise OR operation using the operator | → num1 | num2.
7. Display the result of the bitwise OR operation.
8. Stop

## PROGRAM:
```
#include <stdio.h>

int main()
{
    int num1,num2;
    printf("Enter the two numbers: ");
    scanf("%d %d",&num1,&num2);
    printf("Bitwise-AND result is = %d",num1&num2);
    printf("\nBitwise-OR result is = %d",num1|num2);
}
```
## OUTPUT:
<img width="690" height="141" alt="image" src="https://github.com/user-attachments/assets/5d17f946-e734-418f-9570-ba095c619629" />

## RESULT:
The program successfully performs and displays the results of the bitwise AND (&) and bitwise OR (|) operations on two integers.
