如何判断随机输入的整数是几位数？
int a;
int n=0;
printf("请输入一个整数：");
scanf_s("%d",&a);
do{
   n++;
   a/=10;
}while(a>0);
printf("您输入的这个整数是%d位数",n);
求阶乘？                        //已知循环的次数for；必须循环一次do-while；other：while；
int fact=1:
int i=1;
int n;
scanf_s("%d",n);
for(i=2;i<=n;i++){
   fact*=i
}
printf("%d的阶乘是%d",n,fact);


