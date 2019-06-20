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


