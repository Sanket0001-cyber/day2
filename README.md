# day2
#include <stdio.h>
int main(){
    int i,n,s=0;
    for(i = 1;i <= 5; i++){
        printf("enter a number:");
        scanf("%d", &n);
        s=s+n;
    } printf("%d is sum\n",s);
    return 0;
}
