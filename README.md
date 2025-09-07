#include <stdio.h>

int main() {
    int num1, num2;
    char operation;

    printf("Enter first number: ");
    scanf("%d", &num1);

    printf("Enter operator (+, -, *, /): ");
    scanf(" %c", &operation);

    printf("Enter second number: ");
    scanf("%d", &num2);

    if(operation == '+') {
        printf("%d + %d = %d\n", num1, num2, num1 + num2);
    } else if(operation == '-') {
        printf("%d - %d = %d\n", num1, num2, num1 - num2);
    } else if(operation == '*') {
        printf("%d * %d = %d\n", num1, num2, num1 * num2);
    } else if(operation == '/') {
        if(num2 != 0)
            printf("%d / %d = %.2f\n", num1, num2, (float)num1 / num2);
        else
            printf("Error! Division by zero is
