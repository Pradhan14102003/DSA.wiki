1. reading from the file and sort and store it in another file

#include <stdio.h>

#include <stdlib.h>

void print(int a[5])

{

   for(int i=0;i<5;i++)

   {

    printf("%d ",a[i]);



   }

}



int main()

{

   FILE *fp,*fp1; // creating a file pointer

   int temp;

   fp=fopen("file1.txt","w"); // opening a file

   int a[5],b[5]; //Declaring an array 

   int i=0;

   printf("enter the array element"); //

   for(i=0;i<5;i++)

   {

    scanf("%d",&a[i]);

   }

  print(a);



  for(int i=0;i<5;i++)

   {

   fprintf(fp,"%d ",a[i]);



   }

   fclose(fp);



  fp=fopen("file1.txt","r");

  for(i=0;i<5;i++)

{

     fscanf(fp,"%d",&b[i]);

}



  fp1=fopen("file2.txt","w");

  for(i=0;i<5;i++)

  {

      for(int j=i+1;j<5;j++)

      {

          if(b[j]<b[i])

          temp=b[j];

          b[j]=b[i];

          b[i]=temp;

      }

  }

  print(b);

   for(int i=0;i<5;i++)

   {

   fprintf(fp1,"%d ",b[i]);



   }

   fclose(fp);

  fclose(fp1);

}

2.Generation of random numbers using files

#include <stdio.h>

#include <stdlib.h>

void sort(int a[],int n,FILE *fp)


{

    for(int i=0;i<n-1;i++)

    {

        for(int j=0;j< n-i-1;j++)

        {

            if(a[j]>a[j+1])

            {

                int temp=0;

                temp=a[j];

                a[j]=a[j+1];

                a[j+1]=temp;

            }

        }

    }

    for(int i=0;i<n;i++)

    {

        fprintf(fp,"%d ",a[i]);

    }

}

int main()

{
    int n;

    FILE *fp;

    fp=fopen("test.txt","w");

    if(fp==NULL)

    {

        printf("\nFile not created.");

        exit(0);

    }

    printf("\nEnter number of elements:  ");

    scanf("%d",&n);

    int a[n];

    for(int i=0;i<n;i++)

    {

        a[i]=rand()%100;

    }

    for(int i=0;i<n;i++)

    {

        fprintf(fp,"%d ",a[i]);

    }

    fclose(fp);

    fp=fopen("test1.txt","w");

    if(fp==NULL)

    {

        printf("\nFile not opened.");

        exit(0);

    }

    sort(a,n,fp);

    fclose(fp);

    return 0;

}

3. time to sort the given array using files

#include <stdio.h>

#include <stdlib.h>

#include <time.h>

int main()

{

    FILE *fp;

    fp=fopen("random.txt","w");

    int n;

    printf("\nEnter number: ");

    scanf("%d",&n);

    int arr[n];

    for(int i=0;i<n;i++)

    {

        arr[i]=rand()%100;

    }

    for(int i=0;i<n;i++)

    {

        fprintf(fp,"%d ",arr[i]);

    }

    fclose(fp);

    fp=fopen("random.txt","r");

    int m;

    printf("\nEnter sorting number: ");

    scanf("%d",&m);

    int arr1[m];

    for(int i=0;i<m;i++)

    {
        fscanf(fp,"%d",&arr1[i]);

    }

    fclose(fp);

    /*for(int i=0;i<m;i++)

    {
        printf("%d ",arr1[i]);

    }*/

    time_t t1,t2,t;

    t1=time(NULL);

    for(int i=0;i<m;i++)

    {

        for(int j=0;j<m-1-i;j++)

        {
            if(arr1[j]>arr1[j+1])

            {
                int temp=0;

                temp=arr1[j];

                arr1[j]=arr1[j+1];

                arr1[j+1]=temp;

            }

        }

    }

    for(int i=0;i<m;i++)

    {
        printf("%d ",arr1[i]);

    }

    t2=time(NULL);

    t=t2-t1;

    printf("\n\nTime %d",t);

}
 