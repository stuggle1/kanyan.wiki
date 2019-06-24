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
//求前50位素数
int x=2;
int cnt=0;//定义一个计数器
while(cnt<50)
   int isprime=1;
   for(int i=2;i<x;i++){
      if(x%i==0){
         isprime=0;
         break;
}
   if(isprime==1){
      printf("%d",x);
      cnt++;
}
   x++;
}
//求前n个数的倒数之和
int n;
int i;
double sum=0.0;
for(i=1;i<=n;i++){
   sum+=1.0/x;
}
printf("前%d个数的倒数之和：%f",n,sum);


