#include<stdio.h>
int main()

{
    int row, col, i, j, matrix[100][100];

    printf("row: ");
    scanf("%d",&row);
     printf("collumn: ");
    scanf("%d",&col);

    for(i=0; i<row; i++)
    {
        for(j=0; j<col; j++)
        {
            printf("Maitrix %d%d:   ",i,j);
            scanf("%d",&matrix[i][j]);
        }
    }

    for(i=0; i<row; i++)
    {
        for(j=0; j<col; j++)
        {

                printf(" %d   ",matrix[i][j]);

            if(j==col-1)
            {
                 printf("\n\n");
            }


        }
    }


return 0;
}


