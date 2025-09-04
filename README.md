# positive-negative-and-zero-check
#include <stdio.h>

int main() {
    float number;
    printf("enter number : ");
    scanf("%f",&number);
    if(number>0){
        printf("positive");}
  else if (number<0){
  printf("negative");}
    else{printf("zero");}
    return 0;
}
