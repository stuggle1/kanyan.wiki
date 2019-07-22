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
//交错倒数之和
int n;
int i;
double sum=0.0;
double sign=1.0;
for(i=1;i<=n;i++){
   sum+=sign/i;
   sign=-sign;
}
printf("前%d个数的交错倒数之和：%f",n,sum);
//求两个数的最大公约数
辗转相除法：t=a%b，a=b，b=t，if b==0,a就是最大公约数
a  b  t
12 18 12
18 12 6
12 6  0
6  0
int a;
int b;
int t;
scanf_s("%d %d",&a,&b);
while (b!=0){
   t=a%b;
   a=b;
   b=t;
}
printf("最大公约数：%d",a);
//求平均数
int x;
int cnt=0;
double sum=0.0;
scanf_s("%d",&x);
while(x!=-1){
   sum+=x;
   cnt++;
   scanf_s("%d",&x);
}
if(cnt>0)
printf("这%d个数的平均数是%f",cnt,sum/cnt);

//随机输入0-9数量不确定的整数，统计每个数出现的次数
const int number=10;
int x;
int count[number];
for(int i=0;i<number;i++){
   count[i]=0;
}
scannf_s("%d",&x);
while(x!=-1){
   if(x>=0 && x<=9){
      count[x] ++;
}
   scanf_s("%d",&x);
}
for(int j=0;j<number;j++){
   printf("%d:%d次\n",j,count[j]);
}
//函数
void sum(int begin,int end){
   int i,sum=0;
   for(i=begin;i<=end;i++){
      sum+=i;
}
   printf("%d到%d的和是%d",begin,end,sum);
}
int main(){
   sum(1,10);
   sum(11,1111);
}
//遍历二维数组
int number[i][j];
int a;
for(i=0;i<10;i++){
   for(j=0;j<10;j++){
      a=number[i][j]=i*j;
      printf("%d\t",a);
}
}
//随机输入一个整数查找他在数组中的位置
int search(int key,int a[],int length){
   int i;
   int ret=-1;
   for(i=0;i<length;i++){
      if(a[i]==key){
         ret=i;
         break;
}
}
   return ret;
}
int main(){
   int x;
   int a[]={0,1,2,3,4,5}
   int loc;
   scanf_s("%d",&x);
   loc=search(x,a,sizeof(a)/sizeof(a[0]));
   if(loc!=-1){
      printf("%d在第%d位",x,loc);
}
   else{
      printf("这个数不在该数组中")；
}
}
//二分法
int search(int a[],int k,int len){
   int left=0;
   int right=len-1;
   int ret=-1;
   while(right>left){
      int mid=(left+right)/2;
      if(a[mid]==k){
         ret=mid;
         break;
}
      else if(a[mid]>k){
         right=mid-1;
}
      else{
         left=mid+1;
}
}
      return ret;
}
//选择排序
int max(int a[],int len){
   int maxid=0;
   for(int i=1;i<len;i++){
      if(a[i]>a[maxid]){
         maxid=i;
}
}
   return maxid;
}
int main(){
   int a[]={4,3,2,1,0};
   int len=sizeof(a)/sizeof(a[0]);
   for(int i=len-1;i>0;i--){
      int maxid=max(a,i+1);
      int t=a[maxid];
      a[maxid]=a[i];
      a[i]=t;
}
   for(int i=0;i<len;i++){
      printf("%d ",a[i]);
}
}