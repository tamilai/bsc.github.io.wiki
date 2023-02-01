#include<stdio.h>
#define N 5

int main()
{
    int i, j;
    int a[N][N];
    int flag = 1;
    
    printf("Enter the elements of the %dx%d matrix:\n", N, N);
    for (i = 0; i < N; i++) 
    {
        for (j = 0; j < N; j++) 
        {
            scanf("%d", &a[i][j]);
            if (i > j && a[i][j] != 0) 
            {
                flag = 0;
                break;
            }
        }
    }
    
    if (flag == 1) 
        printf("The matrix is an upper triangular matrix.\n");
    else 
        printf("The matrix is not an upper triangular matrix.\n");
    
    return 0;
}