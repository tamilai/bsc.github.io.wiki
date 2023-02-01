#include <stdio.h>
#define MAX_SIZE 100

int stack[MAX_SIZE];
int top = -1;

int main() {
  int value, choice;

  while (1) {
    printf("1. Push\n");
    printf("2. Pop\n");
    printf("3. Exit\n");

    printf("Enter your choice: ");
    scanf("%d", &choice);

    switch (choice) {
      case 1:
        printf("Enter the value to be inserted: ");
        scanf("%d", &value);
        if (top == MAX_SIZE - 1) {
          printf("Stack Overflow\n");
        } else {
          top++;
          stack[top] = value;
        }
        break;
      case 2:
        if (top == -1) {
          printf("Stack Underflow\n");
        } else {
          top--;
        }
        break;
      case 3:
        return 0;
    }
  }

  return 0;
}