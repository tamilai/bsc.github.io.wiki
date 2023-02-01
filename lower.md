#include <stdio.h>
#define MAX_SIZE 100

int main() {
    int n, m, i, j;
    int matrix[MAX_SIZE][MAX_SIZE];
    int isLowerTriangular = 1;

    printf("Enter the number of rows and columns of the matrix: ");
    scanf("%d%d", &n, &m);

    printf("Enter the elements of the matrix: \n");
    for (i = 0; i < n; i++) {
        for (j = 0; j < m; j++) {
            scanf("%d", &matrix[i][j]);
        }
    }

    for (i = 0; i < n; i++) {
        for (j = 0; j < m; j++) {
            if (i < j && matrix[i][j] != 0) {
                isLowerTriangular = 0;
                break;
            }
        }
    }

    if (isLowerTriangular) {
        printf("The matrix is a lower triangular matrix.\n");
    } else {
        printf("The matrix is not a lower triangular matrix.\n");
    }

    return 0;
}
