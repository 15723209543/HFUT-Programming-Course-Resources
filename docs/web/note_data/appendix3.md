> 本附录只整理三个课程压缩包中的实验源码。代码保持原文件内容，不把作业、可执行文件、实验报告或作废版实验混入。多文件工程按文件分别给出，代码块可直接复制。

# 程序设计基础

## 第一次实验

### 实验题目 1：任意输入三个整数，按升序输出

```cpp
#include <iostream>
using namespace std;

int main() {
	int a,b,c;
	cout<<" 请输入一个三个不同的整数： "<<endl;
	cin>>a>>b>>c;
	while(a==b||b==c||a==c) 
	{
		cout<<" 你的输入非法，请重新输入一个三个不同的整数： "<<endl;
		cin>>a>>b>>c;
	}
	if(a<b) {
		if(b<c) {
			cout<<a<<" "<<b<<" "<<c<<endl;
		} else if(a<c)
			cout<<a<<" "<<c<<" "<<b<<endl;
		else
			cout<<c<<" "<<a<<" "<<b<<endl;
	} else if(a<c)
		cout<<b<<" "<<a<<" "<<c<<endl;
	else if(b<c)
		cout<<b<<" "<<c<<" "<<a<<endl;
	else
		cout<<c<<" "<<b<<" "<<a<<endl;
	return 0;
}
```

### 实验题目 2：输入一个 4 位自然数，判断是否为回文数

```cpp
#include <iostream>
using namespace std;

int main() {
	int a,b,c,d,e;
	cout<<" 请输入一个四位数： "<<endl;
	cin>>a;
	while(a<1000||b>9999) {
		cout<<"输入非法，请重新输入"<<endl;
		cin>>a;
	}
	b=a/1000;
	e=a%10;
	c=a%1000/100;
	d=a%100/10 ;
	if(b==e&&c==d)
		cout<<a<<"是回文数"<<endl;
	else
		cout<<a<<"不是回文数"<<endl;
}
```

### 实验题目 3：根据月份和预订房间数计算宾馆每天应收总金额

```cpp
#include <iostream>
using namespace std;

int main() {
	int a,b,c;
	c=398;
	cout<<" 请依次输入月份和房间数： "<<endl;
	cin>>a>>b;
	while(a<1||a>12||b<1)
	{ 
	cout<<"输入非法，请重新输入"<<endl;
	cin>>a>>b;
	} 
	if(a==7||a==8||a==9) 
	{
		if(b>=20) 
		{
		cout<<"房间的价格是："<<b*398*(1-0.2)<<"元"<<endl;
		}
		else
		cout<<"房间的价格是："<<b*398*(1-0.15)<<"元"<<endl;
	}
	else if(b>=20)
		cout<<"房间的价格是："<<b*398*(1-0.5)<<"元"<<endl;
	else 
	cout<<"房间的价格是："<<b*398*(1-0.3)<<"元"<<endl;
}
```

### 实验题目 4：根据程序设计大赛获奖等级重新计算课程成绩

```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
	int a,b,c;
	string message; 
	c=398;
	cout<<" 请依次输入学生考试成绩和获奖名称（未获奖写无）： "<<endl;
	cin>>a>>message;
	while(a<0||a>100) 
	{
	cout<<" 输入非法，请重新依次输入学生考试成绩和获奖名称（未获奖写无）： "<<endl;
	cin>>a>>message;
	}
	if(message=="一等奖")
	b=a+10 ; 
	else if(message=="二等奖")
	b=a+8 ; 
	else if(message=="三等奖")
	b=a+5 ; 
	else if(message=="优胜奖")
	b=a+2 ;  
	else
	b=a; 
	if(b>100) 
	cout<<" 学生的成绩是： 100分"<<endl;
	else
	cout<<" 学生的考试是： "<<b<<"分"<<endl; 
}
```

### 实验题目 5：判断三个边长能否组成三角形并进一步分类

```cpp
#include <iostream>
using namespace std;

int main() {
	double a,b,c;
	cout<<" 请依次三角形三边长： "<<endl;
	cin>>a>>b>>c;
	if(a+b<=c||c+b<=a||a+c<=b||a<=0||b<=0||c<=0)
	cout<<"三角形不存在"<<endl;
	else if(a==b&b==c) 
	cout<<"三角形是等边三角形"<<endl;	
	else if(a*a+b*b==c*c||b*b+c*c==a*a||a*a+c*c==b*b) 
	cout<<"三角形是直角三角形"<<endl;	
	else
	cout<<"三角形是一般三角形"<<endl;	 
}
```

## 第二次实验

### 实验题目 1：输入年份和月份，输出该月天数并处理闰年

```cpp
#include <iostream>
using namespace std;
int main() {
	cout << "请依次输入月份和年份" << endl;
	int a, b;
	cin >> b >> a;
	if (b <= 0 || b > 12)
		cout << "输入的月份无效" << endl;
	switch(b) {
		case 1:
		case 10:
		case 12:
		case 3:
		case 5:
		case 7:
		case 8:
			cout << 31 << endl;
			break;
		case 4:
		case 6:
		case 9:
		case 11 :
			cout << 30 << endl;
			break;
		case 2:
			if ((a % 4 == 0 && a % 100 != 0) || (a % 400 == 0))
				cout << 29 << endl;
			else
				cout << 28 << endl;
	}
	return 0;
}
```

### 实验题目 2：求 1000 以内的所有自守数

```cpp
#include <iostream> 
using namespace std;

int main()
{
	cout<<"1000以内的自守卫数有"<<endl;
	int a;
	for (a=1;a<=1000;a++)
	{
		if(a<=10)
		{
		if((a*a)%10==a)
		cout<<a<<" ";
	}
		else if(a<=100)
		{
		if((a*a)%100==a)
		cout<<a<<" ";	
		}
		else 
		{
		if((a*a)%1000==a)
		cout<<a<<" ";	
		}
	}
	return 0;
}
```

### 实验题目 3：求满足“个位为 8，移到最前后为原数 4 倍”的最小自然数

```cpp
#include <iostream>
#include <cmath>
using namespace std;

int main() {
	cout<<"满足个位数是8且将个位数移到最前面所得的新数是原数的4倍的最小正整数是："<<endl;
	int a,b=0;
	for (a=1; b==0; a++) {
		if(a%10==8) {
			for(int e=1; pow(10,e)<=a; e++) {
				if(a*4==(8*pow(10,e)+(a/10)))
				{
						cout<<a<<endl;
						b=1;
				}
			}
		}
	}
	return 0;
}
```

### 实验题目 4：输出 1000 以内的所有完数

```cpp
#include <iostream>
#include <cmath>
using namespace std;


int main() {
	int a;
	cout<<"1000以下的完数有："<<endl;
	a = pow(10,3)-1;
	int b;
	int c;
	for(b=1; b<a; b++) {
		int d=0;
		for(c=1; c<b; c++) {
			if(b%c==0) {
				d=d+c;
			}
		}
		if(d==b) {
			cout<<b<<" ";
		}
		d=0;
	}
}
```

### 实验题目 5：输入正整数并输出其逆序数

```cpp
#include <iostream>
#include <cmath>
using namespace std;


int main() {
	int a,b,num;
	int sum=0;
	cout<<"请问输入一个数字："<<endl;
	cin>>num;
	while(num<0) {
		cout<<"输入非法，请重新输入"<<endl;
		cin>>num;
	}
	for(a=1; pow(10,a)<num; a++)
		b=a+1;
	int shuzi[100];
	for(int i=1; i<=b; i++,a--) {
		shuzi[i]=num%10;
		num=num/10;
	}
	for(int i=b,c=0; i>0; i--,c++) {
		sum+=shuzi[i]*pow(10,c);
	}
	cout<<"转化后数字是："<<sum<<endl;
}
```

### 实验题目 6：输入正整数并输出全部质因子

```cpp
#include <iostream>
#include <cmath>
using namespace std;


int main() {
	int a,num;
	cout<<"请问输入一个正整数："<<endl;
	cin>>num;
	while(num<0) {
		cout<<"输入非法，请重新输入"<<endl;
		cin>>num;
	}
	if(num==1)
		cout<<"他没有质因数"<<endl;
	else
		cout<<"该数字的因数有："<<endl;
	int b=0;
	for(a=2; a<=num; a++) {
		while(num%a==0) {
			num=num/a;
			cout<<a<<" ";
		}
	}
	return 0;
}
```

### 实验题目 7：使用循环输出指定数字图形

```cpp
#include <iostream>
#include <cmath>
#include <iomanip>
using namespace std;


int main() {
	int a,num;
	cout<<"请问你需要输出几行："<<endl;
	cin>>num;
	while(num<=0) {
		cout<<"输入非法，请重新输入"<<endl;
		cin>>num;
	}
	for(a=1; a<=num; a++) {
		int j;
		cout<<setw(3*a-1)<<1;
		for(j=2; j<=num-a+1; j++)
			cout<<setw(3)<<j;
		if((num-a+1)==(j-1))
			cout<<endl;
	}
	return 0;
}
```

### 实验题目 8：计算 a + aa + aaa + … + n 个 a 的和

```cpp
#include <iostream> 
#include <cmath> 
#include <iomanip> 
#include <string> 
using namespace std;

int main()
{
	int a,b,n; 
	long long sum=0;
	cout<<"输入两个正整数a和n"<<endl;
	do
	{
		cout<<"(注意a<=9)"<<endl;
		cin>>a>>n;
	}while(a<=0||a>9); 
	b=n;
	for(int i=1;i<=b;i++,n--)
	{
		sum+=pow(10,i-1)*n*a;
	}
	cout<<"a+aa+aaa+aaaa+a…a(n个a)之和"<<sum<<endl;
	return 0;
}
```

## 第三次实验

### 实验题目 1：编写 isPalindromes 函数并输出 1000 内的回文数

```cpp
#include <iostream>
#include <iomanip>
#include <cmath>
using namespace std;

bool isPalindromes(int a) {
	int a1=a,a2=a;
	int weishu;
	int i,b,c,d,e=0;
	for(i=1; a>=pow(10,i); i++);
	for(weishu=i; (weishu/2)!=i; i--) {
		a1=a1%(static_cast<int>(pow(10,i)));
		b=a1/pow(10,i-1);
		d=a2%10;
		a2=a2/10;
		if(b==d)
			e++;
	}
	if(weishu%2!=0)
		return e==((weishu/2)+1);
	else
		return e==(weishu/2);
}

int main() {
	cout<<"1000以内的回文数有：\n";
	for(int i=1; i<1000; i++)
		if(isPalindromes(i))
			cout<<left<<setw(8)<<i;
}
```

### 实验题目 2：编写 isFriend 函数判断两个正整数是否为友好数

```cpp
#include <iostream>
#include <cmath>
using namespace std;

bool isFriend(int a, int b)
{
	int sum1=0,sum2=0;
	for(int i=1; i<a; i++) {
		if(a%i==0)
			sum1=sum1+i;
	}
	for(int i=1; i<b; i++) {
		if(b%i==0)
			sum2=sum2+i;
	}
	return sum2==a&&sum1==b;
}

int main() {
	int num1,num2;
	cout<<"请输入两个正整数："<<endl;
	cin>>num1>>num2;
	while(num1<=0||num2<=0) {
		cout<<"输入非法，请重新输入"<<endl;
		cin>>num1>>num2;
	}
	if(isFriend(num1,num2)) 
	cout<<num1<<"和"<<num2<<"是友好数"<<endl;
	else
	cout<<num1<<"和"<<num2<<"不是友好数"<<endl;
	return 0;
}
```

### 实验题目 3：统计一组无序数据的平均数、中位数和众数

```cpp
#include <iostream>
#include <cstring>
using namespace std;

const int size0 = 99999;

void statisyics(const int pdata[], int n, int result[]) {
    for(int i = 0; i < n; i++) {
        result[i] = pdata[i];
    }
    int i, j, temp;
    for(i = 0; i < n-1; i++) {
        for(j = 0; j < n-i-1; j++) {
            if(result[j] > result[j+1]) {
                temp = result[j];
                result[j] = result[j+1];
                result[j+1] = temp;
            }
        }
    }
}

int main() {
    cout << "请输入数组大小：" << endl;
    int size = 0;
    int a[size0];
    cin >> size;
    cout << "请输入数组数字：" << endl;
    for(int i = 0; i < size; i++) {
        cin >> a[i];
    }
    int result[size0];
    statisyics(a, size, result);
    
    int sum = 0;
    for(int i = 0; i < size; i++) {
        sum += result[i];
    }
    cout << "平均数是：" << 1.0 * sum / size << endl;
    
    if(size % 2 == 0) {
        cout << "中位数是：" << (result[size/2] + result[size/2 - 1]) / 2.0 << endl;
    } else {
        cout << "中位数是：" << result[size/2] << endl;
    }
    
    int mosttime,count=1,maxcount=0;
	for(int i=0; i<size; i++) {
		if(result[i]==result[i+1]) {
			count++;
			
		} else
			count=1;
		if(maxcount<count) {
			mosttime=result[i];
			maxcount=count;
		}
	}
	cout<<"众数是："<<mosttime<<endl;
    return 0;
}
```

### 实验题目 4：编写 strtran 函数实现字符串字母大小写互换

```cpp
#include <iostream>
#include <cstring>
using namespace std;

char *criterion(char *str) {
	char *ptr = str;
	while (*ptr != '\0') {
		if (*ptr >= 'a' && *ptr <= 'z') {
			*ptr = *ptr - 'a' + 'A';
		} else if (*ptr >= 'A' && *ptr <= 'Z') {
			*ptr = *ptr - 'A' + 'a';
		}
		ptr++;
	}
	return str;
}

int main() {
	cout<<"请输入字符串："<<endl;
	char message[1000];
	cin.getline(message,1000);
	cout<<"变化后输出的字符串："<<  criterion(message)<<endl;
	return 0;
}
```

### 实验题目 5：不使用数学函数，利用级数计算 cos(x)

```cpp
#include <iostream>
#include <cmath>
#include <iomanip>
using namespace std;

double myCos(double x) {
	double cos=1;
	double c,b=0;
	x=x*M_PI/180;
	int count=0;
	int i,j;
	for(i=2; i<100; i+=2) {
		c=pow(x,i);
		for(j=i; j!=0; j--)
			c=c/j;
		if(count%2==0)
			cos=cos-c;
		else
			cos=cos+c;
		count++;
	}
	return cos;
}

int main() {
	double a;
	cout<<"请输入角度："<<endl;
	cin>>a;
	cout<<"cos("<<a<<")="<<showpoint<<setprecision(8)<<myCos(a)<<endl;
	return 0;
}
```

## 第四次实验

### 实验题目 1：输入 10 个整数并使用选择法排序

```cpp
#include <iostream>
#include <cmath>
#include <iomanip>
#include <string>
using namespace std;

void selectSort(int a[ ], int arraySize) {
	for(int loop = 0; loop < arraySize - 1; loop++) {
		for(int i = loop + 1; i < arraySize; i++)
			if(a[i] < a[loop]) {
				int temp = a[loop];
				a[loop] = a[i];
				a[i] = temp;
			}
	}
}

int main() {
	const int MAX_NUM = 10;
	int loop;
	int array[MAX_NUM] ;
	cout<<"请输入10个数字：";
	for(int i=0; i<10; i++)
		cin>>array[i];
	selectSort(array, MAX_NUM);
	cout<<"排序后输出的10个数字：";
	for(int i=0; i<10; i++)
		cout<<array[i]<<" ";
	return 0;
}
```

### 实验题目 2：在 10 个有序整数中使用二分法查找指定数

```cpp
#include <iostream>
#include <cmath>
#include <iomanip>
#include <string>
using namespace std;

int binarySearch(const int list[], int key, int listSize) {
	int low = 0;
	int high = listSize - 1;
	while (high >= low) {
		int mid = (low + high) / 2;
		if (key < list[mid])
			high = mid - 1;
		else if (key == list[mid])
			return mid;
		else
			low = mid + 1;
	}
	return -1;
}

int main() {
	const int MAX_NUM = 10;
	int key;
	int array[MAX_NUM] ;
	cout<<"请输入10个数字(有序)：";
	for(int i=0; i<10; i++)
		cin>>array[i];
	cout<<"请输入需要查询的数字：";
	cin>>key;
	if(binarySearch(array, key ,MAX_NUM)==-1)
		cout<<"未查询到";
	else
		cout<<"查询结果："<<binarySearch(array, key ,MAX_NUM);
	return 0;
}
```

### 实验题目 3：统计英文字符串中每个字母出现的频率（忽略大小写）

```cpp
#include <iostream>
#include <cmath>
#include <iomanip>
#include <string>
using namespace std;

char bigtosmall(char s) {
	int a;
	a=s;
	a=a+32;
	s=a;
	return s;
}

int main() {
	const int MAX_NUM = 9999;
	string s;
	char array[MAX_NUM] ;
	cout<<"请输入字符串：";
	getline(cin,s);
	int length=s.length();
	for(int i=0; i<length; i++) {
		array[i]=s.at(i);
		if(array[i]>='A'&&array[i]<='Z')
			array[i]=bigtosmall(s.at(i));
	}
	for(int i=97; i<123; i++) {
		char key=i;
		int count=0;
		for(int j=0; j<length; j++) {
			if(key==array[j])
				count++;
		}
		if(count!=0)
			cout<<"字符串中的"<<key<<"有" <<count<<"个"<<endl;
	}
	return 0;
}
```

### 实验题目 4：将一个正整数转换为字符串

```cpp
#include <iostream>
#include <cmath>
#include <iomanip>
#include <string>
using namespace std;

const int MAX_NUM = 9999;

void inttochar(char array[MAX_NUM],int s) {
	int length;
	for(length=1; s>pow(10,length) ; length++) ;
	int len=length;
	for(int i=0; length>0; length--,i++) {
		int num=s/static_cast<int>(pow(10,(length-1)));
		array[i]=static_cast<char>(num+'0');
		s=s%(static_cast<int>(pow(10,(length-1))));
	}
	for(int i=0; i<len; i++) {
		cout<<array[i];
	}
}


int main() {
	int s;
	char array[MAX_NUM] ;
	cout<<"请输入数字：";
	cin>>s;
	if(s>=0) {
		cout<<"请输出字符串：";
		inttochar(array,s);
	} else {
		int abss=s;
		s=(-1)*s;
		cout<<"请输出字符串：-";
		inttochar(array,s);
	}
	return 0;
}
```

### 实验题目 5：将一个字符串插入另一个字符串的指定位置

```cpp
#include <iostream>
#include <cmath>
#include <iomanip>
#include <string>
using namespace std;

int main() {
	string message1,message2;
	int num;
	cout<<"请输入字符串1：";
	cin>>message1;
	cout<<"请输入字符串2：";
	cin>>message2;
	cout<<"请输入字符串1插入字符串2位置：";
	cin>>num;
	int len1=message1.length();
	int len2=message2.length();
	char s[9999];
	int i;
	for(i=0; i<num-1; i++)
		s[i]=message2.at(i);
	for(; i<(len1+num-1); i++)
		s[i]=message1.at(i-(num-1));
	for(; i<(len1+len2); i++)
		s[i]=message2.at(i-len1);
	cout<<"输出字符串是：";
	for(int j=0; j<(len1+len2); j++)
		cout<<s[j];
	return 0;
}
```

### 实验题目 6：判断输入的身份证号码是否有效

```cpp
#include <iostream>
#include <string>
#include <cstdlib>
#include <ctime>

using namespace std;

int stringToInt(string str) {
    int result = 0;
    for (int i = 0; i < str.length(); i++) {
        result = result * 10 + (str[i] - '0');
    }
    return result;
}

bool checkRegion(string code) {
    for (int i = 0; i < 6; i++) {
        if (!isdigit(code[i])) {
            return false;
        }
    }
    int provinceCode = 0;
    for (int i = 0; i < 2; i++) {
        provinceCode = provinceCode * 10 + (code[i] - '0');
    }
    if (provinceCode < 11 || provinceCode > 70) {
        return false;
    }
    return true;
}

bool isLeapYear(int year) {
    return (year % 4 == 0 && year % 100 != 0) || (year % 400 == 0);
}

bool checkBirthdate(string code) {
    string birthDate = code.substr(6, 8);
    string yearStr = birthDate.substr(0, 4);
    string monthStr = birthDate.substr(4, 2);
    string dayStr = birthDate.substr(6, 2);
    int year = stringToInt(yearStr);
    int month = stringToInt(monthStr);
    int day = stringToInt(dayStr);
    if (month < 1 || month > 12) {
        return false;
    }
    int daysInMonth[12] = {31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31};
    if (isLeapYear(year)) {
        daysInMonth[1] = 29;  
    }
    if (day < 1 || day > daysInMonth[month - 1]) {
        return false;
    }
    return true;
}

bool checkChecksum(string code) {
    int factors[17] = {7, 9, 10, 5, 8, 4, 2, 1, 6, 3, 7, 9, 10, 5, 8, 4, 2};
    char checksumMap[11] = {'1', '0', 'X', '9', '8', '7', '6', '5', '4', '3', '2'};
    int total = 0;
    for (int i = 0; i < 17; i++) {
        total += (code[i] - '0') * factors[i];
    }
    int remainder = total % 11;
    char correctChecksum = checksumMap[remainder];
    char inputChecksum = code[17];
    return inputChecksum == correctChecksum;
}

int main() {
    string idCard;
    cout << "请输入身份证号码: ";
    cin >> idCard;
    while(idCard.length() != 18) {
        cout << "无效的身份证号码，长度必须为18位，请重新输入：" ;
       cin >> idCard;
    }
    bool regionValid = checkRegion(idCard);
    bool birthdateValid = checkBirthdate(idCard);
    bool checksumValid = checkChecksum(idCard);
    cout << "地区码验证: " << (regionValid ? "通过" : "失败") << endl;
    cout << "生日验证: " << (birthdateValid ? "通过" : "失败") << endl;
    cout << "校验码验证: " << (checksumValid ? "通过" : "失败") << endl;
    if (regionValid && birthdateValid && checksumValid) {
        cout << "这是一个有效的身份证号码" << endl;
    } else {
        cout << "这是一个无效的身份证号码" << endl;
    }
    return 0;
}
```

### 实验题目 7：预处理英文字符串后判断是否为回文

```cpp
#include <iostream>
#include <cmath>
#include <iomanip>
#include <string>
using namespace std;

char bigtosmall(char s) {
	int a;
	a=s;
	a=a+32;
	s=a;
	return s;
}

int main() {
	int i,length,count=0;
	int count0=0;
	string message1;
	char message2[200];
	char s[200];
	cout<<"请输入字符串（以回车结束）：";
	getline(cin,message1);
	int len1=message1.length();
	for(i=0; i<len1; i++) {
		if(isalpha(message1[i])) {
			message2[count]=message1[i];
			count++;
		}
	}
	for(i=0; i<count; i++) {
		if(message2[i]<91&&message2[i]>64) {
			message2[i]=bigtosmall(message2[i]) ;
		}
	}
	for(i=0; i<count; i++) {
		if(message2[i]==message2[count-i-1])
			count0++;
	}
	if(count0==count)
		cout<<"是回文字符串";
	else
		cout<<"不是回文字符串";
	return 0;
}
```

### 实验题目 8：打印杨辉三角前 10 行

```cpp
#include <iostream>
#include <cmath>
#include <iomanip>
#include <string>
using namespace std;

int main() {
    int array[99][99] = {0};  
    int size;
    cout << "请问需要输出多少行杨辉三角：";
    cin>>size; 
    for(int i = 0; i < size; i++) {
        array[i][0] = 1;  
        for(int j = 1; j <= i; j++) {
            array[i][j] = array[i-1][j-1] + array[i-1][j];
        }
    }
    cout << "输出杨辉三角：" << endl;
    for(int i = 0; i < size; i++) {
        cout << setw((size-i)*3) << "";
        for(int j = 0; j <= i; j++) 
            cout << setw(6) << array[i][j];
        cout << "\n";
    }
    return 0;
}
```

### 实验题目 9：使用 new/delete 实现动态数组扩展

```cpp
#include <iostream>
using namespace std;

int main() {
    int m, n;
    cout << "请输入初始数组大小 m: ";
    cin >> m;
    int* Array1= new int[m]; 
    cout << "请输入 " << m << " 个整数:" << endl;
    for (int i = 0; i < m; i++) {
        cin >> Array1[i];
    }
    cout << "\n初始数组内容: ";
    for (int i = 0; i < m; i++) {
        cout << Array1[i] << " ";
    }
    cout << "\n请输入要扩展的元素数量 n: ";
    cin >> n;
    int* Array2= new int[m + n];
    for (int i = 0; i < m; i++) {
        Array2[i] = Array1[i];
    }
    delete[] Array1;
    cout << "请输入 " << n << " 个新的整数:" << endl;
    for (int i = 0; i < n; i++) {
        cin >> Array2[m + i];
    }
    cout << "\n扩展后的数组内容 (" << m + n << " 个元素): ";
    for (int i = 0; i < m + n; i++) {
        cout << Array2[i] << " ";
    }
    delete[] Array2;
    return 0;
}
```

## 第五次实验

### 实验题目 1：设计 Point 点类并测试构造、距离、平移、旋转与输出

```cpp
#include <iostream>
#include <cmath>
#include <iomanip>
#include <string>
#include <cstring>
#include <cstdlib>
#include <ctime>
#include <vector>
#include <algorithm>
using namespace std;

class Point {
	private:
		double x;
		double y;
	public:
		Point(double xx = 0,  double yy = 0) {
			x=xx;
			y=yy;
		}
		void pan(double delta_x, double delta_y) {
			x=x+delta_x;
			y=y+delta_y;
		}
		void rotate(double alpha) {
			double length,alphabefore,alphanow;
			length=pow((x*x+y*y),0.5);
			alphabefore=atan(y/x);
			alphanow=alphabefore+alpha/180*M_PI;
			x=length*cos(alphanow);
			y=length*sin(alphanow);
		}
		double getX() {
			return x;
		}
		double getY() {
			return y;
		}
		void display() {
			cout<<"坐标是：("<<x<<","<<y<<")"<<endl;
		}
		double dist() {
			return pow((x*x+y*y),0.5);
		}
};

int main() {
	int n;
	cout<<"请输入p坐标：";
	int x,y;
	cin>>x>>y;
	Point p(x,y);
	cout<<"1-平移p点；2-旋转p点；3-返回坐标；4-计算当前距离原点的值;0-退出。请输入操作：";
	cin>>n;
	while(n!=0) {
		switch(n) {
			case 1:
				cout<<"请输入x、y的平移量：";
				double x,y;
				cin>>x>>y;
				p.pan(x,y);
				break;
			case 2:
				cout<<"请输入旋转量：";
				double jiaodu;
				cin>>jiaodu;
				p.rotate(jiaodu);
				break;
			case 3:
				p.display();
				break;
			case 4:
				cout<<"距离长度是："<<p.dist()<<endl;
				break;
			default:
				cout<<"输入非法，请重新选择";
		}
		cout<<"1-平移p点；2-旋转p点；3-返回坐标；4-计算当前距离原点的值;0-退出。请输入操作：";
		cin>>n;
	}
}
```

### 实验题目 2：实现 MyString 字符串类的构造、拷贝构造、析构与输出

```cpp
#include <iostream>
#include <cmath>
#include <iomanip>
#include <string>
#include <cstring>
#include <cstdlib>
#include <ctime>
#include <vector>
#include <algorithm>
using namespace std;

class MyString {
	private:
		char *p;
		int len;
	public:
		MyString(char *p = NULL );
		MyString(MyString &other);
		~MyString();
		void show();
};

MyString::MyString(char *message) {
	len=strlen(message);
	p=new char[len];
	p=message;
}

MyString::MyString(MyString &other) {
	len=other.len;
	p=new char[len];
	p=other.p;
}

MyString::~MyString() {
	cout<<"调用析构函数"<<endl;
	delete[] p;
}

void MyString::show() {
	cout<<p<<endl;
}

int main() {
	char s1_arr[999];
	cout << "请输入s1: ";
	cin.getline(s1_arr, 999);
	MyString s1(s1_arr);
	cout<<"现在s1的内容是：";
	s1.show();
	cout<<"现在把s1复制给s2"<<endl;
	MyString s2(s1);
	cout<<"现在s2的内容是：";
	s2.show();
	cout<<"现在s1的内容是：";
	s1.show();
}
```

### 实验题目 3：实现 Point、Line、Polygon 类并计算多边形周长和面积

**文件：`tuxing.h`**

```cpp
#ifndef TUXING_H
#define TUXING_H

#include <iostream>
#include <cmath>
#include <iomanip>
#include <string>
#include <cstring>
#include <cstdlib>
#include <ctime>
#include <vector>
#include <algorithm>
using namespace std;

class Point {
private:
    int x, y;
public:
    Point(int x=0, int y=0) {
        this->x = x;  
        this->y = y;
    }
    int getX() {
        return x;
    }
    int getY() {
        return y;
    }
    void show() {
        cout<<"("<<x<<","<<y<<")";
    }
};

class Line {
private:
    Point p1, p2;
public:
    Line(int x1, int y1, int x2, int y2) :p1(x1,y1),p2(x2,y2) {}
    Line(Point p1, Point p2):p1(p1),p2(p2) {}
    Line():p1(),p2() {}
    double length() {
        return pow((pow((p1.getX()-p2.getX()),2)+pow((p1.getY()-p2.getY()),2)),0.5);
    }
    Point getP1() {
        return p1;  
    }
    Point getP2() {
        return p2;  
    }
    void show() {
        cout<<"两个坐标是:";
        p1.show();
        cout<<"、";
        p2.show();
        cout << "，长度：" << length() << endl;
    }
};

class Polygon {
private:
    Line *p;
    int edges;
public:
    Polygon(Line *line, int edge_num) {
        edges = edge_num;
        p = new Line[edge_num];
        for(int i = 0; i < edge_num; i++) {
            p[i] = line[i];  
        }
    }
    Polygon(Point *point, int point_num) {
        edges = point_num;
        p = new Line[point_num];
        for(int i=0; i<edges-1; i++) {
            p[i] = Line(point[i],point[i+1]);
        }
        p[edges-1] = Line(point[edges-1],point[0]);
    }
    Polygon(const Polygon &other) {
        edges = other.edges;
        p = new Line[edges];
        for(int i = 0; i < edges; i++) {
            p[i] = other.p[i]; 
        }
    }
    Polygon& operator=(const Polygon &other) {
        if(this != &other) {
            delete[] p;
            edges = other.edges;
            p = new Line[edges];
            for(int i = 0; i < edges; i++) {
                p[i] = other.p[i];
            }
        }
        return *this;
    }
    
    double getArea() {
        double area = 0.0;
        Point *points = new Point[edges];
        for(int i = 0; i < edges; i++) {
            points[i] = p[i].getP1();
        }
        
        for(int i = 0; i < edges; i++) {
            int j = (i + 1) % edges;
            area += points[i].getX() * points[j].getY();
            area -= points[j].getX() * points[i].getY();
        }
        
        delete[] points;
        return abs(area) / 2.0;
    }
    
    double getPerimeter() {
        double sum = 0;
        for(int i = 0; i < edges; i++) {
            sum += p[i].length();
        }
        return sum;
    }
    
    void show() {
        cout << "这是一个" << edges << "边形" << endl;
        for(int i = 0; i < edges; i++) {
            cout << "边" << i+1 << ": ";
            p[i].show();
        }
        cout << "周长：" << getPerimeter() << "，面积：" << getArea() << endl;
    }
    
    ~Polygon() {
        delete[] p;
        cout << "Polygon析构函数被调用" << endl;
    }
};

#endif
```

**文件：`tuxing.cpp`**

```cpp
#ifndef TUXING_H
#define TUXING_H

#include <iostream>
#include <cmath>
#include <iomanip>
#include <string>
#include <cstring>
#include <cstdlib>
#include <ctime>
#include <vector>
#include <algorithm>
using namespace std;

class Point {
	private:
		int x, y;
	public:
		Point(int x=0, int y=0) {
			this->x = x;
			this->y = y;
		}
		int getX() {
			return x;
		}
		int getY() {
			return y;
		}
		void show() {
			cout<<"("<<x<<","<<y<<")";
		}
};

class Line {
	private:
		Point p1, p2;
	public:
		Line(int x1, int y1, int x2, int y2) :p1(x1,y1),p2(x2,y2) {}
		Line(Point p1, Point p2):p1(p1),p2(p2) {}
		Line():p1(),p2() {}
		double length() {
			return pow((pow((p1.getX()-p2.getX()),2)+pow((p1.getY()-p2.getY()),2)),0.5);
		}
		Point getP1() {
			return p1;
		}
		Point getP2() {
			return p2;
		}
		void show() {
			cout<<"两个坐标是:";
			p1.show();
			cout<<"、";
			p2.show();
			cout << "，长度：" << length() << endl;
		}
};

class Polygon {
	private:
		Line *p;
		int edges;
	public:
		Polygon(Line *line, int edge_num) {
			edges = edge_num;
			p = new Line[edge_num];
			for(int i = 0; i < edge_num; i++) {
				p[i] = line[i];
			}
		}
		Polygon(Point *point, int point_num) {
			edges = point_num;
			p = new Line[point_num];
			for(int i=0; i<edges-1; i++) {
				p[i] = Line(point[i],point[i+1]);
			}
			p[edges-1] = Line(point[edges-1],point[0]);
		}
		Polygon(const Polygon &other) {
			edges = other.edges;
			p = new Line[edges];
			for(int i = 0; i < edges; i++) {
				p[i] = other.p[i];
			}
		}
		Polygon& operator=(const Polygon &other) {
			if(this != &other) {
				delete[] p;
				edges = other.edges;
				p = new Line[edges];
				for(int i = 0; i < edges; i++) {
					p[i] = other.p[i];
				}
			}
			return *this;
		}
		double getArea() {
        double area = 0.0;
        Point *points = new Point[edges];
        for(int i = 0; i < edges; i++) {
            points[i] = p[i].getP1();
        }
        for(int i = 0; i < edges; i++) {
            int j = (i + 1) % edges;
            area += points[i].getX() * points[j].getY();
            area -= points[j].getX() * points[i].getY();
        }
        delete[] points;
        return abs(area) / 2.0;
    }
		double getPerimeter() {
			double sum=0;
			for(int i=0; i<edges; i++) {
				sum=sum+p[i].length();
			}
			return sum;
		}
		void show() {
			cout<<
			    cout<<"周长："<< getPerimeter()<<"面积"<< getArea()<<endl;
		}
		~Polygon() {
			cout<<"有析构函数被调用"<<endl;
			delete[] p;
		}
};

#endif
```

**文件：`第五次实验第三题.cpp`**

```cpp
#include "tuxing.h"

int main() {
	cout << "现在进行测试Point类" << endl;
	Point p1(1, 2);
	Point p2(4, 6);
	cout << "点p1: ";
	p1.show();
	cout << endl;
	cout << "点p2: ";
	p2.show();
	cout << "\n\n现在进行测试Line类" << endl;
	cout << "方法一：通过两个点类构造" << endl;
	Line line1(p1, p2);
	cout << "线段1: ";
	line1.show();
	cout << "线段1长度: " << line1.length() ;
	Line line2(3, 1, 8, 4);
	cout << "\n方法二：通过两个点的坐标构造" << endl;
	cout << "线段2: ";
	line2.show();
	cout << "线段2长度: " << line2.length() ;
	cout << "\n\n现在进行测试Polygon类"<<endl;
	cout << "方法一：通过Line数组构造" << endl;
	Line lines[3] = {
		Line(Point(0,0), Point(4,0)),
		Line(Point(4,0), Point(4,3)),
		Line(Point(4,3), Point(0,0))
	};
	cout << "triangle1是:" << endl;
	Polygon triangle1(lines, 3);
	triangle1.show();
	cout << "方法二：通过Point数组构造" << endl;
	Point points[4] = {
		Point(0,0),
		Point(5,0),
		Point(5,4),
		Point(0,4)
	};
	cout << "triangle2是:" << endl;
	Polygon rectangle(points, 4);
	rectangle.show();
	cout << "\nPolygon类的拷贝构造测试\n现在把triangle1拷贝给triangle2" << endl;
	Polygon triangle2 = triangle1;
	cout << "拷贝后的triangle2是:" << endl;
	triangle2.show();
	cout << "\nPolygon类测试复杂多边形" << endl;
	Point pentagonPoints[5] = {
		Point(0,0),
		Point(3,1),
		Point(4,4),
		Point(1,5),
		Point(-1,3)
	};
	Polygon pentagon(pentagonPoints, 5);
	pentagon.show();
	cout << "\n程序结束，测试析构函数：" << endl;
	return 0;
}
```

## 第六次实验

### 实验题目 1：Person 与 Student：测试继承中的同名函数隐藏

```cpp
#include <iostream>
#include <string>
#include <cstring>
using namespace std;

class Person {
	private:
		string sex;
		string name;
	public:
		Person(string cinname,string cinsex) {
			name = cinname;  
			sex = cinsex;
		}
		void dispInfo() {
			cout<<"姓名："<<name<<endl;
			cout<<"性别："<<sex<<endl;
		}
};

class Student : public Person {
	private:
		string id;
		string major;
	public:
		Student(string cinname,string cinsex,string cinid,string cinmajor) :Person(cinname,cinsex) {
			id = cinid;     
			major = cinmajor;
		}
		Student(Person cinperson,string cinid,string cinmajor) :Person(cinperson) {
			id = cinid;      
			major = cinmajor;
		}
		void dispInfo() {
			cout<<"学号："<<id<<endl;   
			cout<<"专业："<<major<<endl;
		}
		string getId() {
			return id;
		}
		string getMajor() {
			return major;
		}
};

int main() {
	string name, sex, major,id;
	cout<<"请依次输入Person的姓名、性别（回车换行）"<<endl;
	getline(cin,name);
	getline(cin,sex);
	Person p(name, sex) ;
	cout<<"输出Person的信息:"<<endl;
	p.dispInfo();
	cout<<"请依次输入Student1的姓名、性别、专业、学号（回车换行）"<<endl;
	getline(cin,name);
	getline(cin,sex);
	getline(cin,major);
	getline(cin,id);
	Student s1(name, sex, id, major); 
	cout<<"输出Student1的信息："<<endl;
	s1.dispInfo();
	cout<<"请依次输入Student2的专业、学号（回车换行）[Person派生]"<<endl;
	getline(cin,major);
	getline(cin,id);
	Student s2(p,id, major);
	cout<<"输出Student2的信息："<<endl;
	s2.Person::dispInfo();
	s2.dispInfo();
}
```

### 实验题目 2：使用虚基类设计 StudentAssistant 多继承结构

```cpp
#include <iostream>
#include <string>
#include <cstring>
using namespace std;

class Person {
	protected:
		string sex;
		string name;
	public:
		Person(string cinname,string cinsex) {
			name = cinname;
			sex = cinsex;
		}
		void dispInfo() {
			cout<<"姓名："<<name<<endl;
			cout<<"性别："<<sex<<endl;
		}
};

class Student : virtual public Person {
	protected:
		string id;
		string major;
	public:
		Student(string cinname,string cinsex,string cinid,string cinmajor) :Person(cinname,cinsex) {
			id = cinid;
			major = cinmajor;
		}
		Student(Person cinperson,string cinid,string cinmajor) :Person(cinperson) {
			id = cinid;
			major = cinmajor;
		}
		void dispInfo() {
			Person::dispInfo();
			cout<<"学号："<<id<<endl;
			cout<<"专业："<<major<<endl;
		}
		string getId() {
			return id;
		}
		string getMajor() {
			return major;
		}
};

class Assistant : virtual public Person {
	protected:
		double salary;
	public:
		Assistant(string cinname,string cinsex,double cinsalary) :Person(cinname,cinsex) {
			salary=cinsalary;
		}
		Assistant(Person cinperson,double cinsalary) :Person(cinperson) {
			salary=cinsalary;
		}
		void dispInfo() {
			Person::dispInfo();
			cout<<"工资："<<salary<<endl;
		}
		double getsalary() {
			return salary;
		}
};

class StudentAssistant: public Student, public Assistant {
	public:
		StudentAssistant(string n, string s, string i, string m, double sal)
			: Person(n, s), Student(n, s, i, m), Assistant(n, s, sal) { }
		StudentAssistant(Person p, Student s,Assistant a)
			: Person(p), Student(s), Assistant(a) { }
		void dispInfo() {
			Person::dispInfo();
			cout<<"工资："<<salary<<endl;
			cout<<"学号："<<id<<endl;
			cout<<"专业："<<major<<endl;
		}
};

int main() {
	string name, sex, major,id;
	double salary;
	cout<<"请依次输入Person的姓名、性别（回车换行）"<<endl;
	getline(cin,name);
	getline(cin,sex);
	Person p(name, sex) ;
	cout<<"输出Person的信息："<<endl;
	p.dispInfo();

	cout<<"请依次输入Student1的姓名、性别、专业、学号（回车换行）"<<endl;
	getline(cin,name);
	getline(cin,sex);
	getline(cin,major);
	getline(cin,id);
	Student s1(name, sex, id, major);
	cout<<"输出Student1的信息："<<endl;
	s1.dispInfo();

	cout<<"请依次输入Student2的专业、学号（回车换行）[Person派生]"<<endl;
	getline(cin,major);
	getline(cin,id);
	Student s2(p,id, major);
	cout<<"输出Student2的信息："<<endl;
	s2.dispInfo();

	cout<<"请依次输入Assistant1的姓名、性别、工资（回车换行）"<<endl;
	getline(cin,name);
	getline(cin,sex);
	cin>>salary;
	cin.ignore();
	Assistant a1(name, sex, salary);
	cout<<"输出Assistant1的信息："<<endl;
	a1.dispInfo();

	cout<<"请依次输入Assistant2的工资（回车换行）[Person派生]"<<endl;
	cin>>salary;
	cin.ignore();
	Assistant a2(p,salary);
	cout<<"输出Assistant2的信息："<<endl;
	a2.dispInfo();

	cout<<"输入StudentAssistant1的姓名、性别、专业、学号、工资（回车换行）"<<endl;
	getline(cin,name);
	getline(cin,sex);
	getline(cin,major);
	getline(cin,id);
	cin>>salary;
	cin.ignore();
	StudentAssistant sa1(name, sex, id, major,salary);
	cout<<"输出StudentAssistant1的信息："<<endl;
	sa1.dispInfo();

	cout<<"输出StudentAssistant2[Person、Student2、Assistant2派生]的信息："<<endl;
	StudentAssistant sa2(p,s2,a2);
	sa2.dispInfo();
}
```

### 实验题目 3：使用 Shape 抽象类、Rectangle/Circle 与基类指针实现多态

```cpp
#include <iostream>
using namespace std;

#define PI 3.14159

class Shape {
	private:
		double x,y;
	public:
		virtual double getArea()=0;
		virtual double getPerimeter()=0;
};

class Rectangle : public Shape {
	private:
		double width;
		double height;
	public:
		Rectangle(double width,double height) {
			this->width=width;
			this->height=height;
		}
		virtual double getArea() {
			return width*height;
		}
		virtual double getPerimeter() {
			return 2*width+2*height;
		}
};

class Circle : public Shape {
	private:
		double radius;
	public:
		Circle(double radius) {
			this->radius=radius;
		}
		virtual double getArea() {
			return radius*radius*PI;
		}
		virtual double getPerimeter() {
			return 2*PI*radius;
		}
};

void show(Shape *s) {
	cout << "面积：" << s->getArea() << endl;
	cout << "周长：" << s->getPerimeter() << endl;
}


int main() {
	double width, height, radius, side;
	cout<<"请输入长方形长和宽：";
	cin >> width >> height ;
	Rectangle rect(width, height);
	show(&rect);
	cout<<"请输入圆的半径：";
	cin>> radius ;
	Circle cir(radius);
	show(&cir);
	return 0;
}
```

# 数据结构

## 第一次实验

### 实验题目 1：在递增有序顺序表中插入元素并保持有序

**文件：`SeqList.h`**

```cpp
#ifndef SEQLIST_H
#define SEQLIST_H

// 定义元素类型
typedef int elemenType;

// 定义错误码枚举
enum error_code {
    success,        // 操作成功
    fail,           //程序运行错误 
    overflow,       // 表满溢出
    underflow,      // 表空下溢
    range_error     // 序号越界
};

const int maxLen = 100;   // 顺序表最大容量

class SeqList {
public:
	//顺序线性表正常定义（开始） 
    SeqList();                          // 构造函数，初始化空表
    int Length() const;                 // 求表长
    error_code Get_element(int i, elemenType &x) const;  // 按序号取元素
    int Locate(elemenType x) const;     // 按值查找，返回序号（从1开始），0表示不存在
    error_code Insert(int i, elemenType x);   // 插入元素到第i个位置
    error_code Delete_element(int i);         // 删除第i个元素
    void print();                             //打印表格 
    //顺序线性表正常定义（结束） 
    
    //题目要求
	error_code insert_up_number(elemenType x) ;        //在递增元素中插入数字 

private:
    elemenType data[maxLen];
    int count;      // 当前元素个数
};

#endif
```

**文件：`SeqList.cpp`**

```cpp
#include <iostream>
#include "SeqList.h"
using namespace std; 

//顺序线性表正常定义（开始） 
// 初始化
SeqList::SeqList() {
    count = 0;
}

// 求长度
int SeqList::Length() const {
    return count;
}

// 按序号取元素
error_code SeqList::Get_element(int i, elemenType &x) const {
    if (i < 1 || i > count) {
        return range_error;
    }
    x = data[i - 1];
    return success;
}

// 按值查找，返回序号（从1开始），不存在返回0
int SeqList::Locate(elemenType x) const {
    for (int i = 0; i < count; i++) {
        if (data[i] == x) {
            return i + 1;
        }
    }
    return 0;
}

// 插入元素到第i个位置
error_code SeqList::Insert(int i, elemenType x) {
    if (count == maxLen) {
        return overflow;          // 表满
    }
    if (i < 1 || i > count + 1) {
        return range_error;       // 插入位置非法
    }
    // 从最后一个元素开始向后移动
    for (int j = count; j >= i; j--) {
        data[j] = data[j - 1];
    }
    data[i - 1] = x;
    count++;
    return success;
}

// 删除第i个元素
error_code SeqList::Delete_element(int i) {
    if (count == 0) {
        return underflow;         // 空表
    }
    if (i < 1 || i > count) {
        return range_error;       // 删除位置非法
    }
    // 将后面的元素前移
    for (int j = i; j < count; j++) {
        data[j - 1] = data[j];
    }
    count--;
    return success;
}

void SeqList::print(){
	cout<<"当前线性表中数据：";
	for(int i=0;i<count;i++){
		cout<<data[i]<<" ";
	} 
	cout<<endl;
}
//顺序线性表正常定义（结束）

//题目要求
//在递增元素中插入数字 
error_code SeqList::insert_up_number(elemenType x){
	int weizhi=-1;       //记录插入位置 
	if(x<data[0]){
		weizhi=0; 
	} 
	else if(x>data[count-1]){
		weizhi=count;
	}
	else{
		for(int i=0;i<count;i++){
			if(x>data[i]&&x<data[i+1]){
				weizhi=i+1;
				break;
			}
		}
	}
	if (weizhi==-1){
		return fail;          //这种情况是程序运行错误，即没有找到正确数据 
	}
	else{
		count++;
		if(count>maxLen) {
			return overflow;
		}
	} 
	// 将后面的元素前移
	for(int i=count;i>weizhi;i--){
		data[i]=data[i-1];
	}
	data[weizhi]=x;
	return success;
}
```

**文件：`main.cpp`**

```cpp
#include <iostream>
#include "SeqList.h"
using namespace std; 
/* 1)在一个递增有序的顺序表L中插入一个值为x的元素，并保持其递增有序特性。实验测试数据基本要求：
顺序表元素为 （10,20,30,40,50,60,70,80,90,100）,
x分别为25，85，110和8 */

int main() {
	SeqList L;
    int init[] = {10, 20, 30, 40, 50, 60, 70, 80, 90, 100};
    for (int i = 0; i < 10; ++i) {
        L.Insert(i + 1, init[i]);   
    }
    cout << "初始顺序表: "<< endl;
    L.print();
    // 测试数据
    int testVals[] = {25, 85, 110, 8};
    for (int idx = 0; idx < 4; ++idx) {
        int x = testVals[idx];
        error_code ec = L.insert_up_number(x);
        if (ec == success) {
            cout << "插入" << x << "后: "<< endl;
            L.print();
        } else if (ec == overflow) {
            cout << "插入" << x << "失败：表已满" << endl;
        } else {
            cout << "插入" << x << "失败：其他错误" << endl;
        }
    }
	return 0;
}
```

### 实验题目 2：将顺序表中的奇数项与偶数项分解到两个新顺序表

**文件：`SeqList.h`**

```cpp
#ifndef SEQLIST_H
#define SEQLIST_H

// 定义元素类型
typedef int elemenType;

// 定义错误码枚举
enum error_code {
    success,        // 操作成功
    fail,           //程序运行错误 
    overflow,       // 表满溢出
    underflow,      // 表空下溢
    range_error     // 序号越界
};

const int maxLen = 100;   // 顺序表最大容量

class SeqList {
public:
	//顺序线性表正常定义（开始） 
    SeqList();                          // 构造函数，初始化空表
    int Length() const;                 // 求表长
    error_code Get_element(int i, elemenType &x) const;  // 按序号取元素
    int Locate(elemenType x) const;     // 按值查找，返回序号（从1开始），0表示不存在
    error_code Insert(int i, elemenType x);   // 插入元素到第i个位置
    error_code Delete_element(int i);         // 删除第i个元素
    void print();                             //打印表格 
    //顺序线性表正常定义（结束） 
    
    //题目要求
	error_code breakoddandeven(SeqList &odd,SeqList &even) ;        //分开奇偶 

private:
    elemenType data[maxLen];
    int count;      // 当前元素个数
};

#endif
```

**文件：`SeqList.cpp`**

```cpp
#include <iostream>
#include "SeqList.h"
using namespace std; 

//顺序线性表正常定义（开始） 
// 初始化
SeqList::SeqList() {
    count = 0;
}

// 求长度
int SeqList::Length() const {
    return count;
}

// 按序号取元素
error_code SeqList::Get_element(int i, elemenType &x) const {
    if (i < 1 || i > count) {
        return range_error;
    }
    x = data[i - 1];
    return success;
}

// 按值查找，返回序号（从1开始），不存在返回0
int SeqList::Locate(elemenType x) const {
    for (int i = 0; i < count; i++) {
        if (data[i] == x) {
            return i + 1;
        }
    }
    return 0;
}

// 插入元素到第i个位置
error_code SeqList::Insert(int i, elemenType x) {
    if (count == maxLen) {
        return overflow;          // 表满
    }
    if (i < 1 || i > count + 1) {
        return range_error;       // 插入位置非法
    }
    // 从最后一个元素开始向后移动
    for (int j = count; j >= i; j--) {
        data[j] = data[j - 1];
    }
    data[i - 1] = x;
    count++;
    return success;
}

// 删除第i个元素
error_code SeqList::Delete_element(int i) {
    if (count == 0) {
        return underflow;         // 空表
    }
    if (i < 1 || i > count) {
        return range_error;       // 删除位置非法
    }
    // 将后面的元素前移
    for (int j = i; j < count; j++) {
        data[j - 1] = data[j];
    }
    count--;
    return success;
}

void SeqList::print(){
	if(count==0){
		cout<<"空表";
	}
	else{
		cout<<"当前线性表中数据：";
		for(int i=0;i<count;i++){
			cout<<data[i]<<" ";
		} 
	} 
	cout<<endl;
}
//顺序线性表正常定义（结束）

//题目要求
//分开奇偶项 
error_code SeqList::breakoddandeven(SeqList &oddreturn, SeqList &evenreturn) {
	SeqList odd,even;                 //初始化两个空表 
    for (int i = 0; i < count; i++) {
        if (data[i] % 2 == 0) {
            // 插入到 even 表末尾
            if (even.Insert(even.Length() + 1, data[i]) != success)
                return fail;
        } else {
            // 插入到 odd 表末尾
            if (odd.Insert(odd.Length() + 1, data[i]) != success)
                return fail;
        }
    }
    //把值带出去
	oddreturn=odd;
	evenreturn=even;
    return success;
}
```

**文件：`main.cpp`**

```cpp
#include <iostream>
/*2)将顺序表Ｌ中的奇数项和偶数项结点分解开（元素值为奇数、偶数），
分别放入新的顺序表中，然后原表和新表元素同时输出到屏幕上，以便对照求解结果。实验测试数据基本要求：
第一组数据：顺序表元素为 （1,2,3,4,5,6,7,8,9,10,20,30,40,50,60）
第二组数据：顺序表元素为 （10,20,30,40,50,60,70,80,90,100）*/
#include "SeqList.h"
using namespace std;

int main() {
    int arr1[] = {1,2,3,4,5,6,7,8,9,10,20,30,40,50,60};
    SeqList L1;
    for (int i = 0; i < 15; ++i)
        L1.Insert(i+1, arr1[i]);
    SeqList odd1, even1;
    L1.breakoddandeven(odd1, even1);
    cout << "原表   : "; L1.print();
    cout << "奇数表 : "; odd1.print();
    cout << "偶数表 : "; even1.print();
    cout << endl;

    int arr2[] = {10,20,30,40,50,60,70,80,90,100};
    SeqList L2;
    for (int i = 0; i < 10; ++i)
        L2.Insert(i+1, arr2[i]);
    SeqList odd2, even2;
    L2.breakoddandeven(odd2, even2);
    cout << "原表   : "; L2.print();
    cout << "奇数表 : "; odd2.print();
    cout << "偶数表 : "; even2.print();

    return 0;
}
```

### 实验题目 3：求两个递增有序顺序表的公共元素

**文件：`SeqList.h`**

```cpp
#ifndef SEQLIST_H
#define SEQLIST_H

// 定义元素类型
typedef int elemenType;

// 定义错误码枚举
enum error_code {
    success,        // 操作成功
    fail,           //程序运行错误 
    overflow,       // 表满溢出
    underflow,      // 表空下溢
    range_error     // 序号越界
};

const int maxLen = 100;   // 顺序表最大容量

class SeqList {
public:
	//顺序线性表正常定义（开始） 
    SeqList();                          // 构造函数，初始化空表
    int Length() const;                 // 求表长
    error_code Get_element(int i, elemenType &x) const;  // 按序号取元素
    int Locate(elemenType x) const;     // 按值查找，返回序号（从1开始），0表示不存在
    error_code Insert(int i, elemenType x);   // 插入元素到第i个位置
    error_code Delete_element(int i);         // 删除第i个元素
    void print();                             //打印表格 
    //顺序线性表正常定义（结束） 
    
    //题目要求
	error_code getsame(SeqList A,SeqList B,SeqList &returnsame) ;        //返回交集 

private:
    elemenType data[maxLen];
    int count;      // 当前元素个数
};

#endif
```

**文件：`SeqList.cpp`**

```cpp
#include <iostream>
#include "SeqList.h"
using namespace std; 

//顺序线性表正常定义（开始） 
// 初始化
SeqList::SeqList() {
    count = 0;
}

// 求长度
int SeqList::Length() const {
    return count;
}

// 按序号取元素
error_code SeqList::Get_element(int i, elemenType &x) const {
    if (i < 1 || i > count) {
        return range_error;
    }
    x = data[i - 1];
    return success;
}

// 按值查找，返回序号（从1开始），不存在返回0
int SeqList::Locate(elemenType x) const {
    for (int i = 0; i < count; i++) {
        if (data[i] == x) {
            return i + 1;
        }
    }
    return 0;
}

// 插入元素到第i个位置
error_code SeqList::Insert(int i, elemenType x) {
    if (count == maxLen) {
        return overflow;          // 表满
    }
    if (i < 1 || i > count + 1) {
        return range_error;       // 插入位置非法
    }
    // 从最后一个元素开始向后移动
    for (int j = count; j >= i; j--) {
        data[j] = data[j - 1];
    }
    data[i - 1] = x;
    count++;
    return success;
}

// 删除第i个元素
error_code SeqList::Delete_element(int i) {
    if (count == 0) {
        return underflow;         // 空表
    }
    if (i < 1 || i > count) {
        return range_error;       // 删除位置非法
    }
    // 将后面的元素前移
    for (int j = i; j < count; j++) {
        data[j - 1] = data[j];
    }
    count--;
    return success;
}

void SeqList::print(){
	if(count==0){
		cout<<"空表";
	}
	else{
		cout<<"当前线性表中数据：";
		for(int i=0;i<count;i++){
			cout<<data[i]<<" ";
		} 
	} 
	cout<<endl;
}
//顺序线性表正常定义（结束）

//题目要求
//返回交集 
error_code SeqList::getsame(SeqList A,SeqList B,SeqList &returnsame){
	SeqList same;         //空表返回 
	int acount=1;
	int bcount=1;         //定义两个计数器
	int adata,bdata; 
	//依次判断是不是相等 
	while(A.Get_element(acount,adata)==success&&B.Get_element(bcount,bdata)==success){
		if(adata==bdata){     //相等保存 
			if(same.Insert(same.Length()+1,adata) !=success)
				return fail;
			acount++;
			bcount++;
		}
		else if(adata>bdata){  //谁大了另外一个线性表就找下一个数字 
			bcount++;
		}
		else{
			acount++;	
		}
	}
	returnsame=same; 
	return success;
}
```

**文件：`main.cpp`**

```cpp
#include <iostream>
/*3)求两个递增有序顺序表L1和L2中的公共元素，放入新的顺序表L3中。
实验测试数据基本要求： 
第一组
第一个顺序表元素为 （1，3，6，10，15，16，17，18，19，20）
第二个顺序表元素为 （1，2，3，4，5，6，7，8，9，10，18，20，30）
第二组
第一个顺序表元素为 （1，3，6，10，15，16，17，18，19，20）
第二个顺序表元素为 （2，4，5，7，8，9，12，22）
第三组
第一个顺序表元素为 （）
第二个顺序表元素为 （1，2，3，4，5，6，7，8，9，10）*/
#include "SeqList.h"
using namespace std;

int main() {
    int arr1_1[] = {1, 3, 6, 10, 15, 16, 17, 18, 19, 20};
    int arr2_1[] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 18, 20, 30};
    SeqList L1_1, L2_1, L3_1;
    for (int i = 0; i < 10; ++i) L1_1.Insert(i + 1, arr1_1[i]);
    for (int i = 0; i < 13; ++i) L2_1.Insert(i + 1, arr2_1[i]);
    cout << "第一组数据：" << endl;
    cout << "L1: "; 
	L1_1.print();
    cout << "L2: "; 
	L2_1.print();
    L1_1.getsame(L1_1, L2_1, L3_1);
    cout << "交集 L3: "; 
	L3_1.print();
    cout << endl;
    
    int arr1_2[] = {1, 3, 6, 10, 15, 16, 17, 18, 19, 20};
    int arr2_2[] = {2, 4, 5, 7, 8, 9, 12, 22};
    SeqList L1_2, L2_2, L3_2;
    for (int i = 0; i < 10; ++i) L1_2.Insert(i + 1, arr1_2[i]);
    for (int i = 0; i < 8; ++i) L2_2.Insert(i + 1, arr2_2[i]);
    cout << "第二组数据：" << endl;
    cout << "L1: "; 
	L1_2.print();
    cout << "L2: "; 
	L2_2.print();
    L1_2.getsame(L1_2, L2_2, L3_2);
    cout << "交集 L3: "; 
	L3_2.print();
    cout << endl;

    int arr1_3[] = {};          
    int arr2_3[] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
    SeqList L1_3, L2_3, L3_3;
    for (int i = 0; i < 10; ++i) L2_3.Insert(i + 1, arr2_3[i]);
    cout << "第三组数据：" << endl;
    cout << "L1: "; 
	L1_3.print();
    cout << "L2: "; 
	L2_3.print();
    L1_3.getsame(L1_3, L2_3, L3_3);
    cout << "交集 L3: "; 
	L3_3.print();

    return 0;
}
```

### 实验题目 4：删除递增有序顺序表中的重复元素并统计移动次数

**文件：`SeqList.h`**

```cpp
#ifndef SEQLIST_H
#define SEQLIST_H

// 定义元素类型
typedef int elemenType;

// 定义错误码枚举
enum error_code {
    success,        // 操作成功
    fail,           //程序运行错误 
    overflow,       // 表满溢出
    underflow,      // 表空下溢
    range_error     // 序号越界
};

const int maxLen = 100;   // 顺序表最大容量

class SeqList {
public:
	//顺序线性表正常定义（开始） 
    SeqList();                          // 构造函数，初始化空表
    int Length() const;                 // 求表长
    error_code Get_element(int i, elemenType &x) const;  // 按序号取元素
    int Locate(elemenType x) const;     // 按值查找，返回序号（从1开始），0表示不存在
    error_code Insert(int i, elemenType x);   // 插入元素到第i个位置
    error_code Delete_element(int i);         // 删除第i个元素
    void print();                             //打印表格 
    //顺序线性表正常定义（结束） 
    
    //题目要求
	error_code deletesame(SeqList &returnresult, int &movecount);  //删除重复并统计移动次数

private:
    elemenType data[maxLen];
    int count;      // 当前元素个数
};

#endif
```

**文件：`SeqList.cpp`**

```cpp
#include <iostream>
#include "SeqList.h"
using namespace std; 

//顺序线性表正常定义（开始） 
// 初始化
SeqList::SeqList() {
    count = 0;
}

// 求长度
int SeqList::Length() const {
    return count;
}

// 按序号取元素
error_code SeqList::Get_element(int i, elemenType &x) const {
    if (i < 1 || i > count) {
        return range_error;
    }
    x = data[i - 1];
    return success;
}

// 按值查找，返回序号（从1开始），不存在返回0
int SeqList::Locate(elemenType x) const {
    for (int i = 0; i < count; i++) {
        if (data[i] == x) {
            return i + 1;
        }
    }
    return 0;
}

// 插入元素到第i个位置
error_code SeqList::Insert(int i, elemenType x) {
    if (count == maxLen) {
        return overflow;          // 表满
    }
    if (i < 1 || i > count + 1) {
        return range_error;       // 插入位置非法
    }
    // 从最后一个元素开始向后移动
    for (int j = count; j >= i; j--) {
        data[j] = data[j - 1];
    }
    data[i - 1] = x;
    count++;
    return success;
}

// 删除第i个元素
error_code SeqList::Delete_element(int i) {
    if (count == 0) {
        return underflow;         // 空表
    }
    if (i < 1 || i > count) {
        return range_error;       // 删除位置非法
    }
    // 将后面的元素前移
    for (int j = i; j < count; j++) {
        data[j - 1] = data[j];
    }
    count--;
    return success;
}

void SeqList::print(){
	if(count==0){
		cout<<"空表";
	}
	else{
		cout<<"当前线性表中数据：";
		for(int i=0;i<count;i++){
			cout<<data[i]<<" ";
		} 
	} 
	cout<<endl;
}
//顺序线性表正常定义（结束）

//题目要求
error_code SeqList::deletesame(SeqList &returnresult,int &movecount){
    movecount=0;    //移动次数
    SeqList deletesame;    //空表返回
    for(int i=0;i<count;i++){
	    if(data[i]!=data[i+1]){    //找到不一样的，返回
		    if(deletesame.Insert(deletesame.Length()+1,data[i])!=success)
		    	return fail;
	    }
	    else{
	    	movecount++;    //否则算是移动
	    }
	}
	returnresult=deletesame; 
    return success;
}
```

**文件：`main.cpp`**

```cpp
#include <iostream>
/* 4) 删除递增有序顺序表中的重复元素，并统计移动元素次数，要求时间性能最好。实验测试数据基本要求：
第一组数据：顺序表元素为 {1,2,3,4,5,6,7,8,9}
第二组数据：顺序表元素为 {1,2,3,4,5,6}
第三组数据：顺序表元素为 {1,2,3,4,5,6,7,8,9,9,9,9} */
#include "SeqList.h"
using namespace std;

int main() {
    int arr1[] = {1,2,3,4,5,6,7,8,9};
    SeqList L1;
    for (int i = 0; i < 9; ++i) L1.Insert(i+1, arr1[i]);
    cout << "第一组原表: "; L1.print();
    SeqList result1;
    int move1;
    L1.deletesame(result1, move1);
    cout << "移动次数: " << move1 << endl;
    cout << "去重后: "; result1.print();
    cout << endl;

    int arr2[] = {1,1,2,2,2,3,4,5,5,5,6,6,7,7,8,8,9};
    SeqList L2;
    for (int i = 0; i < 17; ++i) L2.Insert(i+1, arr2[i]);
    cout << "第二组原表: "; L2.print();
    SeqList result2;
    int move2;
    L2.deletesame(result2, move2);
    cout << "移动次数: " << move2 << endl;
    cout << "去重后: "; result2.print();
    cout << endl;

    int arr3[] = {1,2,3,4,5,5,6,7,8,8,9,9,9,9,9};
    SeqList L3;
    for (int i = 0; i < 15; ++i) L3.Insert(i+1, arr3[i]);
    cout << "第三组原表: "; L3.print();
    SeqList result3;
    int move3;
    L3.deletesame(result3, move3);
    cout << "移动次数: " << move3 << endl;
    cout << "去重后: "; result3.print();

    return 0;
}
```

### 实验题目 5：用递增有序顺序表实现集合的并、交、差运算

**文件：`SeqList.h`**

```cpp
#ifndef SEQLIST_H
#define SEQLIST_H

// 定义元素类型
typedef int elemenType;

// 定义错误码枚举
enum error_code {
    success,        // 操作成功
    fail,           //程序运行错误 
    overflow,       // 表满溢出
    underflow,      // 表空下溢
    range_error     // 序号越界
};

const int maxLen = 100;   // 顺序表最大容量

class SeqList {
public:
	//顺序线性表正常定义（开始） 
    SeqList();                          // 构造函数，初始化空表
    int Length() const;                 // 求表长
    error_code Get_element(int i, elemenType &x) const;  // 按序号取元素
    int Locate(elemenType x) const;     // 按值查找，返回序号（从1开始），0表示不存在
    error_code Insert(int i, elemenType x);   // 插入元素到第i个位置
    error_code Delete_element(int i);         // 删除第i个元素
    void print();                             //打印表格 
    //顺序线性表正常定义（结束） 
    
    //题目要求
	error_code deletesame(SeqList &returnresult,int &movecount) ;       //删除重复 
	error_code Union(SeqList B, SeqList &C) const;          // C = A并B
	error_code Intersection(SeqList B, SeqList &C) const;   // C = A交B
	error_code Difference(SeqList B, SeqList &C) const;     // C = A-B
	error_code UnionSelf(SeqList B);          // A = A并B
	error_code IntersectionSelf(SeqList B);   // A = A交B
	error_code DifferenceSelf(SeqList B);     // A = A-B

private:
    elemenType data[maxLen];
    int count;      // 当前元素个数
};

#endif
```

**文件：`SeqList.cpp`**

```cpp
#include <iostream>
#include "SeqList.h"
using namespace std; 

//顺序线性表正常定义（开始） 
// 初始化
SeqList::SeqList() {
    count = 0;
}

// 求长度
int SeqList::Length() const {
    return count;
}

// 按序号取元素
error_code SeqList::Get_element(int i, elemenType &x) const {
    if (i < 1 || i > count) {
        return range_error;
    }
    x = data[i - 1];
    return success;
}

// 按值查找，返回序号（从1开始），不存在返回0
int SeqList::Locate(elemenType x) const {
    for (int i = 0; i < count; i++) {
        if (data[i] == x) {
            return i + 1;
        }
    }
    return 0;
}

// 插入元素到第i个位置
error_code SeqList::Insert(int i, elemenType x) {
    if (count == maxLen) {
        return overflow;          // 表满
    }
    if (i < 1 || i > count + 1) {
        return range_error;       // 插入位置非法
    }
    // 从最后一个元素开始向后移动
    for (int j = count; j >= i; j--) {
        data[j] = data[j - 1];
    }
    data[i - 1] = x;
    count++;
    return success;
}

// 删除第i个元素
error_code SeqList::Delete_element(int i) {
    if (count == 0) {
        return underflow;         // 空表
    }
    if (i < 1 || i > count) {
        return range_error;       // 删除位置非法
    }
    // 将后面的元素前移
    for (int j = i; j < count; j++) {
        data[j - 1] = data[j];
    }
    count--;
    return success;
}

void SeqList::print(){
	if(count==0){
		cout<<"空表";
	}
	else{
		cout<<"当前线性表中数据：";
		for(int i=0;i<count;i++){
			cout<<data[i]<<" ";
		} 
	} 
	cout<<endl;
}
//顺序线性表正常定义（结束）

//题目要求
//C = A并B 
error_code SeqList::Union(SeqList B, SeqList &C) const {
    SeqList temp;          // 局部空表
    int i = 1;
	int j = 1;
    int lenA = count;
	int lenB = B.Length();
    elemenType aVal, bVal;
    while (i <= lenA && j <= lenB) {
        Get_element(i, aVal);
        B.Get_element(j, bVal);
        if (aVal < bVal) {
            if (temp.Insert(temp.Length() + 1, aVal) != success) return overflow;
            i++;
        } else if (aVal > bVal) {
            if (temp.Insert(temp.Length() + 1, bVal) != success) return overflow;
            j++;
        } else { // 相等，只插入一个
            if (temp.Insert(temp.Length() + 1, aVal) != success) return overflow;
            i++; j++;
        }
    }
    // 剩余元素
    while (i <= lenA) {
        Get_element(i, aVal);
        if (temp.Insert(temp.Length() + 1, aVal) != success) return overflow;
        i++;
    }
    while (j <= lenB) {
        B.Get_element(j, bVal);
        if (temp.Insert(temp.Length() + 1, bVal) != success) return overflow;
        j++;
    }
    C = temp;   
    return success;
}

//C = A交B
error_code SeqList::Intersection(SeqList B, SeqList &C) const {
    SeqList temp;
    int i = 1, j = 1;
    int lenA = count;
	int lenB = B.Length();
    elemenType aVal, bVal;
    while (i <= lenA && j <= lenB) {
        Get_element(i, aVal);
        B.Get_element(j, bVal);
        if (aVal < bVal) i++;
        else if (aVal > bVal) j++;
        else { // 相等
            if (temp.Insert(temp.Length() + 1, aVal) != success) return overflow;
            i++; j++;
        }
    }
    C = temp;
    return success;
}

//C = A - B
error_code SeqList::Difference(SeqList B, SeqList &C) const {
    SeqList temp;
    int i = 1, j = 1;
    int lenA = count;
	int lenB = B.Length();
    elemenType aVal, bVal;
    while (i <= lenA && j <= lenB) {
        Get_element(i, aVal);
        B.Get_element(j, bVal);
        if (aVal < bVal) {
            if (temp.Insert(temp.Length() + 1, aVal) != success) 
				return overflow;
            i++;
        } else if (aVal > bVal) {
            j++;
        } else {
            i++; j++;
        }
    }
    while (i <= lenA) {
        Get_element(i, aVal);
        if (temp.Insert(temp.Length() + 1, aVal) != success) return overflow;
        i++;
    }
    C = temp;
    return success;
}

//A = A并B
error_code SeqList::UnionSelf(SeqList B) {
    SeqList temp;
    Union(B, temp);          
    int len = Length();
    for (int i = len; i >= 1; --i) Delete_element(i);
    for (int i = 1; i <= temp.Length(); ++i) {
        elemenType x;
        temp.Get_element(i, x);
        if (Insert(i, x) != success) return overflow;
    }
    return success;
}

//A = A交B
error_code SeqList::IntersectionSelf(SeqList B) {
    SeqList temp;
    Intersection(B, temp);
    int len = Length();
    for (int i = len; i >= 1; --i) Delete_element(i);
    for (int i = 1; i <= temp.Length(); ++i) {
        elemenType x;
        temp.Get_element(i, x);
        if (Insert(i, x) != success) return overflow;
    }
    return success;
}

// 原地修改 A = A - B
error_code SeqList::DifferenceSelf(SeqList B) {
    SeqList temp;
    Difference(B, temp);
    int len = Length();
    for (int i = len; i >= 1; --i) Delete_element(i);
    for (int i = 1; i <= temp.Length(); ++i) {
        elemenType x;
        temp.Get_element(i, x);
        if (Insert(i, x) != success) return overflow;
    }
    return success;
}
```

**文件：`main.cpp`**

```cpp
#include <iostream>
/*1)（递增有序）顺序表表示集合A、B，实现：
C=A∪B，C=A∩B，C=A-B
A=A∪B，A=A∩B，A=A-B*/
#include "SeqList.h"
using namespace std;

void print(const char* name, SeqList &L) {
    cout << name << ": "; 
	L.print();
}

int main() {
    int a1[] = {1, 3, 5, 7, 9};
    int b1[] = {2, 4, 6, 8, 10};
    SeqList A1, B1;
    for (int i = 0; i < 5; ++i) A1.Insert(i+1, a1[i]);
    for (int i = 0; i < 5; ++i) B1.Insert(i+1, b1[i]);
    cout << "第一组数据" << endl;
    print("A1", A1); 
	print("B1", B1);
    SeqList C1;
    A1.Union(B1, C1); 
	print("C1 = A1并B1", C1);
    A1.Intersection(B1, C1); 
	print("C1 = A1交B1", C1);
    A1.Difference(B1, C1); 
	print("C1 = A1-B1", C1);
    SeqList A1_union = A1, A1_inter = A1, A1_diff = A1;
    A1_union.UnionSelf(B1); 
	print("A1并B1", A1_union);
    A1_inter.IntersectionSelf(B1); 
	print("A1交B1", A1_inter);
    A1_diff.DifferenceSelf(B1); 
	print("A1-B1", A1_diff);
    cout << endl;

    int a2[] = {1, 2, 3, 4, 5, 6};
    int b2[] = {4, 5, 6, 7, 8, 9};
    SeqList A2, B2;
    for (int i = 0; i < 6; ++i) A2.Insert(i+1, a2[i]);
    for (int i = 0; i < 6; ++i) B2.Insert(i+1, b2[i]);
    cout << "第二组数据" << endl;
    print("A2", A2); 
	print("B2", B2);
    SeqList C2;
    A2.Union(B2, C2); 
	print("C2 = A2并B2", C2);
    A2.Intersection(B2, C2); 
	print("C2 = A2交B2", C2);
    A2.Difference(B2, C2); 
	print("C2 = A2-B2", C2);
    SeqList A2_union = A2, A2_inter = A2, A2_diff = A2;
    A2_union.UnionSelf(B2); 
	print("A2=A2并B2", A2_union);
    A2_inter.IntersectionSelf(B2); 
	print("A2=A2交B2", A2_inter);
    A2_diff.DifferenceSelf(B2);
	print("A2=A2-B2", A2_diff);

    return 0;
}
```

### 实验题目 6：求两个等长升序序列的中位数

**文件：`SeqList.h`**

```cpp
#ifndef SEQLIST_H
#define SEQLIST_H

// 定义元素类型
typedef int elemenType;

// 定义错误码枚举
enum error_code {
    success,        // 操作成功
    fail,           //程序运行错误 
    overflow,       // 表满溢出
    underflow,      // 表空下溢
    range_error     // 序号越界
};

const int maxLen = 100;   // 顺序表最大容量

class SeqList {
public:
	//顺序线性表正常定义（开始） 
    SeqList();                          // 构造函数，初始化空表
    int Length() const;                 // 求表长
    error_code Get_element(int i, elemenType &x) const;  // 按序号取元素
    int Locate(elemenType x) const;     // 按值查找，返回序号（从1开始），0表示不存在
    error_code Insert(int i, elemenType x);   // 插入元素到第i个位置
    error_code Delete_element(int i);         // 删除第i个元素
    void print();                             //打印表格 
    //顺序线性表正常定义（结束） 
    
    //题目要求
	error_code getmid(SeqList a,SeqList b,elemenType &mid) ;//求中位数 

private:
    elemenType data[maxLen];
    int count;      // 当前元素个数
};

#endif
```

**文件：`SeqList.cpp`**

```cpp
#include <iostream>
#include "SeqList.h"
using namespace std; 

//顺序线性表正常定义（开始） 
// 初始化
SeqList::SeqList() {
    count = 0;
}

// 求长度
int SeqList::Length() const {
    return count;
}

// 按序号取元素
error_code SeqList::Get_element(int i, elemenType &x) const {
    if (i < 1 || i > count) {
        return range_error;
    }
    x = data[i - 1];
    return success;
}

// 按值查找，返回序号（从1开始），不存在返回0
int SeqList::Locate(elemenType x) const {
    for (int i = 0; i < count; i++) {
        if (data[i] == x) {
            return i + 1;
        }
    }
    return 0;
}

// 插入元素到第i个位置
error_code SeqList::Insert(int i, elemenType x) {
    if (count == maxLen) {
        return overflow;          // 表满
    }
    if (i < 1 || i > count + 1) {
        return range_error;       // 插入位置非法
    }
    // 从最后一个元素开始向后移动
    for (int j = count; j >= i; j--) {
        data[j] = data[j - 1];
    }
    data[i - 1] = x;
    count++;
    return success;
}

// 删除第i个元素
error_code SeqList::Delete_element(int i) {
    if (count == 0) {
        return underflow;         // 空表
    }
    if (i < 1 || i > count) {
        return range_error;       // 删除位置非法
    }
    // 将后面的元素前移
    for (int j = i; j < count; j++) {
        data[j - 1] = data[j];
    }
    count--;
    return success;
}

void SeqList::print(){
	if(count==0){
		cout<<"空表";
	}
	else{
		cout<<"当前线性表中数据：";
		for(int i=0;i<count;i++){
			cout<<data[i]<<" ";
		} 
	} 
	cout<<endl;
}
//顺序线性表正常定义（结束）

//题目要求
//求中位数	
error_code SeqList::getmid(SeqList a,SeqList b,elemenType &mid){
	int midcount=(a.Length()+b.Length())/2-1;    //确认中位数下标 
	int acount=1;
	int bcount=1;
	int adata,bdata;
	int i=0;
	while(i!=midcount) {
		if(a.Get_element(acount,adata)!=success||b.Get_element(bcount,bdata)!=success)
			return fail;
		else{
			if(adata>bdata){
				bcount++;
			}
			else{
				acount++;
			}
			i++;
		}
	}
	if(a.Get_element(acount,adata)!=success||b.Get_element(bcount,bdata)!=success)
		return fail;
	else{
		if(adata>bdata){
			mid=bdata;
		}
		else{
			mid=adata;
		}
	}
	return success;
}
```

**文件：`main.cpp`**

```cpp
#include <iostream>
/*2) 一个长度为L（L≥1）的升序序列S，处在第          个位置的数称为S 的中位数。
例如，若序列S1=(11, 13, 15, 17, 19)，则S1 的中位数是15。
两个序列的中位数是含它们所有元素的升序序列的中位数。例如，若S2=(2, 4, 6, 8, 20)，则S1 和S2 的中位数是11。
现有两个等长升序序列A 和B，试设计一个在时间和空间两方面都尽可能高效的算法，找出两个序列A 和B 的中位数。要求：
（1）给出算法的基本设计思想。
（2）根据设计思想，采用C 或C++语言描述算法，关键之处给出注释。
（3）说明你所设计算法的时间复杂度和空间复杂度。*/
#include "SeqList.h"
using namespace std;

int main() {
    int arr1[] = {11, 13, 15, 17, 19};
    int arr2[] = {2, 4, 6, 8, 20};
    SeqList A, B;
    for (int i = 0; i < 5; ++i) {
        A.Insert(i+1, arr1[i]);
        B.Insert(i+1, arr2[i]);
    }
    elemenType mid;
    error_code err = A.getmid(A, B, mid); 
    if (err == success) {
        cout << "第一组中位数：" << mid << endl;
    } else {
        cout << "计算失败" << endl;
    }

    int arr3[] = {1, 3, 5, 7, 9};
    int arr4[] = {2, 4, 6, 8, 10};
    SeqList C, D;
    for (int i = 0; i < 5; ++i) {
        C.Insert(i+1, arr3[i]);
        D.Insert(i+1, arr4[i]);
    }
    err = C.getmid(C, D, mid);
    if (err == success) {
        cout << "第二组中位数：" << mid << endl;
    } else {
        cout << "计算失败" << endl;
    }
}
```

## 第二次实验

### 实验题目 1：将单链表中的奇数项与偶数项分解到两个新链表

**文件：`LinkList.h`**

```cpp
#ifndef LINKLIST_H
#define LINKLIST_H

// 定义元素类型
typedef int elemenType;

// 定义错误码枚举
enum error_code {
    success,        // 操作成功
    fail,           //其他失败 
    underflow,      // 表空下溢
    range_error     // 序号越界
};

class LinkList {
private:
    // 结点结构
    struct Node {
        elemenType data;
        Node* next;
    };

    Node* head;     // 头指针，指向头结点
    int count;      // 元素个数

public:
	/*链表正常定义（开始）*/ 
    LinkList();                     // 构造函数，创建头结点
    ~LinkList();                    // 析构函数，释放所有结点
    int Length() const;             // 求表长
    error_code Get_element(int i, elemenType &x) const;  // 按序号取元素
    Node* Locate(elemenType x) const;                     // 按值查找，返回结点指针，NULL表示不存在
    error_code Insert(int i, elemenType x);               // 在第i个位置插入元素
    error_code Delete_element(int i);                     // 删除第i个元素
    // 构造链表
    void CreateFromHead();          // 头插法建立链表（输入以结束符-1终止）
    void CreateFromTail();          // 尾插法建立链表（输入以结束符-1终止）
    void print();                   //打印 
    /*链表正常定义（结束）*/ 
    
    /*题目要求实现*/ 
    error_code breakoddandeven(LinkList &odd,LinkList &even);//分离奇偶 
};

#endif
```

**文件：`LinkList.cpp`**

```cpp
#include "LinkList.h"
#include <iostream>
using namespace std;

/*链表正常定义（开始）*/ 
// 构造函数：创建头结点
LinkList::LinkList() {
    head = new Node;
    head->next = NULL;
    count = 0;
}

// 析构函数：释放所有结点（包括头结点）
LinkList::~LinkList() {
    Node* p = head;
    while (p != NULL) {
        Node* q = p;
        p = p->next;
        delete q;
    }
}

// 求长度
int LinkList::Length() const {
    return count;   // 或者遍历链表返回结点数，这里直接返回count
}

// 按序号取元素（i从1开始）
error_code LinkList::Get_element(int i, elemenType &x) const {
    if (i < 1 || i > count) {
        return range_error;
    }
    Node* p = head->next;
    int j = 1;
    while (p != NULL && j < i) {
        p = p->next;
        j++;
    }
    if (p == NULL) {
        return range_error;   // 理论上不会发生，因为已检查范围
    }
    x = p->data;
    return success;
}

// 按值查找，返回结点指针
LinkList::Node* LinkList::Locate(elemenType x) const {
    Node* p = head->next;
    while (p != NULL) {
        if (p->data == x) {
            return p;
        }
        p = p->next;
    }
    return NULL;
}

// 在第i个位置插入元素（i从1开始，i=count+1表示表尾插入）
error_code LinkList::Insert(int i, elemenType x) {
    if (i < 1 || i > count + 1) {
        return range_error;
    }
    // 找到第i-1个结点（即插入位置的前驱）
    Node* p = head;
    int j = 0;
    while (p != NULL && j < i - 1) {
        p = p->next;
        j++;
    }
    if (p == NULL) {
        return range_error;   // 理论上不会
    }
    Node* s = new Node;
    s->data = x;
    s->next = p->next;
    p->next = s;
    count++;
    return success;
}

// 删除第i个元素
error_code LinkList::Delete_element(int i) {
    if (i < 1 || i > count) {
        return range_error;
    }
    // 找到第i-1个结点
    Node* p = head;
    int j = 0;
    while (p != NULL && j < i - 1) {
        p = p->next;
        j++;
    }
    if (p == NULL || p->next == NULL) {
        return range_error;
    }
    Node* u = p->next;          // 待删除结点
    p->next = u->next;
    delete u;
    count--;
    return success;
}

// 头插法建立链表（输入以结束符终止，例如输入-1结束）
void LinkList::CreateFromHead() {
    elemenType x;
    cin >> x;
    while (x != -1) {   // 假设-1为结束符，可根据需要修改
        Node* s = new Node;
        s->data = x;
        s->next = head->next;
        head->next = s;
        count++;
        cin >> x;
    }
}

// 尾插法建立链表
void LinkList::CreateFromTail() {
    elemenType x;
    cin >> x;
    Node* rear = head;   // 尾指针
    while (x != -1) {
        Node* s = new Node;
        s->data = x;
        s->next = NULL;
        rear->next = s;
        rear = s;
        count++;
        cin >> x;
    }
}

//打印函数 
void LinkList::print() {
    Node *p = head->next;   
    if (p == NULL) {
        cout << "空表" << endl;
    } else {
        while (p != NULL) {
            cout << p->data << " ";
            p = p->next;
        }
        cout << endl;
    }
}
/*链表正常定义（结束）*/ 

/*题目要求实现*/ 
//分离奇偶 
error_code LinkList::breakoddandeven(LinkList &odd,LinkList &even){
	LinkList returnodd,returneven;    //创建两个返回空表
	Node *p = head->next;
	while(p != NULL){
		if(p->data%2 !=0){        //不能除以2的写到odd中 
			if(returnodd.Insert(returnodd.Length()+1,p->data)!=success){
				return fail;
			}
		}
		else{                    //能除以2的写到even中 
			if(returneven.Insert(returneven.Length()+1,p->data)!=success){
				return fail;
			}
		}
		p=p->next;             //完成后指向下一个数据 
	}
	odd=returnodd;
	even=returneven;
	return success;
}
```

**文件：`main.cpp`**

```cpp
#include <iostream>
/*1)将单链表Ｌ中的奇数项和偶数项结点分解开（元素值为奇数、偶数），
分别放入新的单链表中，然后原表和新表元素同时输出到屏幕上，
以便对照求解结果。实验测试数据基本要求：
第一组数据：单链表元素为 （1,2,3,4,5,6,7,8,9,10,20,30,40,50,60）
第二组数据：单链表元素为 （10,20,30,40,50,60,70,80,90,100）*/
#include "LinkList.h"
using namespace std;

int main() {
    LinkList L1;
    cout << "请输入第一组数据（以-1结束）：" ;
    /*测试数据拷贝处：1 2 3 4 5 6 7 8 9 10 20 30 40 50 60 -1*/
    L1.CreateFromTail();  
    cout << "原表 L1: ";
    L1.print();

    LinkList odd1, even1;
    if (L1.breakoddandeven(odd1, even1) == success) {
        cout << "奇数表: ";
        odd1.print();
        cout << "偶数表: ";
        even1.print();
    } else {
        cout << "分离失败" << endl;
    }

    LinkList L2;
    cout << "请输入第二组数据（以-1结束）：" ;
    /*测试数据拷贝处：10 20 30 40 50 60 70 80 90 100 -1*/
    L2.CreateFromTail();
    cout << "原表 L2: ";
    L2.print();

    LinkList odd2, even2;
    if (L2.breakoddandeven(odd2, even2) == success) {
        cout << "奇数表: ";
        odd2.print();
        cout << "偶数表: ";
        even2.print();
    } else {
        cout << "分离失败" << endl;
    }

    return 0;
}
```

### 实验题目 2：求两个递增有序单链表的公共元素

**文件：`LinkList.h`**

```cpp
#ifndef LINKLIST_H
#define LINKLIST_H

// 定义元素类型
typedef int elemenType;

// 定义错误码枚举
enum error_code {
    success,        // 操作成功
    fail,           //其他失败 
    underflow,      // 表空下溢
    range_error     // 序号越界
};

class LinkList {
private:
    // 结点结构
    struct Node {
        elemenType data;
        Node* next;
    };

    Node* head;     // 头指针，指向头结点
    int count;      // 元素个数

public:
	/*链表正常定义（开始）*/ 
    LinkList();                     // 构造函数，创建头结点
    ~LinkList();                    // 析构函数，释放所有结点
    int Length() const;             // 求表长
    error_code Get_element(int i, elemenType &x) const;  // 按序号取元素
    Node* Locate(elemenType x) const;                     // 按值查找，返回结点指针，NULL表示不存在
    error_code Insert(int i, elemenType x);               // 在第i个位置插入元素
    error_code Delete_element(int i);                     // 删除第i个元素
    // 构造链表
    void CreateFromHead();          // 头插法建立链表（输入以结束符-1终止）
    void CreateFromTail();          // 尾插法建立链表（输入以结束符-1终止）
    void print();                   //打印 
    /*链表正常定义（结束）*/ 
    
    /*题目要求实现*/ 
    error_code getsame(LinkList A,LinkList B,LinkList &C);//求交集 
};

#endif
```

**文件：`LinkList.cpp`**

```cpp
#include "LinkList.h"
#include <iostream>
using namespace std;

/*链表正常定义（开始）*/ 
// 构造函数：创建头结点
LinkList::LinkList() {
    head = new Node;
    head->next = NULL;
    count = 0;
}

// 析构函数：释放所有结点（包括头结点）
LinkList::~LinkList() {
    Node* p = head;
    while (p != NULL) {
        Node* q = p;
        p = p->next;
        delete q;
    }
}

// 求长度
int LinkList::Length() const {
    return count;   // 或者遍历链表返回结点数，这里直接返回count
}

// 按序号取元素（i从1开始）
error_code LinkList::Get_element(int i, elemenType &x) const {
    if (i < 1 || i > count) {
        return range_error;
    }
    Node* p = head->next;
    int j = 1;
    while (p != NULL && j < i) {
        p = p->next;
        j++;
    }
    if (p == NULL) {
        return range_error;   // 理论上不会发生，因为已检查范围
    }
    x = p->data;
    return success;
}

// 按值查找，返回结点指针
LinkList::Node* LinkList::Locate(elemenType x) const {
    Node* p = head->next;
    while (p != NULL) {
        if (p->data == x) {
            return p;
        }
        p = p->next;
    }
    return NULL;
}

// 在第i个位置插入元素（i从1开始，i=count+1表示表尾插入）
error_code LinkList::Insert(int i, elemenType x) {
    if (i < 1 || i > count + 1) {
        return range_error;
    }
    // 找到第i-1个结点（即插入位置的前驱）
    Node* p = head;
    int j = 0;
    while (p != NULL && j < i - 1) {
        p = p->next;
        j++;
    }
    if (p == NULL) {
        return range_error;   // 理论上不会
    }
    Node* s = new Node;
    s->data = x;
    s->next = p->next;
    p->next = s;
    count++;
    return success;
}

// 删除第i个元素
error_code LinkList::Delete_element(int i) {
    if (i < 1 || i > count) {
        return range_error;
    }
    // 找到第i-1个结点
    Node* p = head;
    int j = 0;
    while (p != NULL && j < i - 1) {
        p = p->next;
        j++;
    }
    if (p == NULL || p->next == NULL) {
        return range_error;
    }
    Node* u = p->next;          // 待删除结点
    p->next = u->next;
    delete u;
    count--;
    return success;
}

// 头插法建立链表（输入以结束符终止，例如输入-1结束）
void LinkList::CreateFromHead() {
    elemenType x;
    cin >> x;
    while (x != -1) {   // 假设-1为结束符，可根据需要修改
        Node* s = new Node;
        s->data = x;
        s->next = head->next;
        head->next = s;
        count++;
        cin >> x;
    }
}

// 尾插法建立链表
void LinkList::CreateFromTail() {
    elemenType x;
    cin >> x;
    Node* rear = head;   // 尾指针
    while (x != -1) {
        Node* s = new Node;
        s->data = x;
        s->next = NULL;
        rear->next = s;
        rear = s;
        count++;
        cin >> x;
    }
}

//打印函数 
void LinkList::print() {
    Node *p = head->next;   
    if (p == NULL) {
        cout << "空表" << endl;
    } else {
        while (p != NULL) {
            cout << p->data << " ";
            p = p->next;
        }
        cout << endl;
    }
}
/*链表正常定义（结束）*/ 

/*题目要求实现*/ 
//求交集
error_code LinkList::getsame(LinkList A,LinkList B,LinkList &C){
	LinkList returnsame;    //创建一个返回空表
	Node *p = A.head->next;
	Node *q = B.head->next;
	while (p != NULL && q != NULL) {        //只要有一个为空，说明弄完了 
        if (p->data == q->data) {
            if (returnsame.Insert(returnsame.Length() + 1, p->data) != success){// 公共元素，插入到 C 的末尾
            	return fail;
			}
            p = p->next;                     //两个都后移 
            q = q->next;
        } else if (p->data < q->data) {      //谁小谁后移 
            p = p->next;
        } 
		else {
            q = q->next;
        }
    }
    C=returnsame;
    return success;
}
```

**文件：`main.cpp`**

```cpp
#include <iostream>
/*2)求两个递增有序单链表L1和L2中的公共元素，放入新的单链表L3中。
实验测试数据基本要求： 
第一组
第一个单链表元素为 （1，3，6，10，15，16，17，18，19，20）
第二个单链表元素为 （1，2，3，4，5，6，7，8，9，10，18，20，30）
第二组	
第一个单链表元素为 （1，3，6，10，15，16，17，18，19，20）
第二个单链表元素为 （2，4，5，7，8，9，12，22）
第三组
第一个单链表元素为 （）
第二个单链表元素为 （1，2，3，4，5，6，7，8，9，10）*/
#include "LinkList.h"
using namespace std;

int main() {
    LinkList L1, L2, L3;
    cout << "第一组数据：" << endl;
    cout << "请输入第一个递增链表（以-1结束）：" ;
    /*测试数据拷贝处：1 3 6 10 15 16 17 18 19 20 -1*/
    L1.CreateFromTail();
    cout << "请输入第二个递增链表（以-1结束）：" ;
    /*测试数据拷贝处：1 2 3 4 5 6 7 8 9 10 18 20 30 -1*/
    L2.CreateFromTail();
    cout << "链表 L1: "; L1.print();
    cout << "链表 L2: "; L2.print();
    L3.getsame(L1, L2, L3);
    cout << "公共元素 L3: "; L3.print();
    cout << endl;

    LinkList L4, L5, L6;
    cout << "第二组数据：" << endl;
    cout << "请输入第一个递增链表（以-1结束）：" ;
    /*测试数据拷贝处：1 3 6 10 15 16 17 18 19 20 -1*/
    L4.CreateFromTail();
    cout << "请输入第二个递增链表（以-1结束）：" ;
    /*测试数据拷贝处：2 4 5 7 8 9 12 22 -1*/
    L5.CreateFromTail();
    cout << "链表 L4: "; L4.print();
    cout << "链表 L5: "; L5.print();
    L6.getsame(L4, L5, L6);
    cout << "公共元素 L6: "; L6.print();
    cout << endl;

    LinkList L7, L8, L9;
    cout << "第三组数据：" << endl;
    cout << "请输入第一个递增链表（以-1结束）：" ;
    /*测试数据拷贝处：-1*/
    L7.CreateFromTail();
    cout << "请输入第二个递增链表（以-1结束）：" ;
    /*测试数据拷贝处：1 2 3 4 5 6 7 8 9 10 -1*/
    L8.CreateFromTail();
    cout << "链表 L7: "; L7.print();
    cout << "链表 L8: "; L8.print();
    L9.getsame(L7, L8, L9);
    cout << "公共元素 L9: "; L9.print();

    return 0;
}
```

### 实验题目 3：删除递增有序单链表中的重复元素

**文件：`LinkList.h`**

```cpp
#ifndef LINKLIST_H
#define LINKLIST_H

// 定义元素类型
typedef int elemenType;

// 定义错误码枚举
enum error_code {
    success,        // 操作成功
    fail,           //其他失败 
    underflow,      // 表空下溢
    range_error     // 序号越界
};

class LinkList {
private:
    // 结点结构
    struct Node {
        elemenType data;
        Node* next;
    };

    Node* head;     // 头指针，指向头结点
    int count;      // 元素个数

public:
	/*链表正常定义（开始）*/ 
    LinkList();                     // 构造函数，创建头结点
    ~LinkList();                    // 析构函数，释放所有结点
    int Length() const;             // 求表长
    error_code Get_element(int i, elemenType &x) const;  // 按序号取元素
    Node* Locate(elemenType x) const;                     // 按值查找，返回结点指针，NULL表示不存在
    error_code Insert(int i, elemenType x);               // 在第i个位置插入元素
    error_code Delete_element(int i);                     // 删除第i个元素
    // 构造链表
    void CreateFromHead();          // 头插法建立链表（输入以结束符-1终止）
    void CreateFromTail();          // 尾插法建立链表（输入以结束符-1终止）
    void print();                   //打印 
    /*链表正常定义（结束）*/ 
    
    /*题目要求实现*/ 
    error_code deletesame();//删除重复
};

#endif
```

**文件：`LinkList.cpp`**

```cpp
#include "LinkList.h"
#include <iostream>
using namespace std;

/*链表正常定义（开始）*/ 
// 构造函数：创建头结点
LinkList::LinkList() {
    head = new Node;
    head->next = NULL;
    count = 0;
}

// 析构函数：释放所有结点（包括头结点）
LinkList::~LinkList() {
    Node* p = head;
    while (p != NULL) {
        Node* q = p;
        p = p->next;
        delete q;
    }
}

// 求长度
int LinkList::Length() const {
    return count;   // 或者遍历链表返回结点数，这里直接返回count
}

// 按序号取元素（i从1开始）
error_code LinkList::Get_element(int i, elemenType &x) const {
    if (i < 1 || i > count) {
        return range_error;
    }
    Node* p = head->next;
    int j = 1;
    while (p != NULL && j < i) {
        p = p->next;
        j++;
    }
    if (p == NULL) {
        return range_error;   // 理论上不会发生，因为已检查范围
    }
    x = p->data;
    return success;
}

// 按值查找，返回结点指针
LinkList::Node* LinkList::Locate(elemenType x) const {
    Node* p = head->next;
    while (p != NULL) {
        if (p->data == x) {
            return p;
        }
        p = p->next;
    }
    return NULL;
}

// 在第i个位置插入元素（i从1开始，i=count+1表示表尾插入）
error_code LinkList::Insert(int i, elemenType x) {
    if (i < 1 || i > count + 1) {
        return range_error;
    }
    // 找到第i-1个结点（即插入位置的前驱）
    Node* p = head;
    int j = 0;
    while (p != NULL && j < i - 1) {
        p = p->next;
        j++;
    }
    if (p == NULL) {
        return range_error;   // 理论上不会
    }
    Node* s = new Node;
    s->data = x;
    s->next = p->next;
    p->next = s;
    count++;
    return success;
}

// 删除第i个元素
error_code LinkList::Delete_element(int i) {
    if (i < 1 || i > count) {
        return range_error;
    }
    // 找到第i-1个结点
    Node* p = head;
    int j = 0;
    while (p != NULL && j < i - 1) {
        p = p->next;
        j++;
    }
    if (p == NULL || p->next == NULL) {
        return range_error;
    }
    Node* u = p->next;          // 待删除结点
    p->next = u->next;
    delete u;
    count--;
    return success;
}

// 头插法建立链表（输入以结束符终止，例如输入-1结束）
void LinkList::CreateFromHead() {
    elemenType x;
    cin >> x;
    while (x != -1) {   // 假设-1为结束符，可根据需要修改
        Node* s = new Node;
        s->data = x;
        s->next = head->next;
        head->next = s;
        count++;
        cin >> x;
    }
}

// 尾插法建立链表
void LinkList::CreateFromTail() {
    elemenType x;
    cin >> x;
    Node* rear = head;   // 尾指针
    while (x != -1) {
        Node* s = new Node;
        s->data = x;
        s->next = NULL;
        rear->next = s;
        rear = s;
        count++;
        cin >> x;
    }
}

//打印函数 
void LinkList::print() {
    Node *p = head->next;   
    if (p == NULL) {
        cout << "空表" << endl;
    } else {
        while (p != NULL) {
            cout << p->data << " ";
            p = p->next;
        }
        cout << endl;
    }
}
/*链表正常定义（结束）*/ 

/*题目要求实现*/ 
//删除重复 
error_code LinkList::deletesame() {
    if (head->next == NULL) 
		return underflow;  // 空表直接返回
    Node *p = head->next;
    while (p != NULL && p->next != NULL) {
        if (p->data == p->next->data) {
            Node *u = p->next;          // 待删除的重复结点
            p->next = u->next;
            delete u;
            count--;                    // 更新长度，同时 p 不动，继续与下一个比较 
        } else {
            p = p->next;                // p 下一个，继续与下一个比较
        }
    }
    return success;
}
```

**文件：`main.cpp`**

```cpp
#include <iostream>
/*3)删除递增有序单链表中的重复元素，要求时间性能最好。
实验测试数据基本要求：
第一组数据：单链表元素为 （1,2,3,4,5,6,7,8,9）
第二组数据：单链表元素为 （1,1,2,2,2,3,4,5,5,5,6,6,7,7,8,8,9）
第三组数据：单链表元素为 （1,2,3,4,5,5,6,7,8,8,9,9,9,9,9）*/
#include "LinkList.h"
using namespace std;

int main() {
    LinkList L1;
    cout << "请输入第一组递增数据（以-1结束）：" ;
    /*1 2 3 4 5 6 7 8 9 -1*/
    L1.CreateFromTail();
    cout << "原表: "; L1.print();
    L1.deletesame();
    cout << "删除重复后: "; L1.print();
    cout << endl;

    LinkList L2;
    cout << "请输入第二组递增数据（以-1结束）：" ;
    /*1 1 2 2 2 3 4 5 5 5 6 6 7 7 8 8 9 -1*/
    L2.CreateFromTail();
    cout << "原表: "; L2.print();
    L2.deletesame();
    cout << "删除重复后: "; L2.print();
    cout << endl;

    LinkList L3;
    cout << "请输入第三组递增数据（以-1结束）：" ;
    /*1 2 3 4 5 5 6 7 8 8 9 9 9 9 9 -1*/
    L3.CreateFromTail();
    cout << "原表: "; L3.print();
    L3.deletesame();
    cout << "删除重复后: "; L3.print();

    return 0;
}
```

### 实验题目 4：不申请新结点，合并两个递增有序单链表并形成集合

**文件：`LinkList.h`**

```cpp
#ifndef LINKLIST_H
#define LINKLIST_H

// 定义元素类型
typedef int elemenType;

// 定义错误码枚举
enum error_code {
    success,        // 操作成功
    fail,           //其他失败 
    underflow,      // 表空下溢
    range_error     // 序号越界
};

class LinkList {
private:
    // 结点结构
    struct Node {
        elemenType data;
        Node* next;
    };

    Node* head;     // 头指针，指向头结点
    int count;      // 元素个数

public:
	/*链表正常定义（开始）*/ 
    LinkList();                     // 构造函数，创建头结点
    ~LinkList();                    // 析构函数，释放所有结点
    int Length() const;             // 求表长
    error_code Get_element(int i, elemenType &x) const;  // 按序号取元素
    Node* Locate(elemenType x) const;                     // 按值查找，返回结点指针，NULL表示不存在
    error_code Insert(int i, elemenType x);               // 在第i个位置插入元素
    error_code Delete_element(int i);                     // 删除第i个元素
    // 构造链表
    void CreateFromHead();          // 头插法建立链表（输入以结束符-1终止）
    void CreateFromTail();          // 尾插法建立链表（输入以结束符-1终止）
    void print();                   //打印 
    /*链表正常定义（结束）*/ 
    
    /*题目要求实现*/ 
    error_code andtwo(LinkList &add);//合并两表 
};

#endif
```

**文件：`LinkList.cpp`**

```cpp
#include "LinkList.h"
#include <iostream>
using namespace std;

/*链表正常定义（开始）*/ 
// 构造函数：创建头结点
LinkList::LinkList() {
    head = new Node;
    head->next = NULL;
    count = 0;
}

// 析构函数：释放所有结点（包括头结点）
LinkList::~LinkList() {
    Node* p = head;
    while (p != NULL) {
        Node* q = p;
        p = p->next;
        delete q;
    }
}

// 求长度
int LinkList::Length() const {
    return count;   // 或者遍历链表返回结点数，这里直接返回count
}

// 按序号取元素（i从1开始）
error_code LinkList::Get_element(int i, elemenType &x) const {
    if (i < 1 || i > count) {
        return range_error;
    }
    Node* p = head->next;
    int j = 1;
    while (p != NULL && j < i) {
        p = p->next;
        j++;
    }
    if (p == NULL) {
        return range_error;   // 理论上不会发生，因为已检查范围
    }
    x = p->data;
    return success;
}

// 按值查找，返回结点指针
LinkList::Node* LinkList::Locate(elemenType x) const {
    Node* p = head->next;
    while (p != NULL) {
        if (p->data == x) {
            return p;
        }
        p = p->next;
    }
    return NULL;
}

// 在第i个位置插入元素（i从1开始，i=count+1表示表尾插入）
error_code LinkList::Insert(int i, elemenType x) {
    if (i < 1 || i > count + 1) {
        return range_error;
    }
    // 找到第i-1个结点（即插入位置的前驱）
    Node* p = head;
    int j = 0;
    while (p != NULL && j < i - 1) {
        p = p->next;
        j++;
    }
    if (p == NULL) {
        return range_error;   // 理论上不会
    }
    Node* s = new Node;
    s->data = x;
    s->next = p->next;
    p->next = s;
    count++;
    return success;
}

// 删除第i个元素
error_code LinkList::Delete_element(int i) {
    if (i < 1 || i > count) {
        return range_error;
    }
    // 找到第i-1个结点
    Node* p = head;
    int j = 0;
    while (p != NULL && j < i - 1) {
        p = p->next;
        j++;
    }
    if (p == NULL || p->next == NULL) {
        return range_error;
    }
    Node* u = p->next;          // 待删除结点
    p->next = u->next;
    delete u;
    count--;
    return success;
}

// 头插法建立链表（输入以结束符终止，例如输入-1结束）
void LinkList::CreateFromHead() {
    elemenType x;
    cin >> x;
    while (x != -1) {   // 假设-1为结束符，可根据需要修改
        Node* s = new Node;
        s->data = x;
        s->next = head->next;
        head->next = s;
        count++;
        cin >> x;
    }
}

// 尾插法建立链表
void LinkList::CreateFromTail() {
    elemenType x;
    cin >> x;
    Node* rear = head;   // 尾指针
    while (x != -1) {
        Node* s = new Node;
        s->data = x;
        s->next = NULL;
        rear->next = s;
        rear = s;
        count++;
        cin >> x;
    }
}

//打印函数 
void LinkList::print() {
    Node *p = head->next;   
    if (p == NULL) {
        cout << "空表" << endl;
    } else {
        while (p != NULL) {
            cout << p->data << " ";
            p = p->next;
        }
        cout << endl;
    }
}
/*链表正常定义（结束）*/ 

/*题目要求实现*/ 
//合并两表
error_code LinkList::andtwo(LinkList &add){ 
    //L2为空，直接返回
    if (add.head->next == NULL) {
        return success;
    }
    //L1为空，将L2全部结点转移给L1
    if (head->next == NULL) {
        head->next = add.head->next;
        count = add.count;
        // 清空L2（保留头结点）
        add.head->next = NULL;
        add.count = 0;
        return success;
    }
    //正常情况 
 	Node *p = head->next;          // L1当前结点
    Node *q = add.head->next;      // L2当前结点
    Node *now;                     // 指向当前合并链表的最后一个结点
    // 确定第一个结点（谁小谁做头，若相等则取L1的结点）
    if (p->data <= q->data) {
        now = p;
        p = p->next;
        head->next = now;          // 确保头指针指向正确的第一个结点
    } else {
        now = q;
        q = q->next;
        head->next = now;
    }
    // 归并循环，每次将较小的结点链接到now后面，并移动now
    while (p != NULL && q != NULL) {
        if (p->data <= q->data) {
            now->next = p;
            now = p;
            p = p->next;
        } else {
            now->next = q;
            now = q;
            q = q->next;
        }
    }
    // 链接剩余部分
    if (p != NULL) {
        now->next = p;
    } else if (q != NULL) {
        now->next = q;
    }
    // 更新长度并释放add的头结点
    count = count + add.count;
    add.head->next = NULL;     //初始化第二个表 
    add.count = 0;
    return success;
}
```

**文件：`main.cpp`**

```cpp
#include <iostream>
/*4)递增有序单链表L1、L2，不申请新结点，利用原表结点对两表进行合并，
并使得合并后成为一个集合，合并后用L1的头结点作为头结点，删除多余的结点，
删除L2的头结点。要求时间性能最好。实验测试数据基本要求： 
第一组
第一个单链表元素为 （1，3，6，10，15，16，17，18，19，20）
第二个单链表元素为 （1，2，3，4，5，6，7，8，9，10，18，20，30）
第二组
第一个单链表元素为 （1，3，6，10，15，16，17，18，19，20）
第二个单链表元素为 （2，4，5，7，8，9，12，22）
第三组
第一个单链表元素为 （）
第二个单链表元素为 （1，2，3，4，5，6，7，8，9，10）*/
#include "LinkList.h"
using namespace std;

int main() {
    LinkList L1, L2;
    cout << "第一组数据：" << endl;
    cout << "请输入第一个递增链表（以-1结束）：" ;
    /*1 3 6 10 15 16 17 18 19 20 -1*/
    L1.CreateFromTail();
    cout << "请输入第二个递增链表（以-1结束）：" ;
    /*1 2 3 4 5 6 7 8 9 10 18 20 30 -1*/
    L2.CreateFromTail();
    cout << "合并前 L1: "; L1.print();
    cout << "合并前 L2: "; L2.print();
    L1.andtwo(L2);
    cout << "合并后 L1: "; L1.print();
    cout << "合并后 L2: "; L2.print();  
    cout << endl;

    LinkList L3, L4;
    cout << "第二组数据：" << endl;
    cout << "请输入第一个递增链表（以-1结束）：" ;
    /*1 3 6 10 15 16 17 18 19 20 -1*/
    L3.CreateFromTail();
    cout << "请输入第二个递增链表（以-1结束）：" ;
    /*2 4 5 7 8 9 12 22 -1*/
    L4.CreateFromTail();
    cout << "合并前 L3: "; L3.print();
    cout << "合并前 L4: "; L4.print();
    L3.andtwo(L4);
    cout << "合并后 L3: "; L3.print();
    cout << "合并后 L4: "; L4.print();
    cout << endl;

    LinkList L5, L6;
    cout << "第三组数据：" << endl;
    cout << "请输入第一个递增链表（以-1结束）：" ;
    /*-1*/
    L5.CreateFromTail();
    cout << "请输入第二个递增链表（以-1结束）：" ;
    /*1 2 3 4 5 6 7 8 9 10 -1*/
    L6.CreateFromTail();
    cout << "合并前 L5: "; L5.print();
    cout << "合并前 L6: "; L6.print();
    L5.andtwo(L6);
    cout << "合并后 L5: "; L5.print();
    cout << "合并后 L6: "; L6.print();

    return 0;
}
```

### 实验题目 5：在不改变链表的前提下查找倒数第 k 个结点

**文件：`LinkList.h`**

```cpp
#ifndef LINKLIST_H
#define LINKLIST_H

// 定义元素类型
typedef int elemenType;

// 定义错误码枚举
enum error_code {
    success,        // 操作成功
    fail,           //其他失败 
    underflow,      // 表空下溢
    range_error     // 序号越界
};

class LinkList {
private:
    // 结点结构
    struct Node {
        elemenType data;
        Node* next;
    };

    Node* head;     // 头指针，指向头结点
    int count;      // 元素个数

public:
	/*链表正常定义（开始）*/ 
    LinkList();                     // 构造函数，创建头结点
    ~LinkList();                    // 析构函数，释放所有结点
    int Length() const;             // 求表长
    error_code Get_element(int i, elemenType &x) const;  // 按序号取元素
    Node* Locate(elemenType x) const;                     // 按值查找，返回结点指针，NULL表示不存在
    error_code Insert(int i, elemenType x);               // 在第i个位置插入元素
    error_code Delete_element(int i);                     // 删除第i个元素
    // 构造链表
    void CreateFromHead();          // 头插法建立链表（输入以结束符-1终止）
    void CreateFromTail();          // 尾插法建立链表（输入以结束符-1终止）
    void print();                   //打印 
    /*链表正常定义（结束）*/ 
    
    /*题目要求实现*/ 
    int back_Get_element(int i, elemenType &x) const; //逆序查找 
};

#endif
```

**文件：`LinkList.cpp`**

```cpp
#include "LinkList.h"
#include <iostream>
using namespace std;

/*链表正常定义（开始）*/ 
// 构造函数：创建头结点
LinkList::LinkList() {
    head = new Node;
    head->next = NULL;
    count = 0;
}

// 析构函数：释放所有结点（包括头结点）
LinkList::~LinkList() {
    Node* p = head;
    while (p != NULL) {
        Node* q = p;
        p = p->next;
        delete q;
    }
}

// 求长度
int LinkList::Length() const {
    return count;   // 或者遍历链表返回结点数，这里直接返回count
}

// 按序号取元素（i从1开始）
error_code LinkList::Get_element(int i, elemenType &x) const {
    if (i < 1 || i > count) {
        return range_error;
    }
    Node* p = head->next;
    int j = 1;
    while (p != NULL && j < i) {
        p = p->next;
        j++;
    }
    if (p == NULL) {
        return range_error;   // 理论上不会发生，因为已检查范围
    }
    x = p->data;
    return success;
}

// 按值查找，返回结点指针
LinkList::Node* LinkList::Locate(elemenType x) const {
    Node* p = head->next;
    while (p != NULL) {
        if (p->data == x) {
            return p;
        }
        p = p->next;
    }
    return NULL;
}

// 在第i个位置插入元素（i从1开始，i=count+1表示表尾插入）
error_code LinkList::Insert(int i, elemenType x) {
    if (i < 1 || i > count + 1) {
        return range_error;
    }
    // 找到第i-1个结点（即插入位置的前驱）
    Node* p = head;
    int j = 0;
    while (p != NULL && j < i - 1) {
        p = p->next;
        j++;
    }
    if (p == NULL) {
        return range_error;   // 理论上不会
    }
    Node* s = new Node;
    s->data = x;
    s->next = p->next;
    p->next = s;
    count++;
    return success;
}

// 删除第i个元素
error_code LinkList::Delete_element(int i) {
    if (i < 1 || i > count) {
        return range_error;
    }
    // 找到第i-1个结点
    Node* p = head;
    int j = 0;
    while (p != NULL && j < i - 1) {
        p = p->next;
        j++;
    }
    if (p == NULL || p->next == NULL) {
        return range_error;
    }
    Node* u = p->next;          // 待删除结点
    p->next = u->next;
    delete u;
    count--;
    return success;
}

// 头插法建立链表（输入以结束符终止，例如输入-1结束）
void LinkList::CreateFromHead() {
    elemenType x;
    cin >> x;
    while (x != -1) {   // 假设-1为结束符，可根据需要修改
        Node* s = new Node;
        s->data = x;
        s->next = head->next;
        head->next = s;
        count++;
        cin >> x;
    }
}

// 尾插法建立链表
void LinkList::CreateFromTail() {
    elemenType x;
    cin >> x;
    Node* rear = head;   // 尾指针
    while (x != -1) {
        Node* s = new Node;
        s->data = x;
        s->next = NULL;
        rear->next = s;
        rear = s;
        count++;
        cin >> x;
    }
}

//打印函数 
void LinkList::print() {
    Node *p = head->next;   
    if (p == NULL) {
        cout << "空表" << endl;
    } else {
        while (p != NULL) {
            cout << p->data << " ";
            p = p->next;
        }
        cout << endl;
    }
}
/*链表正常定义（结束）*/ 

/*题目要求实现*/ 
int LinkList::back_Get_element(int i, elemenType &x) const {
    if (i < 1 || i > count) {
        return 0;    //如果输入范围不对 
    }
    i=count-i+1;     //正序数字 
    Node* p = head->next;
    int j = 1;
    while (p != NULL && j < i) {
        p = p->next; //找到那个数字 
        j++;
    }
    x = p->data;     //存到x中返回 
    return 1;
}
```

**文件：`main.cpp`**

```cpp
#include <iostream>
/*5)已知一个带有表头结点的单链表，结点结构如下图。假设该链表只给出了头指针list。
在不改变链表的前提下，请设计一个尽可能高效的算法，查找链表中倒数第k个位置上的结点（k为正整数）。
若查找成功，算法输出该结点的data值，并返回1；否则，只返回0。要求：
（1）描述算法的基本设计思想
（2）描述算法的详细实现步骤
（3）根据设计思想和实现步骤，采用程序设计语言描述算法（使用C 或C++语言实现），关键之处请给出简要注释。*/
#include "LinkList.h"
using namespace std;

int main() {
    LinkList L;
    cout << "请输入递增链表（以-1结束）：" << endl;
    // 测试数据：1 2 3 4 5 6 7 8 9 -1
    L.CreateFromTail();
    cout << "链表内容：";
    L.print();
    int k, value;
    cout << "请输入要查找的倒数位置 k：";
    cin >> k;
    if (L.back_Get_element(k, value)) {
        cout << "倒数第 " << k << " 个结点的值为：" << value << endl;
    } else {
        cout << "查找失败（k 超出范围或无效）" << endl;
    }

    return 0;
}
```

## 第三次实验

### 实验题目 1：使用栈判断表达式中的多种括号是否匹配

**文件：`Stack.h`**

```cpp
#ifndef STACK_H
#define STACK_H

// 定义元素类型，可根据需要修改为其他类型（如char、double等）
typedef char elemenType;

// 定义Bool类型（此处使用C++的bool）
typedef bool Bool;

// 定义错误码枚举
enum error_code {
    success,    // 操作成功
    overflow,   // 栈满溢出
    underflow,  // 栈空下溢
    fail,       //失败 
    error       //程序错误 
};

// 定义栈的最大容量，可根据实际需求调整
const int maxlen = 100;

// 栈类的定义（顺序存储结构）
class Stack {
	public:
		/*正常栈定义（开始）*/ 
		Stack();                            // 构造函数，初始化空栈
		Bool Empty() const;                 // 判断栈是否为空
		Bool Full() const;                  // 判断栈是否为满
		error_code Get_top(elemenType &x) const; // 取栈顶元素，通过参数返回
		error_code Push(const elemenType &x);     // 入栈（元素x压入栈顶）
		error_code Pop();                    // 出栈（删除栈顶元素）
		void print();                        //打印 
		/*正常栈定义（结束）*/ 

	private:
		int count;                          // 栈中当前元素个数
		elemenType data[maxlen];             // 存储栈元素的数组
};

#endif
```

**文件：`Stack.cpp`**

```cpp
#include "Stack.h"
#include <iostream>
using namespace std;

/*正常栈定义（开始）*/ 
// 构造函数：将栈初始化为空
Stack::Stack() {
	count = 0;
}

// 判断栈空：若元素个数为0，则返回TRUE，否则返回FALSE
Bool Stack::Empty() const {
	return count == 0;
}

// 判断栈满：若元素个数达到最大容量，则返回TRUE，否则返回FALSE
Bool Stack::Full() const {
	return count == maxlen;
}

// 取栈顶元素：若栈非空，将栈顶元素赋给x并返回success；否则返回underflow
error_code Stack::Get_top(elemenType &x) const {
	if (Empty()) {
		return underflow;
	}
	x = data[count - 1];
	return success;
}

// 入栈：若栈未满，将x压入栈顶并返回success；否则返回overflow
error_code Stack::Push(const elemenType &x) {
	if (Full()) {
		return overflow;
	}
	data[count] = x;
	count++;
	return success;
}

// 出栈：若栈非空，删除栈顶元素并返回success；否则返回underflow
error_code Stack::Pop() {
	if (Empty()) {
		return underflow;
	}
	count--;
	return success;
}

//打印 
void Stack::print(){
	if (Empty()) {
		cout<<"空"<<endl;
	}
	else{
		for(int i=0;i<count;i++){
			cout<<data[i]<<" ";
		}
		cout<<endl;
	}
}
/*正常栈定义（结束）*/
```

**文件：`main.cpp`**

```cpp
#include <iostream>
#include <string>
/* 1)对一个合法的数学表达式来说，其中的各大小括号“{”，“}”，“[”，“]”，“(”和“)”应是相互匹配的。
设计算法对以字符串形式读入的表达式S，
判断其中的各括号是否是匹配的。比如：“{[](){}}”是匹配的，“{[(})]”就是不匹配的。*/
#include "Stack.h"
using namespace std;

//判断是否匹配 
error_code march(string s){
	int len=s.length();            //看字符串长度 
	Stack S;                       //用一个栈保存 
	for(int i=0;i<len;i++){        //开始遍历 
		if(s[i]=='{'||s[i]=='['||s[i]=='('){ //如果是左边就入栈保存 
			if(S.Push(s[i])!=success)
				return error;
		}
		else{
			elemenType out;      //如果是右边读取出栈元素（并进行配对判断） 
			if(S.Get_top(out)!=success)
				return error;
			if(out=='{'&&s[i]=='}'){
				S.Pop();
			}
			else if(out=='['&&s[i]==']'){
				S.Pop();
			}
			else if(out=='('&&s[i]==')'){
				S.Pop();
			}
		} 
	}
	if(S.Empty()) 
		return success;
	else
		return fail;
} 


int main() {
    string testCases[] = {
        "{[](){}}",    // 匹配
        "{[()]}",      // 匹配
        "()[]{}",      // 匹配
        "((()))",      // 匹配
        "",            // 空串，匹配
        "([)]",        // 不匹配（交叉）
        "{[(})]",      // 不匹配（类型错乱）
        "[]{()",       // 不匹配（左括号多余）
        "(()",         // 不匹配（左括号多余）
        "}{",          // 不匹配（右括号先出现）
        "{[()]}"       // 匹配
    };
    const int numTests = 11; 

    for (int i = 0; i < numTests; ++i) {
        error_code res = march(testCases[i]);
        cout << "表达式: \"" << testCases[i] << "\" -> ";
        if (res == success)
            cout << "括号匹配" << endl;
        else
            cout << "括号不匹配" << endl;
    }
    return 0;
}
```

### 实验题目 2：求输入序列 1…n 的所有可能出栈序列

**文件：`Stack.h`**

```cpp
#ifndef STACK_H
#define STACK_H

// 定义元素类型，可根据需要修改为其他类型（如char、double等）
typedef int elemenType;

// 定义Bool类型（此处使用C++的bool）
typedef bool Bool;

// 定义错误码枚举
enum error_code {
    success,    // 操作成功
    overflow,   // 栈满溢出
    underflow,  // 栈空下溢
    fail,       //失败 
    error       //程序错误 
};

// 定义栈的最大容量，可根据实际需求调整
const int maxlen = 100;

// 栈类的定义（顺序存储结构）
class Stack {
	public:
		/*正常栈定义（开始）*/ 
		Stack();                            // 构造函数，初始化空栈
		Bool Empty() const;                 // 判断栈是否为空
		Bool Full() const;                  // 判断栈是否为满
		error_code Get_top(elemenType &x) const; // 取栈顶元素，通过参数返回
		error_code Push(const elemenType &x);     // 入栈（元素x压入栈顶）
		error_code Pop();                    // 出栈（删除栈顶元素）
		void print();                        //打印 
		/*正常栈定义（结束）*/ 

	private:
		int count;                          // 栈中当前元素个数
		elemenType data[maxlen];             // 存储栈元素的数组
};

#endif
```

**文件：`Stack.cpp`**

```cpp
#include "Stack.h"
#include <iostream>
using namespace std;

/*正常栈定义（开始）*/ 
// 构造函数：将栈初始化为空
Stack::Stack() {
	count = 0;
}

// 判断栈空：若元素个数为0，则返回TRUE，否则返回FALSE
Bool Stack::Empty() const {
	return count == 0;
}

// 判断栈满：若元素个数达到最大容量，则返回TRUE，否则返回FALSE
Bool Stack::Full() const {
	return count == maxlen;
}

// 取栈顶元素：若栈非空，将栈顶元素赋给x并返回success；否则返回underflow
error_code Stack::Get_top(elemenType &x) const {
	if (Empty()) {
		return underflow;
	}
	x = data[count - 1];
	return success;
}

// 入栈：若栈未满，将x压入栈顶并返回success；否则返回overflow
error_code Stack::Push(const elemenType &x) {
	if (Full()) {
		return overflow;
	}
	data[count] = x;
	count++;
	return success;
}

// 出栈：若栈非空，删除栈顶元素并返回success；否则返回underflow
error_code Stack::Pop() {
	if (Empty()) {
		return underflow;
	}
	count--;
	return success;
}

//打印 
void Stack::print(){
	if (Empty()) {
		cout<<"空"<<endl;
	}
	else{
		for(int i=0;i<count;i++){
			cout<<data[i];
		}
		cout<<" ";
	}
}
/*正常栈定义（结束）*/
```

**文件：`main.cpp`**

```cpp
#include <iostream>
/* 2)假设栈的输入序列为1、2、3、...、n，设计算法求出所有可能的出栈序列。
比如输入1、2、3、4、5，可能出栈的序列为12345、13452等42个。*/
#include "Stack.h"
using namespace std;

// 递归生成所有出栈序列
// in:下一个待入栈的数字（1~n）
// n:最大数字
// outStack:Stack 对象，存储已出栈序列（栈底为先出栈）
// outLen:当前已出栈的元素个数
// stack:Stack对象，模拟中间栈
// totalCount:引用，累计序列总数
void generate(int in, int n, Stack& outStack, int outLen, Stack& stack, int& totalCount) {
    // 递归终止：已出栈 n 个元素，输出序列
    if (outLen == n) {
        outStack.print();   // 使用 Stack 的 print 函数输出出栈序列
        totalCount++;
        if(totalCount%10==0){
        	cout<<endl;
		}
        return;
    }
    // 分支1：尝试将下一个数字入栈（如果还有数字可入）
    if (in <= n) {
        if (stack.Push(in) == success) {
            generate(in + 1, n, outStack, outLen, stack, totalCount);
            stack.Pop();                    //回溯：弹出栈顶，变成原样，
        }
    }
    // 分支2：尝试将栈顶元素出栈（如果栈非空）
    if (!stack.Empty()) {
        int topVal;                         //存储栈顶 
        if (stack.Get_top(topVal) == success) {
            stack.Pop();                    //出栈
            outStack.Push(topVal);          //将出栈元素压入outStack（栈底为先出栈）
            generate(in, n, outStack, outLen + 1, stack, totalCount);
            outStack.Pop();                 
            stack.Push(topVal);             //回溯：弹出 outStack栈顶，重新压回 stack，用于执行分支1 
        }
    }
}

// 输出所有可能的出栈序列（使用 Stack 类存储出栈序列）
void printall(int n) {
    Stack outStack;      // 存储出栈序列
    Stack stack;         // 模拟中间栈
    int totalCount = 0;
    generate(1, n, outStack, 0, stack, totalCount);
    cout << "总数量：" << totalCount << endl;
}

int main() {
	int test[6]={1,2,3,4,5,6}; 
    for(int i=0;i<6;i++){
    	cout<<"对于数字"<<test[i]<<"的情况"<<endl; 
    	printall(test[i]);
	}
}
```

### 实验题目 3：使用队列求解约瑟夫环问题

**文件：`queue.h`**

```cpp
#ifndef QUEUE_H
#define QUEUE_H

// 定义元素类型，可根据需要修改（如 char、double 等）
typedef int elemenType;

// 定义 Bool 类型（直接使用 C++ 的 bool）
typedef bool Bool;

// 定义错误码枚举
enum error_code {
    success,    // 操作成功
    overflow,   // 队列满溢出
    underflow,  // 队列空下溢
    error       //程序错误 
};

// 定义队列的最大容量（数组大小），实际最多存放 maxlen-1 个元素（保留一个空间）
const int maxlen = 100;

// 队列类的定义（循环队列，顺序存储结构）
class Queue {
public:
    Queue();                            // 构造函数，初始化空队列
    Bool Empty() const;                 // 判断队列是否为空
    Bool Full() const;                  // 判断队列是否为满
    error_code Get_front(elemenType &x) const; // 取队头元素（通过参数返回）
    error_code Append(const elemenType x);     // 入队（将元素 x 插入队尾）
    error_code Serve();                  // 出队（删除队头元素）
    int getcount();                      //确认有多少个元素 

private:
    int front, rear;    // 队头前一个位置的下标，队尾元素的下标
    int count;          // 当前队列中的元素个数
    elemenType data[maxlen]; // 存储队列元素的数组
};

#endif
```

**文件：`queue.cpp`**

```cpp
#include "queue.h"

// 构造函数：将队列初始化为空
Queue::Queue() {
    front = 0;
    rear = 0;
    count = 0;
}

// 判断队列是否为空：若 front == rear，则为空
Bool Queue::Empty() const {
    return front == rear;
}

// 判断队列是否为满：采用“保留一个元素空间”的方法，即最多存放 maxlen-1 个元素
Bool Queue::Full() const {
    return count == maxlen - 1;
    // 等价于：return (rear + 1) % maxlen == front;
}

// 取队头元素：若队列非空，将队头元素赋给 x 并返回 success；否则返回 underflow
error_code Queue::Get_front(elemenType &x) const {
    if (Empty()) {
        return underflow;
    }
    // 队头元素位于 front 的下一个位置
    x = data[(front + 1) % maxlen];
    return success;
}

// 入队：若队列未满，将 x 插入队尾，并返回 success；否则返回 overflow
error_code Queue::Append(const elemenType x) {
    if (Full()) {
        return overflow;
    }
    rear = (rear + 1) % maxlen;
    data[rear] = x;
    count++;
    return success;
}

// 出队：若队列非空，删除队头元素，并返回 success；否则返回 underflow
error_code Queue::Serve() {
    if (Empty()) {
        return underflow;
    }
    front = (front + 1) % maxlen;
    count--;
    return success;
}

int Queue::getcount(){
	return count; 
}
```

**文件：`main.cpp`**

```cpp
#include <iostream>
#include "queue.h"
using namespace std; 
/* 即：n为初始总人数；k为出圈的报数；m为最后留下的人数。
    请用队列求此问题。
	测试用例：
输入：9 2 1		//总人数n； 报数数值k； 剩下人数m
输出：3			//剩下人的编号
输入：6 5 1
输出：1			//剩下人的编号
输入：11 3 2
输出：2 7		//剩下人的编号 */

error_code getendpeople(Queue &q,int n,int baoshu,int endpeoplecount){
	//直接存数据 
	for(int i=0;i<n;i++){
		if(q.Append(i+1)!=success) 
			return error;
	}
	long long count=1;  //记录当前次数 
	//看满不满足剩下人数 
	while(q.getcount()!=endpeoplecount){   //还要死人时 
		int len=q.getcount();
		for(int i=0;i<len;i++){
			int num; //存储出队元素 
			if(q.Get_front(num)==success && count%baoshu!=0){      //没有轮到时先出队再入队 
				if(q.Append(num)!=success || q.Serve()!=success) 
					return error;
			}
			else{             //轮到时直接出队
				if(q.Serve()!=success) 
					return error;
			}
			count++;         //完成一次计数器++ 
		}
	}
	return success;
}

int main() {
    // 定义5组测试数据
    int testCases[5][3] = {
        {9, 2, 1},   // 预期输出: 3
        {6, 5, 1},   // 预期输出: 1
        {11, 3, 2},  // 预期输出: 2 7
        {7, 3, 3},   // 新增: 总人数7，报数3，剩余3人；预期输出：1 4 5 
        {10, 4, 2}   // 新增: 总人数10，报数4，剩余2人；预期输出：5 6
    };
    for (int t = 0; t < 5; ++t) {
        int n = testCases[t][0];
        int k = testCases[t][1];
        int m = testCases[t][2];
    	Queue q;
	    if (getendpeople(q, n, k, m) != success) {
	        cerr << "程序错误" << endl;
	        return 0;
	    }
	    else{
	    	// 将队列中剩余的人取出
		    int survivors[100];
		    int cnt = 0;
		    cout<<"输入："<<n<<" "<<k<<" "<<m<<endl; 
		    cout<<"输出："; 
		    while (!q.Empty()) {
		        int x;
		        q.Get_front(x);
		        cout<< x <<" ";
		        q.Serve();
	   		}
	   		cout<<endl;
		}
	}
	return 0;
}
```

### 实验题目 4：分别使用顺序表和链表求解约瑟夫环问题

**文件：`LinkList.h`**

```cpp
#ifndef LINKLIST_H
#define LINKLIST_H

// 定义元素类型
typedef int elemenType;

// 定义错误码枚举
enum error_code {
    success,        // 操作成功
    overflow,       // 表满溢出（动态链表一般不会满，保留）
    underflow,      // 表空下溢
    range_error,    // 序号越界
    error           //程序错误 
};

class LinkList {
private:
    // 结点结构
    struct Node {
        elemenType data;
        Node* next;
    };

    Node* head;     // 头指针，指向头结点
    int count;      // 元素个数

public:
    LinkList();                     // 构造函数，创建头结点
    ~LinkList();                    // 析构函数，释放所有结点
    int Length() const;             // 求表长
    error_code Get_element(int i, elemenType &x) const;  // 按序号取元素
    Node* Locate(elemenType x) const;                     // 按值查找，返回结点指针，NULL表示不存在
    error_code Insert(int i, elemenType x);               // 在第i个位置插入元素
    error_code Delete_element(int i);                     // 删除第i个元素

    // 构造链表（扩展功能，可选）
    void CreateFromHead();          // 头插法建立链表（输入以结束符终止）
    void CreateFromTail();          // 尾插法建立链表（输入以结束符终止）
};

#endif
```

**文件：`SeqList.h`**

```cpp
#ifndef SEQLIST_H
#define SEQLIST_H
#include "LinkList.h"

// 定义元素类型
typedef int elemenType;

// 定义错误码枚举
/*
enum error_code {
    success,        // 操作成功
    overflow,       // 表满溢出
    underflow,      // 表空下溢
    range_error,   // 序号越界
    error           //程序错误 
};
*/

const int maxLen = 100;   // 顺序表最大容量

class SeqList {
public:
    SeqList();                          // 构造函数，初始化空表
    int Length() const;                 // 求表长
    error_code Get_element(int i, elemenType &x) const;  // 按序号取元素
    int Locate(elemenType x) const;     // 按值查找，返回序号（从1开始），0表示不存在
    error_code Insert(int i, elemenType x);   // 插入元素到第i个位置
    error_code Delete_element(int i);         // 删除第i个元素

private:
    elemenType data[maxLen];
    int count;      // 当前元素个数
};

#endif
```

**文件：`LinkList.cpp`**

```cpp
#include "LinkList.h"
#include <iostream>
using namespace std;

// 构造函数：创建头结点
LinkList::LinkList() {
    head = new Node;
    head->next = NULL;
    count = 0;
}

// 析构函数：释放所有结点（包括头结点）
LinkList::~LinkList() {
    Node* p = head;
    while (p != NULL) {
        Node* q = p;
        p = p->next;
        delete q;
    }
}

// 求长度
int LinkList::Length() const {
    return count;   // 或者遍历链表返回结点数，这里直接返回count
}

// 按序号取元素（i从1开始）
error_code LinkList::Get_element(int i, elemenType &x) const {
    if (i < 1 || i > count) {
        return range_error;
    }
    Node* p = head->next;
    int j = 1;
    while (p != NULL && j < i) {
        p = p->next;
        j++;
    }
    if (p == NULL) {
        return range_error;   // 理论上不会发生，因为已检查范围
    }
    x = p->data;
    return success;
}

// 按值查找，返回结点指针
LinkList::Node* LinkList::Locate(elemenType x) const {
    Node* p = head->next;
    while (p != NULL) {
        if (p->data == x) {
            return p;
        }
        p = p->next;
    }
    return NULL;
}

// 在第i个位置插入元素（i从1开始，i=count+1表示表尾插入）
error_code LinkList::Insert(int i, elemenType x) {
    if (i < 1 || i > count + 1) {
        return range_error;
    }
    // 找到第i-1个结点（即插入位置的前驱）
    Node* p = head;
    int j = 0;
    while (p != NULL && j < i - 1) {
        p = p->next;
        j++;
    }
    if (p == NULL) {
        return range_error;   // 理论上不会
    }
    Node* s = new Node;
    s->data = x;
    s->next = p->next;
    p->next = s;
    count++;
    return success;
}

// 删除第i个元素
error_code LinkList::Delete_element(int i) {
    if (i < 1 || i > count) {
        return range_error;
    }
    // 找到第i-1个结点
    Node* p = head;
    int j = 0;
    while (p != NULL && j < i - 1) {
        p = p->next;
        j++;
    }
    if (p == NULL || p->next == NULL) {
        return range_error;
    }
    Node* u = p->next;          // 待删除结点
    p->next = u->next;
    delete u;
    count--;
    return success;
}

// 头插法建立链表（输入以结束符终止，例如输入-1结束）
void LinkList::CreateFromHead() {
    elemenType x;
    cin >> x;
    while (x != -1) {   // 假设-1为结束符，可根据需要修改
        Node* s = new Node;
        s->data = x;
        s->next = head->next;
        head->next = s;
        count++;
        cin >> x;
    }
}

// 尾插法建立链表
void LinkList::CreateFromTail() {
    elemenType x;
    cin >> x;
    Node* rear = head;   // 尾指针
    while (x != -1) {
        Node* s = new Node;
        s->data = x;
        s->next = NULL;
        rear->next = s;
        rear = s;
        count++;
        cin >> x;
    }
}
```

**文件：`SeqList.cpp`**

```cpp
#include "SeqList.h"

// 初始化
SeqList::SeqList() {
    count = 0;
}

// 求长度
int SeqList::Length() const {
    return count;
}

// 按序号取元素
error_code SeqList::Get_element(int i, elemenType &x) const {
    if (i < 1 || i > count) {
        return range_error;
    }
    x = data[i - 1];
    return success;
}

// 按值查找，返回序号（从1开始），不存在返回0
int SeqList::Locate(elemenType x) const {
    for (int i = 0; i < count; i++) {
        if (data[i] == x) {
            return i + 1;
        }
    }
    return 0;
}

// 插入元素到第i个位置
error_code SeqList::Insert(int i, elemenType x) {
    if (count == maxLen) {
        return overflow;          // 表满
    }
    if (i < 1 || i > count + 1) {
        return range_error;       // 插入位置非法
    }
    // 从最后一个元素开始向后移动
    for (int j = count; j >= i; j--) {
        data[j] = data[j - 1];
    }
    data[i - 1] = x;
    count++;
    return success;
}

// 删除第i个元素
error_code SeqList::Delete_element(int i) {
    if (count == 0) {
        return underflow;         // 空表
    }
    if (i < 1 || i > count) {
        return range_error;       // 删除位置非法
    }
    // 将后面的元素前移
    for (int j = i; j < count; j++) {
        data[j - 1] = data[j];
    }
    count--;
    return success;
}
```

**文件：`main.cpp`**

```cpp
#include <iostream>
#include "SeqList.h"
#include "LinkList.h"
using namespace std;

//使用顺序表解决约瑟夫环问题
error_code usingseqlist_Josephus_loop_problem(SeqList &s,int n,int baoshu,int endpeoplecount) {
	// 初始化
	for(int i=0; i<n; i++) {
		if(s.Insert(i+1,i+1)!=success)
			return error;
	}
	long long count=1;  // 全局报数计数器
	while(s.Length() != endpeoplecount) {
		int len = s.Length();   // 当前人数
		for(int i=0; i<len; i++) {
			if(count % baoshu == 0) {
				// 删除当前第 i+1 个元素
				if(s.Delete_element(i+1) != success)
					return error;
				// 删除后，后面的元素前移，所以 i 要减1，len 也要减1
				i--;
				len--;
			}
			count++;
		}
	}
	return success;
}

//使用链表解决约瑟夫环问题
error_code usinglinklist_Josephus_loop_problem(LinkList &s,int n,int baoshu,int endpeoplecount) {
	// 初始化
	for(int i=0; i<n; i++) {
		if(s.Insert(i+1,i+1)!=success)
			return error;
	}
	long long count=1;  // 全局报数计数器
	while(s.Length() != endpeoplecount) {
		int len = s.Length();   // 当前人数
		for(int i=0; i<len; i++) {
			if(count % baoshu == 0) {
				// 删除当前第 i+1 个元素
				if(s.Delete_element(i+1) != success)
					return error;
				// 删除后，链表长度减小，索引回退
				i--;
				len--;
			}
			count++;
		}
	}
	return success;
}

int main() {
	// 5组测试数据：(总人数, 报数, 剩余人数)
	int testCases[5][3] = {
		{9, 2, 1},
		{6, 5, 1},
		{11, 3, 2},
		{7, 3, 3},
		{10, 4, 2}
	};
	SeqList seq[5];   // 创建顺序表对象
	LinkList link[5];   // 创建链表对象

	cout << "顺序表求解" << endl;
	for (int j = 0; j < 5; j++) {
		int n = testCases[j][0];
		int k = testCases[j][1];
		int m = testCases[j][2];
		error_code err = usingseqlist_Josephus_loop_problem(seq[j], n, k, m);
		cout<<"输入："<<n<<" "<<k<<" "<<m<<endl; 
		cout<<"输出："; 
		for (int i=0; i<seq[j].Length(); i++) {
			int val;
			if(seq[j].Get_element(i+1, val)==success) {
				cout << val <<" ";
			}
		}
		cout << endl;
	}
	cout << endl;
	cout << "链表求解" << endl;
	for (int j= 0; j< 5; j++) {
		int n = testCases[j][0];
		int k = testCases[j][1];
		int m = testCases[j][2];
		error_code err = usinglinklist_Josephus_loop_problem(link[j], n, k, m);
		cout<<"输入："<<n<<" "<<k<<" "<<m<<endl; 
		cout<<"输出："; 
		for (int i= 0; i<link[j].Length(); i++) {
			int val;
			if(link[j].Get_element(i+1, val)==success) {
				cout << val <<" ";
			}
		}
		cout << endl;
	}
	return 0;
}
```

## 第四次实验

### 实验题目 1：将二叉链表存储的二叉树转换为顺序存储形式

**文件：`CreateBiTree.h`**

```cpp
#ifndef CREATE_BI_TREE_H
#define CREATE_BI_TREE_H

#include <iostream>
#include <cstdio>
#include <cstring>
using namespace std;

#define NODENUM  100       //定义最大结点数

typedef char elementType;

//二叉树的二叉链表结点结构，也就是二叉树的指针存储结构
typedef struct btNode {
	elementType data;            //结点数据域
	struct btNode *lChild;       //左孩子指针
	struct btNode *rChild;       //右孩子指针
} btNode,*biTree;

//二叉树类：包含二叉链表根指针和创建、遍历算法
class BiTreeClass {
	public:
		btNode *root;        //二叉树指针存储结构的根指针
		void strLTrim(char* str);  //申明删除字符串左边空格
		//层次遍历--因为结构定义及运算实现的次序关系，临时放在此处
		void hieTraverse(btNode *T);
		//键盘交互创建二叉树开始-------------------------------------------------------------------------
		//键盘交互递归创建二叉树子树函数
		void createSubTree(btNode *&p, int k);
		//键盘交互创建二叉树主控函数
		void createBTConsole(btNode *&T);
		//键盘交互创建二叉树开始-------------------------------------------------------------------------
		//键盘交互完全二叉树方式创建二叉树结束-------------------------------------------------------------------------
		void getCompleteArr(elementType *arr, int &num);
		void createBtArr(btNode* &T, elementType* InArr, int i, int n);
		//键盘交互完全二叉树方式创建二叉树结束-------------------------------------------------------------------------
		//数据文件创建二叉树开始-------------------------------------------------------------------------
		//********************** 从数据文件创建二叉树 ***********************//
		//* 分两步完成：第一步将数据从文本文件读入数组                      *//
		//* 第二步从数组递归创建二叉树                                      *//
		//* 两步由2个函数完成                                               *//
		//*******************************************************************//
		//从文本文件数据读入到数组中，同时返回实际结点数量
		bool ReadFileToArray(char fileName[], char strLine[NODENUM][3], int & nArrLen);
		//从数组创建二叉树--数组中保存的是二叉树的先序序列，及每个结点的子树信息
		bool CreateBiTreeFromFile(btNode* & pBT, char strLine[NODENUM][3],int nLen, int & nRow);
		//数据文件创建二叉树结束------------------------------------------------------------------------
				
		/*以上内容复制的是老师文件*/
		/*以下内容为我自己实现*/
		void getshunxu(btNode *T, char seqTree[], int index, int &maxIndex);//变为顺序存储 	
};

#endif
```

**文件：`createTree.h`**

```cpp
#ifndef CREATE_TREE_H
#define CREATE_TREE_H

#include <iostream>
#include <cstdio>
#include <cstring>

using namespace std;

//树（森林）的双亲表示定义和算法--------------------------------------------
#define MAXLEN 100

typedef char elementType;
//树的结点结构
typedef struct pNode {
	elementType data;   //结点数据域
	int parent;         //父结点指针（下标）

} PTNode;

//双亲表示的树（森林）结构
typedef struct pTree {
	PTNode node[MAXLEN];   //结点数组
	int n;              //结点总数
} pTree;

//孩子兄弟链表表示定义、创建算法开始---------------------------------------------------
//树（森林）的孩子兄弟链表表示
typedef struct csNode {
	elementType data;
	struct csNode *firstChild, *nextSibling;
} csNode,*csTree;

//树（森林）类：同时包含双亲表示和孩子兄弟链表指针存储结构
class TreeClass {
	public:
		pTree parentTree;      //双亲表示存储结构
		csTree csRoot;         //孩子兄弟链表指针存储结构，即树（森林）的根指针
		//初始化树
		void initialTree(pTree &T);
		//求祖先结点
		bool getAncestor(pTree &T, elementType x);
		//求孩子结点
		void getChildren(pTree &T, elementType x);
		//先序遍历
		int firstChild(pTree &T,int v);    //搜索下标为v的结点的第一个孩子结点下标
		int nextSibling(pTree &T,int v,int w);  //搜索v的下标位于w之后的下一个孩子结点下标
		void preOrder(pTree &T,int v);
		void preTraverse(pTree &T);
		void postOrder(pTree &T,int v);
		void postTraverse(pTree &T);
		//打印树
		void printTree(pTree &T);
		//删除字符串、字符数组左边空格
		void strLTrim(char* str);
		//****************** 文件创建双亲表示的树（森林）********************//
		//* 函数功能：从文本文件创建双亲表示的图                            *//
		//* 入口参数  char fileName[]，数据文件名                           *//
		//* 出口参数：pTree &T，即创建的树                                  *//
		//* 返 回 值：bool，true创建成功；false创建失败                     *//
		//* 函 数 名：CreateTreeFromFile(char fileName[], pTree &T)         *//
		//* 备注：本函数使用的数据文件格式以边（父子对）为基本数据          *//
		//*******************************************************************//
		int CreateTreeFromFile(char fileName[], pTree &T);
		//搜索双亲表示中，下标w的下一个兄弟结点，返回兄弟结点的下标
		int next(pTree T,int w);
		//递归创建一棵孩子兄弟链表表示的树
		void create(csNode *&T,pTree &T1,int v);
		//从双亲表示的树（森林）创建孩子兄弟链表表示的树（森林）
		void createCsTree(csNode *&T,pTree T1);
};

//孩子兄弟链表表示定义、创建算法结束---------------------------------------------------

#endif
```

**文件：`read.h`**

```cpp
#ifndef READ_H
#define READ_H

#include "createTree.h"
#include "CreateBiTree.h"

//读取类：专门负责从文件中读取普通树、森林或者二叉树
class read {
	public:
		//读取二叉树
		//fileName：二叉树数据文件名
		//bt：二叉树类对象，用来保存读取后得到的二叉链表二叉树
		void readbt(char fileName[], BiTreeClass &bt);

		//读取普通树或者森林
		//fileName：普通树或者森林数据文件名
		//t：树类对象，用来保存读取后得到的双亲表示和孩子兄弟链表
		void readt(char fileName[], TreeClass &t);
};

#endif
```

**文件：`CreateBiTree.cpp`**

```cpp
#include "CreateBiTree.h"

//层次遍历--因为结构定义及运算实现的次序关系，临时放在此处
void BiTreeClass::hieTraverse(btNode *T) {
	btNode *queue[NODENUM];
	btNode *p;
	int front;
	int rear;
	if(T==NULL)
		return;
	front=0;
	rear=0;
	queue[rear]=T;
	rear=(rear+1)%NODENUM;
	while(front!=rear) {
		p=queue[front];
		front=(front+1)%NODENUM;
		cout<<p->data<<" ";         //访问根结点。打印当前结点元素值，替代visit(T)函数
		if(p->lChild) {
			queue[rear]=p->lChild;
			rear=(rear+1)%NODENUM;
		}
		if(p->rChild) {
			queue[rear]=p->rChild;
			rear=(rear+1)%NODENUM;
		}
	}
	cout<<endl;
}

//键盘交互创建二叉树开始-------------------------------------------------------------------------
//键盘交互递归创建二叉树子树函数
void BiTreeClass::createSubTree(btNode *&p, int k) {
	//k=1--左子树；k=2--右子树
	btNode *s;
	elementType x;
	cout<<"请输入结点元素数值，'/'表示无子树，x=";
	cin>>x;
	if(x!='/') {
		s=new btNode;
		s->data=x;
		s->lChild=NULL;
		s->rChild=NULL;
		if(k==1)
			p->lChild=s;     //s接到p的左孩子
		if(k==2)
			p->rChild=s;     //s接为p的右孩子
		createSubTree(s,1);  //递归创建s的左子树
		createSubTree(s,2);  //递归创建s的右子树
	}
}

//键盘交互创建二叉树主控函数
void BiTreeClass::createBTConsole(btNode *&T) {
	btNode *p;
	elementType x;
	p=NULL;
	cout<<"请按先序序列输入二叉树结点，（‘/’表示无子树）:"<<endl;
	cout<<"请输入结点元素数值，'/'表示无子树，x=";
	cin>>x;
	if(x=='/') {
		T=NULL;
		return;    //空树，退出
	}
	T=new btNode;
	T->data=x;
	T->lChild=NULL;
	T->rChild=NULL;
	p=T;
	(void)p;

	createSubTree(T,1);    //创建根结点的左子树
	createSubTree(T,2);    //创建根结点的右子树
}
//键盘交互创建二叉树开始-------------------------------------------------------------------------

//键盘交互完全二叉树方式创建二叉树开始-------------------------------------------------------------------------
void BiTreeClass::getCompleteArr(elementType *arr, int &num) {
	//完全二叉树顺序存储方式创建二叉链表结构二叉树
	//缺少的结点数值用'/'代替
	//用'#'结束结点输入
	//arr为结点数组
	//num返回实际结点数
	elementType x;
	int i=1;   //arr[0]单元不用
	num=0;
	cout<<"请按完全二叉树方式输入二叉树结点，‘/’表示缺少结点，'#'结束输入。"<<endl;
	cout<<"请输入结点元素数值，'/'表示缺少结点，'#'结束输入，x=";
	cin>>x;
	while(x!='#' && i<NODENUM) {
		*(arr+i)=x;
		i++;
		num++;

		cin>>x;
	}
}

void BiTreeClass::createBtArr(btNode* &T, elementType* InArr, int i, int n) {
	//T--为根结点指针
	//InArr--为按完全二叉树存储的树的结点数组
	//i--当前结点序号
	//n--二叉树结点总数
	if(i>n) {
		T=NULL;
		return;
	}
	if(InArr[i]!='/') {     //有效数据创建结点
		T=new btNode;       //创建根结点
		T->data=InArr[i];   //结点赋值
		T->lChild=NULL;
		T->rChild=NULL;
	} else {
		T=NULL;
		return;
	}
	createBtArr(T->lChild, InArr, 2*i, n);    //递归创建T的左子树
	createBtArr(T->rChild, InArr, 2*i+1, n);  //递归创建T的右子树
}

//键盘交互完全二叉树方式创建二叉树结束-------------------------------------------------------------------------


//数据文件创建二叉树开始-------------------------------------------------------------------------
//********************** 从数据文件创建二叉树 ***********************//
//* 分两步完成：第一步将数据从文本文件读入数组                      *//
//* 第二步从数组递归创建二叉树                                      *//
//* 两步由2个函数完成                                               *//
//*******************************************************************//

//从文本文件数据读入到数组中，同时返回实际结点数量
bool BiTreeClass::ReadFileToArray(char fileName[], char strLine[NODENUM][3], int & nArrLen) {
	//读文本文件数据到数组，返回数组及其长度
	FILE* pFile;      //定义二叉树的文件指针
	char str[1000];   //存放读出一行文本的字符串
	char strTemp[10]; //判断是否注释行

	pFile=fopen(fileName,"r");
	if(!pFile) {
		cout<<"错误：文件"<<fileName<<"打开失败。"<<endl;
		return false;
	}

	while(fgets(str,1000,pFile)!=NULL) { //跳过空行和注释行
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')               //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		strTemp[2]='\0';
		if(strstr(strTemp,"//")!=NULL)  //跳过注释行
			continue;
		else                            //非注释行、非空行，跳出循环
			break;
	}
	//循环结束，str中应该已经是二叉树数据标识"BinaryTree"，判断文件格式
	if(strstr(str,"BinaryTree")==NULL) {
		printf("错误：打开的文件格式错误！\n");
		fclose(pFile);           //关闭文件
		return false;
	}



	//nArrLen=0;
	//while(fscanf(pFile,"%c  %c  %c\n",&strLine[nArrLen][0],&strLine[nArrLen][1],&strLine[nArrLen][2])!=EOF)
	//{
	//printf("%c\n",strLine[nArrLen][0]);
	//	nArrLen++;
	//}

	nArrLen=0;     //数组行号初始化为0
	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		strTemp[2]='\0';
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;

		char* token=strtok(str," \t\r\n");   //以空格为分隔符，分割一行数据
		if(token==NULL) { //分割为空串，失败退出
			printf("错误：读取二叉树结点数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}

		strLine[nArrLen][0]=*token;  //获取结点数据
		token = strtok( NULL, " \t\r\n");  //读取下一个子串，即此结点的左子树信息
		if(token==NULL) { //分割为空串，失败退出
			printf("错误：读取二叉树结点数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}
		strLine[nArrLen][1]=*token;  //获取此结点的左子树信息数据
		token = strtok( NULL, " \t\r\n");  //读取下一个子串，即此结点的右子树信息
		if(token==NULL) { //分割为空串，失败退出
			printf("错误：读取二叉树结点数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}
		strLine[nArrLen][2]=*token;  //获取此结点的右子树信息数据

		nArrLen++;  //数组行号加1
		if(nArrLen>=NODENUM)
			break;
	}

	fclose(pFile); //关闭文件
	return true;
}


//从数组创建二叉树--数组中保存的是二叉树的先序序列，及每个结点的子树信息
bool BiTreeClass::CreateBiTreeFromFile(btNode* & pBT, char strLine[NODENUM][3],int nLen, int & nRow) {
	//strLine[NODENUM][3]--保存节点数据的二维数组
	//nLen--数组长度，即：节点个数
	//nRow--数组当前行号

	if((nRow>=nLen) || (nLen==0))
		return false;  //数据已经处理完毕，或者没有数据，退出

	//根据数组数据递归创建子树
	pBT=new btNode;
	pBT->data=strLine[nRow][0];
	pBT->lChild=NULL;
	pBT->rChild=NULL;

	int nRowNext=nRow;  //保留本次递归的行号

	if(strLine[nRowNext][1]=='1') { //当前结点有左子树，递归创建左子树，读下一行数据
		nRow++;
		CreateBiTreeFromFile(pBT->lChild, strLine,nLen,nRow);
	}

	if(strLine[nRowNext][2]=='1') { //当前结点有右子树，递归创建右子树，读下一行数组
		nRow++;
		CreateBiTreeFromFile(pBT->rChild, strLine,nLen,nRow);
	}

	return true;
}


//数据文件创建二叉树结束------------------------------------------------------------------------



//删除字符串、字符数组左边空格
void BiTreeClass::strLTrim(char* str) {
	int i,j;
	int n=0;
	n=strlen(str)+1;
	for(i=0; i<n; i++) {
		if(str[i]!=' ')  //找到左起第一个非空格位置
			break;
	}
	//以第一个非空格字符为手字符移动字符串
	for(j=0; j<n; j++) {
		str[j]=str[i];
		i++;
	}
}

/*以上内容复制的是老师文件*/
/*以下内容为我自己实现*/
//变成顺序存储
void BiTreeClass::getshunxu(btNode *T, char seqTree[], int index, int &maxIndex) {
	if(T == NULL) {
		return;
	}

	//main函数中顺序存储数组长度为1000，这里防止下标越界
	if(index <= 0 || index >= 1000) {
		return;
	}

	//按照完全二叉树顺序存储规则保存当前结点
	seqTree[index] = T->data;

	//记录当前顺序存储数组中使用到的最大下标
	if(index > maxIndex) {
		maxIndex = index;
	}

	//完全二叉树顺序存储规则：左孩子为2*i，右孩子为2*i+1
	getshunxu(T->lChild, seqTree, 2 * index, maxIndex);
	getshunxu(T->rChild, seqTree, 2 * index + 1, maxIndex);
}
```

**文件：`createTree.cpp`**

```cpp
#include "createTree.h"

//初始化树
void TreeClass::initialTree(pTree &T)
{
	T.n=0;   //结点数初始化为0
	csRoot=NULL;
}

//求祖先结点
bool TreeClass::getAncestor(pTree &T, elementType x)
{
	int w=0;
	int p=-1;
	for(w=0;w<T.n;w++)
	{
		if(T.node[w].data==x)
			break;
	}
	if(w>=T.n)    //x不在树上，返回false
		return false;

	p=T.node[w].parent;     //取得x的父结点
	while(p!=-1)
	{
		cout<<T.node[p].data<<"\t";
		p=T.node[p].parent;     //取得w的双亲结点下标
	}
	return true;
}

//求孩子结点
void TreeClass::getChildren(pTree &T, elementType x)
{
	int i,w;
	for(w=0;w<T.n;w++)     //获取x在结点数组中的下标
	{
		if(T.node[w].data==x)
			break;
	}
	if(w>=T.n)  //x不在表中
		return;
	for(i=0;i<T.n;i++)
	{
		if(T.node[i].parent==w)   //找到子结点，打印
			cout<<T.node[i].data<<"\t";
	}
	cout<<endl;
}

//先序遍历
int TreeClass::firstChild(pTree &T,int v)    //搜索下标为v的结点的第一个孩子结点下标
{
	int w;
	if(v==-1)
		return -1;

	for(w=0;w<T.n;w++)
	{
		if(T.node[w].parent==v)
			return w;
	}
	return -1;
}

int TreeClass::nextSibling(pTree &T,int v,int w)  //搜索v的下标位于w之后的下一个孩子结点下标
{
	int i;
	for(i=w+1;i<T.n;i++)
		if(T.node[i].parent==v)
			return i;
	return -1;
}

void TreeClass::preOrder(pTree &T,int v)
{
	int w;
	if(v<0 || v>=T.n)
		return;
	cout<<T.node[v].data<<"\t";

	w=firstChild(T,v);
	while(w!=-1)
	{
		preOrder(T,w);
		w=nextSibling(T,v,w);
	}
}

void TreeClass::preTraverse(pTree &T)
{
	int i;
	int visited[MAXLEN];
	for(i=0;i<T.n;i++)
	{
		visited[i]=0;
	}
	    //搜索根结点，可能是森林，有多个根结点
	for(i=0;i<T.n;i++)
	{
		if(T.node[i].parent==-1)
			preOrder(T,i);
	}
}

void TreeClass::postOrder(pTree &T,int v)
{
	int w;
	if(v<0 || v>=T.n)
		return;
	w=firstChild(T,v);
	while(w!=-1)
	{
		postOrder(T,w);
		w=nextSibling(T,v,w);
	}
	cout<<T.node[v].data<<"\t";   //访问根结点
}

void TreeClass::postTraverse(pTree &T)
{
	int i;
	int visited[MAXLEN];
	for(i=0;i<T.n;i++)
	{
		visited[i]=0;
	}
	    //搜索根结点，可能是森林，有多个根结点
	for(i=0;i<T.n;i++)
	{
		if(T.node[i].parent==-1)
			postOrder(T,i);
	}
}

//打印树
void TreeClass::printTree(pTree &T)
{
	int i;
	cout<<"下标\t结点\t双亲"<<endl;
	for(i=0;i<T.n;i++)
		cout<<i<<"\t"<<T.node[i].data<<"\t"<<T.node[i].parent<<endl;
}

//双亲表示定义、算法结束---------------------------------------------------------------

//删除字符串、字符数组左边空格
void TreeClass::strLTrim(char* str)
{
	int i,j;
	int n=0;
	n=strlen(str)+1;
	for(i=0;i<n;i++)
	{
		if(str[i]!=' ')  //找到左起第一个非空格位置
			break;
	}
	    //以第一个非空格字符为手字符移动字符串
	for(j=0;j<n;j++)
	{
		str[j]=str[i];
		i++;
	}
}


//****************** 文件创建双亲表示的树（森林）********************//
//* 函数功能：从文本文件创建双亲表示的图                            *//
//* 入口参数  char fileName[]，数据文件名                           *//
//* 出口参数：pTree &T，即创建的树                                  *//
//* 返 回 值：bool，true创建成功；false创建失败                     *//
//* 函 数 名：CreateTreeFromFile(char fileName[], pTree &T)         *//
//* 备注：本函数使用的数据文件格式以边（父子对）为基本数据          *//
//*******************************************************************//
int TreeClass::CreateTreeFromFile(char fileName[], pTree &T)
{
	FILE* pFile;     //定义顺序表的文件指针
	char str[1000];  //存放读出一行文本的字符串
	char strTemp[10]; //判断是否注释行

    int i=0,j=0;
	(void)i;
	(void)j;

	pFile=fopen(fileName,"r");
	if(!pFile)
	{
		printf("错误：文件%s打开失败。\n",fileName);
		return false;
	}

	while(fgets(str,1000,pFile)!=NULL)  //跳过空行和注释行
	{
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		strTemp[2]='\0';
		if(strstr(strTemp,"//")!=NULL)  //跳过注释行
			continue;
		else  //非注释行、非空行，跳出循环
			break;
	}

    //循环结束，str中应该已经是文件标识，判断文件格式
	if(strstr(str,"Tree or Forest")==NULL)
	{
		printf("错误：打开的文件格式错误！\n");
		fclose(pFile); //关闭文件
		return false;
	}


	//读取结点数据，到str。跳过空行
	while(fgets(str,1000,pFile)!=NULL)
	{
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		strTemp[2]='\0';
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;
		else  //非空行，也非注释行，即图的顶点元素行
			break;
	}

	//结点数据存入树的结点数组
	char* token=strtok(str," \t\r\n");
	int nNum=0;
	while(token!=NULL && nNum<MAXLEN)
	{
		T.node[nNum].data=*token;
		T.node[nNum].parent=-1;       //父结点指针初始化为-1

		token = strtok( NULL, " \t\r\n");

		nNum++;
	}

    //循环读取边（父子队）数据
	int nP;  //父结点数组下标
	int nC;  //子结点数组下标

	elementType Nf,Ns; //父子结点对的两个结点
	while(fgets(str,1000,pFile)!=NULL)
	{
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		strTemp[2]='\0';
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;

		char* token=strtok(str," \t\r\n");  //以空格为分隔符，分割一行数据，写入邻接矩阵

		if(token==NULL)  //分割为空串，失败退出
		{
			printf("错误：读取树的边数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}
		Nf=*token;  //获取父结点

		token = strtok( NULL, " \t\r\n");  //读取下一个子串，即子结点
		if(token==NULL)  //分割为空串，失败退出
		{
			printf("错误：读取树的边数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}

		Ns=*token;  //获取边的第二个结点（子结点）
            //取得父结点下标
		for(nP=0;nP<nNum;nP++)
		{
			if(T.node[nP].data==Nf)  //从顶点列表找到第一个顶点的编号
				break;
		}
           //获取子结点的数组下标
		for(nC=0;nC<nNum;nC++)
		{
			if(T.node[nC].data==Ns)  //从顶点列表找到第二个顶点的编号
				break;
		}

		if(nP<nNum && nC<nNum)
			T.node[nC].parent=nP;        //nC的父结点的下标为nP
	}

    T.n=nNum;  //树的结点数，即顶点数组的实际大小

	fclose(pFile); //关闭文件
	return true;
}

//搜索双亲表示中，下标w的下一个兄弟结点，返回兄弟结点的下标
int TreeClass::next(pTree T,int w)
{
	int i;
	for(i=w+1;i<T.n;i++)
	{
		if(T.node[w].parent==T.node[i].parent)
			return i;
	}
	return -1;
}

//递归创建一棵孩子兄弟链表表示的树
void TreeClass::create(csNode *&T,pTree &T1,int v)
{
	int w;
	if(v<0 || v>=T1.n)
	{
		T=NULL;
		return;
	}
	T=new csNode;
	T->data=T1.node[v].data;
	T->firstChild=NULL;
	T->nextSibling=NULL;
	w=firstChild(T1,v);  //搜索v的第一个孩子结点
	if(w!=-1)
	{
		create(T->firstChild,T1,w);
	}

	w=next(T1,v);       //搜索v的下一个兄弟结点
	if(w!=-1)
	{
		create(T->nextSibling,T1,w);
	}
}

//从双亲表示的树（森林）创建孩子兄弟链表表示的树（森林）
void TreeClass::createCsTree(csNode *&T,pTree T1)
{
	int i;
	T=NULL;
	//搜索T1的第一个根结点
	for(i=0;i<T1.n;i++)
	{
		if(T1.node[i].parent==-1)   //找到第一个根结点
			break;
	}
	if(i<T1.n)
		create(T,T1,i);
}
```

**文件：`read.cpp`**

```cpp
#include "read.h"
#include <iostream>

using namespace std;

//读取二叉树
//fileName：二叉树数据文件名
//bt：二叉树类对象，用来保存读取后得到的二叉链表二叉树
void read::readbt(char fileName[], BiTreeClass &bt)
{
	char strLine[NODENUM][3];    //保存文件中读取出来的二叉树结点信息
	int nArrLen;                 //实际读取到的结点数量
	int nRow;                    //递归创建二叉树时当前处理到的行号

	nArrLen = 0;
	nRow = 0;
	bt.root = NULL;

	//第一步：从文件中读取二叉树数据到数组
	if(!bt.ReadFileToArray(fileName, strLine, nArrLen))
	{
		cout << "二叉树文件读取失败。" << endl;
		return;
	}

	//第二步：根据数组递归创建二叉链表二叉树
	if(!bt.CreateBiTreeFromFile(bt.root, strLine, nArrLen, nRow))
	{
		cout << "二叉树创建失败。" << endl;
		bt.root = NULL;
		return;
	}

	cout << "二叉树读取成功。" << endl;
}

//读取普通树或者森林
//fileName：普通树或者森林数据文件名
//t：树类对象，用来保存读取后得到的双亲表示和孩子兄弟链表
void read::readt(char fileName[], TreeClass &t)
{
	int ok;    //判断普通树或者森林文件是否读取成功

	//初始化树类对象中的双亲表示和孩子兄弟链表根指针
	t.initialTree(t.parentTree);
	t.csRoot = NULL;
	ok = 0;

	//第一步：从文件中读取普通树或者森林，得到双亲表示结构
	ok = t.CreateTreeFromFile(fileName, t.parentTree);
	if(!ok)
	{
		cout << "普通树或者森林文件读取失败。" << endl;
		t.parentTree.n = 0;
		t.csRoot = NULL;
		return;
	}

	//第二步：由双亲表示结构创建孩子兄弟链表指针存储结构
	//如果文件是普通树，csRoot就是普通树根结点
	//如果文件是森林，csRoot就是森林第一棵树的根结点，后续根结点通过nextSibling连接
	t.createCsTree(t.csRoot, t.parentTree);

	cout << "普通树或者森林读取成功。" << endl;
}
```

**文件：`main.cpp`**

```cpp
#include <iostream>
#include <cstdlib>
#include <iomanip>
#include "CreateBiTree.h"
#include "read.h"

using namespace std;

/*
1)将二叉链表存储的二叉树转换为顺序存储形式（提示：数组中要扩展为完全二叉树）。实验测试数据基本要求：
	第一组数据： bt8.btr
	第二组数据： bt14.btr
*/

int main() {
	read wenjian;
	char arr[1000];
	int maxIndex;
	int index;
	int i;
	BiTreeClass bt1, bt2;
	char fileName1[] = "bt8.btr";
	char fileName2[] = "bt14.btr";

	//第一组数据：bt8.btr
	for(i = 0; i < 1000; i++) {
		arr[i] = '\0';
	}
	index = 1;
	maxIndex = 0;

	cout << "第一组数据：bt8.btr" << endl;
	wenjian.readbt(fileName1, bt1);
	cout << "二叉链表层次遍历结果：" << endl;
	bt1.hieTraverse(bt1.root);
	bt1.getshunxu(bt1.root, arr, index, maxIndex);

	cout << "转换后的顺序存储下标：" << endl;
	for(i = 1; i <= maxIndex; i++) {
		cout << left << setw(4) << i ;
	}
	cout << endl;
	cout << "转换后的顺序存储内容：" << endl;
	for(i = 1; i <= maxIndex; i++) {
		if(arr[i] == '\0') {
			cout << left << setw(4) << "无";
		} else {
			cout << left << setw(4) << arr[i] ;
		}
	}
	cout << endl;

	//第二组数据：bt14.btr
	for(i = 0; i < 1000; i++) {
		arr[i] = '\0';
	}
	index = 1;
	maxIndex = 0;
	
	cout << "第二组数据：bt14.btr" << endl;
	wenjian.readbt(fileName2, bt2);
	cout << "二叉链表层次遍历结果：" << endl;
	bt2.hieTraverse(bt2.root);
	bt2.getshunxu(bt2.root, arr, index, maxIndex);

	cout << "转换后的顺序存储下标：" << endl;
	for(i = 1; i <= maxIndex; i++) {
		cout << left << setw(4) << i ;
	}
	cout << endl;

	cout << "转换后的顺序存储内容：" << endl;
	for(i = 1; i <= maxIndex; i++) {
		if(arr[i] == '\0') {
			cout << left << setw(4) << "无";
		} else {
			cout << left << setw(4) << arr[i] ;
		}
	}
	cout << endl;

	system("pause");
	return 0;
}
```

### 实验题目 2：查询二叉树结点的父结点、兄弟结点和子结点

**文件：`CreateBiTree.h`**

```cpp
#ifndef CREATE_BI_TREE_H
#define CREATE_BI_TREE_H

#include <iostream>
#include <cstdio>
#include <cstring>
using namespace std;

#define NODENUM  100       //定义最大结点数

typedef char elementType;

//二叉树的二叉链表结点结构，也就是二叉树的指针存储结构
typedef struct btNode {
	elementType data;            //结点数据域
	struct btNode *lChild;       //左孩子指针
	struct btNode *rChild;       //右孩子指针
} btNode,*biTree;

//二叉树类：包含二叉链表根指针和创建、遍历算法
class BiTreeClass {
	public:
		btNode *root;        //二叉树指针存储结构的根指针
		void strLTrim(char* str);  //申明删除字符串左边空格
		//层次遍历--因为结构定义及运算实现的次序关系，临时放在此处
		void hieTraverse(btNode *T);
		//键盘交互创建二叉树开始-------------------------------------------------------------------------
		//键盘交互递归创建二叉树子树函数
		void createSubTree(btNode *&p, int k);
		//键盘交互创建二叉树主控函数
		void createBTConsole(btNode *&T);
		//键盘交互创建二叉树开始-------------------------------------------------------------------------
		//键盘交互完全二叉树方式创建二叉树结束-------------------------------------------------------------------------
		void getCompleteArr(elementType *arr, int &num);
		void createBtArr(btNode* &T, elementType* InArr, int i, int n);
		//键盘交互完全二叉树方式创建二叉树结束-------------------------------------------------------------------------
		//数据文件创建二叉树开始-------------------------------------------------------------------------
		//********************** 从数据文件创建二叉树 ***********************//
		//* 分两步完成：第一步将数据从文本文件读入数组                      *//
		//* 第二步从数组递归创建二叉树                                      *//
		//* 两步由2个函数完成                                               *//
		//*******************************************************************//
		//从文本文件数据读入到数组中，同时返回实际结点数量
		bool ReadFileToArray(char fileName[], char strLine[NODENUM][3], int & nArrLen);
		//从数组创建二叉树--数组中保存的是二叉树的先序序列，及每个结点的子树信息
		bool CreateBiTreeFromFile(btNode* & pBT, char strLine[NODENUM][3],int nLen, int & nRow);
		//数据文件创建二叉树结束------------------------------------------------------------------------
				
		/*以上内容复制的是老师文件*/
		/*以下内容为我自己实现*/
		void getinformatin(btNode *T, char cinchar,btNode *TF);//找信息 	
};

#endif
```

**文件：`createTree.h`**

```cpp
#ifndef CREATE_TREE_H
#define CREATE_TREE_H

#include <iostream>
#include <cstdio>
#include <cstring>

using namespace std;

//树（森林）的双亲表示定义和算法--------------------------------------------
#define MAXLEN 100

typedef char elementType;
//树的结点结构
typedef struct pNode {
	elementType data;   //结点数据域
	int parent;         //父结点指针（下标）

} PTNode;

//双亲表示的树（森林）结构
typedef struct pTree {
	PTNode node[MAXLEN];   //结点数组
	int n;              //结点总数
} pTree;

//孩子兄弟链表表示定义、创建算法开始---------------------------------------------------
//树（森林）的孩子兄弟链表表示
typedef struct csNode {
	elementType data;
	struct csNode *firstChild, *nextSibling;
} csNode,*csTree;

//树（森林）类：同时包含双亲表示和孩子兄弟链表指针存储结构
class TreeClass {
	public:
		pTree parentTree;      //双亲表示存储结构
		csTree csRoot;         //孩子兄弟链表指针存储结构，即树（森林）的根指针
		//初始化树
		void initialTree(pTree &T);
		//求祖先结点
		bool getAncestor(pTree &T, elementType x);
		//求孩子结点
		void getChildren(pTree &T, elementType x);
		//先序遍历
		int firstChild(pTree &T,int v);    //搜索下标为v的结点的第一个孩子结点下标
		int nextSibling(pTree &T,int v,int w);  //搜索v的下标位于w之后的下一个孩子结点下标
		void preOrder(pTree &T,int v);
		void preTraverse(pTree &T);
		void postOrder(pTree &T,int v);
		void postTraverse(pTree &T);
		//打印树
		void printTree(pTree &T);
		//删除字符串、字符数组左边空格
		void strLTrim(char* str);
		//****************** 文件创建双亲表示的树（森林）********************//
		//* 函数功能：从文本文件创建双亲表示的图                            *//
		//* 入口参数  char fileName[]，数据文件名                           *//
		//* 出口参数：pTree &T，即创建的树                                  *//
		//* 返 回 值：bool，true创建成功；false创建失败                     *//
		//* 函 数 名：CreateTreeFromFile(char fileName[], pTree &T)         *//
		//* 备注：本函数使用的数据文件格式以边（父子对）为基本数据          *//
		//*******************************************************************//
		int CreateTreeFromFile(char fileName[], pTree &T);
		//搜索双亲表示中，下标w的下一个兄弟结点，返回兄弟结点的下标
		int next(pTree T,int w);
		//递归创建一棵孩子兄弟链表表示的树
		void create(csNode *&T,pTree &T1,int v);
		//从双亲表示的树（森林）创建孩子兄弟链表表示的树（森林）
		void createCsTree(csNode *&T,pTree T1);
};

//孩子兄弟链表表示定义、创建算法结束---------------------------------------------------

#endif
```

**文件：`read.h`**

```cpp
#ifndef READ_H
#define READ_H

#include "createTree.h"
#include "CreateBiTree.h"

//读取类：专门负责从文件中读取普通树、森林或者二叉树
class read {
	public:
		//读取二叉树
		//fileName：二叉树数据文件名
		//bt：二叉树类对象，用来保存读取后得到的二叉链表二叉树
		void readbt(char fileName[], BiTreeClass &bt);

		//读取普通树或者森林
		//fileName：普通树或者森林数据文件名
		//t：树类对象，用来保存读取后得到的双亲表示和孩子兄弟链表
		void readt(char fileName[], TreeClass &t);
};

#endif
```

**文件：`CreateBiTree.cpp`**

```cpp
#include "CreateBiTree.h"

//层次遍历--因为结构定义及运算实现的次序关系，临时放在此处
void BiTreeClass::hieTraverse(btNode *T) {
	btNode *queue[NODENUM];
	btNode *p;
	int front;
	int rear;
	if(T==NULL)
		return;
	front=0;
	rear=0;
	queue[rear]=T;
	rear=(rear+1)%NODENUM;
	while(front!=rear) {
		p=queue[front];
		front=(front+1)%NODENUM;
		cout<<p->data<<" ";         //访问根结点。打印当前结点元素值，替代visit(T)函数
		if(p->lChild) {
			queue[rear]=p->lChild;
			rear=(rear+1)%NODENUM;
		}
		if(p->rChild) {
			queue[rear]=p->rChild;
			rear=(rear+1)%NODENUM;
		}
	}
	cout<<endl;
}

//键盘交互创建二叉树开始-------------------------------------------------------------------------
//键盘交互递归创建二叉树子树函数
void BiTreeClass::createSubTree(btNode *&p, int k) {
	//k=1--左子树；k=2--右子树
	btNode *s;
	elementType x;
	cout<<"请输入结点元素数值，'/'表示无子树，x=";
	cin>>x;
	if(x!='/') {
		s=new btNode;
		s->data=x;
		s->lChild=NULL;
		s->rChild=NULL;
		if(k==1)
			p->lChild=s;     //s接到p的左孩子
		if(k==2)
			p->rChild=s;     //s接为p的右孩子
		createSubTree(s,1);  //递归创建s的左子树
		createSubTree(s,2);  //递归创建s的右子树
	}
}

//键盘交互创建二叉树主控函数
void BiTreeClass::createBTConsole(btNode *&T) {
	btNode *p;
	elementType x;
	p=NULL;
	cout<<"请按先序序列输入二叉树结点，（‘/’表示无子树）:"<<endl;
	cout<<"请输入结点元素数值，'/'表示无子树，x=";
	cin>>x;
	if(x=='/') {
		T=NULL;
		return;    //空树，退出
	}
	T=new btNode;
	T->data=x;
	T->lChild=NULL;
	T->rChild=NULL;
	p=T;
	(void)p;

	createSubTree(T,1);    //创建根结点的左子树
	createSubTree(T,2);    //创建根结点的右子树
}
//键盘交互创建二叉树开始-------------------------------------------------------------------------

//键盘交互完全二叉树方式创建二叉树开始-------------------------------------------------------------------------
void BiTreeClass::getCompleteArr(elementType *arr, int &num) {
	//完全二叉树顺序存储方式创建二叉链表结构二叉树
	//缺少的结点数值用'/'代替
	//用'#'结束结点输入
	//arr为结点数组
	//num返回实际结点数
	elementType x;
	int i=1;   //arr[0]单元不用
	num=0;
	cout<<"请按完全二叉树方式输入二叉树结点，‘/’表示缺少结点，'#'结束输入。"<<endl;
	cout<<"请输入结点元素数值，'/'表示缺少结点，'#'结束输入，x=";
	cin>>x;
	while(x!='#' && i<NODENUM) {
		*(arr+i)=x;
		i++;
		num++;

		cin>>x;
	}
}

void BiTreeClass::createBtArr(btNode* &T, elementType* InArr, int i, int n) {
	//T--为根结点指针
	//InArr--为按完全二叉树存储的树的结点数组
	//i--当前结点序号
	//n--二叉树结点总数
	if(i>n) {
		T=NULL;
		return;
	}
	if(InArr[i]!='/') {     //有效数据创建结点
		T=new btNode;       //创建根结点
		T->data=InArr[i];   //结点赋值
		T->lChild=NULL;
		T->rChild=NULL;
	} else {
		T=NULL;
		return;
	}
	createBtArr(T->lChild, InArr, 2*i, n);    //递归创建T的左子树
	createBtArr(T->rChild, InArr, 2*i+1, n);  //递归创建T的右子树
}

//键盘交互完全二叉树方式创建二叉树结束-------------------------------------------------------------------------


//数据文件创建二叉树开始-------------------------------------------------------------------------
//********************** 从数据文件创建二叉树 ***********************//
//* 分两步完成：第一步将数据从文本文件读入数组                      *//
//* 第二步从数组递归创建二叉树                                      *//
//* 两步由2个函数完成                                               *//
//*******************************************************************//

//从文本文件数据读入到数组中，同时返回实际结点数量
bool BiTreeClass::ReadFileToArray(char fileName[], char strLine[NODENUM][3], int & nArrLen) {
	//读文本文件数据到数组，返回数组及其长度
	FILE* pFile;      //定义二叉树的文件指针
	char str[1000];   //存放读出一行文本的字符串
	char strTemp[10]; //判断是否注释行

	pFile=fopen(fileName,"r");
	if(!pFile) {
		cout<<"错误：文件"<<fileName<<"打开失败。"<<endl;
		return false;
	}

	while(fgets(str,1000,pFile)!=NULL) { //跳过空行和注释行
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')               //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		strTemp[2]='\0';
		if(strstr(strTemp,"//")!=NULL)  //跳过注释行
			continue;
		else                            //非注释行、非空行，跳出循环
			break;
	}
	//循环结束，str中应该已经是二叉树数据标识"BinaryTree"，判断文件格式
	if(strstr(str,"BinaryTree")==NULL) {
		printf("错误：打开的文件格式错误！\n");
		fclose(pFile);           //关闭文件
		return false;
	}



	//nArrLen=0;
	//while(fscanf(pFile,"%c  %c  %c\n",&strLine[nArrLen][0],&strLine[nArrLen][1],&strLine[nArrLen][2])!=EOF)
	//{
	//printf("%c\n",strLine[nArrLen][0]);
	//	nArrLen++;
	//}

	nArrLen=0;     //数组行号初始化为0
	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		strTemp[2]='\0';
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;

		char* token=strtok(str," \t\r\n");   //以空格为分隔符，分割一行数据
		if(token==NULL) { //分割为空串，失败退出
			printf("错误：读取二叉树结点数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}

		strLine[nArrLen][0]=*token;  //获取结点数据
		token = strtok( NULL, " \t\r\n");  //读取下一个子串，即此结点的左子树信息
		if(token==NULL) { //分割为空串，失败退出
			printf("错误：读取二叉树结点数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}
		strLine[nArrLen][1]=*token;  //获取此结点的左子树信息数据
		token = strtok( NULL, " \t\r\n");  //读取下一个子串，即此结点的右子树信息
		if(token==NULL) { //分割为空串，失败退出
			printf("错误：读取二叉树结点数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}
		strLine[nArrLen][2]=*token;  //获取此结点的右子树信息数据

		nArrLen++;  //数组行号加1
		if(nArrLen>=NODENUM)
			break;
	}

	fclose(pFile); //关闭文件
	return true;
}


//从数组创建二叉树--数组中保存的是二叉树的先序序列，及每个结点的子树信息
bool BiTreeClass::CreateBiTreeFromFile(btNode* & pBT, char strLine[NODENUM][3],int nLen, int & nRow) {
	//strLine[NODENUM][3]--保存节点数据的二维数组
	//nLen--数组长度，即：节点个数
	//nRow--数组当前行号

	if((nRow>=nLen) || (nLen==0))
		return false;  //数据已经处理完毕，或者没有数据，退出

	//根据数组数据递归创建子树
	pBT=new btNode;
	pBT->data=strLine[nRow][0];
	pBT->lChild=NULL;
	pBT->rChild=NULL;

	int nRowNext=nRow;  //保留本次递归的行号

	if(strLine[nRowNext][1]=='1') { //当前结点有左子树，递归创建左子树，读下一行数据
		nRow++;
		CreateBiTreeFromFile(pBT->lChild, strLine,nLen,nRow);
	}

	if(strLine[nRowNext][2]=='1') { //当前结点有右子树，递归创建右子树，读下一行数组
		nRow++;
		CreateBiTreeFromFile(pBT->rChild, strLine,nLen,nRow);
	}

	return true;
}


//数据文件创建二叉树结束------------------------------------------------------------------------



//删除字符串、字符数组左边空格
void BiTreeClass::strLTrim(char* str) {
	int i,j;
	int n=0;
	n=strlen(str)+1;
	for(i=0; i<n; i++) {
		if(str[i]!=' ')  //找到左起第一个非空格位置
			break;
	}
	//以第一个非空格字符为手字符移动字符串
	for(j=0; j<n; j++) {
		str[j]=str[i];
		i++;
	}
}

/*以上内容复制的是老师文件*/
/*以下内容为我自己实现*/
//找信息
void BiTreeClass::getinformatin(btNode *T, char cinchar, btNode *TF) {
	static bool found = false;   //所有递归层共用一个found,记录本次查找是否已经找到
	bool first = false;	 //判断是不是根节点 
	
	if(TF == NULL) {
		found = false;
		first = true;
	}
	if(found||T==NULL) {
		return;
	}

	//找到目标结点，开始输出相关信息
	if(T->data == cinchar) {
		found = true;
		cout << "查找结点：" << cinchar << endl;
		//输出父结点
		if(TF == NULL) {
			cout << "父结点不存在，该结点为根结点。" << endl;
		} else {
			cout << "父结点是：" << TF->data << endl;
		}
		//输出兄弟结点
		if(TF == NULL) {
			cout << "兄弟结点不存在，该结点为根结点。" << endl;
		} else if(TF->lChild == T) {
			if(TF->rChild != NULL) {
				cout << "右兄弟是：" << TF->rChild->data << endl;
			} else {
				cout << "右兄弟不存在。" << endl;
			}
		} else if(TF->rChild == T) {
			if(TF->lChild != NULL) {
				cout << "左兄弟是：" << TF->lChild->data << endl;
			} else {
				cout << "左兄弟不存在。" << endl;
			}
		}
		//输出孩子结点
		if(T->lChild != NULL) {
			cout << "左孩子是：" << T->lChild->data << endl;
		} else {
			cout << "左孩子不存在。" << endl;
		}
		if(T->rChild != NULL) {
			cout << "右孩子是：" << T->rChild->data << endl;
		} else {
			cout << "右孩子不存在。" << endl;
		}
		return;
	}

	//递归查找左子树和右子树
	getinformatin(T->lChild, cinchar, T);
	getinformatin(T->rChild, cinchar, T);
	
	//只有整棵树查完以后，才输出一次没有找到
	if(first && !found) {
		cout << "没有找到结点" << cinchar << endl;
	}
}
```

**文件：`createTree.cpp`**

```cpp
#include "createTree.h"

//初始化树
void TreeClass::initialTree(pTree &T)
{
	T.n=0;   //结点数初始化为0
	csRoot=NULL;
}

//求祖先结点
bool TreeClass::getAncestor(pTree &T, elementType x)
{
	int w=0;
	int p=-1;
	for(w=0;w<T.n;w++)
	{
		if(T.node[w].data==x)
			break;
	}
	if(w>=T.n)    //x不在树上，返回false
		return false;

	p=T.node[w].parent;     //取得x的父结点
	while(p!=-1)
	{
		cout<<T.node[p].data<<"\t";
		p=T.node[p].parent;     //取得w的双亲结点下标
	}
	return true;
}

//求孩子结点
void TreeClass::getChildren(pTree &T, elementType x)
{
	int i,w;
	for(w=0;w<T.n;w++)     //获取x在结点数组中的下标
	{
		if(T.node[w].data==x)
			break;
	}
	if(w>=T.n)  //x不在表中
		return;
	for(i=0;i<T.n;i++)
	{
		if(T.node[i].parent==w)   //找到子结点，打印
			cout<<T.node[i].data<<"\t";
	}
	cout<<endl;
}

//先序遍历
int TreeClass::firstChild(pTree &T,int v)    //搜索下标为v的结点的第一个孩子结点下标
{
	int w;
	if(v==-1)
		return -1;

	for(w=0;w<T.n;w++)
	{
		if(T.node[w].parent==v)
			return w;
	}
	return -1;
}

int TreeClass::nextSibling(pTree &T,int v,int w)  //搜索v的下标位于w之后的下一个孩子结点下标
{
	int i;
	for(i=w+1;i<T.n;i++)
		if(T.node[i].parent==v)
			return i;
	return -1;
}

void TreeClass::preOrder(pTree &T,int v)
{
	int w;
	if(v<0 || v>=T.n)
		return;
	cout<<T.node[v].data<<"\t";

	w=firstChild(T,v);
	while(w!=-1)
	{
		preOrder(T,w);
		w=nextSibling(T,v,w);
	}
}

void TreeClass::preTraverse(pTree &T)
{
	int i;
	int visited[MAXLEN];
	for(i=0;i<T.n;i++)
	{
		visited[i]=0;
	}
	    //搜索根结点，可能是森林，有多个根结点
	for(i=0;i<T.n;i++)
	{
		if(T.node[i].parent==-1)
			preOrder(T,i);
	}
}

void TreeClass::postOrder(pTree &T,int v)
{
	int w;
	if(v<0 || v>=T.n)
		return;
	w=firstChild(T,v);
	while(w!=-1)
	{
		postOrder(T,w);
		w=nextSibling(T,v,w);
	}
	cout<<T.node[v].data<<"\t";   //访问根结点
}

void TreeClass::postTraverse(pTree &T)
{
	int i;
	int visited[MAXLEN];
	for(i=0;i<T.n;i++)
	{
		visited[i]=0;
	}
	    //搜索根结点，可能是森林，有多个根结点
	for(i=0;i<T.n;i++)
	{
		if(T.node[i].parent==-1)
			postOrder(T,i);
	}
}

//打印树
void TreeClass::printTree(pTree &T)
{
	int i;
	cout<<"下标\t结点\t双亲"<<endl;
	for(i=0;i<T.n;i++)
		cout<<i<<"\t"<<T.node[i].data<<"\t"<<T.node[i].parent<<endl;
}

//双亲表示定义、算法结束---------------------------------------------------------------

//删除字符串、字符数组左边空格
void TreeClass::strLTrim(char* str)
{
	int i,j;
	int n=0;
	n=strlen(str)+1;
	for(i=0;i<n;i++)
	{
		if(str[i]!=' ')  //找到左起第一个非空格位置
			break;
	}
	    //以第一个非空格字符为手字符移动字符串
	for(j=0;j<n;j++)
	{
		str[j]=str[i];
		i++;
	}
}


//****************** 文件创建双亲表示的树（森林）********************//
//* 函数功能：从文本文件创建双亲表示的图                            *//
//* 入口参数  char fileName[]，数据文件名                           *//
//* 出口参数：pTree &T，即创建的树                                  *//
//* 返 回 值：bool，true创建成功；false创建失败                     *//
//* 函 数 名：CreateTreeFromFile(char fileName[], pTree &T)         *//
//* 备注：本函数使用的数据文件格式以边（父子对）为基本数据          *//
//*******************************************************************//
int TreeClass::CreateTreeFromFile(char fileName[], pTree &T)
{
	FILE* pFile;     //定义顺序表的文件指针
	char str[1000];  //存放读出一行文本的字符串
	char strTemp[10]; //判断是否注释行

    int i=0,j=0;
	(void)i;
	(void)j;

	pFile=fopen(fileName,"r");
	if(!pFile)
	{
		printf("错误：文件%s打开失败。\n",fileName);
		return false;
	}

	while(fgets(str,1000,pFile)!=NULL)  //跳过空行和注释行
	{
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		strTemp[2]='\0';
		if(strstr(strTemp,"//")!=NULL)  //跳过注释行
			continue;
		else  //非注释行、非空行，跳出循环
			break;
	}

    //循环结束，str中应该已经是文件标识，判断文件格式
	if(strstr(str,"Tree or Forest")==NULL)
	{
		printf("错误：打开的文件格式错误！\n");
		fclose(pFile); //关闭文件
		return false;
	}


	//读取结点数据，到str。跳过空行
	while(fgets(str,1000,pFile)!=NULL)
	{
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		strTemp[2]='\0';
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;
		else  //非空行，也非注释行，即图的顶点元素行
			break;
	}

	//结点数据存入树的结点数组
	char* token=strtok(str," \t\r\n");
	int nNum=0;
	while(token!=NULL && nNum<MAXLEN)
	{
		T.node[nNum].data=*token;
		T.node[nNum].parent=-1;       //父结点指针初始化为-1

		token = strtok( NULL, " \t\r\n");

		nNum++;
	}

    //循环读取边（父子队）数据
	int nP;  //父结点数组下标
	int nC;  //子结点数组下标

	elementType Nf,Ns; //父子结点对的两个结点
	while(fgets(str,1000,pFile)!=NULL)
	{
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		strTemp[2]='\0';
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;

		char* token=strtok(str," \t\r\n");  //以空格为分隔符，分割一行数据，写入邻接矩阵

		if(token==NULL)  //分割为空串，失败退出
		{
			printf("错误：读取树的边数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}
		Nf=*token;  //获取父结点

		token = strtok( NULL, " \t\r\n");  //读取下一个子串，即子结点
		if(token==NULL)  //分割为空串，失败退出
		{
			printf("错误：读取树的边数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}

		Ns=*token;  //获取边的第二个结点（子结点）
            //取得父结点下标
		for(nP=0;nP<nNum;nP++)
		{
			if(T.node[nP].data==Nf)  //从顶点列表找到第一个顶点的编号
				break;
		}
           //获取子结点的数组下标
		for(nC=0;nC<nNum;nC++)
		{
			if(T.node[nC].data==Ns)  //从顶点列表找到第二个顶点的编号
				break;
		}

		if(nP<nNum && nC<nNum)
			T.node[nC].parent=nP;        //nC的父结点的下标为nP
	}

    T.n=nNum;  //树的结点数，即顶点数组的实际大小

	fclose(pFile); //关闭文件
	return true;
}

//搜索双亲表示中，下标w的下一个兄弟结点，返回兄弟结点的下标
int TreeClass::next(pTree T,int w)
{
	int i;
	for(i=w+1;i<T.n;i++)
	{
		if(T.node[w].parent==T.node[i].parent)
			return i;
	}
	return -1;
}

//递归创建一棵孩子兄弟链表表示的树
void TreeClass::create(csNode *&T,pTree &T1,int v)
{
	int w;
	if(v<0 || v>=T1.n)
	{
		T=NULL;
		return;
	}
	T=new csNode;
	T->data=T1.node[v].data;
	T->firstChild=NULL;
	T->nextSibling=NULL;
	w=firstChild(T1,v);  //搜索v的第一个孩子结点
	if(w!=-1)
	{
		create(T->firstChild,T1,w);
	}

	w=next(T1,v);       //搜索v的下一个兄弟结点
	if(w!=-1)
	{
		create(T->nextSibling,T1,w);
	}
}

//从双亲表示的树（森林）创建孩子兄弟链表表示的树（森林）
void TreeClass::createCsTree(csNode *&T,pTree T1)
{
	int i;
	T=NULL;
	//搜索T1的第一个根结点
	for(i=0;i<T1.n;i++)
	{
		if(T1.node[i].parent==-1)   //找到第一个根结点
			break;
	}
	if(i<T1.n)
		create(T,T1,i);
}
```

**文件：`read.cpp`**

```cpp
#include "read.h"
#include <iostream>

using namespace std;

//读取二叉树
//fileName：二叉树数据文件名
//bt：二叉树类对象，用来保存读取后得到的二叉链表二叉树
void read::readbt(char fileName[], BiTreeClass &bt)
{
	char strLine[NODENUM][3];    //保存文件中读取出来的二叉树结点信息
	int nArrLen;                 //实际读取到的结点数量
	int nRow;                    //递归创建二叉树时当前处理到的行号

	nArrLen = 0;
	nRow = 0;
	bt.root = NULL;

	//第一步：从文件中读取二叉树数据到数组
	if(!bt.ReadFileToArray(fileName, strLine, nArrLen))
	{
		cout << "二叉树文件读取失败。" << endl;
		return;
	}

	//第二步：根据数组递归创建二叉链表二叉树
	if(!bt.CreateBiTreeFromFile(bt.root, strLine, nArrLen, nRow))
	{
		cout << "二叉树创建失败。" << endl;
		bt.root = NULL;
		return;
	}

	cout << "二叉树读取成功。" << endl;
}

//读取普通树或者森林
//fileName：普通树或者森林数据文件名
//t：树类对象，用来保存读取后得到的双亲表示和孩子兄弟链表
void read::readt(char fileName[], TreeClass &t)
{
	int ok;    //判断普通树或者森林文件是否读取成功

	//初始化树类对象中的双亲表示和孩子兄弟链表根指针
	t.initialTree(t.parentTree);
	t.csRoot = NULL;
	ok = 0;

	//第一步：从文件中读取普通树或者森林，得到双亲表示结构
	ok = t.CreateTreeFromFile(fileName, t.parentTree);
	if(!ok)
	{
		cout << "普通树或者森林文件读取失败。" << endl;
		t.parentTree.n = 0;
		t.csRoot = NULL;
		return;
	}

	//第二步：由双亲表示结构创建孩子兄弟链表指针存储结构
	//如果文件是普通树，csRoot就是普通树根结点
	//如果文件是森林，csRoot就是森林第一棵树的根结点，后续根结点通过nextSibling连接
	t.createCsTree(t.csRoot, t.parentTree);

	cout << "普通树或者森林读取成功。" << endl;
}
```

**文件：`main.cpp`**

```cpp
#include <iostream>
#include <cstdlib>
#include "CreateBiTree.h"
#include "read.h"

using namespace std;

/*
2) 键盘输入一个元素x，求其父结点、兄弟结点、子结点的值，不存在时给出相应提示信息。
对兄弟结点和孩子结点，存在时要明确指出是左兄弟、左孩子、右兄弟或右孩子。
实验测试数据基本要求：
	第一组数据：bt8.btr
	第二组数据：bt21.btr
*/

int main() {
	read wenjian;
	BiTreeClass bt1, bt2;
	char fileName1[] = "bt8.btr";
	char fileName2[] = "bt21.btr";
	char x;

	//第一组数据：bt8.btr
	wenjian.readbt(fileName1, bt1);
	cout << "二叉树层次遍历结果：";
	bt1.hieTraverse(bt1.root);
	cout << "请输入要查询的结点值：";
	cin >> x;
	bt1.getinformatin(bt1.root, x, NULL);
	cout << endl;

	//第二组数据：bt21.btr
	wenjian.readbt(fileName2, bt2);
	cout << "二叉树层次遍历结果：";
	bt2.hieTraverse(bt2.root);
	cout << "请输入要查询的结点值：";
	cin >> x;
	bt2.getinformatin(bt2.root, x, NULL);

	system("pause");
	return 0;
}
```

### 实验题目 3：求二叉树中两个结点的最近共同祖先

**文件：`CreateBiTree.h`**

```cpp
#ifndef CREATE_BI_TREE_H
#define CREATE_BI_TREE_H

#include <iostream>
#include <cstdio>
#include <cstring>
using namespace std;

#define NODENUM  100       //定义最大结点数

typedef char elementType;

//二叉树的二叉链表结点结构，也就是二叉树的指针存储结构
typedef struct btNode {
	elementType data;            //结点数据域
	struct btNode *lChild;       //左孩子指针
	struct btNode *rChild;       //右孩子指针
} btNode,*biTree;

//二叉树类：包含二叉链表根指针和创建、遍历算法
class BiTreeClass {
	public:
		btNode *root;        //二叉树指针存储结构的根指针
		void strLTrim(char* str);  //申明删除字符串左边空格
		//层次遍历--因为结构定义及运算实现的次序关系，临时放在此处
		void hieTraverse(btNode *T);
		//键盘交互创建二叉树开始-------------------------------------------------------------------------
		//键盘交互递归创建二叉树子树函数
		void createSubTree(btNode *&p, int k);
		//键盘交互创建二叉树主控函数
		void createBTConsole(btNode *&T);
		//键盘交互创建二叉树开始-------------------------------------------------------------------------
		//键盘交互完全二叉树方式创建二叉树结束-------------------------------------------------------------------------
		void getCompleteArr(elementType *arr, int &num);
		void createBtArr(btNode* &T, elementType* InArr, int i, int n);
		//键盘交互完全二叉树方式创建二叉树结束-------------------------------------------------------------------------
		//数据文件创建二叉树开始-------------------------------------------------------------------------
		//********************** 从数据文件创建二叉树 ***********************//
		//* 分两步完成：第一步将数据从文本文件读入数组                      *//
		//* 第二步从数组递归创建二叉树                                      *//
		//* 两步由2个函数完成                                               *//
		//*******************************************************************//
		//从文本文件数据读入到数组中，同时返回实际结点数量
		bool ReadFileToArray(char fileName[], char strLine[NODENUM][3], int & nArrLen);
		//从数组创建二叉树--数组中保存的是二叉树的先序序列，及每个结点的子树信息
		bool CreateBiTreeFromFile(btNode* & pBT, char strLine[NODENUM][3],int nLen, int & nRow);
		//数据文件创建二叉树结束------------------------------------------------------------------------
				
		/*以上内容复制的是老师文件*/
		/*以下内容为我自己实现*/
		btNode* getzuxian(btNode *T, char a, char b, bool &findA, bool &findB);//变为祖先 	
};

#endif
```

**文件：`createTree.h`**

```cpp
#ifndef CREATE_TREE_H
#define CREATE_TREE_H

#include <iostream>
#include <cstdio>
#include <cstring>

using namespace std;

//树（森林）的双亲表示定义和算法--------------------------------------------
#define MAXLEN 100

typedef char elementType;
//树的结点结构
typedef struct pNode {
	elementType data;   //结点数据域
	int parent;         //父结点指针（下标）

} PTNode;

//双亲表示的树（森林）结构
typedef struct pTree {
	PTNode node[MAXLEN];   //结点数组
	int n;              //结点总数
} pTree;

//孩子兄弟链表表示定义、创建算法开始---------------------------------------------------
//树（森林）的孩子兄弟链表表示
typedef struct csNode {
	elementType data;
	struct csNode *firstChild, *nextSibling;
} csNode,*csTree;

//树（森林）类：同时包含双亲表示和孩子兄弟链表指针存储结构
class TreeClass {
	public:
		pTree parentTree;      //双亲表示存储结构
		csTree csRoot;         //孩子兄弟链表指针存储结构，即树（森林）的根指针
		//初始化树
		void initialTree(pTree &T);
		//求祖先结点
		bool getAncestor(pTree &T, elementType x);
		//求孩子结点
		void getChildren(pTree &T, elementType x);
		//先序遍历
		int firstChild(pTree &T,int v);    //搜索下标为v的结点的第一个孩子结点下标
		int nextSibling(pTree &T,int v,int w);  //搜索v的下标位于w之后的下一个孩子结点下标
		void preOrder(pTree &T,int v);
		void preTraverse(pTree &T);
		void postOrder(pTree &T,int v);
		void postTraverse(pTree &T);
		//打印树
		void printTree(pTree &T);
		//删除字符串、字符数组左边空格
		void strLTrim(char* str);
		//****************** 文件创建双亲表示的树（森林）********************//
		//* 函数功能：从文本文件创建双亲表示的图                            *//
		//* 入口参数  char fileName[]，数据文件名                           *//
		//* 出口参数：pTree &T，即创建的树                                  *//
		//* 返 回 值：bool，true创建成功；false创建失败                     *//
		//* 函 数 名：CreateTreeFromFile(char fileName[], pTree &T)         *//
		//* 备注：本函数使用的数据文件格式以边（父子对）为基本数据          *//
		//*******************************************************************//
		int CreateTreeFromFile(char fileName[], pTree &T);
		//搜索双亲表示中，下标w的下一个兄弟结点，返回兄弟结点的下标
		int next(pTree T,int w);
		//递归创建一棵孩子兄弟链表表示的树
		void create(csNode *&T,pTree &T1,int v);
		//从双亲表示的树（森林）创建孩子兄弟链表表示的树（森林）
		void createCsTree(csNode *&T,pTree T1);
};

//孩子兄弟链表表示定义、创建算法结束---------------------------------------------------

#endif
```

**文件：`read.h`**

```cpp
#ifndef READ_H
#define READ_H

#include "createTree.h"
#include "CreateBiTree.h"

//读取类：专门负责从文件中读取普通树、森林或者二叉树
class read {
	public:
		//读取二叉树
		//fileName：二叉树数据文件名
		//bt：二叉树类对象，用来保存读取后得到的二叉链表二叉树
		void readbt(char fileName[], BiTreeClass &bt);

		//读取普通树或者森林
		//fileName：普通树或者森林数据文件名
		//t：树类对象，用来保存读取后得到的双亲表示和孩子兄弟链表
		void readt(char fileName[], TreeClass &t);
};

#endif
```

**文件：`CreateBiTree.cpp`**

```cpp
#include "CreateBiTree.h"

//层次遍历--因为结构定义及运算实现的次序关系，临时放在此处
void BiTreeClass::hieTraverse(btNode *T) {
	btNode *queue[NODENUM];
	btNode *p;
	int front;
	int rear;
	if(T==NULL)
		return;
	front=0;
	rear=0;
	queue[rear]=T;
	rear=(rear+1)%NODENUM;
	while(front!=rear) {
		p=queue[front];
		front=(front+1)%NODENUM;
		cout<<p->data<<" ";         //访问根结点。打印当前结点元素值，替代visit(T)函数
		if(p->lChild) {
			queue[rear]=p->lChild;
			rear=(rear+1)%NODENUM;
		}
		if(p->rChild) {
			queue[rear]=p->rChild;
			rear=(rear+1)%NODENUM;
		}
	}
	cout<<endl;
}

//键盘交互创建二叉树开始-------------------------------------------------------------------------
//键盘交互递归创建二叉树子树函数
void BiTreeClass::createSubTree(btNode *&p, int k) {
	//k=1--左子树；k=2--右子树
	btNode *s;
	elementType x;
	cout<<"请输入结点元素数值，'/'表示无子树，x=";
	cin>>x;
	if(x!='/') {
		s=new btNode;
		s->data=x;
		s->lChild=NULL;
		s->rChild=NULL;
		if(k==1)
			p->lChild=s;     //s接到p的左孩子
		if(k==2)
			p->rChild=s;     //s接为p的右孩子
		createSubTree(s,1);  //递归创建s的左子树
		createSubTree(s,2);  //递归创建s的右子树
	}
}

//键盘交互创建二叉树主控函数
void BiTreeClass::createBTConsole(btNode *&T) {
	btNode *p;
	elementType x;
	p=NULL;
	cout<<"请按先序序列输入二叉树结点，（‘/’表示无子树）:"<<endl;
	cout<<"请输入结点元素数值，'/'表示无子树，x=";
	cin>>x;
	if(x=='/') {
		T=NULL;
		return;    //空树，退出
	}
	T=new btNode;
	T->data=x;
	T->lChild=NULL;
	T->rChild=NULL;
	p=T;
	(void)p;

	createSubTree(T,1);    //创建根结点的左子树
	createSubTree(T,2);    //创建根结点的右子树
}
//键盘交互创建二叉树开始-------------------------------------------------------------------------

//键盘交互完全二叉树方式创建二叉树开始-------------------------------------------------------------------------
void BiTreeClass::getCompleteArr(elementType *arr, int &num) {
	//完全二叉树顺序存储方式创建二叉链表结构二叉树
	//缺少的结点数值用'/'代替
	//用'#'结束结点输入
	//arr为结点数组
	//num返回实际结点数
	elementType x;
	int i=1;   //arr[0]单元不用
	num=0;
	cout<<"请按完全二叉树方式输入二叉树结点，‘/’表示缺少结点，'#'结束输入。"<<endl;
	cout<<"请输入结点元素数值，'/'表示缺少结点，'#'结束输入，x=";
	cin>>x;
	while(x!='#' && i<NODENUM) {
		*(arr+i)=x;
		i++;
		num++;

		cin>>x;
	}
}

void BiTreeClass::createBtArr(btNode* &T, elementType* InArr, int i, int n) {
	//T--为根结点指针
	//InArr--为按完全二叉树存储的树的结点数组
	//i--当前结点序号
	//n--二叉树结点总数
	if(i>n) {
		T=NULL;
		return;
	}
	if(InArr[i]!='/') {     //有效数据创建结点
		T=new btNode;       //创建根结点
		T->data=InArr[i];   //结点赋值
		T->lChild=NULL;
		T->rChild=NULL;
	} else {
		T=NULL;
		return;
	}
	createBtArr(T->lChild, InArr, 2*i, n);    //递归创建T的左子树
	createBtArr(T->rChild, InArr, 2*i+1, n);  //递归创建T的右子树
}

//键盘交互完全二叉树方式创建二叉树结束-------------------------------------------------------------------------


//数据文件创建二叉树开始-------------------------------------------------------------------------
//********************** 从数据文件创建二叉树 ***********************//
//* 分两步完成：第一步将数据从文本文件读入数组                      *//
//* 第二步从数组递归创建二叉树                                      *//
//* 两步由2个函数完成                                               *//
//*******************************************************************//

//从文本文件数据读入到数组中，同时返回实际结点数量
bool BiTreeClass::ReadFileToArray(char fileName[], char strLine[NODENUM][3], int & nArrLen) {
	//读文本文件数据到数组，返回数组及其长度
	FILE* pFile;      //定义二叉树的文件指针
	char str[1000];   //存放读出一行文本的字符串
	char strTemp[10]; //判断是否注释行

	pFile=fopen(fileName,"r");
	if(!pFile) {
		cout<<"错误：文件"<<fileName<<"打开失败。"<<endl;
		return false;
	}

	while(fgets(str,1000,pFile)!=NULL) { //跳过空行和注释行
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')               //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		strTemp[2]='\0';
		if(strstr(strTemp,"//")!=NULL)  //跳过注释行
			continue;
		else                            //非注释行、非空行，跳出循环
			break;
	}
	//循环结束，str中应该已经是二叉树数据标识"BinaryTree"，判断文件格式
	if(strstr(str,"BinaryTree")==NULL) {
		printf("错误：打开的文件格式错误！\n");
		fclose(pFile);           //关闭文件
		return false;
	}



	//nArrLen=0;
	//while(fscanf(pFile,"%c  %c  %c\n",&strLine[nArrLen][0],&strLine[nArrLen][1],&strLine[nArrLen][2])!=EOF)
	//{
	//printf("%c\n",strLine[nArrLen][0]);
	//	nArrLen++;
	//}

	nArrLen=0;     //数组行号初始化为0
	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		strTemp[2]='\0';
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;

		char* token=strtok(str," \t\r\n");   //以空格为分隔符，分割一行数据
		if(token==NULL) { //分割为空串，失败退出
			printf("错误：读取二叉树结点数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}

		strLine[nArrLen][0]=*token;  //获取结点数据
		token = strtok( NULL, " \t\r\n");  //读取下一个子串，即此结点的左子树信息
		if(token==NULL) { //分割为空串，失败退出
			printf("错误：读取二叉树结点数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}
		strLine[nArrLen][1]=*token;  //获取此结点的左子树信息数据
		token = strtok( NULL, " \t\r\n");  //读取下一个子串，即此结点的右子树信息
		if(token==NULL) { //分割为空串，失败退出
			printf("错误：读取二叉树结点数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}
		strLine[nArrLen][2]=*token;  //获取此结点的右子树信息数据

		nArrLen++;  //数组行号加1
		if(nArrLen>=NODENUM)
			break;
	}

	fclose(pFile); //关闭文件
	return true;
}


//从数组创建二叉树--数组中保存的是二叉树的先序序列，及每个结点的子树信息
bool BiTreeClass::CreateBiTreeFromFile(btNode* & pBT, char strLine[NODENUM][3],int nLen, int & nRow) {
	//strLine[NODENUM][3]--保存节点数据的二维数组
	//nLen--数组长度，即：节点个数
	//nRow--数组当前行号

	if((nRow>=nLen) || (nLen==0))
		return false;  //数据已经处理完毕，或者没有数据，退出

	//根据数组数据递归创建子树
	pBT=new btNode;
	pBT->data=strLine[nRow][0];
	pBT->lChild=NULL;
	pBT->rChild=NULL;

	int nRowNext=nRow;  //保留本次递归的行号

	if(strLine[nRowNext][1]=='1') { //当前结点有左子树，递归创建左子树，读下一行数据
		nRow++;
		CreateBiTreeFromFile(pBT->lChild, strLine,nLen,nRow);
	}

	if(strLine[nRowNext][2]=='1') { //当前结点有右子树，递归创建右子树，读下一行数组
		nRow++;
		CreateBiTreeFromFile(pBT->rChild, strLine,nLen,nRow);
	}

	return true;
}


//数据文件创建二叉树结束------------------------------------------------------------------------



//删除字符串、字符数组左边空格
void BiTreeClass::strLTrim(char* str) {
	int i,j;
	int n=0;
	n=strlen(str)+1;
	for(i=0; i<n; i++) {
		if(str[i]!=' ')  //找到左起第一个非空格位置
			break;
	}
	//以第一个非空格字符为手字符移动字符串
	for(j=0; j<n; j++) {
		str[j]=str[i];
		i++;
	}
}


/*以上内容复制的是老师文件*/
/*以下内容为我自己实现*/
// 求两个结点的最近共同祖先
btNode* BiTreeClass::getzuxian(btNode *T, char a, char b, bool &findA, bool &findB) {
	btNode *left;     // 保存左子树查找结果
	btNode *right;    // 保存右子树查找结果

	// 若当前结点为空，说明该分支没有找到目标结点
	if(T == NULL) {
		return NULL;
	}

	// 递归查找
	left = getzuxian(T->lChild, a, b, findA, findB);
	right = getzuxian(T->rChild, a, b, findA, findB);

	// 判断当前结点是否为目标
	if(T->data == a) {
		findA = true;
	}
	if(T->data == b) {
		findB = true;
	}

	// 如果当前结点就是 a 或 b，则向上一层返回当前结点
	if(T->data == a || T->data == b) {
		return T;
	}

	// 如果左子树和右子树都找到了目标结点，说明两个目标结点分别在当前结点的两侧，因此当前结点就是最近共同祖先
	if(left != NULL && right != NULL) {
		return T;
	}
	else if(left != NULL) {
		return left;// 如果只有左子树找到了目标结点，则向上返回左子树结果
	}
	else if(right != NULL) {
		return right;// 如果只有右子树找到了目标结点，则向上返回右子树结果
	}
	else{
		return NULL;//不知名错误，反正没找到 
	} 
}
```

**文件：`createTree.cpp`**

```cpp
#include "createTree.h"

//初始化树
void TreeClass::initialTree(pTree &T)
{
	T.n=0;   //结点数初始化为0
	csRoot=NULL;
}

//求祖先结点
bool TreeClass::getAncestor(pTree &T, elementType x)
{
	int w=0;
	int p=-1;
	for(w=0;w<T.n;w++)
	{
		if(T.node[w].data==x)
			break;
	}
	if(w>=T.n)    //x不在树上，返回false
		return false;

	p=T.node[w].parent;     //取得x的父结点
	while(p!=-1)
	{
		cout<<T.node[p].data<<"\t";
		p=T.node[p].parent;     //取得w的双亲结点下标
	}
	return true;
}

//求孩子结点
void TreeClass::getChildren(pTree &T, elementType x)
{
	int i,w;
	for(w=0;w<T.n;w++)     //获取x在结点数组中的下标
	{
		if(T.node[w].data==x)
			break;
	}
	if(w>=T.n)  //x不在表中
		return;
	for(i=0;i<T.n;i++)
	{
		if(T.node[i].parent==w)   //找到子结点，打印
			cout<<T.node[i].data<<"\t";
	}
	cout<<endl;
}

//先序遍历
int TreeClass::firstChild(pTree &T,int v)    //搜索下标为v的结点的第一个孩子结点下标
{
	int w;
	if(v==-1)
		return -1;

	for(w=0;w<T.n;w++)
	{
		if(T.node[w].parent==v)
			return w;
	}
	return -1;
}

int TreeClass::nextSibling(pTree &T,int v,int w)  //搜索v的下标位于w之后的下一个孩子结点下标
{
	int i;
	for(i=w+1;i<T.n;i++)
		if(T.node[i].parent==v)
			return i;
	return -1;
}

void TreeClass::preOrder(pTree &T,int v)
{
	int w;
	if(v<0 || v>=T.n)
		return;
	cout<<T.node[v].data<<"\t";

	w=firstChild(T,v);
	while(w!=-1)
	{
		preOrder(T,w);
		w=nextSibling(T,v,w);
	}
}

void TreeClass::preTraverse(pTree &T)
{
	int i;
	int visited[MAXLEN];
	for(i=0;i<T.n;i++)
	{
		visited[i]=0;
	}
	    //搜索根结点，可能是森林，有多个根结点
	for(i=0;i<T.n;i++)
	{
		if(T.node[i].parent==-1)
			preOrder(T,i);
	}
}

void TreeClass::postOrder(pTree &T,int v)
{
	int w;
	if(v<0 || v>=T.n)
		return;
	w=firstChild(T,v);
	while(w!=-1)
	{
		postOrder(T,w);
		w=nextSibling(T,v,w);
	}
	cout<<T.node[v].data<<"\t";   //访问根结点
}

void TreeClass::postTraverse(pTree &T)
{
	int i;
	int visited[MAXLEN];
	for(i=0;i<T.n;i++)
	{
		visited[i]=0;
	}
	    //搜索根结点，可能是森林，有多个根结点
	for(i=0;i<T.n;i++)
	{
		if(T.node[i].parent==-1)
			postOrder(T,i);
	}
}

//打印树
void TreeClass::printTree(pTree &T)
{
	int i;
	cout<<"下标\t结点\t双亲"<<endl;
	for(i=0;i<T.n;i++)
		cout<<i<<"\t"<<T.node[i].data<<"\t"<<T.node[i].parent<<endl;
}

//双亲表示定义、算法结束---------------------------------------------------------------

//删除字符串、字符数组左边空格
void TreeClass::strLTrim(char* str)
{
	int i,j;
	int n=0;
	n=strlen(str)+1;
	for(i=0;i<n;i++)
	{
		if(str[i]!=' ')  //找到左起第一个非空格位置
			break;
	}
	    //以第一个非空格字符为手字符移动字符串
	for(j=0;j<n;j++)
	{
		str[j]=str[i];
		i++;
	}
}


//****************** 文件创建双亲表示的树（森林）********************//
//* 函数功能：从文本文件创建双亲表示的图                            *//
//* 入口参数  char fileName[]，数据文件名                           *//
//* 出口参数：pTree &T，即创建的树                                  *//
//* 返 回 值：bool，true创建成功；false创建失败                     *//
//* 函 数 名：CreateTreeFromFile(char fileName[], pTree &T)         *//
//* 备注：本函数使用的数据文件格式以边（父子对）为基本数据          *//
//*******************************************************************//
int TreeClass::CreateTreeFromFile(char fileName[], pTree &T)
{
	FILE* pFile;     //定义顺序表的文件指针
	char str[1000];  //存放读出一行文本的字符串
	char strTemp[10]; //判断是否注释行

    int i=0,j=0;
	(void)i;
	(void)j;

	pFile=fopen(fileName,"r");
	if(!pFile)
	{
		printf("错误：文件%s打开失败。\n",fileName);
		return false;
	}

	while(fgets(str,1000,pFile)!=NULL)  //跳过空行和注释行
	{
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		strTemp[2]='\0';
		if(strstr(strTemp,"//")!=NULL)  //跳过注释行
			continue;
		else  //非注释行、非空行，跳出循环
			break;
	}

    //循环结束，str中应该已经是文件标识，判断文件格式
	if(strstr(str,"Tree or Forest")==NULL)
	{
		printf("错误：打开的文件格式错误！\n");
		fclose(pFile); //关闭文件
		return false;
	}


	//读取结点数据，到str。跳过空行
	while(fgets(str,1000,pFile)!=NULL)
	{
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		strTemp[2]='\0';
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;
		else  //非空行，也非注释行，即图的顶点元素行
			break;
	}

	//结点数据存入树的结点数组
	char* token=strtok(str," \t\r\n");
	int nNum=0;
	while(token!=NULL && nNum<MAXLEN)
	{
		T.node[nNum].data=*token;
		T.node[nNum].parent=-1;       //父结点指针初始化为-1

		token = strtok( NULL, " \t\r\n");

		nNum++;
	}

    //循环读取边（父子队）数据
	int nP;  //父结点数组下标
	int nC;  //子结点数组下标

	elementType Nf,Ns; //父子结点对的两个结点
	while(fgets(str,1000,pFile)!=NULL)
	{
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		strTemp[2]='\0';
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;

		char* token=strtok(str," \t\r\n");  //以空格为分隔符，分割一行数据，写入邻接矩阵

		if(token==NULL)  //分割为空串，失败退出
		{
			printf("错误：读取树的边数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}
		Nf=*token;  //获取父结点

		token = strtok( NULL, " \t\r\n");  //读取下一个子串，即子结点
		if(token==NULL)  //分割为空串，失败退出
		{
			printf("错误：读取树的边数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}

		Ns=*token;  //获取边的第二个结点（子结点）
            //取得父结点下标
		for(nP=0;nP<nNum;nP++)
		{
			if(T.node[nP].data==Nf)  //从顶点列表找到第一个顶点的编号
				break;
		}
           //获取子结点的数组下标
		for(nC=0;nC<nNum;nC++)
		{
			if(T.node[nC].data==Ns)  //从顶点列表找到第二个顶点的编号
				break;
		}

		if(nP<nNum && nC<nNum)
			T.node[nC].parent=nP;        //nC的父结点的下标为nP
	}

    T.n=nNum;  //树的结点数，即顶点数组的实际大小

	fclose(pFile); //关闭文件
	return true;
}

//搜索双亲表示中，下标w的下一个兄弟结点，返回兄弟结点的下标
int TreeClass::next(pTree T,int w)
{
	int i;
	for(i=w+1;i<T.n;i++)
	{
		if(T.node[w].parent==T.node[i].parent)
			return i;
	}
	return -1;
}

//递归创建一棵孩子兄弟链表表示的树
void TreeClass::create(csNode *&T,pTree &T1,int v)
{
	int w;
	if(v<0 || v>=T1.n)
	{
		T=NULL;
		return;
	}
	T=new csNode;
	T->data=T1.node[v].data;
	T->firstChild=NULL;
	T->nextSibling=NULL;
	w=firstChild(T1,v);  //搜索v的第一个孩子结点
	if(w!=-1)
	{
		create(T->firstChild,T1,w);
	}

	w=next(T1,v);       //搜索v的下一个兄弟结点
	if(w!=-1)
	{
		create(T->nextSibling,T1,w);
	}
}

//从双亲表示的树（森林）创建孩子兄弟链表表示的树（森林）
void TreeClass::createCsTree(csNode *&T,pTree T1)
{
	int i;
	T=NULL;
	//搜索T1的第一个根结点
	for(i=0;i<T1.n;i++)
	{
		if(T1.node[i].parent==-1)   //找到第一个根结点
			break;
	}
	if(i<T1.n)
		create(T,T1,i);
}
```

**文件：`read.cpp`**

```cpp
#include "read.h"
#include <iostream>

using namespace std;

//读取二叉树
//fileName：二叉树数据文件名
//bt：二叉树类对象，用来保存读取后得到的二叉链表二叉树
void read::readbt(char fileName[], BiTreeClass &bt)
{
	char strLine[NODENUM][3];    //保存文件中读取出来的二叉树结点信息
	int nArrLen;                 //实际读取到的结点数量
	int nRow;                    //递归创建二叉树时当前处理到的行号

	nArrLen = 0;
	nRow = 0;
	bt.root = NULL;

	//第一步：从文件中读取二叉树数据到数组
	if(!bt.ReadFileToArray(fileName, strLine, nArrLen))
	{
		cout << "二叉树文件读取失败。" << endl;
		return;
	}

	//第二步：根据数组递归创建二叉链表二叉树
	if(!bt.CreateBiTreeFromFile(bt.root, strLine, nArrLen, nRow))
	{
		cout << "二叉树创建失败。" << endl;
		bt.root = NULL;
		return;
	}

	cout << "二叉树读取成功。" << endl;
}

//读取普通树或者森林
//fileName：普通树或者森林数据文件名
//t：树类对象，用来保存读取后得到的双亲表示和孩子兄弟链表
void read::readt(char fileName[], TreeClass &t)
{
	int ok;    //判断普通树或者森林文件是否读取成功

	//初始化树类对象中的双亲表示和孩子兄弟链表根指针
	t.initialTree(t.parentTree);
	t.csRoot = NULL;
	ok = 0;

	//第一步：从文件中读取普通树或者森林，得到双亲表示结构
	ok = t.CreateTreeFromFile(fileName, t.parentTree);
	if(!ok)
	{
		cout << "普通树或者森林文件读取失败。" << endl;
		t.parentTree.n = 0;
		t.csRoot = NULL;
		return;
	}

	//第二步：由双亲表示结构创建孩子兄弟链表指针存储结构
	//如果文件是普通树，csRoot就是普通树根结点
	//如果文件是森林，csRoot就是森林第一棵树的根结点，后续根结点通过nextSibling连接
	t.createCsTree(t.csRoot, t.parentTree);

	cout << "普通树或者森林读取成功。" << endl;
}
```

**文件：`main.cpp`**

```cpp
#include <iostream>
#include <cstdlib>
#include <iomanip>
#include "CreateBiTree.h"
#include "read.h"
using namespace std;

/*
3)对二叉链表表示的二叉树，求2个结点最近的共同祖先。实验测试数据基本要求：   
	第一组数据： bt261.btr
	第二组数据： bt21.btr
*/

int main() {
	read wenjian;
	BiTreeClass bt1, bt2;
	btNode *ans;
	char fileName1[] = "bt261.btr";
	char fileName2[] = "bt21.btr";
	char a, b;
	bool findA, findB;

	cout << "第一组数据：bt261.btr" << endl;
	wenjian.readbt(fileName1, bt1);
	cout << "二叉树层次遍历结果：";
	bt1.hieTraverse(bt1.root);
	cout << "请输入第一个结点：";
	cin >> a;
	cout << "请输入第二个结点：";
	cin >> b;
	findA = false;
	findB = false;
	ans = bt1.getzuxian(bt1.root, a, b, findA, findB);
	if(!findA) {
		cout << "结点 " << a << " 不存在，无法求最近共同祖先。" << endl;
	} else if(!findB) {
		cout << "结点 " << b << " 不存在，无法求最近共同祖先。" << endl;
	} else {
		cout << "结点 " << a << " 和结点 " << b << " 的最近共同祖先是：" << ans->data << endl;
	}
	cout << endl;

	cout << "第二组数据：bt21.btr" << endl;
	wenjian.readbt(fileName2, bt2);
	cout << "二叉树层次遍历结果：";
	bt2.hieTraverse(bt2.root);
	cout << "请输入第一个结点：";
	cin >> a;
	cout << "请输入第二个结点：";
	cin >> b; 
	findA = false;
	findB = false;
	ans = bt2.getzuxian(bt2.root, a, b, findA, findB);
	if(!findA) {
		cout << "结点 " << a << " 不存在，无法求最近共同祖先。" << endl;
	} else if(!findB) {
		cout << "结点 " << b << " 不存在，无法求最近共同祖先。" << endl;
	} else {
		cout << "结点 " << a << " 和结点 " << b << " 的最近共同祖先是：" << ans->data << endl;
	}

	system("pause");
	return 0;
}
```

### 实验题目 4：输出二叉树每个叶子结点到根结点的路径

**文件：`CreateBiTree.h`**

```cpp
#ifndef CREATE_BI_TREE_H
#define CREATE_BI_TREE_H

#include <iostream>
#include <cstdio>
#include <cstring>
using namespace std;

#define NODENUM  100       //定义最大结点数

typedef char elementType;

//二叉树的二叉链表结点结构，也就是二叉树的指针存储结构
typedef struct btNode {
	elementType data;            //结点数据域
	struct btNode *lChild;       //左孩子指针
	struct btNode *rChild;       //右孩子指针
} btNode,*biTree;

//二叉树类：包含二叉链表根指针和创建、遍历算法
class BiTreeClass {
	public:
		btNode *root;        //二叉树指针存储结构的根指针
		void strLTrim(char* str);  //申明删除字符串左边空格
		//层次遍历--因为结构定义及运算实现的次序关系，临时放在此处
		void hieTraverse(btNode *T);
		//键盘交互创建二叉树开始-------------------------------------------------------------------------
		//键盘交互递归创建二叉树子树函数
		void createSubTree(btNode *&p, int k);
		//键盘交互创建二叉树主控函数
		void createBTConsole(btNode *&T);
		//键盘交互创建二叉树开始-------------------------------------------------------------------------
		//键盘交互完全二叉树方式创建二叉树结束-------------------------------------------------------------------------
		void getCompleteArr(elementType *arr, int &num);
		void createBtArr(btNode* &T, elementType* InArr, int i, int n);
		//键盘交互完全二叉树方式创建二叉树结束-------------------------------------------------------------------------
		//数据文件创建二叉树开始-------------------------------------------------------------------------
		//********************** 从数据文件创建二叉树 ***********************//
		//* 分两步完成：第一步将数据从文本文件读入数组                      *//
		//* 第二步从数组递归创建二叉树                                      *//
		//* 两步由2个函数完成                                               *//
		//*******************************************************************//
		//从文本文件数据读入到数组中，同时返回实际结点数量
		bool ReadFileToArray(char fileName[], char strLine[NODENUM][3], int & nArrLen);
		//从数组创建二叉树--数组中保存的是二叉树的先序序列，及每个结点的子树信息
		bool CreateBiTreeFromFile(btNode* & pBT, char strLine[NODENUM][3],int nLen, int & nRow);
		//数据文件创建二叉树结束------------------------------------------------------------------------
				
		/*以上内容复制的是老师文件*/
		/*以下内容为我自己实现*/
		void getleafroad(btNode *T, char arr[]);//变为输出路径 	
};

#endif
```

**文件：`createTree.h`**

```cpp
#ifndef CREATE_TREE_H
#define CREATE_TREE_H

#include <iostream>
#include <cstdio>
#include <cstring>

using namespace std;

//树（森林）的双亲表示定义和算法--------------------------------------------
#define MAXLEN 100

typedef char elementType;
//树的结点结构
typedef struct pNode {
	elementType data;   //结点数据域
	int parent;         //父结点指针（下标）

} PTNode;

//双亲表示的树（森林）结构
typedef struct pTree {
	PTNode node[MAXLEN];   //结点数组
	int n;              //结点总数
} pTree;

//孩子兄弟链表表示定义、创建算法开始---------------------------------------------------
//树（森林）的孩子兄弟链表表示
typedef struct csNode {
	elementType data;
	struct csNode *firstChild, *nextSibling;
} csNode,*csTree;

//树（森林）类：同时包含双亲表示和孩子兄弟链表指针存储结构
class TreeClass {
	public:
		pTree parentTree;      //双亲表示存储结构
		csTree csRoot;         //孩子兄弟链表指针存储结构，即树（森林）的根指针
		//初始化树
		void initialTree(pTree &T);
		//求祖先结点
		bool getAncestor(pTree &T, elementType x);
		//求孩子结点
		void getChildren(pTree &T, elementType x);
		//先序遍历
		int firstChild(pTree &T,int v);    //搜索下标为v的结点的第一个孩子结点下标
		int nextSibling(pTree &T,int v,int w);  //搜索v的下标位于w之后的下一个孩子结点下标
		void preOrder(pTree &T,int v);
		void preTraverse(pTree &T);
		void postOrder(pTree &T,int v);
		void postTraverse(pTree &T);
		//打印树
		void printTree(pTree &T);
		//删除字符串、字符数组左边空格
		void strLTrim(char* str);
		//****************** 文件创建双亲表示的树（森林）********************//
		//* 函数功能：从文本文件创建双亲表示的图                            *//
		//* 入口参数  char fileName[]，数据文件名                           *//
		//* 出口参数：pTree &T，即创建的树                                  *//
		//* 返 回 值：bool，true创建成功；false创建失败                     *//
		//* 函 数 名：CreateTreeFromFile(char fileName[], pTree &T)         *//
		//* 备注：本函数使用的数据文件格式以边（父子对）为基本数据          *//
		//*******************************************************************//
		int CreateTreeFromFile(char fileName[], pTree &T);
		//搜索双亲表示中，下标w的下一个兄弟结点，返回兄弟结点的下标
		int next(pTree T,int w);
		//递归创建一棵孩子兄弟链表表示的树
		void create(csNode *&T,pTree &T1,int v);
		//从双亲表示的树（森林）创建孩子兄弟链表表示的树（森林）
		void createCsTree(csNode *&T,pTree T1);
};

//孩子兄弟链表表示定义、创建算法结束---------------------------------------------------

#endif
```

**文件：`read.h`**

```cpp
#ifndef READ_H
#define READ_H

#include "createTree.h"
#include "CreateBiTree.h"

//读取类：专门负责从文件中读取普通树、森林或者二叉树
class read {
	public:
		//读取二叉树
		//fileName：二叉树数据文件名
		//bt：二叉树类对象，用来保存读取后得到的二叉链表二叉树
		void readbt(char fileName[], BiTreeClass &bt);

		//读取普通树或者森林
		//fileName：普通树或者森林数据文件名
		//t：树类对象，用来保存读取后得到的双亲表示和孩子兄弟链表
		void readt(char fileName[], TreeClass &t);
};

#endif
```

**文件：`CreateBiTree.cpp`**

```cpp
#include "CreateBiTree.h"

//层次遍历--因为结构定义及运算实现的次序关系，临时放在此处
void BiTreeClass::hieTraverse(btNode *T) {
	btNode *queue[NODENUM];
	btNode *p;
	int front;
	int rear;
	if(T==NULL)
		return;
	front=0;
	rear=0;
	queue[rear]=T;
	rear=(rear+1)%NODENUM;
	while(front!=rear) {
		p=queue[front];
		front=(front+1)%NODENUM;
		cout<<p->data<<" ";         //访问根结点。打印当前结点元素值，替代visit(T)函数
		if(p->lChild) {
			queue[rear]=p->lChild;
			rear=(rear+1)%NODENUM;
		}
		if(p->rChild) {
			queue[rear]=p->rChild;
			rear=(rear+1)%NODENUM;
		}
	}
	cout<<endl;
}

//键盘交互创建二叉树开始-------------------------------------------------------------------------
//键盘交互递归创建二叉树子树函数
void BiTreeClass::createSubTree(btNode *&p, int k) {
	//k=1--左子树；k=2--右子树
	btNode *s;
	elementType x;
	cout<<"请输入结点元素数值，'/'表示无子树，x=";
	cin>>x;
	if(x!='/') {
		s=new btNode;
		s->data=x;
		s->lChild=NULL;
		s->rChild=NULL;
		if(k==1)
			p->lChild=s;     //s接到p的左孩子
		if(k==2)
			p->rChild=s;     //s接为p的右孩子
		createSubTree(s,1);  //递归创建s的左子树
		createSubTree(s,2);  //递归创建s的右子树
	}
}

//键盘交互创建二叉树主控函数
void BiTreeClass::createBTConsole(btNode *&T) {
	btNode *p;
	elementType x;
	p=NULL;
	cout<<"请按先序序列输入二叉树结点，（‘/’表示无子树）:"<<endl;
	cout<<"请输入结点元素数值，'/'表示无子树，x=";
	cin>>x;
	if(x=='/') {
		T=NULL;
		return;    //空树，退出
	}
	T=new btNode;
	T->data=x;
	T->lChild=NULL;
	T->rChild=NULL;
	p=T;
	(void)p;

	createSubTree(T,1);    //创建根结点的左子树
	createSubTree(T,2);    //创建根结点的右子树
}
//键盘交互创建二叉树开始-------------------------------------------------------------------------

//键盘交互完全二叉树方式创建二叉树开始-------------------------------------------------------------------------
void BiTreeClass::getCompleteArr(elementType *arr, int &num) {
	//完全二叉树顺序存储方式创建二叉链表结构二叉树
	//缺少的结点数值用'/'代替
	//用'#'结束结点输入
	//arr为结点数组
	//num返回实际结点数
	elementType x;
	int i=1;   //arr[0]单元不用
	num=0;
	cout<<"请按完全二叉树方式输入二叉树结点，‘/’表示缺少结点，'#'结束输入。"<<endl;
	cout<<"请输入结点元素数值，'/'表示缺少结点，'#'结束输入，x=";
	cin>>x;
	while(x!='#' && i<NODENUM) {
		*(arr+i)=x;
		i++;
		num++;

		cin>>x;
	}
}

void BiTreeClass::createBtArr(btNode* &T, elementType* InArr, int i, int n) {
	//T--为根结点指针
	//InArr--为按完全二叉树存储的树的结点数组
	//i--当前结点序号
	//n--二叉树结点总数
	if(i>n) {
		T=NULL;
		return;
	}
	if(InArr[i]!='/') {     //有效数据创建结点
		T=new btNode;       //创建根结点
		T->data=InArr[i];   //结点赋值
		T->lChild=NULL;
		T->rChild=NULL;
	} else {
		T=NULL;
		return;
	}
	createBtArr(T->lChild, InArr, 2*i, n);    //递归创建T的左子树
	createBtArr(T->rChild, InArr, 2*i+1, n);  //递归创建T的右子树
}

//键盘交互完全二叉树方式创建二叉树结束-------------------------------------------------------------------------


//数据文件创建二叉树开始-------------------------------------------------------------------------
//********************** 从数据文件创建二叉树 ***********************//
//* 分两步完成：第一步将数据从文本文件读入数组                      *//
//* 第二步从数组递归创建二叉树                                      *//
//* 两步由2个函数完成                                               *//
//*******************************************************************//

//从文本文件数据读入到数组中，同时返回实际结点数量
bool BiTreeClass::ReadFileToArray(char fileName[], char strLine[NODENUM][3], int & nArrLen) {
	//读文本文件数据到数组，返回数组及其长度
	FILE* pFile;      //定义二叉树的文件指针
	char str[1000];   //存放读出一行文本的字符串
	char strTemp[10]; //判断是否注释行

	pFile=fopen(fileName,"r");
	if(!pFile) {
		cout<<"错误：文件"<<fileName<<"打开失败。"<<endl;
		return false;
	}

	while(fgets(str,1000,pFile)!=NULL) { //跳过空行和注释行
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')               //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		strTemp[2]='\0';
		if(strstr(strTemp,"//")!=NULL)  //跳过注释行
			continue;
		else                            //非注释行、非空行，跳出循环
			break;
	}
	//循环结束，str中应该已经是二叉树数据标识"BinaryTree"，判断文件格式
	if(strstr(str,"BinaryTree")==NULL) {
		printf("错误：打开的文件格式错误！\n");
		fclose(pFile);           //关闭文件
		return false;
	}



	//nArrLen=0;
	//while(fscanf(pFile,"%c  %c  %c\n",&strLine[nArrLen][0],&strLine[nArrLen][1],&strLine[nArrLen][2])!=EOF)
	//{
	//printf("%c\n",strLine[nArrLen][0]);
	//	nArrLen++;
	//}

	nArrLen=0;     //数组行号初始化为0
	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		strTemp[2]='\0';
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;

		char* token=strtok(str," \t\r\n");   //以空格为分隔符，分割一行数据
		if(token==NULL) { //分割为空串，失败退出
			printf("错误：读取二叉树结点数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}

		strLine[nArrLen][0]=*token;  //获取结点数据
		token = strtok( NULL, " \t\r\n");  //读取下一个子串，即此结点的左子树信息
		if(token==NULL) { //分割为空串，失败退出
			printf("错误：读取二叉树结点数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}
		strLine[nArrLen][1]=*token;  //获取此结点的左子树信息数据
		token = strtok( NULL, " \t\r\n");  //读取下一个子串，即此结点的右子树信息
		if(token==NULL) { //分割为空串，失败退出
			printf("错误：读取二叉树结点数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}
		strLine[nArrLen][2]=*token;  //获取此结点的右子树信息数据

		nArrLen++;  //数组行号加1
		if(nArrLen>=NODENUM)
			break;
	}

	fclose(pFile); //关闭文件
	return true;
}


//从数组创建二叉树--数组中保存的是二叉树的先序序列，及每个结点的子树信息
bool BiTreeClass::CreateBiTreeFromFile(btNode* & pBT, char strLine[NODENUM][3],int nLen, int & nRow) {
	//strLine[NODENUM][3]--保存节点数据的二维数组
	//nLen--数组长度，即：节点个数
	//nRow--数组当前行号

	if((nRow>=nLen) || (nLen==0))
		return false;  //数据已经处理完毕，或者没有数据，退出

	//根据数组数据递归创建子树
	pBT=new btNode;
	pBT->data=strLine[nRow][0];
	pBT->lChild=NULL;
	pBT->rChild=NULL;

	int nRowNext=nRow;  //保留本次递归的行号

	if(strLine[nRowNext][1]=='1') { //当前结点有左子树，递归创建左子树，读下一行数据
		nRow++;
		CreateBiTreeFromFile(pBT->lChild, strLine,nLen,nRow);
	}

	if(strLine[nRowNext][2]=='1') { //当前结点有右子树，递归创建右子树，读下一行数组
		nRow++;
		CreateBiTreeFromFile(pBT->rChild, strLine,nLen,nRow);
	}

	return true;
}


//数据文件创建二叉树结束------------------------------------------------------------------------



//删除字符串、字符数组左边空格
void BiTreeClass::strLTrim(char* str) {
	int i,j;
	int n=0;
	n=strlen(str)+1;
	for(i=0; i<n; i++) {
		if(str[i]!=' ')  //找到左起第一个非空格位置
			break;
	}
	//以第一个非空格字符为手字符移动字符串
	for(j=0; j<n; j++) {
		str[j]=str[i];
		i++;
	}
}


/*以上内容复制的是老师文件*/
/*以下内容为我自己实现*/
// 求叶子路径 
// 输出每个叶子结点到根结点的路径
void BiTreeClass::getleafroad(btNode *T, char arr[]) {
	static int length = 0;     // 记录当前路径长度

	// 当前结点为空，直接返回
	if(T == NULL) {
		return;
	}

	// 将当前结点存入路径数组
	arr[length] = T->data;
	length++;

	// 如果当前结点是叶子结点，则输出从叶子到根的路径
	if(T->lChild == NULL && T->rChild == NULL) {
		cout << "叶子结点 " << T->data << " 到根结点的路径为：";
		// arr中保存的是根到叶子的路径，所以倒序输出就是叶子到根
		for(int i = length - 1; i >= 0; i--) {
			cout << arr[i];
			if(i != 0) {
				cout << "->";
			}
		}
		cout << endl;
	}

	// 递归处理
	getleafroad(T->lChild, arr);
	getleafroad(T->rChild, arr);

	// 回溯
	length--;
}
```

**文件：`createTree.cpp`**

```cpp
#include "createTree.h"

//初始化树
void TreeClass::initialTree(pTree &T)
{
	T.n=0;   //结点数初始化为0
	csRoot=NULL;
}

//求祖先结点
bool TreeClass::getAncestor(pTree &T, elementType x)
{
	int w=0;
	int p=-1;
	for(w=0;w<T.n;w++)
	{
		if(T.node[w].data==x)
			break;
	}
	if(w>=T.n)    //x不在树上，返回false
		return false;

	p=T.node[w].parent;     //取得x的父结点
	while(p!=-1)
	{
		cout<<T.node[p].data<<"\t";
		p=T.node[p].parent;     //取得w的双亲结点下标
	}
	return true;
}

//求孩子结点
void TreeClass::getChildren(pTree &T, elementType x)
{
	int i,w;
	for(w=0;w<T.n;w++)     //获取x在结点数组中的下标
	{
		if(T.node[w].data==x)
			break;
	}
	if(w>=T.n)  //x不在表中
		return;
	for(i=0;i<T.n;i++)
	{
		if(T.node[i].parent==w)   //找到子结点，打印
			cout<<T.node[i].data<<"\t";
	}
	cout<<endl;
}

//先序遍历
int TreeClass::firstChild(pTree &T,int v)    //搜索下标为v的结点的第一个孩子结点下标
{
	int w;
	if(v==-1)
		return -1;

	for(w=0;w<T.n;w++)
	{
		if(T.node[w].parent==v)
			return w;
	}
	return -1;
}

int TreeClass::nextSibling(pTree &T,int v,int w)  //搜索v的下标位于w之后的下一个孩子结点下标
{
	int i;
	for(i=w+1;i<T.n;i++)
		if(T.node[i].parent==v)
			return i;
	return -1;
}

void TreeClass::preOrder(pTree &T,int v)
{
	int w;
	if(v<0 || v>=T.n)
		return;
	cout<<T.node[v].data<<"\t";

	w=firstChild(T,v);
	while(w!=-1)
	{
		preOrder(T,w);
		w=nextSibling(T,v,w);
	}
}

void TreeClass::preTraverse(pTree &T)
{
	int i;
	int visited[MAXLEN];
	for(i=0;i<T.n;i++)
	{
		visited[i]=0;
	}
	    //搜索根结点，可能是森林，有多个根结点
	for(i=0;i<T.n;i++)
	{
		if(T.node[i].parent==-1)
			preOrder(T,i);
	}
}

void TreeClass::postOrder(pTree &T,int v)
{
	int w;
	if(v<0 || v>=T.n)
		return;
	w=firstChild(T,v);
	while(w!=-1)
	{
		postOrder(T,w);
		w=nextSibling(T,v,w);
	}
	cout<<T.node[v].data<<"\t";   //访问根结点
}

void TreeClass::postTraverse(pTree &T)
{
	int i;
	int visited[MAXLEN];
	for(i=0;i<T.n;i++)
	{
		visited[i]=0;
	}
	    //搜索根结点，可能是森林，有多个根结点
	for(i=0;i<T.n;i++)
	{
		if(T.node[i].parent==-1)
			postOrder(T,i);
	}
}

//打印树
void TreeClass::printTree(pTree &T)
{
	int i;
	cout<<"下标\t结点\t双亲"<<endl;
	for(i=0;i<T.n;i++)
		cout<<i<<"\t"<<T.node[i].data<<"\t"<<T.node[i].parent<<endl;
}

//双亲表示定义、算法结束---------------------------------------------------------------

//删除字符串、字符数组左边空格
void TreeClass::strLTrim(char* str)
{
	int i,j;
	int n=0;
	n=strlen(str)+1;
	for(i=0;i<n;i++)
	{
		if(str[i]!=' ')  //找到左起第一个非空格位置
			break;
	}
	    //以第一个非空格字符为手字符移动字符串
	for(j=0;j<n;j++)
	{
		str[j]=str[i];
		i++;
	}
}


//****************** 文件创建双亲表示的树（森林）********************//
//* 函数功能：从文本文件创建双亲表示的图                            *//
//* 入口参数  char fileName[]，数据文件名                           *//
//* 出口参数：pTree &T，即创建的树                                  *//
//* 返 回 值：bool，true创建成功；false创建失败                     *//
//* 函 数 名：CreateTreeFromFile(char fileName[], pTree &T)         *//
//* 备注：本函数使用的数据文件格式以边（父子对）为基本数据          *//
//*******************************************************************//
int TreeClass::CreateTreeFromFile(char fileName[], pTree &T)
{
	FILE* pFile;     //定义顺序表的文件指针
	char str[1000];  //存放读出一行文本的字符串
	char strTemp[10]; //判断是否注释行

    int i=0,j=0;
	(void)i;
	(void)j;

	pFile=fopen(fileName,"r");
	if(!pFile)
	{
		printf("错误：文件%s打开失败。\n",fileName);
		return false;
	}

	while(fgets(str,1000,pFile)!=NULL)  //跳过空行和注释行
	{
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		strTemp[2]='\0';
		if(strstr(strTemp,"//")!=NULL)  //跳过注释行
			continue;
		else  //非注释行、非空行，跳出循环
			break;
	}

    //循环结束，str中应该已经是文件标识，判断文件格式
	if(strstr(str,"Tree or Forest")==NULL)
	{
		printf("错误：打开的文件格式错误！\n");
		fclose(pFile); //关闭文件
		return false;
	}


	//读取结点数据，到str。跳过空行
	while(fgets(str,1000,pFile)!=NULL)
	{
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		strTemp[2]='\0';
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;
		else  //非空行，也非注释行，即图的顶点元素行
			break;
	}

	//结点数据存入树的结点数组
	char* token=strtok(str," \t\r\n");
	int nNum=0;
	while(token!=NULL && nNum<MAXLEN)
	{
		T.node[nNum].data=*token;
		T.node[nNum].parent=-1;       //父结点指针初始化为-1

		token = strtok( NULL, " \t\r\n");

		nNum++;
	}

    //循环读取边（父子队）数据
	int nP;  //父结点数组下标
	int nC;  //子结点数组下标

	elementType Nf,Ns; //父子结点对的两个结点
	while(fgets(str,1000,pFile)!=NULL)
	{
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		strTemp[2]='\0';
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;

		char* token=strtok(str," \t\r\n");  //以空格为分隔符，分割一行数据，写入邻接矩阵

		if(token==NULL)  //分割为空串，失败退出
		{
			printf("错误：读取树的边数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}
		Nf=*token;  //获取父结点

		token = strtok( NULL, " \t\r\n");  //读取下一个子串，即子结点
		if(token==NULL)  //分割为空串，失败退出
		{
			printf("错误：读取树的边数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}

		Ns=*token;  //获取边的第二个结点（子结点）
            //取得父结点下标
		for(nP=0;nP<nNum;nP++)
		{
			if(T.node[nP].data==Nf)  //从顶点列表找到第一个顶点的编号
				break;
		}
           //获取子结点的数组下标
		for(nC=0;nC<nNum;nC++)
		{
			if(T.node[nC].data==Ns)  //从顶点列表找到第二个顶点的编号
				break;
		}

		if(nP<nNum && nC<nNum)
			T.node[nC].parent=nP;        //nC的父结点的下标为nP
	}

    T.n=nNum;  //树的结点数，即顶点数组的实际大小

	fclose(pFile); //关闭文件
	return true;
}

//搜索双亲表示中，下标w的下一个兄弟结点，返回兄弟结点的下标
int TreeClass::next(pTree T,int w)
{
	int i;
	for(i=w+1;i<T.n;i++)
	{
		if(T.node[w].parent==T.node[i].parent)
			return i;
	}
	return -1;
}

//递归创建一棵孩子兄弟链表表示的树
void TreeClass::create(csNode *&T,pTree &T1,int v)
{
	int w;
	if(v<0 || v>=T1.n)
	{
		T=NULL;
		return;
	}
	T=new csNode;
	T->data=T1.node[v].data;
	T->firstChild=NULL;
	T->nextSibling=NULL;
	w=firstChild(T1,v);  //搜索v的第一个孩子结点
	if(w!=-1)
	{
		create(T->firstChild,T1,w);
	}

	w=next(T1,v);       //搜索v的下一个兄弟结点
	if(w!=-1)
	{
		create(T->nextSibling,T1,w);
	}
}

//从双亲表示的树（森林）创建孩子兄弟链表表示的树（森林）
void TreeClass::createCsTree(csNode *&T,pTree T1)
{
	int i;
	T=NULL;
	//搜索T1的第一个根结点
	for(i=0;i<T1.n;i++)
	{
		if(T1.node[i].parent==-1)   //找到第一个根结点
			break;
	}
	if(i<T1.n)
		create(T,T1,i);
}
```

**文件：`read.cpp`**

```cpp
#include "read.h"
#include <iostream>

using namespace std;

//读取二叉树
//fileName：二叉树数据文件名
//bt：二叉树类对象，用来保存读取后得到的二叉链表二叉树
void read::readbt(char fileName[], BiTreeClass &bt)
{
	char strLine[NODENUM][3];    //保存文件中读取出来的二叉树结点信息
	int nArrLen;                 //实际读取到的结点数量
	int nRow;                    //递归创建二叉树时当前处理到的行号

	nArrLen = 0;
	nRow = 0;
	bt.root = NULL;

	//第一步：从文件中读取二叉树数据到数组
	if(!bt.ReadFileToArray(fileName, strLine, nArrLen))
	{
		cout << "二叉树文件读取失败。" << endl;
		return;
	}

	//第二步：根据数组递归创建二叉链表二叉树
	if(!bt.CreateBiTreeFromFile(bt.root, strLine, nArrLen, nRow))
	{
		cout << "二叉树创建失败。" << endl;
		bt.root = NULL;
		return;
	}

	cout << "二叉树读取成功。" << endl;
}

//读取普通树或者森林
//fileName：普通树或者森林数据文件名
//t：树类对象，用来保存读取后得到的双亲表示和孩子兄弟链表
void read::readt(char fileName[], TreeClass &t)
{
	int ok;    //判断普通树或者森林文件是否读取成功

	//初始化树类对象中的双亲表示和孩子兄弟链表根指针
	t.initialTree(t.parentTree);
	t.csRoot = NULL;
	ok = 0;

	//第一步：从文件中读取普通树或者森林，得到双亲表示结构
	ok = t.CreateTreeFromFile(fileName, t.parentTree);
	if(!ok)
	{
		cout << "普通树或者森林文件读取失败。" << endl;
		t.parentTree.n = 0;
		t.csRoot = NULL;
		return;
	}

	//第二步：由双亲表示结构创建孩子兄弟链表指针存储结构
	//如果文件是普通树，csRoot就是普通树根结点
	//如果文件是森林，csRoot就是森林第一棵树的根结点，后续根结点通过nextSibling连接
	t.createCsTree(t.csRoot, t.parentTree);

	cout << "普通树或者森林读取成功。" << endl;
}
```

**文件：`main.cpp`**

```cpp
#include <iostream>
#include <cstdlib>
#include "CreateBiTree.h"
#include "read.h"

using namespace std;

/*
4) 输出二叉树从每个叶子结点到根结点的路径。
实验测试数据基本要求：
	第一组数据：bt261.btr
	第二组数据：bt21.btr
*/

int main() {
	read wenjian;
	BiTreeClass bt1, bt2;
	char fileName1[] = "bt261.btr";
	char fileName2[] = "bt21.btr";
	char arr[100];

	cout << "第一组数据：bt261.btr" << endl;
	wenjian.readbt(fileName1, bt1);
	cout << "二叉树层次遍历结果：";
	bt1.hieTraverse(bt1.root);
	cout << "各叶子结点到根结点的路径如下：" << endl;
	bt1.getleafroad(bt1.root, arr);
	cout << endl;

	cout << "第二组数据：bt21.btr" << endl;
	wenjian.readbt(fileName2, bt2);
	cout << "二叉树层次遍历结果：";
	bt2.hieTraverse(bt2.root);
	cout << "各叶子结点到根结点的路径如下：" << endl;
	bt2.getleafroad(bt2.root, arr);

	system("pause");
	return 0;
}
```

### 实验题目 5：孩子兄弟链表存储下求树（森林）的度

**文件：`CreateBiTree.h`**

```cpp
#ifndef CREATE_BI_TREE_H
#define CREATE_BI_TREE_H

#include <iostream>
#include <cstdio>
#include <cstring>
using namespace std;

#define NODENUM  100       //定义最大结点数

typedef char elementType;

//二叉树的二叉链表结点结构，也就是二叉树的指针存储结构
typedef struct btNode {
	elementType data;            //结点数据域
	struct btNode *lChild;       //左孩子指针
	struct btNode *rChild;       //右孩子指针
} btNode,*biTree;

//二叉树类：包含二叉链表根指针和创建、遍历算法
class BiTreeClass {
	public:
		btNode *root;        //二叉树指针存储结构的根指针
		void strLTrim(char* str);  //申明删除字符串左边空格
		//层次遍历--因为结构定义及运算实现的次序关系，临时放在此处
		void hieTraverse(btNode *T);
		//键盘交互创建二叉树开始-------------------------------------------------------------------------
		//键盘交互递归创建二叉树子树函数
		void createSubTree(btNode *&p, int k);
		//键盘交互创建二叉树主控函数
		void createBTConsole(btNode *&T);
		//键盘交互创建二叉树开始-------------------------------------------------------------------------
		//键盘交互完全二叉树方式创建二叉树结束-------------------------------------------------------------------------
		void getCompleteArr(elementType *arr, int &num);
		void createBtArr(btNode* &T, elementType* InArr, int i, int n);
		//键盘交互完全二叉树方式创建二叉树结束-------------------------------------------------------------------------
		//数据文件创建二叉树开始-------------------------------------------------------------------------
		//********************** 从数据文件创建二叉树 ***********************//
		//* 分两步完成：第一步将数据从文本文件读入数组                      *//
		//* 第二步从数组递归创建二叉树                                      *//
		//* 两步由2个函数完成                                               *//
		//*******************************************************************//
		//从文本文件数据读入到数组中，同时返回实际结点数量
		bool ReadFileToArray(char fileName[], char strLine[NODENUM][3], int & nArrLen);
		//从数组创建二叉树--数组中保存的是二叉树的先序序列，及每个结点的子树信息
		bool CreateBiTreeFromFile(btNode* & pBT, char strLine[NODENUM][3],int nLen, int & nRow);
		//数据文件创建二叉树结束------------------------------------------------------------------------
				
		/*以上内容复制的是老师文件*/
		/*以下内容为我自己实现*/
		void getshunxu(btNode *T, char seqTree[], int index, int &maxIndex);//变为顺序存储 	
};

#endif
```

**文件：`createTree.h`**

```cpp
#ifndef CREATE_TREE_H
#define CREATE_TREE_H

#include <iostream>
#include <cstdio>
#include <cstring>

using namespace std;

//树（森林）的双亲表示定义和算法--------------------------------------------
#define MAXLEN 100

typedef char elementType;
//树的结点结构
typedef struct pNode {
	elementType data;   //结点数据域
	int parent;         //父结点指针（下标）

} PTNode;

//双亲表示的树（森林）结构
typedef struct pTree {
	PTNode node[MAXLEN];   //结点数组
	int n;              //结点总数
} pTree;

//孩子兄弟链表表示定义、创建算法开始---------------------------------------------------
//树（森林）的孩子兄弟链表表示
typedef struct csNode {
	elementType data;
	struct csNode *firstChild, *nextSibling;
} csNode,*csTree;

//树（森林）类：同时包含双亲表示和孩子兄弟链表指针存储结构
class TreeClass {
	public:
		pTree parentTree;      //双亲表示存储结构
		csTree csRoot;         //孩子兄弟链表指针存储结构，即树（森林）的根指针
		//初始化树
		void initialTree(pTree &T);
		//求祖先结点
		bool getAncestor(pTree &T, elementType x);
		//求孩子结点
		void getChildren(pTree &T, elementType x);
		//先序遍历
		int firstChild(pTree &T,int v);    //搜索下标为v的结点的第一个孩子结点下标
		int nextSibling(pTree &T,int v,int w);  //搜索v的下标位于w之后的下一个孩子结点下标
		void preOrder(pTree &T,int v);
		void preTraverse(pTree &T);
		void postOrder(pTree &T,int v);
		void postTraverse(pTree &T);
		//打印树
		void printTree(pTree &T);
		//删除字符串、字符数组左边空格
		void strLTrim(char* str);
		//****************** 文件创建双亲表示的树（森林）********************//
		//* 函数功能：从文本文件创建双亲表示的图                            *//
		//* 入口参数  char fileName[]，数据文件名                           *//
		//* 出口参数：pTree &T，即创建的树                                  *//
		//* 返 回 值：bool，true创建成功；false创建失败                     *//
		//* 函 数 名：CreateTreeFromFile(char fileName[], pTree &T)         *//
		//* 备注：本函数使用的数据文件格式以边（父子对）为基本数据          *//
		//*******************************************************************//
		int CreateTreeFromFile(char fileName[], pTree &T);
		//搜索双亲表示中，下标w的下一个兄弟结点，返回兄弟结点的下标
		int next(pTree T,int w);
		//递归创建一棵孩子兄弟链表表示的树
		void create(csNode *&T,pTree &T1,int v);
		//从双亲表示的树（森林）创建孩子兄弟链表表示的树（森林）
		void createCsTree(csNode *&T,pTree T1);

		/*以上内容复制的是老师文件*/
		/*以下内容为我自己实现*/
		int getdegree(csNode *T);// 求树或森林的度
};

//孩子兄弟链表表示定义、创建算法结束---------------------------------------------------

#endif
```

**文件：`read.h`**

```cpp
#ifndef READ_H
#define READ_H

#include "createTree.h"
#include "CreateBiTree.h"

//读取类：专门负责从文件中读取普通树、森林或者二叉树
class read {
	public:
		//读取二叉树
		//fileName：二叉树数据文件名
		//bt：二叉树类对象，用来保存读取后得到的二叉链表二叉树
		void readbt(char fileName[], BiTreeClass &bt);

		//读取普通树或者森林
		//fileName：普通树或者森林数据文件名
		//t：树类对象，用来保存读取后得到的双亲表示和孩子兄弟链表
		void readt(char fileName[], TreeClass &t);
};

#endif
```

**文件：`CreateBiTree.cpp`**

```cpp
#include "CreateBiTree.h"

//层次遍历--因为结构定义及运算实现的次序关系，临时放在此处
void BiTreeClass::hieTraverse(btNode *T)
{
	btNode *queue[NODENUM];
	btNode *p;
	int front;
	int rear;
	if(T==NULL)
		return;
	front=0;
	rear=0;
	queue[rear]=T;
	rear=(rear+1)%NODENUM;
	while(front!=rear)
	{
		p=queue[front];
		front=(front+1)%NODENUM;
		cout<<p->data<<" ";         //访问根结点。打印当前结点元素值，替代visit(T)函数
		if(p->lChild)
		{
			queue[rear]=p->lChild;
			rear=(rear+1)%NODENUM;
		}
		if(p->rChild)
		{
			queue[rear]=p->rChild;
			rear=(rear+1)%NODENUM;
		}
	}
	cout<<endl;
}

//键盘交互创建二叉树开始-------------------------------------------------------------------------
//键盘交互递归创建二叉树子树函数
void BiTreeClass::createSubTree(btNode *&p, int k)
{
	//k=1--左子树；k=2--右子树
	btNode *s;
	elementType x;
	cout<<"请输入结点元素数值，'/'表示无子树，x=";
	cin>>x;
	if(x!='/')
	{
		s=new btNode;
		s->data=x;
		s->lChild=NULL;
		s->rChild=NULL;
		if(k==1)
			p->lChild=s;     //s接到p的左孩子
		if(k==2)
			p->rChild=s;     //s接为p的右孩子
		createSubTree(s,1);  //递归创建s的左子树
		createSubTree(s,2);  //递归创建s的右子树
	}
}

//键盘交互创建二叉树主控函数
void BiTreeClass::createBTConsole(btNode *&T)
{
	btNode *p;
	elementType x;
	p=NULL;
	cout<<"请按先序序列输入二叉树结点，（‘/’表示无子树）:"<<endl;
	cout<<"请输入结点元素数值，'/'表示无子树，x=";
	cin>>x;
	if(x=='/')
	{
		T=NULL;
		return;    //空树，退出
	}
	T=new btNode;
	T->data=x;
	T->lChild=NULL;
	T->rChild=NULL;
	p=T;
	(void)p;

	createSubTree(T,1);    //创建根结点的左子树
	createSubTree(T,2);    //创建根结点的右子树
}
//键盘交互创建二叉树开始-------------------------------------------------------------------------

//键盘交互完全二叉树方式创建二叉树开始-------------------------------------------------------------------------
void BiTreeClass::getCompleteArr(elementType *arr, int &num)
{
	    //完全二叉树顺序存储方式创建二叉链表结构二叉树
	    //缺少的结点数值用'/'代替
	    //用'#'结束结点输入
	    //arr为结点数组
	    //num返回实际结点数
	elementType x;
	int i=1;   //arr[0]单元不用
	num=0;
	cout<<"请按完全二叉树方式输入二叉树结点，‘/’表示缺少结点，'#'结束输入。"<<endl;
	cout<<"请输入结点元素数值，'/'表示缺少结点，'#'结束输入，x=";
	cin>>x;
	while(x!='#' && i<NODENUM)
	{
		*(arr+i)=x;
		i++;
		num++;

		cin>>x;
	}
}

void BiTreeClass::createBtArr(btNode* &T, elementType* InArr, int i, int n)
{
	//T--为根结点指针
	//InArr--为按完全二叉树存储的树的结点数组
	//i--当前结点序号
	//n--二叉树结点总数
	if(i>n)
	{
		T=NULL;
		return;
	}
	if(InArr[i]!='/')       //有效数据创建结点
	{
		T=new btNode;       //创建根结点
		T->data=InArr[i];   //结点赋值
		T->lChild=NULL;
		T->rChild=NULL;
	}
	else
	{
		T=NULL;
		return;
	}
	createBtArr(T->lChild, InArr, 2*i, n);    //递归创建T的左子树
	createBtArr(T->rChild, InArr, 2*i+1, n);  //递归创建T的右子树
}

//键盘交互完全二叉树方式创建二叉树结束-------------------------------------------------------------------------


//数据文件创建二叉树开始-------------------------------------------------------------------------
//********************** 从数据文件创建二叉树 ***********************//
//* 分两步完成：第一步将数据从文本文件读入数组                      *//
//* 第二步从数组递归创建二叉树                                      *//
//* 两步由2个函数完成                                               *//
//*******************************************************************//

//从文本文件数据读入到数组中，同时返回实际结点数量
bool BiTreeClass::ReadFileToArray(char fileName[], char strLine[NODENUM][3], int & nArrLen)
{
	//读文本文件数据到数组，返回数组及其长度
	FILE* pFile;      //定义二叉树的文件指针
	char str[1000];   //存放读出一行文本的字符串
	char strTemp[10]; //判断是否注释行

	pFile=fopen(fileName,"r");
	if(!pFile)
	{
		cout<<"错误：文件"<<fileName<<"打开失败。"<<endl;
		return false;
	}

	while(fgets(str,1000,pFile)!=NULL)  //跳过空行和注释行
	{
		   //删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')               //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		strTemp[2]='\0';
		if(strstr(strTemp,"//")!=NULL)  //跳过注释行
			continue;
		else                            //非注释行、非空行，跳出循环
			break;
	}
           //循环结束，str中应该已经是二叉树数据标识"BinaryTree"，判断文件格式
	if(strstr(str,"BinaryTree")==NULL)
	{
		printf("错误：打开的文件格式错误！\n");
		fclose(pFile);           //关闭文件
		return false;
	}



	//nArrLen=0;
	//while(fscanf(pFile,"%c  %c  %c\n",&strLine[nArrLen][0],&strLine[nArrLen][1],&strLine[nArrLen][2])!=EOF)
	//{
		//printf("%c\n",strLine[nArrLen][0]);
	//	nArrLen++;
	//}

	nArrLen=0;     //数组行号初始化为0
	while(fgets(str,1000,pFile)!=NULL)
	{
		    //删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		strTemp[2]='\0';
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;

		char* token=strtok(str," \t\r\n");   //以空格为分隔符，分割一行数据
		if(token==NULL)  //分割为空串，失败退出
		{
			printf("错误：读取二叉树结点数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}

		strLine[nArrLen][0]=*token;  //获取结点数据
		token = strtok( NULL, " \t\r\n");  //读取下一个子串，即此结点的左子树信息
		if(token==NULL)  //分割为空串，失败退出
		{
			printf("错误：读取二叉树结点数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}
		strLine[nArrLen][1]=*token;  //获取此结点的左子树信息数据
		token = strtok( NULL, " \t\r\n");  //读取下一个子串，即此结点的右子树信息
		if(token==NULL)  //分割为空串，失败退出
		{
			printf("错误：读取二叉树结点数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}
		strLine[nArrLen][2]=*token;  //获取此结点的右子树信息数据

		nArrLen++;  //数组行号加1
		if(nArrLen>=NODENUM)
			break;
	}

	fclose(pFile); //关闭文件
	return true;
}


//从数组创建二叉树--数组中保存的是二叉树的先序序列，及每个结点的子树信息
bool BiTreeClass::CreateBiTreeFromFile(btNode* & pBT, char strLine[NODENUM][3],int nLen, int & nRow)
{
	//strLine[NODENUM][3]--保存节点数据的二维数组
	//nLen--数组长度，即：节点个数
	//nRow--数组当前行号

	if((nRow>=nLen) || (nLen==0))
		return false;  //数据已经处理完毕，或者没有数据，退出

	//根据数组数据递归创建子树
	pBT=new btNode;
	pBT->data=strLine[nRow][0];
	pBT->lChild=NULL;
	pBT->rChild=NULL;

	int nRowNext=nRow;  //保留本次递归的行号

	if(strLine[nRowNext][1]=='1')  //当前结点有左子树，递归创建左子树，读下一行数据
	{
		nRow++;
		CreateBiTreeFromFile(pBT->lChild, strLine,nLen,nRow);
	}

	if(strLine[nRowNext][2]=='1')  //当前结点有右子树，递归创建右子树，读下一行数组
	{
		nRow++;
		CreateBiTreeFromFile(pBT->rChild, strLine,nLen,nRow);
	}

	return true;
}


//数据文件创建二叉树结束------------------------------------------------------------------------



//删除字符串、字符数组左边空格
void BiTreeClass::strLTrim(char* str)
{
	int i,j;
	int n=0;
	n=strlen(str)+1;
	for(i=0;i<n;i++)
	{
		if(str[i]!=' ')  //找到左起第一个非空格位置
			break;
	}
	    //以第一个非空格字符为手字符移动字符串
	for(j=0;j<n;j++)
	{
		str[j]=str[i];
		i++;
	}
}

/*以上内容复制的是老师文件*/
/*以下内容为我自己实现*/
//变成顺序存储
void BiTreeClass::getshunxu(btNode *T, char seqTree[], int index, int &maxIndex)
{
    if(T == NULL)
    {
        return;
    }

    //main函数中顺序存储数组长度为1000，这里防止下标越界
    if(index <= 0 || index >= 1000)
    {
        return;
    }

    //按照完全二叉树顺序存储规则保存当前结点
    seqTree[index] = T->data;

    //记录当前顺序存储数组中使用到的最大下标
    if(index > maxIndex)
    {
        maxIndex = index;
    }

    //完全二叉树顺序存储规则：左孩子为2*i，右孩子为2*i+1
    getshunxu(T->lChild, seqTree, 2 * index, maxIndex);
    getshunxu(T->rChild, seqTree, 2 * index + 1, maxIndex);
}
```

**文件：`createTree.cpp`**

```cpp
#include "createTree.h"

//初始化树
void TreeClass::initialTree(pTree &T) {
	T.n=0;   //结点数初始化为0
	csRoot=NULL;
}

//求祖先结点
bool TreeClass::getAncestor(pTree &T, elementType x) {
	int w=0;
	int p=-1;
	for(w=0; w<T.n; w++) {
		if(T.node[w].data==x)
			break;
	}
	if(w>=T.n)    //x不在树上，返回false
		return false;

	p=T.node[w].parent;     //取得x的父结点
	while(p!=-1) {
		cout<<T.node[p].data<<"\t";
		p=T.node[p].parent;     //取得w的双亲结点下标
	}
	return true;
}

//求孩子结点
void TreeClass::getChildren(pTree &T, elementType x) {
	int i,w;
	for(w=0; w<T.n; w++) { //获取x在结点数组中的下标
		if(T.node[w].data==x)
			break;
	}
	if(w>=T.n)  //x不在表中
		return;
	for(i=0; i<T.n; i++) {
		if(T.node[i].parent==w)   //找到子结点，打印
			cout<<T.node[i].data<<"\t";
	}
	cout<<endl;
}

//先序遍历
int TreeClass::firstChild(pTree &T,int v) {  //搜索下标为v的结点的第一个孩子结点下标
	int w;
	if(v==-1)
		return -1;

	for(w=0; w<T.n; w++) {
		if(T.node[w].parent==v)
			return w;
	}
	return -1;
}

int TreeClass::nextSibling(pTree &T,int v,int w) { //搜索v的下标位于w之后的下一个孩子结点下标
	int i;
	for(i=w+1; i<T.n; i++)
		if(T.node[i].parent==v)
			return i;
	return -1;
}

void TreeClass::preOrder(pTree &T,int v) {
	int w;
	if(v<0 || v>=T.n)
		return;
	cout<<T.node[v].data<<"\t";

	w=firstChild(T,v);
	while(w!=-1) {
		preOrder(T,w);
		w=nextSibling(T,v,w);
	}
}

void TreeClass::preTraverse(pTree &T) {
	int i;
	int visited[MAXLEN];
	for(i=0; i<T.n; i++) {
		visited[i]=0;
	}
	//搜索根结点，可能是森林，有多个根结点
	for(i=0; i<T.n; i++) {
		if(T.node[i].parent==-1)
			preOrder(T,i);
	}
}

void TreeClass::postOrder(pTree &T,int v) {
	int w;
	if(v<0 || v>=T.n)
		return;
	w=firstChild(T,v);
	while(w!=-1) {
		postOrder(T,w);
		w=nextSibling(T,v,w);
	}
	cout<<T.node[v].data<<"\t";   //访问根结点
}

void TreeClass::postTraverse(pTree &T) {
	int i;
	int visited[MAXLEN];
	for(i=0; i<T.n; i++) {
		visited[i]=0;
	}
	//搜索根结点，可能是森林，有多个根结点
	for(i=0; i<T.n; i++) {
		if(T.node[i].parent==-1)
			postOrder(T,i);
	}
}

//打印树
void TreeClass::printTree(pTree &T) {
	int i;
	cout<<"下标\t结点\t双亲"<<endl;
	for(i=0; i<T.n; i++)
		cout<<i<<"\t"<<T.node[i].data<<"\t"<<T.node[i].parent<<endl;
}

//双亲表示定义、算法结束---------------------------------------------------------------

//删除字符串、字符数组左边空格
void TreeClass::strLTrim(char* str) {
	int i,j;
	int n=0;
	n=strlen(str)+1;
	for(i=0; i<n; i++) {
		if(str[i]!=' ')  //找到左起第一个非空格位置
			break;
	}
	//以第一个非空格字符为手字符移动字符串
	for(j=0; j<n; j++) {
		str[j]=str[i];
		i++;
	}
}


//****************** 文件创建双亲表示的树（森林）********************//
//* 函数功能：从文本文件创建双亲表示的图                            *//
//* 入口参数  char fileName[]，数据文件名                           *//
//* 出口参数：pTree &T，即创建的树                                  *//
//* 返 回 值：bool，true创建成功；false创建失败                     *//
//* 函 数 名：CreateTreeFromFile(char fileName[], pTree &T)         *//
//* 备注：本函数使用的数据文件格式以边（父子对）为基本数据          *//
//*******************************************************************//
int TreeClass::CreateTreeFromFile(char fileName[], pTree &T) {
	FILE* pFile;     //定义顺序表的文件指针
	char str[1000];  //存放读出一行文本的字符串
	char strTemp[10]; //判断是否注释行

	int i=0,j=0;
	(void)i;
	(void)j;

	pFile=fopen(fileName,"r");
	if(!pFile) {
		printf("错误：文件%s打开失败。\n",fileName);
		return false;
	}

	while(fgets(str,1000,pFile)!=NULL) { //跳过空行和注释行
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		strTemp[2]='\0';
		if(strstr(strTemp,"//")!=NULL)  //跳过注释行
			continue;
		else  //非注释行、非空行，跳出循环
			break;
	}

	//循环结束，str中应该已经是文件标识，判断文件格式
	if(strstr(str,"Tree or Forest")==NULL) {
		printf("错误：打开的文件格式错误！\n");
		fclose(pFile); //关闭文件
		return false;
	}


	//读取结点数据，到str。跳过空行
	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		strTemp[2]='\0';
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;
		else  //非空行，也非注释行，即图的顶点元素行
			break;
	}

	//结点数据存入树的结点数组
	char* token=strtok(str," \t\r\n");
	int nNum=0;
	while(token!=NULL && nNum<MAXLEN) {
		T.node[nNum].data=*token;
		T.node[nNum].parent=-1;       //父结点指针初始化为-1

		token = strtok( NULL, " \t\r\n");

		nNum++;
	}

	//循环读取边（父子队）数据
	int nP;  //父结点数组下标
	int nC;  //子结点数组下标

	elementType Nf,Ns; //父子结点对的两个结点
	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		strTemp[2]='\0';
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;

		char* token=strtok(str," \t\r\n");  //以空格为分隔符，分割一行数据，写入邻接矩阵

		if(token==NULL) { //分割为空串，失败退出
			printf("错误：读取树的边数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}
		Nf=*token;  //获取父结点

		token = strtok( NULL, " \t\r\n");  //读取下一个子串，即子结点
		if(token==NULL) { //分割为空串，失败退出
			printf("错误：读取树的边数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}

		Ns=*token;  //获取边的第二个结点（子结点）
		//取得父结点下标
		for(nP=0; nP<nNum; nP++) {
			if(T.node[nP].data==Nf)  //从顶点列表找到第一个顶点的编号
				break;
		}
		//获取子结点的数组下标
		for(nC=0; nC<nNum; nC++) {
			if(T.node[nC].data==Ns)  //从顶点列表找到第二个顶点的编号
				break;
		}

		if(nP<nNum && nC<nNum)
			T.node[nC].parent=nP;        //nC的父结点的下标为nP
	}

	T.n=nNum;  //树的结点数，即顶点数组的实际大小

	fclose(pFile); //关闭文件
	return true;
}

//搜索双亲表示中，下标w的下一个兄弟结点，返回兄弟结点的下标
int TreeClass::next(pTree T,int w) {
	int i;
	for(i=w+1; i<T.n; i++) {
		if(T.node[w].parent==T.node[i].parent)
			return i;
	}
	return -1;
}

//递归创建一棵孩子兄弟链表表示的树
void TreeClass::create(csNode *&T,pTree &T1,int v) {
	int w;
	if(v<0 || v>=T1.n) {
		T=NULL;
		return;
	}
	T=new csNode;
	T->data=T1.node[v].data;
	T->firstChild=NULL;
	T->nextSibling=NULL;
	w=firstChild(T1,v);  //搜索v的第一个孩子结点
	if(w!=-1) {
		create(T->firstChild,T1,w);
	}

	w=next(T1,v);       //搜索v的下一个兄弟结点
	if(w!=-1) {
		create(T->nextSibling,T1,w);
	}
}

//从双亲表示的树（森林）创建孩子兄弟链表表示的树（森林）
void TreeClass::createCsTree(csNode *&T,pTree T1) {
	int i;
	T=NULL;
	//搜索T1的第一个根结点
	for(i=0; i<T1.n; i++) {
		if(T1.node[i].parent==-1)   //找到第一个根结点
			break;
	}
	if(i<T1.n)
		create(T,T1,i);
}

/*以上内容复制的是老师文件*/
/*以下内容为我自己实现*/
// 求树或森林的度
int TreeClass::getdegree(csNode *T) {
	int degree=0;          // 当前结点的度
	int childMax;        // 孩子子树中的最大度
	int siblingMax;      // 兄弟子树中的最大度
	csNode *p;           // 用来遍历当前结点的孩子链
	
	// 当前结点为空，度为0
	if(T == NULL) {
		return 0;
	}
	
	// p为T第一个孩子 
	p = T->firstChild;
	
	// 统计当前结点有多少个孩子
	while(p != NULL) {
		degree++;
		p = p->nextSibling;
	}

	// 递归求当前结点孩子子树中的最大度
	childMax = getdegree(T->firstChild);
	// 递归求当前结点兄弟子树中的最大度
	siblingMax = getdegree(T->nextSibling);

	// 取当前结点度、孩子子树最大度、兄弟子树最大度三者中的最大值
	if(childMax > degree) {
		degree = childMax;
	}
	if(siblingMax > degree) {
		degree = siblingMax;
	}

	return degree;
}
```

**文件：`read.cpp`**

```cpp
#include "read.h"
#include <iostream>

using namespace std;

//读取二叉树
//fileName：二叉树数据文件名
//bt：二叉树类对象，用来保存读取后得到的二叉链表二叉树
void read::readbt(char fileName[], BiTreeClass &bt)
{
	char strLine[NODENUM][3];    //保存文件中读取出来的二叉树结点信息
	int nArrLen;                 //实际读取到的结点数量
	int nRow;                    //递归创建二叉树时当前处理到的行号

	nArrLen = 0;
	nRow = 0;
	bt.root = NULL;

	//第一步：从文件中读取二叉树数据到数组
	if(!bt.ReadFileToArray(fileName, strLine, nArrLen))
	{
		cout << "二叉树文件读取失败。" << endl;
		return;
	}

	//第二步：根据数组递归创建二叉链表二叉树
	if(!bt.CreateBiTreeFromFile(bt.root, strLine, nArrLen, nRow))
	{
		cout << "二叉树创建失败。" << endl;
		bt.root = NULL;
		return;
	}

	cout << "二叉树读取成功。" << endl;
}

//读取普通树或者森林
//fileName：普通树或者森林数据文件名
//t：树类对象，用来保存读取后得到的双亲表示和孩子兄弟链表
void read::readt(char fileName[], TreeClass &t)
{
	int ok;    //判断普通树或者森林文件是否读取成功

	//初始化树类对象中的双亲表示和孩子兄弟链表根指针
	t.initialTree(t.parentTree);
	t.csRoot = NULL;
	ok = 0;

	//第一步：从文件中读取普通树或者森林，得到双亲表示结构
	ok = t.CreateTreeFromFile(fileName, t.parentTree);
	if(!ok)
	{
		cout << "普通树或者森林文件读取失败。" << endl;
		t.parentTree.n = 0;
		t.csRoot = NULL;
		return;
	}

	//第二步：由双亲表示结构创建孩子兄弟链表指针存储结构
	//如果文件是普通树，csRoot就是普通树根结点
	//如果文件是森林，csRoot就是森林第一棵树的根结点，后续根结点通过nextSibling连接
	t.createCsTree(t.csRoot, t.parentTree);

	cout << "普通树或者森林读取成功。" << endl;
}
```

**文件：`main.cpp`**

```cpp
#include <iostream>
#include <cstdlib>
#include "createTree.h"
#include "read.h"

using namespace std;

/*
5) 树（森林）以孩子兄弟链表存储，求树（森林）的度。
实验测试数据基本要求：
	第一组数据：tree11.tre
	第二组数据：f20.tre
*/

int main() {
	read wenjian;
	TreeClass t1, t2;
	char fileName1[] = "tree11.tre";
	char fileName2[] = "f20.tre";
	int degree;

	cout << "第一组数据：tree11.tre" << endl;
	wenjian.readt(fileName1, t1);
	degree = t1.getdegree(t1.csRoot);
	cout << "度为：" << degree << endl;
	cout << endl;

	cout << "第二组数据：f20.tre" << endl;
	wenjian.readt(fileName2, t2);
	degree = t2.getdegree(t2.csRoot);
	cout << "度为：" << degree << endl;

	system("pause");
	return 0;
}
```

### 实验题目 6：输出孩子兄弟链表存储的树（森林）的广义表表示

**文件：`CreateBiTree.h`**

```cpp
#ifndef CREATE_BI_TREE_H
#define CREATE_BI_TREE_H

#include <iostream>
#include <cstdio>
#include <cstring>
using namespace std;

#define NODENUM  100       //定义最大结点数

typedef char elementType;

//二叉树的二叉链表结点结构，也就是二叉树的指针存储结构
typedef struct btNode {
	elementType data;            //结点数据域
	struct btNode *lChild;       //左孩子指针
	struct btNode *rChild;       //右孩子指针
} btNode,*biTree;

//二叉树类：包含二叉链表根指针和创建、遍历算法
class BiTreeClass {
	public:
		btNode *root;        //二叉树指针存储结构的根指针
		void strLTrim(char* str);  //申明删除字符串左边空格
		//层次遍历--因为结构定义及运算实现的次序关系，临时放在此处
		void hieTraverse(btNode *T);
		//键盘交互创建二叉树开始-------------------------------------------------------------------------
		//键盘交互递归创建二叉树子树函数
		void createSubTree(btNode *&p, int k);
		//键盘交互创建二叉树主控函数
		void createBTConsole(btNode *&T);
		//键盘交互创建二叉树开始-------------------------------------------------------------------------
		//键盘交互完全二叉树方式创建二叉树结束-------------------------------------------------------------------------
		void getCompleteArr(elementType *arr, int &num);
		void createBtArr(btNode* &T, elementType* InArr, int i, int n);
		//键盘交互完全二叉树方式创建二叉树结束-------------------------------------------------------------------------
		//数据文件创建二叉树开始-------------------------------------------------------------------------
		//********************** 从数据文件创建二叉树 ***********************//
		//* 分两步完成：第一步将数据从文本文件读入数组                      *//
		//* 第二步从数组递归创建二叉树                                      *//
		//* 两步由2个函数完成                                               *//
		//*******************************************************************//
		//从文本文件数据读入到数组中，同时返回实际结点数量
		bool ReadFileToArray(char fileName[], char strLine[NODENUM][3], int & nArrLen);
		//从数组创建二叉树--数组中保存的是二叉树的先序序列，及每个结点的子树信息
		bool CreateBiTreeFromFile(btNode* & pBT, char strLine[NODENUM][3],int nLen, int & nRow);
		//数据文件创建二叉树结束------------------------------------------------------------------------
				
		/*以上内容复制的是老师文件*/
		/*以下内容为我自己实现*/
		void getshunxu(btNode *T, char seqTree[], int index, int &maxIndex);//变为顺序存储 	
};

#endif
```

**文件：`createTree.h`**

```cpp
#ifndef CREATE_TREE_H
#define CREATE_TREE_H

#include <iostream>
#include <cstdio>
#include <cstring>

using namespace std;

//树（森林）的双亲表示定义和算法--------------------------------------------
#define MAXLEN 100

typedef char elementType;
//树的结点结构
typedef struct pNode {
	elementType data;   //结点数据域
	int parent;         //父结点指针（下标）

} PTNode;

//双亲表示的树（森林）结构
typedef struct pTree {
	PTNode node[MAXLEN];   //结点数组
	int n;              //结点总数
} pTree;

//孩子兄弟链表表示定义、创建算法开始---------------------------------------------------
//树（森林）的孩子兄弟链表表示
typedef struct csNode {
	elementType data;
	struct csNode *firstChild, *nextSibling;
} csNode,*csTree;

//树（森林）类：同时包含双亲表示和孩子兄弟链表指针存储结构
class TreeClass {
	public:
		pTree parentTree;      //双亲表示存储结构
		csTree csRoot;         //孩子兄弟链表指针存储结构，即树（森林）的根指针
		//初始化树
		void initialTree(pTree &T);
		//求祖先结点
		bool getAncestor(pTree &T, elementType x);
		//求孩子结点
		void getChildren(pTree &T, elementType x);
		//先序遍历
		int firstChild(pTree &T,int v);    //搜索下标为v的结点的第一个孩子结点下标
		int nextSibling(pTree &T,int v,int w);  //搜索v的下标位于w之后的下一个孩子结点下标
		void preOrder(pTree &T,int v);
		void preTraverse(pTree &T);
		void postOrder(pTree &T,int v);
		void postTraverse(pTree &T);
		//打印树
		void printTree(pTree &T);
		//删除字符串、字符数组左边空格
		void strLTrim(char* str);
		//****************** 文件创建双亲表示的树（森林）********************//
		//* 函数功能：从文本文件创建双亲表示的图                            *//
		//* 入口参数  char fileName[]，数据文件名                           *//
		//* 出口参数：pTree &T，即创建的树                                  *//
		//* 返 回 值：bool，true创建成功；false创建失败                     *//
		//* 函 数 名：CreateTreeFromFile(char fileName[], pTree &T)         *//
		//* 备注：本函数使用的数据文件格式以边（父子对）为基本数据          *//
		//*******************************************************************//
		int CreateTreeFromFile(char fileName[], pTree &T);
		//搜索双亲表示中，下标w的下一个兄弟结点，返回兄弟结点的下标
		int next(pTree T,int w);
		//递归创建一棵孩子兄弟链表表示的树
		void create(csNode *&T,pTree &T1,int v);
		//从双亲表示的树（森林）创建孩子兄弟链表表示的树（森林）
		void createCsTree(csNode *&T,pTree T1);

		/*以上内容复制的是老师文件*/
		/*以下内容为我自己实现*/
		void getlist(csNode *T);// 输出树或森林的广义表表示
};

//孩子兄弟链表表示定义、创建算法结束---------------------------------------------------

#endif
```

**文件：`read.h`**

```cpp
#ifndef READ_H
#define READ_H

#include "createTree.h"
#include "CreateBiTree.h"

//读取类：专门负责从文件中读取普通树、森林或者二叉树
class read {
	public:
		//读取二叉树
		//fileName：二叉树数据文件名
		//bt：二叉树类对象，用来保存读取后得到的二叉链表二叉树
		void readbt(char fileName[], BiTreeClass &bt);

		//读取普通树或者森林
		//fileName：普通树或者森林数据文件名
		//t：树类对象，用来保存读取后得到的双亲表示和孩子兄弟链表
		void readt(char fileName[], TreeClass &t);
};

#endif
```

**文件：`CreateBiTree.cpp`**

```cpp
#include "CreateBiTree.h"

//层次遍历--因为结构定义及运算实现的次序关系，临时放在此处
void BiTreeClass::hieTraverse(btNode *T)
{
	btNode *queue[NODENUM];
	btNode *p;
	int front;
	int rear;
	if(T==NULL)
		return;
	front=0;
	rear=0;
	queue[rear]=T;
	rear=(rear+1)%NODENUM;
	while(front!=rear)
	{
		p=queue[front];
		front=(front+1)%NODENUM;
		cout<<p->data<<" ";         //访问根结点。打印当前结点元素值，替代visit(T)函数
		if(p->lChild)
		{
			queue[rear]=p->lChild;
			rear=(rear+1)%NODENUM;
		}
		if(p->rChild)
		{
			queue[rear]=p->rChild;
			rear=(rear+1)%NODENUM;
		}
	}
	cout<<endl;
}

//键盘交互创建二叉树开始-------------------------------------------------------------------------
//键盘交互递归创建二叉树子树函数
void BiTreeClass::createSubTree(btNode *&p, int k)
{
	//k=1--左子树；k=2--右子树
	btNode *s;
	elementType x;
	cout<<"请输入结点元素数值，'/'表示无子树，x=";
	cin>>x;
	if(x!='/')
	{
		s=new btNode;
		s->data=x;
		s->lChild=NULL;
		s->rChild=NULL;
		if(k==1)
			p->lChild=s;     //s接到p的左孩子
		if(k==2)
			p->rChild=s;     //s接为p的右孩子
		createSubTree(s,1);  //递归创建s的左子树
		createSubTree(s,2);  //递归创建s的右子树
	}
}

//键盘交互创建二叉树主控函数
void BiTreeClass::createBTConsole(btNode *&T)
{
	btNode *p;
	elementType x;
	p=NULL;
	cout<<"请按先序序列输入二叉树结点，（‘/’表示无子树）:"<<endl;
	cout<<"请输入结点元素数值，'/'表示无子树，x=";
	cin>>x;
	if(x=='/')
	{
		T=NULL;
		return;    //空树，退出
	}
	T=new btNode;
	T->data=x;
	T->lChild=NULL;
	T->rChild=NULL;
	p=T;
	(void)p;

	createSubTree(T,1);    //创建根结点的左子树
	createSubTree(T,2);    //创建根结点的右子树
}
//键盘交互创建二叉树开始-------------------------------------------------------------------------

//键盘交互完全二叉树方式创建二叉树开始-------------------------------------------------------------------------
void BiTreeClass::getCompleteArr(elementType *arr, int &num)
{
	    //完全二叉树顺序存储方式创建二叉链表结构二叉树
	    //缺少的结点数值用'/'代替
	    //用'#'结束结点输入
	    //arr为结点数组
	    //num返回实际结点数
	elementType x;
	int i=1;   //arr[0]单元不用
	num=0;
	cout<<"请按完全二叉树方式输入二叉树结点，‘/’表示缺少结点，'#'结束输入。"<<endl;
	cout<<"请输入结点元素数值，'/'表示缺少结点，'#'结束输入，x=";
	cin>>x;
	while(x!='#' && i<NODENUM)
	{
		*(arr+i)=x;
		i++;
		num++;

		cin>>x;
	}
}

void BiTreeClass::createBtArr(btNode* &T, elementType* InArr, int i, int n)
{
	//T--为根结点指针
	//InArr--为按完全二叉树存储的树的结点数组
	//i--当前结点序号
	//n--二叉树结点总数
	if(i>n)
	{
		T=NULL;
		return;
	}
	if(InArr[i]!='/')       //有效数据创建结点
	{
		T=new btNode;       //创建根结点
		T->data=InArr[i];   //结点赋值
		T->lChild=NULL;
		T->rChild=NULL;
	}
	else
	{
		T=NULL;
		return;
	}
	createBtArr(T->lChild, InArr, 2*i, n);    //递归创建T的左子树
	createBtArr(T->rChild, InArr, 2*i+1, n);  //递归创建T的右子树
}

//键盘交互完全二叉树方式创建二叉树结束-------------------------------------------------------------------------


//数据文件创建二叉树开始-------------------------------------------------------------------------
//********************** 从数据文件创建二叉树 ***********************//
//* 分两步完成：第一步将数据从文本文件读入数组                      *//
//* 第二步从数组递归创建二叉树                                      *//
//* 两步由2个函数完成                                               *//
//*******************************************************************//

//从文本文件数据读入到数组中，同时返回实际结点数量
bool BiTreeClass::ReadFileToArray(char fileName[], char strLine[NODENUM][3], int & nArrLen)
{
	//读文本文件数据到数组，返回数组及其长度
	FILE* pFile;      //定义二叉树的文件指针
	char str[1000];   //存放读出一行文本的字符串
	char strTemp[10]; //判断是否注释行

	pFile=fopen(fileName,"r");
	if(!pFile)
	{
		cout<<"错误：文件"<<fileName<<"打开失败。"<<endl;
		return false;
	}

	while(fgets(str,1000,pFile)!=NULL)  //跳过空行和注释行
	{
		   //删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')               //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		strTemp[2]='\0';
		if(strstr(strTemp,"//")!=NULL)  //跳过注释行
			continue;
		else                            //非注释行、非空行，跳出循环
			break;
	}
           //循环结束，str中应该已经是二叉树数据标识"BinaryTree"，判断文件格式
	if(strstr(str,"BinaryTree")==NULL)
	{
		printf("错误：打开的文件格式错误！\n");
		fclose(pFile);           //关闭文件
		return false;
	}



	//nArrLen=0;
	//while(fscanf(pFile,"%c  %c  %c\n",&strLine[nArrLen][0],&strLine[nArrLen][1],&strLine[nArrLen][2])!=EOF)
	//{
		//printf("%c\n",strLine[nArrLen][0]);
	//	nArrLen++;
	//}

	nArrLen=0;     //数组行号初始化为0
	while(fgets(str,1000,pFile)!=NULL)
	{
		    //删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		strTemp[2]='\0';
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;

		char* token=strtok(str," \t\r\n");   //以空格为分隔符，分割一行数据
		if(token==NULL)  //分割为空串，失败退出
		{
			printf("错误：读取二叉树结点数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}

		strLine[nArrLen][0]=*token;  //获取结点数据
		token = strtok( NULL, " \t\r\n");  //读取下一个子串，即此结点的左子树信息
		if(token==NULL)  //分割为空串，失败退出
		{
			printf("错误：读取二叉树结点数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}
		strLine[nArrLen][1]=*token;  //获取此结点的左子树信息数据
		token = strtok( NULL, " \t\r\n");  //读取下一个子串，即此结点的右子树信息
		if(token==NULL)  //分割为空串，失败退出
		{
			printf("错误：读取二叉树结点数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}
		strLine[nArrLen][2]=*token;  //获取此结点的右子树信息数据

		nArrLen++;  //数组行号加1
		if(nArrLen>=NODENUM)
			break;
	}

	fclose(pFile); //关闭文件
	return true;
}


//从数组创建二叉树--数组中保存的是二叉树的先序序列，及每个结点的子树信息
bool BiTreeClass::CreateBiTreeFromFile(btNode* & pBT, char strLine[NODENUM][3],int nLen, int & nRow)
{
	//strLine[NODENUM][3]--保存节点数据的二维数组
	//nLen--数组长度，即：节点个数
	//nRow--数组当前行号

	if((nRow>=nLen) || (nLen==0))
		return false;  //数据已经处理完毕，或者没有数据，退出

	//根据数组数据递归创建子树
	pBT=new btNode;
	pBT->data=strLine[nRow][0];
	pBT->lChild=NULL;
	pBT->rChild=NULL;

	int nRowNext=nRow;  //保留本次递归的行号

	if(strLine[nRowNext][1]=='1')  //当前结点有左子树，递归创建左子树，读下一行数据
	{
		nRow++;
		CreateBiTreeFromFile(pBT->lChild, strLine,nLen,nRow);
	}

	if(strLine[nRowNext][2]=='1')  //当前结点有右子树，递归创建右子树，读下一行数组
	{
		nRow++;
		CreateBiTreeFromFile(pBT->rChild, strLine,nLen,nRow);
	}

	return true;
}


//数据文件创建二叉树结束------------------------------------------------------------------------



//删除字符串、字符数组左边空格
void BiTreeClass::strLTrim(char* str)
{
	int i,j;
	int n=0;
	n=strlen(str)+1;
	for(i=0;i<n;i++)
	{
		if(str[i]!=' ')  //找到左起第一个非空格位置
			break;
	}
	    //以第一个非空格字符为手字符移动字符串
	for(j=0;j<n;j++)
	{
		str[j]=str[i];
		i++;
	}
}

/*以上内容复制的是老师文件*/
/*以下内容为我自己实现*/
//变成顺序存储
void BiTreeClass::getshunxu(btNode *T, char seqTree[], int index, int &maxIndex)
{
    if(T == NULL)
    {
        return;
    }

    //main函数中顺序存储数组长度为1000，这里防止下标越界
    if(index <= 0 || index >= 1000)
    {
        return;
    }

    //按照完全二叉树顺序存储规则保存当前结点
    seqTree[index] = T->data;

    //记录当前顺序存储数组中使用到的最大下标
    if(index > maxIndex)
    {
        maxIndex = index;
    }

    //完全二叉树顺序存储规则：左孩子为2*i，右孩子为2*i+1
    getshunxu(T->lChild, seqTree, 2 * index, maxIndex);
    getshunxu(T->rChild, seqTree, 2 * index + 1, maxIndex);
}
```

**文件：`createTree.cpp`**

```cpp
#include "createTree.h"

//初始化树
void TreeClass::initialTree(pTree &T) {
	T.n=0;   //结点数初始化为0
	csRoot=NULL;
}

//求祖先结点
bool TreeClass::getAncestor(pTree &T, elementType x) {
	int w=0;
	int p=-1;
	for(w=0; w<T.n; w++) {
		if(T.node[w].data==x)
			break;
	}
	if(w>=T.n)    //x不在树上，返回false
		return false;

	p=T.node[w].parent;     //取得x的父结点
	while(p!=-1) {
		cout<<T.node[p].data<<"\t";
		p=T.node[p].parent;     //取得w的双亲结点下标
	}
	return true;
}

//求孩子结点
void TreeClass::getChildren(pTree &T, elementType x) {
	int i,w;
	for(w=0; w<T.n; w++) { //获取x在结点数组中的下标
		if(T.node[w].data==x)
			break;
	}
	if(w>=T.n)  //x不在表中
		return;
	for(i=0; i<T.n; i++) {
		if(T.node[i].parent==w)   //找到子结点，打印
			cout<<T.node[i].data<<"\t";
	}
	cout<<endl;
}

//先序遍历
int TreeClass::firstChild(pTree &T,int v) {  //搜索下标为v的结点的第一个孩子结点下标
	int w;
	if(v==-1)
		return -1;

	for(w=0; w<T.n; w++) {
		if(T.node[w].parent==v)
			return w;
	}
	return -1;
}

int TreeClass::nextSibling(pTree &T,int v,int w) { //搜索v的下标位于w之后的下一个孩子结点下标
	int i;
	for(i=w+1; i<T.n; i++)
		if(T.node[i].parent==v)
			return i;
	return -1;
}

void TreeClass::preOrder(pTree &T,int v) {
	int w;
	if(v<0 || v>=T.n)
		return;
	cout<<T.node[v].data<<"\t";

	w=firstChild(T,v);
	while(w!=-1) {
		preOrder(T,w);
		w=nextSibling(T,v,w);
	}
}

void TreeClass::preTraverse(pTree &T) {
	int i;
	int visited[MAXLEN];
	for(i=0; i<T.n; i++) {
		visited[i]=0;
	}
	//搜索根结点，可能是森林，有多个根结点
	for(i=0; i<T.n; i++) {
		if(T.node[i].parent==-1)
			preOrder(T,i);
	}
}

void TreeClass::postOrder(pTree &T,int v) {
	int w;
	if(v<0 || v>=T.n)
		return;
	w=firstChild(T,v);
	while(w!=-1) {
		postOrder(T,w);
		w=nextSibling(T,v,w);
	}
	cout<<T.node[v].data<<"\t";   //访问根结点
}

void TreeClass::postTraverse(pTree &T) {
	int i;
	int visited[MAXLEN];
	for(i=0; i<T.n; i++) {
		visited[i]=0;
	}
	//搜索根结点，可能是森林，有多个根结点
	for(i=0; i<T.n; i++) {
		if(T.node[i].parent==-1)
			postOrder(T,i);
	}
}

//打印树
void TreeClass::printTree(pTree &T) {
	int i;
	cout<<"下标\t结点\t双亲"<<endl;
	for(i=0; i<T.n; i++)
		cout<<i<<"\t"<<T.node[i].data<<"\t"<<T.node[i].parent<<endl;
}

//双亲表示定义、算法结束---------------------------------------------------------------

//删除字符串、字符数组左边空格
void TreeClass::strLTrim(char* str) {
	int i,j;
	int n=0;
	n=strlen(str)+1;
	for(i=0; i<n; i++) {
		if(str[i]!=' ')  //找到左起第一个非空格位置
			break;
	}
	//以第一个非空格字符为手字符移动字符串
	for(j=0; j<n; j++) {
		str[j]=str[i];
		i++;
	}
}


//****************** 文件创建双亲表示的树（森林）********************//
//* 函数功能：从文本文件创建双亲表示的图                            *//
//* 入口参数  char fileName[]，数据文件名                           *//
//* 出口参数：pTree &T，即创建的树                                  *//
//* 返 回 值：bool，true创建成功；false创建失败                     *//
//* 函 数 名：CreateTreeFromFile(char fileName[], pTree &T)         *//
//* 备注：本函数使用的数据文件格式以边（父子对）为基本数据          *//
//*******************************************************************//
int TreeClass::CreateTreeFromFile(char fileName[], pTree &T) {
	FILE* pFile;     //定义顺序表的文件指针
	char str[1000];  //存放读出一行文本的字符串
	char strTemp[10]; //判断是否注释行

	int i=0,j=0;
	(void)i;
	(void)j;

	pFile=fopen(fileName,"r");
	if(!pFile) {
		printf("错误：文件%s打开失败。\n",fileName);
		return false;
	}

	while(fgets(str,1000,pFile)!=NULL) { //跳过空行和注释行
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		strTemp[2]='\0';
		if(strstr(strTemp,"//")!=NULL)  //跳过注释行
			continue;
		else  //非注释行、非空行，跳出循环
			break;
	}

	//循环结束，str中应该已经是文件标识，判断文件格式
	if(strstr(str,"Tree or Forest")==NULL) {
		printf("错误：打开的文件格式错误！\n");
		fclose(pFile); //关闭文件
		return false;
	}


	//读取结点数据，到str。跳过空行
	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		strTemp[2]='\0';
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;
		else  //非空行，也非注释行，即图的顶点元素行
			break;
	}

	//结点数据存入树的结点数组
	char* token=strtok(str," \t\r\n");
	int nNum=0;
	while(token!=NULL && nNum<MAXLEN) {
		T.node[nNum].data=*token;
		T.node[nNum].parent=-1;       //父结点指针初始化为-1

		token = strtok( NULL, " \t\r\n");

		nNum++;
	}

	//循环读取边（父子队）数据
	int nP;  //父结点数组下标
	int nC;  //子结点数组下标

	elementType Nf,Ns; //父子结点对的两个结点
	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		strTemp[2]='\0';
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;

		char* token=strtok(str," \t\r\n");  //以空格为分隔符，分割一行数据，写入邻接矩阵

		if(token==NULL) { //分割为空串，失败退出
			printf("错误：读取树的边数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}
		Nf=*token;  //获取父结点

		token = strtok( NULL, " \t\r\n");  //读取下一个子串，即子结点
		if(token==NULL) { //分割为空串，失败退出
			printf("错误：读取树的边数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}

		Ns=*token;  //获取边的第二个结点（子结点）
		//取得父结点下标
		for(nP=0; nP<nNum; nP++) {
			if(T.node[nP].data==Nf)  //从顶点列表找到第一个顶点的编号
				break;
		}
		//获取子结点的数组下标
		for(nC=0; nC<nNum; nC++) {
			if(T.node[nC].data==Ns)  //从顶点列表找到第二个顶点的编号
				break;
		}

		if(nP<nNum && nC<nNum)
			T.node[nC].parent=nP;        //nC的父结点的下标为nP
	}

	T.n=nNum;  //树的结点数，即顶点数组的实际大小

	fclose(pFile); //关闭文件
	return true;
}

//搜索双亲表示中，下标w的下一个兄弟结点，返回兄弟结点的下标
int TreeClass::next(pTree T,int w) {
	int i;
	for(i=w+1; i<T.n; i++) {
		if(T.node[w].parent==T.node[i].parent)
			return i;
	}
	return -1;
}

//递归创建一棵孩子兄弟链表表示的树
void TreeClass::create(csNode *&T,pTree &T1,int v) {
	int w;
	if(v<0 || v>=T1.n) {
		T=NULL;
		return;
	}
	T=new csNode;
	T->data=T1.node[v].data;
	T->firstChild=NULL;
	T->nextSibling=NULL;
	w=firstChild(T1,v);  //搜索v的第一个孩子结点
	if(w!=-1) {
		create(T->firstChild,T1,w);
	}

	w=next(T1,v);       //搜索v的下一个兄弟结点
	if(w!=-1) {
		create(T->nextSibling,T1,w);
	}
}

//从双亲表示的树（森林）创建孩子兄弟链表表示的树（森林）
void TreeClass::createCsTree(csNode *&T,pTree T1) {
	int i;
	T=NULL;
	//搜索T1的第一个根结点
	for(i=0; i<T1.n; i++) {
		if(T1.node[i].parent==-1)   //找到第一个根结点
			break;
	}
	if(i<T1.n)
		create(T,T1,i);
}

/*以上内容复制的是老师文件*/
/*以下内容为我自己实现*/
// 输出树或森林的广义表表示
void TreeClass::getlist(csNode *T) {
	csNode *p;     // 用来遍历同一层的兄弟结点

	// 当前结点为空，直接返回
	if(T == NULL) {
		return;
	}
	
	//让p指向当前树这一级的第一个结点 
	p = T;

	// 依次处理当前结点以及它的兄弟结点
	while(p != NULL) {
		// 先输出当前结点的数据
		cout << p->data;

		// 如果当前结点有孩子，则用括号输出孩子子树
		if(p->firstChild != NULL) {
			cout << "(";
			getlist(p->firstChild);
			cout << ")";
		}

		// 如果当前结点后面还有兄弟结点，用逗号隔开
		if(p->nextSibling != NULL) {
			cout << ",";
		}

		// 移动到下一个兄弟结点
		p = p->nextSibling;
	}
}
```

**文件：`read.cpp`**

```cpp
#include "read.h"
#include <iostream>

using namespace std;

//读取二叉树
//fileName：二叉树数据文件名
//bt：二叉树类对象，用来保存读取后得到的二叉链表二叉树
void read::readbt(char fileName[], BiTreeClass &bt)
{
	char strLine[NODENUM][3];    //保存文件中读取出来的二叉树结点信息
	int nArrLen;                 //实际读取到的结点数量
	int nRow;                    //递归创建二叉树时当前处理到的行号

	nArrLen = 0;
	nRow = 0;
	bt.root = NULL;

	//第一步：从文件中读取二叉树数据到数组
	if(!bt.ReadFileToArray(fileName, strLine, nArrLen))
	{
		cout << "二叉树文件读取失败。" << endl;
		return;
	}

	//第二步：根据数组递归创建二叉链表二叉树
	if(!bt.CreateBiTreeFromFile(bt.root, strLine, nArrLen, nRow))
	{
		cout << "二叉树创建失败。" << endl;
		bt.root = NULL;
		return;
	}

	cout << "二叉树读取成功。" << endl;
}

//读取普通树或者森林
//fileName：普通树或者森林数据文件名
//t：树类对象，用来保存读取后得到的双亲表示和孩子兄弟链表
void read::readt(char fileName[], TreeClass &t)
{
	int ok;    //判断普通树或者森林文件是否读取成功

	//初始化树类对象中的双亲表示和孩子兄弟链表根指针
	t.initialTree(t.parentTree);
	t.csRoot = NULL;
	ok = 0;

	//第一步：从文件中读取普通树或者森林，得到双亲表示结构
	ok = t.CreateTreeFromFile(fileName, t.parentTree);
	if(!ok)
	{
		cout << "普通树或者森林文件读取失败。" << endl;
		t.parentTree.n = 0;
		t.csRoot = NULL;
		return;
	}

	//第二步：由双亲表示结构创建孩子兄弟链表指针存储结构
	//如果文件是普通树，csRoot就是普通树根结点
	//如果文件是森林，csRoot就是森林第一棵树的根结点，后续根结点通过nextSibling连接
	t.createCsTree(t.csRoot, t.parentTree);

	cout << "普通树或者森林读取成功。" << endl;
}
```

**文件：`main.cpp`**

```cpp
#include <iostream>
#include <cstdlib>
#include "createTree.h"
#include "read.h"

using namespace std;

/*
6) 树（森林）以孩子兄弟链表存储，输出广义表表示的树（森林）。
实验测试数据基本要求：
	第一组数据：tree11.tre
	第二组数据：f20.tre
*/

int main() {
	read wenjian;
	TreeClass t1, t2;
	char fileName1[] = "tree11.tre";
	char fileName2[] = "f20.tre";

	cout << "第一组数据：tree11.tre" << endl;
	wenjian.readt(fileName1, t1);
	cout << "tree11.tre 的广义表表示为：";
	t1.getlist(t1.csRoot);
	cout << endl;

	cout << "第二组数据：f20.tre" << endl;
	wenjian.readt(fileName2, t2);
	cout << "f20.tre 的广义表表示为：";
	t2.getlist(t2.csRoot);
	cout << endl;

	system("pause");
	return 0;
}
```

## 第五次实验

### 实验题目 1：设计图类并求给定图中的边或弧数量

**文件：`grasp.h`**

```cpp
#ifndef grasp_h
#define grasp_h

#include <stdio.h>
#include <stdlib.h>
#include <string.h>

//图中允许保存的最大顶点个数
const int maxvertexnum = 100;

//无穷大，用在网的邻接矩阵中，表示两个顶点之间没有边或弧
const int INF = 10000;

//顶点元素类型
typedef char elementType;

//邻接矩阵单元类型
//普通图中一般保存 0 或 1；网中保存权值或 INF
typedef int cellType;

//边或弧的附加信息类型
//在网中表示权值，在普通图中一般保存 1
typedef int eInfoType;

//图的类型
//UDG：无向图
//UDN：无向网
//DG ：有向图
//DN ：有向网
enum GraphKind {
    UDG,
    UDN,
    DG,
    DN
};

//边链表结点，用于邻接表存储
struct EdgeNode {
	int adjVer; //邻接点编号，从 1 开始
	eInfoType eInfo;//边或弧的信息，普通图为 1，网为权值
	EdgeNode* next; //指向下一条边或弧
};

//顶点表结点，用于邻接表存储
struct VerNode {
	elementType data;    //顶点元素，例如 a、b、c
	EdgeNode* firstEdge;//指向该顶点第一条边或弧
};

//图的存储结构体
struct Graph {
	elementType Data[maxvertexnum + 1];//邻接矩阵存储时使用的顶点数组
	//邻接矩阵，保存边、弧或权值
	cellType AdjMatrix[maxvertexnum + 1][maxvertexnum + 1];
	VerNode VerList[maxvertexnum + 1];//邻接表顶点数组，每个顶点带一条边链表
	int VerNum;  //顶点个数
	int ArcNum;  //边数或弧数
	GraphKind gKind;    //图的类型
};

//图类
//本类只封装两个参考文件中给出的函数，不额外增加算法函数。
class graph {
	public:
		//删除字符串左边的空格，用于读取文件时跳过行首空格
		void strLTrim(char* str);

		//从边表格式文件创建邻接矩阵表示的图
		//文件中每一行边数据写成：起点 终点 [权值]
		bool CreateGrpFromFile(char fileName[], Graph &G);

		//从邻接矩阵格式文件创建邻接表表示的图
		//文件中边数据部分是一整块矩阵
		int CreateGrpFromFile1(char fileName[], Graph &G);

		//从边表格式文件创建邻接表表示的图
		//文件中每一行边数据写成：起点 终点 [权值]
		int CreateGraphFromFile(char fileName[], Graph &G);

		//销毁邻接表表示的图，释放动态申请的边结点空间
		void DestroyGraph(Graph &G);

		/*以上内容复制的是老师文件*/
		/*以下内容为我自己实现*/
		// 邻接表存储的图G，求图中边或弧的数目
		int getnum(Graph &G);
};

#endif
```

**文件：`grasp.cpp`**

```cpp
#include "grasp.h"

//*************************从数据文件创建图**************************//
//* 函数功能：从文本文件创建邻接矩阵表示的图                        *//
//* 入口参数  char fileName[]，文件名                               *//
//* 出口参数：                                                      *//
//* 返 回 值：bool，true创建成功；false创建失败                     *//
//* 函 数 名：CreateGrpFromFile(char fileName[])                  *//
//*******************************************************************//
bool graph::CreateGrpFromFile(char fileName[], Graph &G) {
	FILE* pFile;      //定义顺序表的文件指针
	char str[1000];   //存放读出一行文本的字符串
	char strTemp[10]; //判断是否注释行

	cellType  eWeight;     //边的信息，常为边的权值
	GraphKind GrpType;  //图类型枚举变量

	pFile=fopen(fileName,"r");
	if(!pFile) {

		printf("错误：文件%s打开失败。\n",fileName);
		return false;
	}

	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		if(strstr(strTemp,"//")!=NULL)  //跳过注释行
			continue;
		else  //非注释行、非空行，跳出循环
			break;
	}

	//循环结束，str中应该已经是文件标识，判断文件格式
	if(strstr(str,"Graph")==NULL) {
		printf("错误：打开的文件格式错误！\n");
		fclose(pFile); //关闭文件
		return false;
	}

	//读取图的类型，跳过空行
	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;
		else  //非空行，也非注释行，即图的类型标识
			break;
	}

	//设置图的类型
	if(strstr(str,"UDG"))
		GrpType=UDG;  //无向图
	else if(strstr(str,"UDN"))
		GrpType=UDN;  //无向网
	else if(strstr(str,"DG"))
		GrpType=DG;   //有向图
	else if(strstr(str,"DN"))
		GrpType=DN;   //有向网
	else {
		printf("错误：读取图的类型标记失败！\n");
		fclose(pFile); //关闭文件
		return false;
	}

	//读取顶点元素，到str。跳过空行
	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;
		else  //非空行，也非注释行，即图的顶点元素行
			break;
	}

	//顶点数据放入图的顶点数组
	char* token=strtok(str," ");
	int nNum=1;
	while(token!=NULL) {
		G.Data[nNum]=*token; // atoi(token);	//顶点数据转换为整数，若为字符则不需转换
		token = strtok( NULL, " ");
		nNum++;
	}
	nNum--;   //顶点数

	//图的邻接矩阵初始化
	int nRow=1;  //矩阵行下标，从1开始
	int nCol=1;  //矩阵列下标，从1开始
	if(GrpType==UDG || GrpType==DG) {
		for(nRow=1; nRow<=nNum; nRow++)
			for(nCol=1; nCol<=nNum; nCol++)
				G.AdjMatrix[nRow][nCol]=0;
	} else {
		for(nRow=1; nRow<=nNum; nRow++)
			for(nCol=1; nCol<=nNum; nCol++)
				G.AdjMatrix[nRow][nCol]=INF;  //INF表示无穷大
	}

	//循环读取边的数据到邻接矩阵

	int edgeNum=0;  //边的数量
	elementType Nf,Ns; //边或弧的2个相邻顶点
	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;

		char* token=strtok(str," ");  //以空格为分隔符，分割一行数据，写入邻接矩阵

		if(token==NULL) { //分割为空串，失败退出
			printf("错误：读取图的边数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}
		Nf=*token;  //获取边的第一个顶点

		token = strtok( NULL, " ");  //读取下一个子串，即第二个顶点
		if(token==NULL) { //分割为空串，失败退出
			printf("错误：读取图的边数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}

		Ns=*token;  //获取边的第二个顶点
		//从第一个顶点获取行号
		for(nRow=1; nRow<=nNum; nRow++) {
			if(G.Data[nRow]==Nf)  //从顶点列表找到第一个顶点的编号
				break;
		}
		//从第二个顶点获取列号
		for(nCol=1; nCol<=nNum; nCol++) {
			if(G.Data[nCol]==Ns)  //从顶点列表找到第二个顶点的编号
				break;
		}

		//如果为网，读取权值
		if(GrpType==UDN || GrpType==DN) {
			token = strtok( NULL, " ");  //读取下一个子串，即边的附加信息，常为边的权重
			if(token==NULL) { //分割为空串，失败退出
				printf("错误：读取图的边数据失败！\n");
				fclose(pFile); //关闭文件
				return false;
			}
			eWeight=atoi(token);  //取得边的附加信息
		}
		if(GrpType==UDN || GrpType==DN)  //如果为网，邻接矩阵中对应的边设置权值，否则置为1
			G.AdjMatrix[nRow][nCol]=eWeight;
		else
			G.AdjMatrix[nRow][nCol]=1;  //atoi(token);	//字符串转为整数

		edgeNum++;   //边数加1
	}

	G.VerNum=nNum;  //图的顶点数
	if(GrpType==UDG || GrpType==UDN)
		G.ArcNum=edgeNum / 2;  //无向图或网的边数等于统计的数字除2
	else
		G.ArcNum=edgeNum;

	G.gKind=GrpType;  //图的类型

	fclose(pFile); //关闭文件
	return true;
}

//删除字符串、字符数组左边空格
void graph::strLTrim(char* str) {
	int i,j;
	int n=0;
	n=strlen(str)+1;
	for(i=0; i<n; i++) {
		if(str[i]!=' ')  //找到左起第一个非空格位置
			break;
	}
	//以第一个非空格字符为手字符移动字符串
	for(j=0; j<n; j++) {
		str[j]=str[i];
		i++;
	}
}

//***************************2 文件创建图****************************//
//* 函数功能：从文本文件创建邻接矩阵表示的图                        *//
//* 入口参数  char fileName[]，文件名                               *//
//* 出口参数：Graph &G，即创建的图                                  *//
//* 返 回 值：bool，true创建成功；false创建失败                     *//
//* 函 数 名：CreateGrpFromFile(char fileName[], Graph &G)          *//
//* 备    注：本函数使用的数据文件以邻接矩阵为输入数据              *//
//*******************************************************************//
int graph::CreateGrpFromFile1(char fileName[], Graph &G) {
	FILE* pFile;     //定义顺序表的文件指针
	char str[1000];  //存放读出一行文本的字符串
	char strTemp[10]; //判断是否注释行
	char* ss;
	int i=0,j=0;
	int edgeNum=0;  //边的数量

	GraphKind graphType;  //图类型枚举变量

	pFile=fopen(fileName,"r");
	if(!pFile) {
		printf("错误：文件%s打开失败。\n",fileName);
		return false;
	}

	ss=fgets(str,1000,pFile);
	strncpy(strTemp,str,2);
	while((ss!=NULL) && (strstr(strTemp,"//")!=NULL) ) { //跳过注释行
		ss=fgets(str,1000,pFile);
		strncpy(strTemp,str,2);
		//cout<<strTemp<<endl;
	}
	//循环结束，str中应该已经是文件标识，判断文件格式
	//cout<<str<<endl;
	if(strstr(str,"Graph")==NULL) {
		printf("错误：打开的文件格式错误！\n");
		fclose(pFile); //关闭文件
		return false;
	}
	//读取图的类型
	if(fgets(str,1000,pFile)==NULL) {
		printf("错误：读取图的类型标记失败！\n");
		fclose(pFile); //关闭文件
		return false;
	}
	//设置图的类型
	if(strstr(str,"UDG"))
		graphType=UDG;  //无向图
	else if(strstr(str,"UDN"))
		graphType=UDN;  //无向网
	else if(strstr(str,"DG"))
		graphType=DG;   //有向图
	else if(strstr(str,"DN"))
		graphType=DN;   //有向网
	else {
		printf("错误：读取图的类型标记失败！\n");
		fclose(pFile); //关闭文件
		return false;
	}

	//读取顶点元素，到str
	if(fgets(str,1000,pFile)==NULL) {
		printf("错误：读取图的顶点元素失败！\n");
		fclose(pFile); //关闭文件
		return false;
	}


	//顶点数据放入图的顶点数组
	char* token=strtok(str," ");
	int nNum=1;
	while(token!=NULL) {
		G.VerList[nNum].data=*token;
		G.VerList[nNum].firstEdge=NULL;
		//p=NULL;
		//eR=G.VerList[i].firstEdge;
		token = strtok( NULL, " ");
		nNum++;
	}

	//循环读取邻接矩阵数据
	int nRow=1;		//矩阵行下标
	int nCol=1;		//矩阵列下标
	EdgeNode* eR;	//边链表尾指针
	EdgeNode* p;

	while(fgets(str,1000,pFile)!=NULL) {
		eR=NULL;
		p=NULL;
		nCol=1;  //列号设为0，一行重新开始
		char* token=strtok(str," ");  //以空格为分隔符，分割一行数据，写入邻接矩阵
		while(token!=NULL) {
			if(atoi(token)>=1 && atoi(token)<INF) { //考虑到网
				p=new EdgeNode;  //申请一个边链表结点
				p->adjVer=nCol;   //顶点的编号，从1开始
				p->eInfo=atoi(token);  //有权图保存权值，无权图为1
				p->next=NULL;
				if(G.VerList[nRow].firstEdge==NULL) {
					G.VerList[nRow].firstEdge=p;
					eR=p;
				} else {
					eR->next=p;
					eR=p;  //新的尾指针
				}
				edgeNum++;   //边数加1
			}
			token = strtok( NULL, " ");  //读取下一个子串
			nCol++;
		}
		nRow++; //一行数据处理完毕
	}

	G.VerNum=nNum;  //图的顶点数
	if(graphType==UDG || graphType==UDN)
		G.ArcNum=edgeNum / 2;  //无向图或网的边数等于统计的数字除2
	else
		G.ArcNum=edgeNum;

	G.gKind=graphType;  //图的类型

	fclose(pFile); //关闭文件
	return true;
}

//***************************3 文件创建图****************************//
//* 函数功能：从文本文件创建邻接矩阵表示的图                        *//
//* 入口参数  char fileName[]，文件名                               *//
//* 出口参数：Graph &G，即创建的图                                  *//
//* 返 回 值：bool，true创建成功；false创建失败                     *//
//* 函 数 名：CreateGraphUDFromFile(char fileName[], Graph &G)      *//
//* 备注：本函数使用的数据文件格式以边（顶点对）为基本数据          *//
//*******************************************************************//
int graph::CreateGraphFromFile(char fileName[], Graph &G) {
	FILE* pFile;			//定义顺序表的文件指针
	char str[1000];			//存放读出一行文本的字符串
	char strTemp[10];		//判断是否注释行

	int i=0,j=0;
	int edgeNum=0;			//边的数量

	eInfoType eWeight;		//边的信息，常为边的权值
	GraphKind graphType;	//图类型枚举变量

	pFile=fopen(fileName,"r");
	if(!pFile) {
		printf("错误：文件%s打开失败。\n",fileName);
		return false;
	}

	while(fgets(str,1000,pFile)!=NULL) { //跳过空行和注释行
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		if(strstr(strTemp,"//")!=NULL)  //跳过注释行
			continue;
		else	 //非注释行、非空行，跳出循环
			break;
	}

	//循环结束，str中应该已经是文件标识，判断文件格式
	if(strstr(str,"Graph")==NULL) {
		printf("错误：打开的文件格式错误！\n");
		fclose(pFile); //关闭文件
		return false;
	}

	//读取图的类型，跳过空行及注释行
	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;
		else  //非空行，也非注释行，即图的类型标识
			break;

	}

	//设置图的类型
	if(strstr(str,"UDG"))
		graphType=UDG;  //无向图
	else if(strstr(str,"UDN"))
		graphType=UDN;  //无向网
	else if(strstr(str,"DG"))
		graphType=DG;   //有向图
	else if(strstr(str,"DN"))
		graphType=DN;   //有向网
	else {
		printf("错误：读取图的类型标记失败！\n");
		fclose(pFile); //关闭文件
		return false;
	}


	//读取顶点元素，到str。跳过空行
	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;
		else  //非空行，也非注释行，即图的顶点元素行
			break;
	}

	//顶点数据放入图的顶点数组
	char* token=strtok(str," ");
	int nNum=0;
	while(token!=NULL) {
		G.VerList[nNum+1].data=*token;
		G.VerList[nNum+1].firstEdge=NULL;
		//p=NULL;
		//eR=G.VerList[i].firstEdge;
		token = strtok( NULL, " ");
		nNum++;
	}

	//循环读取边（顶点对）数据
	int nRow=1;  //矩阵行下标
	int nCol=1;  //矩阵列下标
	EdgeNode* eR;  //边链表尾指针
	EdgeNode* p;

	elementType Nf,Ns; //边或弧的2个相邻顶点
	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;

		//nCol=0;  //列号设为0，一行重新开始
		char* token=strtok(str," ");  //以空格为分隔符，分割一行数据，写入邻接矩阵

		if(token==NULL) { //分割为空串，失败退出
			printf("错误：读取图的边数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}
		Nf=*token;  //获取边的第一个顶点

		token = strtok( NULL, " ");  //读取下一个子串，即第二个顶点
		if(token==NULL) { //分割为空串，失败退出
			printf("错误：读取图的边数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}

		Ns=*token;  //获取边的第二个顶点
		//从第一个顶点获取行号
		for(nRow=1; nRow<=nNum; nRow++) {
			if(G.VerList[nRow].data==Nf)  //从顶点列表找到第一个顶点的编号
				break;
		}
		//从第二个顶点获取列号
		for(nCol=1; nCol<=nNum; nCol++) {
			if(G.VerList[nCol].data==Ns)  //从顶点列表找到第二个顶点的编号
				break;
		}

		//如果为网，读取权值
		if(graphType==UDN || graphType==DN) {
			token = strtok( NULL, " ");  //读取下一个子串，即边的附加信息，常为边的权重
			if(token==NULL) { //分割为空串，失败退出
				printf("错误：读取图的边数据失败！\n");
				fclose(pFile); //关闭文件
				return false;
			}
			eWeight=atoi(token);  //取得边的附加信息
		}


		eR=G.VerList[nRow].firstEdge;
		while(eR!=NULL && eR->next!=NULL) {
			eR=eR->next;  //后移边链表指针，直至尾节点
		}

		p=new EdgeNode;  //申请一个边链表结点
		p->adjVer=nCol;   //顶点的编号，从1开始
		if(graphType==UDN || graphType==DN) //边的附加信息，对有权图保存权值，无权图为1
			p->eInfo=eWeight;
		else
			p->eInfo=1;
		p->next=NULL;

		if(G.VerList[nRow].firstEdge==NULL) {
			G.VerList[nRow].firstEdge=p;
			eR=p;
		} else {
			eR->next=p;
			eR=p;  //新的尾指针
		}

		edgeNum++;   //边数加1
	}



	G.VerNum=nNum;  //图的顶点数
	if(graphType==UDG || graphType==UDN)
		G.ArcNum=edgeNum / 2;  //无向图或网的边数等于统计的数字除2
	else
		G.ArcNum=edgeNum;

	G.gKind=graphType;  //图的类型

	fclose(pFile); //关闭文件
	return true;
}

//销毁图
void graph::DestroyGraph(Graph &G) {
	EdgeNode *p,*u;
	int vID;
	for(vID=1; vID<=G.VerNum; vID++) { //循环删除每个顶点的边链表
		p=G.VerList[vID].firstEdge;
		G.VerList[vID].firstEdge=NULL;
		while(p) { //循环删除当前顶点所有的关联边
			u=p->next;  //u指向下一个边结点
			delete(p);  //删除当前边结点
			p=u;
		}
	}
	p=NULL;
	u=NULL;
	G.VerNum=-1;  //编辑图已经销毁
}


/*以上内容复制的是老师文件*/
/*以下内容为我自己实现*/
// 邻接表存储的图G，求图中边或弧的数目
int graph::getnum(Graph &G) {
	int count = 0; // 统计边结点个数
	int i; // 顶点下标
	EdgeNode *p; // 边链表指针

	// 依次遍历每一个顶点的边链表
	for(i = 1; i <= G.VerNum; i++) {
		p = G.VerList[i].firstEdge;

		// 统计当前顶点边链表中的边结点个数
		while(p != NULL) {
			count++;
			p = p->next;
		}
	}

	// 无向图或无向网中，每条边在邻接表中存储了两次，所以需要除以2
	if(G.gKind == UDG || G.gKind == UDN) {
		count = count / 2;
	}

	// 有向图或有向网中，每条弧只存储一次，直接返回
	return count;
}
```

**文件：`main.cpp`**

```cpp
#include <iostream>
#include <cstdlib>
#include "grasp.h"

using namespace std;

/*
<1> 设计一个无向图的类，并基于此图类实现以下功能： 
（1）求给定图中边的个数；
*/

int main() {
	graph gtool;
	Graph G;
	char fileName1[] = "udg8.grp";
	char fileName2[] = "dg6.grp";
	char fileName3[] = "newgrasp.grp";
	int num;

	cout << "第一组数据：udg8.grp" << endl;
	if(gtool.CreateGraphFromFile(fileName1, G)) {
		num = gtool.getnum(G);
		cout << "图中边或弧的数目为：" << num << endl;
		gtool.DestroyGraph(G);
	}
	cout << endl;

	cout << "第二组数据：dg6.grp" << endl;
	if(gtool.CreateGraphFromFile(fileName2, G)) {
		num = gtool.getnum(G);
		cout << "图中边或弧的数目为：" << num << endl;
		gtool.DestroyGraph(G);
	}
	cout << endl;

	cout << "第三组数据：newgrasp.grp" << endl;
	if(gtool.CreateGraphFromFile(fileName3, G)) {
		num = gtool.getnum(G);
		cout << "图中边或弧的数目为：" << num << endl;
		gtool.DestroyGraph(G);
	}
	cout << endl;

	system("pause");
	return 0;
}
```

### 实验题目 2：判断给定无向图是否为一棵树

**文件：`grasp.h`**

```cpp
#ifndef grasp_h
#define grasp_h

#include <stdio.h>
#include <stdlib.h>
#include <string.h>

//图中允许保存的最大顶点个数
const int maxvertexnum = 100;

//无穷大，用在网的邻接矩阵中，表示两个顶点之间没有边或弧
const int INF = 10000;

//顶点元素类型
typedef char elementType;

//邻接矩阵单元类型
//普通图中一般保存 0 或 1；网中保存权值或 INF
typedef int cellType;

//边或弧的附加信息类型
//在网中表示权值，在普通图中一般保存 1
typedef int eInfoType;

//图的类型
//UDG：无向图
//UDN：无向网
//DG ：有向图
//DN ：有向网
enum GraphKind {
    UDG,
    UDN,
    DG,
    DN
};

//边链表结点，用于邻接表存储
struct EdgeNode {
	int adjVer; //邻接点编号，从 1 开始
	eInfoType eInfo;//边或弧的信息，普通图为 1，网为权值
	EdgeNode* next; //指向下一条边或弧
};

//顶点表结点，用于邻接表存储
struct VerNode {
	elementType data;    //顶点元素，例如 a、b、c
	EdgeNode* firstEdge;//指向该顶点第一条边或弧
};

//图的存储结构体
struct Graph {
	elementType Data[maxvertexnum + 1];//邻接矩阵存储时使用的顶点数组
	//邻接矩阵，保存边、弧或权值
	cellType AdjMatrix[maxvertexnum + 1][maxvertexnum + 1];
	VerNode VerList[maxvertexnum + 1];//邻接表顶点数组，每个顶点带一条边链表
	int VerNum;  //顶点个数
	int ArcNum;  //边数或弧数
	GraphKind gKind;    //图的类型
};

//图类
//本类只封装两个参考文件中给出的函数，不额外增加算法函数。
class graph {
	public:
		//删除字符串左边的空格，用于读取文件时跳过行首空格
		void strLTrim(char* str);

		//从边表格式文件创建邻接矩阵表示的图
		//文件中每一行边数据写成：起点 终点 [权值]
		bool CreateGrpFromFile(char fileName[], Graph &G);

		//从邻接矩阵格式文件创建邻接表表示的图
		//文件中边数据部分是一整块矩阵
		int CreateGrpFromFile1(char fileName[], Graph &G);

		//从边表格式文件创建邻接表表示的图
		//文件中每一行边数据写成：起点 终点 [权值]
		int CreateGraphFromFile(char fileName[], Graph &G);

		//销毁邻接表表示的图，释放动态申请的边结点空间
		void DestroyGraph(Graph &G);

		/*以上内容复制的是老师文件*/
		/*以下内容为我自己实现*/
		// 判断无向图是否是一棵树
		bool panduan_tree(Graph &G);
};

#endif
```

**文件：`grasp.cpp`**

```cpp
#include <iostream>
#include <cstdlib>
#include "grasp.h"

using namespace std;

//*************************从数据文件创建图**************************//
//* 函数功能：从文本文件创建邻接矩阵表示的图                        *//
//* 入口参数  char fileName[]，文件名                               *//
//* 出口参数：                                                      *//
//* 返 回 值：bool，true创建成功；false创建失败                     *//
//* 函 数 名：CreateGrpFromFile(char fileName[])                  *//
//*******************************************************************//
bool graph::CreateGrpFromFile(char fileName[], Graph &G) {
	FILE* pFile;      //定义顺序表的文件指针
	char str[1000];   //存放读出一行文本的字符串
	char strTemp[10]; //判断是否注释行

	cellType  eWeight;     //边的信息，常为边的权值
	GraphKind GrpType;  //图类型枚举变量

	pFile=fopen(fileName,"r");
	if(!pFile) {

		printf("错误：文件%s打开失败。\n",fileName);
		return false;
	}

	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		if(strstr(strTemp,"//")!=NULL)  //跳过注释行
			continue;
		else  //非注释行、非空行，跳出循环
			break;
	}

	//循环结束，str中应该已经是文件标识，判断文件格式
	if(strstr(str,"Graph")==NULL) {
		printf("错误：打开的文件格式错误！\n");
		fclose(pFile); //关闭文件
		return false;
	}

	//读取图的类型，跳过空行
	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;
		else  //非空行，也非注释行，即图的类型标识
			break;
	}

	//设置图的类型
	if(strstr(str,"UDG"))
		GrpType=UDG;  //无向图
	else if(strstr(str,"UDN"))
		GrpType=UDN;  //无向网
	else if(strstr(str,"DG"))
		GrpType=DG;   //有向图
	else if(strstr(str,"DN"))
		GrpType=DN;   //有向网
	else {
		printf("错误：读取图的类型标记失败！\n");
		fclose(pFile); //关闭文件
		return false;
	}

	//读取顶点元素，到str。跳过空行
	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;
		else  //非空行，也非注释行，即图的顶点元素行
			break;
	}

	//顶点数据放入图的顶点数组
	char* token=strtok(str," ");
	int nNum=1;
	while(token!=NULL) {
		G.Data[nNum]=*token; // atoi(token);	//顶点数据转换为整数，若为字符则不需转换
		token = strtok( NULL, " ");
		nNum++;
	}
	nNum--;   //顶点数

	//图的邻接矩阵初始化
	int nRow=1;  //矩阵行下标，从1开始
	int nCol=1;  //矩阵列下标，从1开始
	if(GrpType==UDG || GrpType==DG) {
		for(nRow=1; nRow<=nNum; nRow++)
			for(nCol=1; nCol<=nNum; nCol++)
				G.AdjMatrix[nRow][nCol]=0;
	} else {
		for(nRow=1; nRow<=nNum; nRow++)
			for(nCol=1; nCol<=nNum; nCol++)
				G.AdjMatrix[nRow][nCol]=INF;  //INF表示无穷大
	}

	//循环读取边的数据到邻接矩阵

	int edgeNum=0;  //边的数量
	elementType Nf,Ns; //边或弧的2个相邻顶点
	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;

		char* token=strtok(str," ");  //以空格为分隔符，分割一行数据，写入邻接矩阵

		if(token==NULL) { //分割为空串，失败退出
			printf("错误：读取图的边数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}
		Nf=*token;  //获取边的第一个顶点

		token = strtok( NULL, " ");  //读取下一个子串，即第二个顶点
		if(token==NULL) { //分割为空串，失败退出
			printf("错误：读取图的边数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}

		Ns=*token;  //获取边的第二个顶点
		//从第一个顶点获取行号
		for(nRow=1; nRow<=nNum; nRow++) {
			if(G.Data[nRow]==Nf)  //从顶点列表找到第一个顶点的编号
				break;
		}
		//从第二个顶点获取列号
		for(nCol=1; nCol<=nNum; nCol++) {
			if(G.Data[nCol]==Ns)  //从顶点列表找到第二个顶点的编号
				break;
		}

		//如果为网，读取权值
		if(GrpType==UDN || GrpType==DN) {
			token = strtok( NULL, " ");  //读取下一个子串，即边的附加信息，常为边的权重
			if(token==NULL) { //分割为空串，失败退出
				printf("错误：读取图的边数据失败！\n");
				fclose(pFile); //关闭文件
				return false;
			}
			eWeight=atoi(token);  //取得边的附加信息
		}
		if(GrpType==UDN || GrpType==DN)  //如果为网，邻接矩阵中对应的边设置权值，否则置为1
			G.AdjMatrix[nRow][nCol]=eWeight;
		else
			G.AdjMatrix[nRow][nCol]=1;  //atoi(token);	//字符串转为整数

		edgeNum++;   //边数加1
	}

	G.VerNum=nNum;  //图的顶点数
	if(GrpType==UDG || GrpType==UDN)
		G.ArcNum=edgeNum / 2;  //无向图或网的边数等于统计的数字除2
	else
		G.ArcNum=edgeNum;

	G.gKind=GrpType;  //图的类型

	fclose(pFile); //关闭文件
	return true;
}

//删除字符串、字符数组左边空格
void graph::strLTrim(char* str) {
	int i,j;
	int n=0;
	n=strlen(str)+1;
	for(i=0; i<n; i++) {
		if(str[i]!=' ')  //找到左起第一个非空格位置
			break;
	}
	//以第一个非空格字符为手字符移动字符串
	for(j=0; j<n; j++) {
		str[j]=str[i];
		i++;
	}
}

//***************************2 文件创建图****************************//
//* 函数功能：从文本文件创建邻接矩阵表示的图                        *//
//* 入口参数  char fileName[]，文件名                               *//
//* 出口参数：Graph &G，即创建的图                                  *//
//* 返 回 值：bool，true创建成功；false创建失败                     *//
//* 函 数 名：CreateGrpFromFile(char fileName[], Graph &G)          *//
//* 备    注：本函数使用的数据文件以邻接矩阵为输入数据              *//
//*******************************************************************//
int graph::CreateGrpFromFile1(char fileName[], Graph &G) {
	FILE* pFile;     //定义顺序表的文件指针
	char str[1000];  //存放读出一行文本的字符串
	char strTemp[10]; //判断是否注释行
	char* ss;
	int i=0,j=0;
	int edgeNum=0;  //边的数量

	GraphKind graphType;  //图类型枚举变量

	pFile=fopen(fileName,"r");
	if(!pFile) {
		printf("错误：文件%s打开失败。\n",fileName);
		return false;
	}

	ss=fgets(str,1000,pFile);
	strncpy(strTemp,str,2);
	while((ss!=NULL) && (strstr(strTemp,"//")!=NULL) ) { //跳过注释行
		ss=fgets(str,1000,pFile);
		strncpy(strTemp,str,2);
		//cout<<strTemp<<endl;
	}
	//循环结束，str中应该已经是文件标识，判断文件格式
	//cout<<str<<endl;
	if(strstr(str,"Graph")==NULL) {
		printf("错误：打开的文件格式错误！\n");
		fclose(pFile); //关闭文件
		return false;
	}
	//读取图的类型
	if(fgets(str,1000,pFile)==NULL) {
		printf("错误：读取图的类型标记失败！\n");
		fclose(pFile); //关闭文件
		return false;
	}
	//设置图的类型
	if(strstr(str,"UDG"))
		graphType=UDG;  //无向图
	else if(strstr(str,"UDN"))
		graphType=UDN;  //无向网
	else if(strstr(str,"DG"))
		graphType=DG;   //有向图
	else if(strstr(str,"DN"))
		graphType=DN;   //有向网
	else {
		printf("错误：读取图的类型标记失败！\n");
		fclose(pFile); //关闭文件
		return false;
	}

	//读取顶点元素，到str
	if(fgets(str,1000,pFile)==NULL) {
		printf("错误：读取图的顶点元素失败！\n");
		fclose(pFile); //关闭文件
		return false;
	}


	//顶点数据放入图的顶点数组
	char* token=strtok(str," ");
	int nNum=1;
	while(token!=NULL) {
		G.VerList[nNum].data=*token;
		G.VerList[nNum].firstEdge=NULL;
		//p=NULL;
		//eR=G.VerList[i].firstEdge;
		token = strtok( NULL, " ");
		nNum++;
	}

	//循环读取邻接矩阵数据
	int nRow=1;		//矩阵行下标
	int nCol=1;		//矩阵列下标
	EdgeNode* eR;	//边链表尾指针
	EdgeNode* p;

	while(fgets(str,1000,pFile)!=NULL) {
		eR=NULL;
		p=NULL;
		nCol=1;  //列号设为0，一行重新开始
		char* token=strtok(str," ");  //以空格为分隔符，分割一行数据，写入邻接矩阵
		while(token!=NULL) {
			if(atoi(token)>=1 && atoi(token)<INF) { //考虑到网
				p=new EdgeNode;  //申请一个边链表结点
				p->adjVer=nCol;   //顶点的编号，从1开始
				p->eInfo=atoi(token);  //有权图保存权值，无权图为1
				p->next=NULL;
				if(G.VerList[nRow].firstEdge==NULL) {
					G.VerList[nRow].firstEdge=p;
					eR=p;
				} else {
					eR->next=p;
					eR=p;  //新的尾指针
				}
				edgeNum++;   //边数加1
			}
			token = strtok( NULL, " ");  //读取下一个子串
			nCol++;
		}
		nRow++; //一行数据处理完毕
	}

	G.VerNum=nNum;  //图的顶点数
	if(graphType==UDG || graphType==UDN)
		G.ArcNum=edgeNum / 2;  //无向图或网的边数等于统计的数字除2
	else
		G.ArcNum=edgeNum;

	G.gKind=graphType;  //图的类型

	fclose(pFile); //关闭文件
	return true;
}

//***************************3 文件创建图****************************//
//* 函数功能：从文本文件创建邻接矩阵表示的图                        *//
//* 入口参数  char fileName[]，文件名                               *//
//* 出口参数：Graph &G，即创建的图                                  *//
//* 返 回 值：bool，true创建成功；false创建失败                     *//
//* 函 数 名：CreateGraphUDFromFile(char fileName[], Graph &G)      *//
//* 备注：本函数使用的数据文件格式以边（顶点对）为基本数据          *//
//*******************************************************************//
int graph::CreateGraphFromFile(char fileName[], Graph &G) {
	FILE* pFile;			//定义顺序表的文件指针
	char str[1000];			//存放读出一行文本的字符串
	char strTemp[10];		//判断是否注释行

	int i=0,j=0;
	int edgeNum=0;			//边的数量

	eInfoType eWeight;		//边的信息，常为边的权值
	GraphKind graphType;	//图类型枚举变量

	pFile=fopen(fileName,"r");
	if(!pFile) {
		printf("错误：文件%s打开失败。\n",fileName);
		return false;
	}

	while(fgets(str,1000,pFile)!=NULL) { //跳过空行和注释行
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		if(strstr(strTemp,"//")!=NULL)  //跳过注释行
			continue;
		else	 //非注释行、非空行，跳出循环
			break;
	}

	//循环结束，str中应该已经是文件标识，判断文件格式
	if(strstr(str,"Graph")==NULL) {
		printf("错误：打开的文件格式错误！\n");
		fclose(pFile); //关闭文件
		return false;
	}

	//读取图的类型，跳过空行及注释行
	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;
		else  //非空行，也非注释行，即图的类型标识
			break;

	}

	//设置图的类型
	if(strstr(str,"UDG"))
		graphType=UDG;  //无向图
	else if(strstr(str,"UDN"))
		graphType=UDN;  //无向网
	else if(strstr(str,"DG"))
		graphType=DG;   //有向图
	else if(strstr(str,"DN"))
		graphType=DN;   //有向网
	else {
		printf("错误：读取图的类型标记失败！\n");
		fclose(pFile); //关闭文件
		return false;
	}


	//读取顶点元素，到str。跳过空行
	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;
		else  //非空行，也非注释行，即图的顶点元素行
			break;
	}

	//顶点数据放入图的顶点数组
	char* token=strtok(str," ");
	int nNum=0;
	while(token!=NULL) {
		G.VerList[nNum+1].data=*token;
		G.VerList[nNum+1].firstEdge=NULL;
		//p=NULL;
		//eR=G.VerList[i].firstEdge;
		token = strtok( NULL, " ");
		nNum++;
	}

	//循环读取边（顶点对）数据
	int nRow=1;  //矩阵行下标
	int nCol=1;  //矩阵列下标
	EdgeNode* eR;  //边链表尾指针
	EdgeNode* p;

	elementType Nf,Ns; //边或弧的2个相邻顶点
	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;

		//nCol=0;  //列号设为0，一行重新开始
		char* token=strtok(str," ");  //以空格为分隔符，分割一行数据，写入邻接矩阵

		if(token==NULL) { //分割为空串，失败退出
			printf("错误：读取图的边数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}
		Nf=*token;  //获取边的第一个顶点

		token = strtok( NULL, " ");  //读取下一个子串，即第二个顶点
		if(token==NULL) { //分割为空串，失败退出
			printf("错误：读取图的边数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}

		Ns=*token;  //获取边的第二个顶点
		//从第一个顶点获取行号
		for(nRow=1; nRow<=nNum; nRow++) {
			if(G.VerList[nRow].data==Nf)  //从顶点列表找到第一个顶点的编号
				break;
		}
		//从第二个顶点获取列号
		for(nCol=1; nCol<=nNum; nCol++) {
			if(G.VerList[nCol].data==Ns)  //从顶点列表找到第二个顶点的编号
				break;
		}

		//如果为网，读取权值
		if(graphType==UDN || graphType==DN) {
			token = strtok( NULL, " ");  //读取下一个子串，即边的附加信息，常为边的权重
			if(token==NULL) { //分割为空串，失败退出
				printf("错误：读取图的边数据失败！\n");
				fclose(pFile); //关闭文件
				return false;
			}
			eWeight=atoi(token);  //取得边的附加信息
		}


		eR=G.VerList[nRow].firstEdge;
		while(eR!=NULL && eR->next!=NULL) {
			eR=eR->next;  //后移边链表指针，直至尾节点
		}

		p=new EdgeNode;  //申请一个边链表结点
		p->adjVer=nCol;   //顶点的编号，从1开始
		if(graphType==UDN || graphType==DN) //边的附加信息，对有权图保存权值，无权图为1
			p->eInfo=eWeight;
		else
			p->eInfo=1;
		p->next=NULL;

		if(G.VerList[nRow].firstEdge==NULL) {
			G.VerList[nRow].firstEdge=p;
			eR=p;
		} else {
			eR->next=p;
			eR=p;  //新的尾指针
		}

		edgeNum++;   //边数加1
	}



	G.VerNum=nNum;  //图的顶点数
	if(graphType==UDG || graphType==UDN)
		G.ArcNum=edgeNum / 2;  //无向图或网的边数等于统计的数字除2
	else
		G.ArcNum=edgeNum;

	G.gKind=graphType;  //图的类型

	fclose(pFile); //关闭文件
	return true;
}

//销毁图
void graph::DestroyGraph(Graph &G) {
	EdgeNode *p,*u;
	int vID;
	for(vID=1; vID<=G.VerNum; vID++) { //循环删除每个顶点的边链表
		p=G.VerList[vID].firstEdge;
		G.VerList[vID].firstEdge=NULL;
		while(p) { //循环删除当前顶点所有的关联边
			u=p->next;  //u指向下一个边结点
			delete(p);  //删除当前边结点
			p=u;
		}
	}
	p=NULL;
	u=NULL;
	G.VerNum=-1;  //编辑图已经销毁
}


/*以上内容复制的是老师文件*/
/*以下内容为我自己实现*/
// 判断无向图是否是一棵树
bool graph::panduan_tree(Graph &G) {
	int edgeNum = 0;     // 边数
	int count = 0;    // DFS访问到的顶点个数
	int top = 0;    // 栈顶下标
	int now;   // 当前访问的顶点
	int stack[maxvertexnum + 1];  // 顺序栈，用来进行DFS
	bool visited[maxvertexnum + 1];  // 访问标记数组
	EdgeNode *p;     // 边链表指针

	// 本题只判断无向图或无向网
	if(G.gKind != UDG && G.gKind != UDN) {
		cout<<"不是无向图"<<endl;
		return false;
	}

	// 初始化访问标记
	for(int i = 1; i <= G.VerNum; i++) {
		visited[i] = false;
	}

	// 统计邻接表中的边结点个数
	for(int i = 1; i <= G.VerNum; i++) {
		p = G.VerList[i].firstEdge;
		while(p != NULL) {
			edgeNum++;
			p = p->next;
		}
	}

	// 无向图中每条边在邻接表中存储两次，边数要除2
	edgeNum = edgeNum / 2;

	// 树必须满足边数=顶点数-1
	if(edgeNum != G.VerNum - 1) {
		return false;
	}

	// 从1号顶点开始DFS，判断图是否连通
	top++;
	stack[top] = 1;
	visited[1] = true;

	while(top > 0) {
		now = stack[top];
		top--;
		count++;

		p = G.VerList[now].firstEdge;
		while(p != NULL) {
			if(!visited[p->adjVer]) {
				top++;
				stack[top] = p->adjVer;
				visited[p->adjVer] = true;
			}
			//继续向下找 
			p = p->next;
		}
	}

	// 如果DFS能访问所有顶点，说明图连通
	if(count == G.VerNum) {
		return true;
	} else {
		return false;
	}
}
```

**文件：`main.cpp`**

```cpp
#include <iostream>
#include <cstdlib>
#include "grasp.h"

using namespace std;

/*
第二题：判断该无向图是否是一棵树。
测试数据：
	第一组：newgrasp.grp
	第二组：udtree11.grp
*/

int main() {
	graph gtool;
	Graph G;
	char fileName1[] = "newgrasp.grp";
	char fileName2[] = "udtree11.grp";
	bool result;

	cout << "第一组数据：newgrasp.grp" << endl;
	if(gtool.CreateGraphFromFile(fileName1, G)) {
		result = gtool.panduan_tree(G);
		if(result) {
			cout << "该图是一棵树。" << endl;
		} else {
			cout << "该图不是一棵树。" << endl;
		}
		gtool.DestroyGraph(G);
	}
	cout << endl;

	cout << "第二组数据：udtree11.grp" << endl;
	if(gtool.CreateGraphFromFile(fileName2, G)) {
		result = gtool.panduan_tree(G);
		if(result) {
			cout << "该图是一棵树。" << endl;
		} else {
			cout << "该图不是一棵树。" << endl;
		}
		gtool.DestroyGraph(G);
	}

	system("pause");
	return 0;
}
```

### 实验题目 3：完成 DFS 并输出深度优先遍历序列

**文件：`grasp.h`**

```cpp
#ifndef grasp_h
#define grasp_h

#include <stdio.h>
#include <stdlib.h>
#include <string.h>

//图中允许保存的最大顶点个数
const int maxvertexnum = 100;

//无穷大，用在网的邻接矩阵中，表示两个顶点之间没有边或弧
const int INF = 10000;

//顶点元素类型
typedef char elementType;

//邻接矩阵单元类型
//普通图中一般保存 0 或 1；网中保存权值或 INF
typedef int cellType;

//边或弧的附加信息类型
//在网中表示权值，在普通图中一般保存 1
typedef int eInfoType;

//图的类型
//UDG：无向图
//UDN：无向网
//DG ：有向图
//DN ：有向网
enum GraphKind {
    UDG,
    UDN,
    DG,
    DN
};

//边链表结点，用于邻接表存储
struct EdgeNode {
	int adjVer; //邻接点编号，从 1 开始
	eInfoType eInfo;//边或弧的信息，普通图为 1，网为权值
	EdgeNode* next; //指向下一条边或弧
};

//顶点表结点，用于邻接表存储
struct VerNode {
	elementType data;    //顶点元素，例如 a、b、c
	EdgeNode* firstEdge;//指向该顶点第一条边或弧
};

//图的存储结构体
struct Graph {
	elementType Data[maxvertexnum + 1];//邻接矩阵存储时使用的顶点数组
	//邻接矩阵，保存边、弧或权值
	cellType AdjMatrix[maxvertexnum + 1][maxvertexnum + 1];
	VerNode VerList[maxvertexnum + 1];//邻接表顶点数组，每个顶点带一条边链表
	int VerNum;  //顶点个数
	int ArcNum;  //边数或弧数
	GraphKind gKind;    //图的类型
};

//图类
//本类只封装两个参考文件中给出的函数，不额外增加算法函数。
class graph {
	public:
		//删除字符串左边的空格，用于读取文件时跳过行首空格
		void strLTrim(char* str);

		//从边表格式文件创建邻接矩阵表示的图
		//文件中每一行边数据写成：起点 终点 [权值]
		bool CreateGrpFromFile(char fileName[], Graph &G);

		//从邻接矩阵格式文件创建邻接表表示的图
		//文件中边数据部分是一整块矩阵
		int CreateGrpFromFile1(char fileName[], Graph &G);

		//从边表格式文件创建邻接表表示的图
		//文件中每一行边数据写成：起点 终点 [权值]
		int CreateGraphFromFile(char fileName[], Graph &G);

		//销毁邻接表表示的图，释放动态申请的边结点空间
		void DestroyGraph(Graph &G);

		/*以上内容复制的是老师文件*/
		/*以下内容为我自己实现*/
		// 打印DFS序列
		void dfs(Graph &G);
};

#endif
```

**文件：`grasp.cpp`**

```cpp
#include <iostream>
#include <cstdlib>
#include "grasp.h"

using namespace std;

//*************************从数据文件创建图**************************//
//* 函数功能：从文本文件创建邻接矩阵表示的图                        *//
//* 入口参数  char fileName[]，文件名                               *//
//* 出口参数：                                                      *//
//* 返 回 值：bool，true创建成功；false创建失败                     *//
//* 函 数 名：CreateGrpFromFile(char fileName[])                  *//
//*******************************************************************//
bool graph::CreateGrpFromFile(char fileName[], Graph &G) {
	FILE* pFile;      //定义顺序表的文件指针
	char str[1000];   //存放读出一行文本的字符串
	char strTemp[10]; //判断是否注释行

	cellType  eWeight;     //边的信息，常为边的权值
	GraphKind GrpType;  //图类型枚举变量

	pFile=fopen(fileName,"r");
	if(!pFile) {

		printf("错误：文件%s打开失败。\n",fileName);
		return false;
	}

	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		if(strstr(strTemp,"//")!=NULL)  //跳过注释行
			continue;
		else  //非注释行、非空行，跳出循环
			break;
	}

	//循环结束，str中应该已经是文件标识，判断文件格式
	if(strstr(str,"Graph")==NULL) {
		printf("错误：打开的文件格式错误！\n");
		fclose(pFile); //关闭文件
		return false;
	}

	//读取图的类型，跳过空行
	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;
		else  //非空行，也非注释行，即图的类型标识
			break;
	}

	//设置图的类型
	if(strstr(str,"UDG"))
		GrpType=UDG;  //无向图
	else if(strstr(str,"UDN"))
		GrpType=UDN;  //无向网
	else if(strstr(str,"DG"))
		GrpType=DG;   //有向图
	else if(strstr(str,"DN"))
		GrpType=DN;   //有向网
	else {
		printf("错误：读取图的类型标记失败！\n");
		fclose(pFile); //关闭文件
		return false;
	}

	//读取顶点元素，到str。跳过空行
	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;
		else  //非空行，也非注释行，即图的顶点元素行
			break;
	}

	//顶点数据放入图的顶点数组
	char* token=strtok(str," ");
	int nNum=1;
	while(token!=NULL) {
		G.Data[nNum]=*token; // atoi(token);	//顶点数据转换为整数，若为字符则不需转换
		token = strtok( NULL, " ");
		nNum++;
	}
	nNum--;   //顶点数

	//图的邻接矩阵初始化
	int nRow=1;  //矩阵行下标，从1开始
	int nCol=1;  //矩阵列下标，从1开始
	if(GrpType==UDG || GrpType==DG) {
		for(nRow=1; nRow<=nNum; nRow++)
			for(nCol=1; nCol<=nNum; nCol++)
				G.AdjMatrix[nRow][nCol]=0;
	} else {
		for(nRow=1; nRow<=nNum; nRow++)
			for(nCol=1; nCol<=nNum; nCol++)
				G.AdjMatrix[nRow][nCol]=INF;  //INF表示无穷大
	}

	//循环读取边的数据到邻接矩阵

	int edgeNum=0;  //边的数量
	elementType Nf,Ns; //边或弧的2个相邻顶点
	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;

		char* token=strtok(str," ");  //以空格为分隔符，分割一行数据，写入邻接矩阵

		if(token==NULL) { //分割为空串，失败退出
			printf("错误：读取图的边数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}
		Nf=*token;  //获取边的第一个顶点

		token = strtok( NULL, " ");  //读取下一个子串，即第二个顶点
		if(token==NULL) { //分割为空串，失败退出
			printf("错误：读取图的边数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}

		Ns=*token;  //获取边的第二个顶点
		//从第一个顶点获取行号
		for(nRow=1; nRow<=nNum; nRow++) {
			if(G.Data[nRow]==Nf)  //从顶点列表找到第一个顶点的编号
				break;
		}
		//从第二个顶点获取列号
		for(nCol=1; nCol<=nNum; nCol++) {
			if(G.Data[nCol]==Ns)  //从顶点列表找到第二个顶点的编号
				break;
		}

		//如果为网，读取权值
		if(GrpType==UDN || GrpType==DN) {
			token = strtok( NULL, " ");  //读取下一个子串，即边的附加信息，常为边的权重
			if(token==NULL) { //分割为空串，失败退出
				printf("错误：读取图的边数据失败！\n");
				fclose(pFile); //关闭文件
				return false;
			}
			eWeight=atoi(token);  //取得边的附加信息
		}
		if(GrpType==UDN || GrpType==DN)  //如果为网，邻接矩阵中对应的边设置权值，否则置为1
			G.AdjMatrix[nRow][nCol]=eWeight;
		else
			G.AdjMatrix[nRow][nCol]=1;  //atoi(token);	//字符串转为整数

		edgeNum++;   //边数加1
	}

	G.VerNum=nNum;  //图的顶点数
	if(GrpType==UDG || GrpType==UDN)
		G.ArcNum=edgeNum / 2;  //无向图或网的边数等于统计的数字除2
	else
		G.ArcNum=edgeNum;

	G.gKind=GrpType;  //图的类型

	fclose(pFile); //关闭文件
	return true;
}

//删除字符串、字符数组左边空格
void graph::strLTrim(char* str) {
	int i,j;
	int n=0;
	n=strlen(str)+1;
	for(i=0; i<n; i++) {
		if(str[i]!=' ')  //找到左起第一个非空格位置
			break;
	}
	//以第一个非空格字符为手字符移动字符串
	for(j=0; j<n; j++) {
		str[j]=str[i];
		i++;
	}
}

//***************************2 文件创建图****************************//
//* 函数功能：从文本文件创建邻接矩阵表示的图                        *//
//* 入口参数  char fileName[]，文件名                               *//
//* 出口参数：Graph &G，即创建的图                                  *//
//* 返 回 值：bool，true创建成功；false创建失败                     *//
//* 函 数 名：CreateGrpFromFile(char fileName[], Graph &G)          *//
//* 备    注：本函数使用的数据文件以邻接矩阵为输入数据              *//
//*******************************************************************//
int graph::CreateGrpFromFile1(char fileName[], Graph &G) {
	FILE* pFile;     //定义顺序表的文件指针
	char str[1000];  //存放读出一行文本的字符串
	char strTemp[10]; //判断是否注释行
	char* ss;
	int i=0,j=0;
	int edgeNum=0;  //边的数量

	GraphKind graphType;  //图类型枚举变量

	pFile=fopen(fileName,"r");
	if(!pFile) {
		printf("错误：文件%s打开失败。\n",fileName);
		return false;
	}

	ss=fgets(str,1000,pFile);
	strncpy(strTemp,str,2);
	while((ss!=NULL) && (strstr(strTemp,"//")!=NULL) ) { //跳过注释行
		ss=fgets(str,1000,pFile);
		strncpy(strTemp,str,2);
		//cout<<strTemp<<endl;
	}
	//循环结束，str中应该已经是文件标识，判断文件格式
	//cout<<str<<endl;
	if(strstr(str,"Graph")==NULL) {
		printf("错误：打开的文件格式错误！\n");
		fclose(pFile); //关闭文件
		return false;
	}
	//读取图的类型
	if(fgets(str,1000,pFile)==NULL) {
		printf("错误：读取图的类型标记失败！\n");
		fclose(pFile); //关闭文件
		return false;
	}
	//设置图的类型
	if(strstr(str,"UDG"))
		graphType=UDG;  //无向图
	else if(strstr(str,"UDN"))
		graphType=UDN;  //无向网
	else if(strstr(str,"DG"))
		graphType=DG;   //有向图
	else if(strstr(str,"DN"))
		graphType=DN;   //有向网
	else {
		printf("错误：读取图的类型标记失败！\n");
		fclose(pFile); //关闭文件
		return false;
	}

	//读取顶点元素，到str
	if(fgets(str,1000,pFile)==NULL) {
		printf("错误：读取图的顶点元素失败！\n");
		fclose(pFile); //关闭文件
		return false;
	}


	//顶点数据放入图的顶点数组
	char* token=strtok(str," ");
	int nNum=1;
	while(token!=NULL) {
		G.VerList[nNum].data=*token;
		G.VerList[nNum].firstEdge=NULL;
		//p=NULL;
		//eR=G.VerList[i].firstEdge;
		token = strtok( NULL, " ");
		nNum++;
	}

	//循环读取邻接矩阵数据
	int nRow=1;		//矩阵行下标
	int nCol=1;		//矩阵列下标
	EdgeNode* eR;	//边链表尾指针
	EdgeNode* p;

	while(fgets(str,1000,pFile)!=NULL) {
		eR=NULL;
		p=NULL;
		nCol=1;  //列号设为0，一行重新开始
		char* token=strtok(str," ");  //以空格为分隔符，分割一行数据，写入邻接矩阵
		while(token!=NULL) {
			if(atoi(token)>=1 && atoi(token)<INF) { //考虑到网
				p=new EdgeNode;  //申请一个边链表结点
				p->adjVer=nCol;   //顶点的编号，从1开始
				p->eInfo=atoi(token);  //有权图保存权值，无权图为1
				p->next=NULL;
				if(G.VerList[nRow].firstEdge==NULL) {
					G.VerList[nRow].firstEdge=p;
					eR=p;
				} else {
					eR->next=p;
					eR=p;  //新的尾指针
				}
				edgeNum++;   //边数加1
			}
			token = strtok( NULL, " ");  //读取下一个子串
			nCol++;
		}
		nRow++; //一行数据处理完毕
	}

	G.VerNum=nNum;  //图的顶点数
	if(graphType==UDG || graphType==UDN)
		G.ArcNum=edgeNum / 2;  //无向图或网的边数等于统计的数字除2
	else
		G.ArcNum=edgeNum;

	G.gKind=graphType;  //图的类型

	fclose(pFile); //关闭文件
	return true;
}

//***************************3 文件创建图****************************//
//* 函数功能：从文本文件创建邻接矩阵表示的图                        *//
//* 入口参数  char fileName[]，文件名                               *//
//* 出口参数：Graph &G，即创建的图                                  *//
//* 返 回 值：bool，true创建成功；false创建失败                     *//
//* 函 数 名：CreateGraphUDFromFile(char fileName[], Graph &G)      *//
//* 备注：本函数使用的数据文件格式以边（顶点对）为基本数据          *//
//*******************************************************************//
int graph::CreateGraphFromFile(char fileName[], Graph &G) {
	FILE* pFile;			//定义顺序表的文件指针
	char str[1000];			//存放读出一行文本的字符串
	char strTemp[10];		//判断是否注释行

	int i=0,j=0;
	int edgeNum=0;			//边的数量

	eInfoType eWeight;		//边的信息，常为边的权值
	GraphKind graphType;	//图类型枚举变量

	pFile=fopen(fileName,"r");
	if(!pFile) {
		printf("错误：文件%s打开失败。\n",fileName);
		return false;
	}

	while(fgets(str,1000,pFile)!=NULL) { //跳过空行和注释行
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		if(strstr(strTemp,"//")!=NULL)  //跳过注释行
			continue;
		else	 //非注释行、非空行，跳出循环
			break;
	}

	//循环结束，str中应该已经是文件标识，判断文件格式
	if(strstr(str,"Graph")==NULL) {
		printf("错误：打开的文件格式错误！\n");
		fclose(pFile); //关闭文件
		return false;
	}

	//读取图的类型，跳过空行及注释行
	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;
		else  //非空行，也非注释行，即图的类型标识
			break;

	}

	//设置图的类型
	if(strstr(str,"UDG"))
		graphType=UDG;  //无向图
	else if(strstr(str,"UDN"))
		graphType=UDN;  //无向网
	else if(strstr(str,"DG"))
		graphType=DG;   //有向图
	else if(strstr(str,"DN"))
		graphType=DN;   //有向网
	else {
		printf("错误：读取图的类型标记失败！\n");
		fclose(pFile); //关闭文件
		return false;
	}


	//读取顶点元素，到str。跳过空行
	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;
		else  //非空行，也非注释行，即图的顶点元素行
			break;
	}

	//顶点数据放入图的顶点数组
	char* token=strtok(str," ");
	int nNum=0;
	while(token!=NULL) {
		G.VerList[nNum+1].data=*token;
		G.VerList[nNum+1].firstEdge=NULL;
		//p=NULL;
		//eR=G.VerList[i].firstEdge;
		token = strtok( NULL, " ");
		nNum++;
	}

	//循环读取边（顶点对）数据
	int nRow=1;  //矩阵行下标
	int nCol=1;  //矩阵列下标
	EdgeNode* eR;  //边链表尾指针
	EdgeNode* p;

	elementType Nf,Ns; //边或弧的2个相邻顶点
	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;

		//nCol=0;  //列号设为0，一行重新开始
		char* token=strtok(str," ");  //以空格为分隔符，分割一行数据，写入邻接矩阵

		if(token==NULL) { //分割为空串，失败退出
			printf("错误：读取图的边数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}
		Nf=*token;  //获取边的第一个顶点

		token = strtok( NULL, " ");  //读取下一个子串，即第二个顶点
		if(token==NULL) { //分割为空串，失败退出
			printf("错误：读取图的边数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}

		Ns=*token;  //获取边的第二个顶点
		//从第一个顶点获取行号
		for(nRow=1; nRow<=nNum; nRow++) {
			if(G.VerList[nRow].data==Nf)  //从顶点列表找到第一个顶点的编号
				break;
		}
		//从第二个顶点获取列号
		for(nCol=1; nCol<=nNum; nCol++) {
			if(G.VerList[nCol].data==Ns)  //从顶点列表找到第二个顶点的编号
				break;
		}

		//如果为网，读取权值
		if(graphType==UDN || graphType==DN) {
			token = strtok( NULL, " ");  //读取下一个子串，即边的附加信息，常为边的权重
			if(token==NULL) { //分割为空串，失败退出
				printf("错误：读取图的边数据失败！\n");
				fclose(pFile); //关闭文件
				return false;
			}
			eWeight=atoi(token);  //取得边的附加信息
		}


		eR=G.VerList[nRow].firstEdge;
		while(eR!=NULL && eR->next!=NULL) {
			eR=eR->next;  //后移边链表指针，直至尾节点
		}

		p=new EdgeNode;  //申请一个边链表结点
		p->adjVer=nCol;   //顶点的编号，从1开始
		if(graphType==UDN || graphType==DN) //边的附加信息，对有权图保存权值，无权图为1
			p->eInfo=eWeight;
		else
			p->eInfo=1;
		p->next=NULL;

		if(G.VerList[nRow].firstEdge==NULL) {
			G.VerList[nRow].firstEdge=p;
			eR=p;
		} else {
			eR->next=p;
			eR=p;  //新的尾指针
		}

		edgeNum++;   //边数加1
	}



	G.VerNum=nNum;  //图的顶点数
	if(graphType==UDG || graphType==UDN)
		G.ArcNum=edgeNum / 2;  //无向图或网的边数等于统计的数字除2
	else
		G.ArcNum=edgeNum;

	G.gKind=graphType;  //图的类型

	fclose(pFile); //关闭文件
	return true;
}

//销毁图
void graph::DestroyGraph(Graph &G) {
	EdgeNode *p,*u;
	int vID;
	for(vID=1; vID<=G.VerNum; vID++) { //循环删除每个顶点的边链表
		p=G.VerList[vID].firstEdge;
		G.VerList[vID].firstEdge=NULL;
		while(p) { //循环删除当前顶点所有的关联边
			u=p->next;  //u指向下一个边结点
			delete(p);  //删除当前边结点
			p=u;
		}
	}
	p=NULL;
	u=NULL;
	G.VerNum=-1;  //编辑图已经销毁
}

/*以上内容复制的是老师文件*/
/*以下内容为我自己实现*/
// 对无向图进行DFS遍历，输出DFS序列
void graph::dfs(Graph &G) {
	int top;   // 栈顶下标
	int now;  // 当前访问的顶点编号
	int count;   // 临时保存邻接点个数
	int stack[maxvertexnum + 1];   // 顺序栈
	int adj[maxvertexnum + 1];  // 临时保存当前顶点的邻接点
	bool visited[maxvertexnum + 1];  // 访问标记数组
	EdgeNode *p;       // 边链表指针

	// 图判断 
	if(G.gKind != UDG && G.gKind != UDN) {
		cout << "该图不是无向图，不能进行DFS遍历。" << endl;
		return;
	}

	// 初始化访问标记
	for(int i = 1; i <= G.VerNum; i++) {
		visited[i] = false;
	}

	cout << "DFS序列为：";
	// 如果图不连通，则从每个未访问顶点重新开始DFS
	for(int i = 1; i <= G.VerNum; i++) {
		if(!visited[i]) {
			top = 0;

			// 起始顶点入栈
			top++;
			stack[top] = i;
			visited[i] = true;

			while(top > 0) {
				// 取出栈顶顶点
				now = stack[top];
				top--;
				// 输出当前访问顶点
				cout << G.VerList[now].data << " ";
				// 先把当前顶点所有未访问邻接点保存到数组中
				count = 0;
				p = G.VerList[now].firstEdge;
				while(p != NULL) {
					if(!visited[p->adjVer]) {
						count++;
						adj[count] = p->adjVer;
					}
					//继续找下一个邻接点 
					p = p->next;
				}

				// 倒序入栈，使出栈访问顺序和邻接表顺序一致
				for(int j = count; j >= 1; j--) {
					top++;
					stack[top] = adj[j];
					//代表结点已经入栈，后面不需要再安排了 
					visited[adj[j]] = true;
				}
			}
		}
	}
	cout << endl;
}
```

**文件：`main.cpp`**

```cpp
#include <iostream>
#include <cstdlib>
#include "grasp.h"

using namespace std;

/*
第三题：完成DFS算法，输出DFS序列。
测试数据：
	第一组：newgrasp.grp
	第二组：udTree11.grp
	第三组：udg8.grp
*/

int main() {
	graph gtool;
	Graph G;
	char fileName1[] = "newgrasp.grp";
	char fileName2[] = "udTree11.grp";
	char fileName3[] = "udg8.grp";

	cout << "第一组数据：newgrasp.grp" << endl;
	if(gtool.CreateGraphFromFile(fileName1, G)) {
		cout << "图中顶点为：";
		for(int i = 1; i <= G.VerNum; i++) {
			cout << G.VerList[i].data << " ";
		}
		cout << endl;
		gtool.dfs(G);
		gtool.DestroyGraph(G);
	}
	cout << endl;

	cout << "第二组数据：udTree11.grp" << endl;
	if(gtool.CreateGraphFromFile(fileName2, G)) {
			cout << "图中顶点为：";
		for(int i = 1; i <= G.VerNum; i++) {
			cout << G.VerList[i].data << " ";
		}
		cout << endl;
		gtool.dfs(G);
		gtool.DestroyGraph(G);
	}
	cout << endl;

	cout << "第三组数据：udg8.grp" << endl;
	if(gtool.CreateGraphFromFile(fileName3, G)) {
			cout << "图中顶点为：";
		for(int i = 1; i <= G.VerNum; i++) {
			cout << G.VerList[i].data << " ";
		}
		cout << endl;
		gtool.dfs(G);
		gtool.DestroyGraph(G);
	}
	cout << endl;

	system("pause");
	return 0;
}
```

### 实验题目 4：完成 BFS 并输出广度优先遍历序列

**文件：`grasp.h`**

```cpp
#ifndef grasp_h
#define grasp_h

#include <stdio.h>
#include <stdlib.h>
#include <string.h>

//图中允许保存的最大顶点个数
const int maxvertexnum = 100;

//无穷大，用在网的邻接矩阵中，表示两个顶点之间没有边或弧
const int INF = 10000;

//顶点元素类型
typedef char elementType;

//邻接矩阵单元类型
//普通图中一般保存 0 或 1；网中保存权值或 INF
typedef int cellType;

//边或弧的附加信息类型
//在网中表示权值，在普通图中一般保存 1
typedef int eInfoType;

//图的类型
//UDG：无向图
//UDN：无向网
//DG ：有向图
//DN ：有向网
enum GraphKind {
    UDG,
    UDN,
    DG,
    DN
};

//边链表结点，用于邻接表存储
struct EdgeNode {
	int adjVer; //邻接点编号，从 1 开始
	eInfoType eInfo;//边或弧的信息，普通图为 1，网为权值
	EdgeNode* next; //指向下一条边或弧
};

//顶点表结点，用于邻接表存储
struct VerNode {
	elementType data;    //顶点元素，例如 a、b、c
	EdgeNode* firstEdge;//指向该顶点第一条边或弧
};

//图的存储结构体
struct Graph {
	elementType Data[maxvertexnum + 1];//邻接矩阵存储时使用的顶点数组
	//邻接矩阵，保存边、弧或权值
	cellType AdjMatrix[maxvertexnum + 1][maxvertexnum + 1];
	VerNode VerList[maxvertexnum + 1];//邻接表顶点数组，每个顶点带一条边链表
	int VerNum;  //顶点个数
	int ArcNum;  //边数或弧数
	GraphKind gKind;    //图的类型
};

//图类
//本类只封装两个参考文件中给出的函数，不额外增加算法函数。
class graph {
	public:
		//删除字符串左边的空格，用于读取文件时跳过行首空格
		void strLTrim(char* str);

		//从边表格式文件创建邻接矩阵表示的图
		//文件中每一行边数据写成：起点 终点 [权值]
		bool CreateGrpFromFile(char fileName[], Graph &G);

		//从邻接矩阵格式文件创建邻接表表示的图
		//文件中边数据部分是一整块矩阵
		int CreateGrpFromFile1(char fileName[], Graph &G);

		//从边表格式文件创建邻接表表示的图
		//文件中每一行边数据写成：起点 终点 [权值]
		int CreateGraphFromFile(char fileName[], Graph &G);

		//销毁邻接表表示的图，释放动态申请的边结点空间
		void DestroyGraph(Graph &G);

		/*以上内容复制的是老师文件*/
		/*以下内容为我自己实现*/
		// 打印DFS序列
		void bfs(Graph &G);
};

#endif
```

**文件：`grasp.cpp`**

```cpp
#include <iostream>
#include <cstdlib>
#include "grasp.h"

using namespace std;

//*************************从数据文件创建图**************************//
//* 函数功能：从文本文件创建邻接矩阵表示的图                        *//
//* 入口参数  char fileName[]，文件名                               *//
//* 出口参数：                                                      *//
//* 返 回 值：bool，true创建成功；false创建失败                     *//
//* 函 数 名：CreateGrpFromFile(char fileName[])                  *//
//*******************************************************************//
bool graph::CreateGrpFromFile(char fileName[], Graph &G) {
	FILE* pFile;      //定义顺序表的文件指针
	char str[1000];   //存放读出一行文本的字符串
	char strTemp[10]; //判断是否注释行

	cellType  eWeight;     //边的信息，常为边的权值
	GraphKind GrpType;  //图类型枚举变量

	pFile=fopen(fileName,"r");
	if(!pFile) {

		printf("错误：文件%s打开失败。\n",fileName);
		return false;
	}

	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		if(strstr(strTemp,"//")!=NULL)  //跳过注释行
			continue;
		else  //非注释行、非空行，跳出循环
			break;
	}

	//循环结束，str中应该已经是文件标识，判断文件格式
	if(strstr(str,"Graph")==NULL) {
		printf("错误：打开的文件格式错误！\n");
		fclose(pFile); //关闭文件
		return false;
	}

	//读取图的类型，跳过空行
	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;
		else  //非空行，也非注释行，即图的类型标识
			break;
	}

	//设置图的类型
	if(strstr(str,"UDG"))
		GrpType=UDG;  //无向图
	else if(strstr(str,"UDN"))
		GrpType=UDN;  //无向网
	else if(strstr(str,"DG"))
		GrpType=DG;   //有向图
	else if(strstr(str,"DN"))
		GrpType=DN;   //有向网
	else {
		printf("错误：读取图的类型标记失败！\n");
		fclose(pFile); //关闭文件
		return false;
	}

	//读取顶点元素，到str。跳过空行
	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;
		else  //非空行，也非注释行，即图的顶点元素行
			break;
	}

	//顶点数据放入图的顶点数组
	char* token=strtok(str," ");
	int nNum=1;
	while(token!=NULL) {
		G.Data[nNum]=*token; // atoi(token);	//顶点数据转换为整数，若为字符则不需转换
		token = strtok( NULL, " ");
		nNum++;
	}
	nNum--;   //顶点数

	//图的邻接矩阵初始化
	int nRow=1;  //矩阵行下标，从1开始
	int nCol=1;  //矩阵列下标，从1开始
	if(GrpType==UDG || GrpType==DG) {
		for(nRow=1; nRow<=nNum; nRow++)
			for(nCol=1; nCol<=nNum; nCol++)
				G.AdjMatrix[nRow][nCol]=0;
	} else {
		for(nRow=1; nRow<=nNum; nRow++)
			for(nCol=1; nCol<=nNum; nCol++)
				G.AdjMatrix[nRow][nCol]=INF;  //INF表示无穷大
	}

	//循环读取边的数据到邻接矩阵

	int edgeNum=0;  //边的数量
	elementType Nf,Ns; //边或弧的2个相邻顶点
	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;

		char* token=strtok(str," ");  //以空格为分隔符，分割一行数据，写入邻接矩阵

		if(token==NULL) { //分割为空串，失败退出
			printf("错误：读取图的边数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}
		Nf=*token;  //获取边的第一个顶点

		token = strtok( NULL, " ");  //读取下一个子串，即第二个顶点
		if(token==NULL) { //分割为空串，失败退出
			printf("错误：读取图的边数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}

		Ns=*token;  //获取边的第二个顶点
		//从第一个顶点获取行号
		for(nRow=1; nRow<=nNum; nRow++) {
			if(G.Data[nRow]==Nf)  //从顶点列表找到第一个顶点的编号
				break;
		}
		//从第二个顶点获取列号
		for(nCol=1; nCol<=nNum; nCol++) {
			if(G.Data[nCol]==Ns)  //从顶点列表找到第二个顶点的编号
				break;
		}

		//如果为网，读取权值
		if(GrpType==UDN || GrpType==DN) {
			token = strtok( NULL, " ");  //读取下一个子串，即边的附加信息，常为边的权重
			if(token==NULL) { //分割为空串，失败退出
				printf("错误：读取图的边数据失败！\n");
				fclose(pFile); //关闭文件
				return false;
			}
			eWeight=atoi(token);  //取得边的附加信息
		}
		if(GrpType==UDN || GrpType==DN)  //如果为网，邻接矩阵中对应的边设置权值，否则置为1
			G.AdjMatrix[nRow][nCol]=eWeight;
		else
			G.AdjMatrix[nRow][nCol]=1;  //atoi(token);	//字符串转为整数

		edgeNum++;   //边数加1
	}

	G.VerNum=nNum;  //图的顶点数
	if(GrpType==UDG || GrpType==UDN)
		G.ArcNum=edgeNum / 2;  //无向图或网的边数等于统计的数字除2
	else
		G.ArcNum=edgeNum;

	G.gKind=GrpType;  //图的类型

	fclose(pFile); //关闭文件
	return true;
}

//删除字符串、字符数组左边空格
void graph::strLTrim(char* str) {
	int i,j;
	int n=0;
	n=strlen(str)+1;
	for(i=0; i<n; i++) {
		if(str[i]!=' ')  //找到左起第一个非空格位置
			break;
	}
	//以第一个非空格字符为手字符移动字符串
	for(j=0; j<n; j++) {
		str[j]=str[i];
		i++;
	}
}

//***************************2 文件创建图****************************//
//* 函数功能：从文本文件创建邻接矩阵表示的图                        *//
//* 入口参数  char fileName[]，文件名                               *//
//* 出口参数：Graph &G，即创建的图                                  *//
//* 返 回 值：bool，true创建成功；false创建失败                     *//
//* 函 数 名：CreateGrpFromFile(char fileName[], Graph &G)          *//
//* 备    注：本函数使用的数据文件以邻接矩阵为输入数据              *//
//*******************************************************************//
int graph::CreateGrpFromFile1(char fileName[], Graph &G) {
	FILE* pFile;     //定义顺序表的文件指针
	char str[1000];  //存放读出一行文本的字符串
	char strTemp[10]; //判断是否注释行
	char* ss;
	int i=0,j=0;
	int edgeNum=0;  //边的数量

	GraphKind graphType;  //图类型枚举变量

	pFile=fopen(fileName,"r");
	if(!pFile) {
		printf("错误：文件%s打开失败。\n",fileName);
		return false;
	}

	ss=fgets(str,1000,pFile);
	strncpy(strTemp,str,2);
	while((ss!=NULL) && (strstr(strTemp,"//")!=NULL) ) { //跳过注释行
		ss=fgets(str,1000,pFile);
		strncpy(strTemp,str,2);
		//cout<<strTemp<<endl;
	}
	//循环结束，str中应该已经是文件标识，判断文件格式
	//cout<<str<<endl;
	if(strstr(str,"Graph")==NULL) {
		printf("错误：打开的文件格式错误！\n");
		fclose(pFile); //关闭文件
		return false;
	}
	//读取图的类型
	if(fgets(str,1000,pFile)==NULL) {
		printf("错误：读取图的类型标记失败！\n");
		fclose(pFile); //关闭文件
		return false;
	}
	//设置图的类型
	if(strstr(str,"UDG"))
		graphType=UDG;  //无向图
	else if(strstr(str,"UDN"))
		graphType=UDN;  //无向网
	else if(strstr(str,"DG"))
		graphType=DG;   //有向图
	else if(strstr(str,"DN"))
		graphType=DN;   //有向网
	else {
		printf("错误：读取图的类型标记失败！\n");
		fclose(pFile); //关闭文件
		return false;
	}

	//读取顶点元素，到str
	if(fgets(str,1000,pFile)==NULL) {
		printf("错误：读取图的顶点元素失败！\n");
		fclose(pFile); //关闭文件
		return false;
	}


	//顶点数据放入图的顶点数组
	char* token=strtok(str," ");
	int nNum=1;
	while(token!=NULL) {
		G.VerList[nNum].data=*token;
		G.VerList[nNum].firstEdge=NULL;
		//p=NULL;
		//eR=G.VerList[i].firstEdge;
		token = strtok( NULL, " ");
		nNum++;
	}

	//循环读取邻接矩阵数据
	int nRow=1;		//矩阵行下标
	int nCol=1;		//矩阵列下标
	EdgeNode* eR;	//边链表尾指针
	EdgeNode* p;

	while(fgets(str,1000,pFile)!=NULL) {
		eR=NULL;
		p=NULL;
		nCol=1;  //列号设为0，一行重新开始
		char* token=strtok(str," ");  //以空格为分隔符，分割一行数据，写入邻接矩阵
		while(token!=NULL) {
			if(atoi(token)>=1 && atoi(token)<INF) { //考虑到网
				p=new EdgeNode;  //申请一个边链表结点
				p->adjVer=nCol;   //顶点的编号，从1开始
				p->eInfo=atoi(token);  //有权图保存权值，无权图为1
				p->next=NULL;
				if(G.VerList[nRow].firstEdge==NULL) {
					G.VerList[nRow].firstEdge=p;
					eR=p;
				} else {
					eR->next=p;
					eR=p;  //新的尾指针
				}
				edgeNum++;   //边数加1
			}
			token = strtok( NULL, " ");  //读取下一个子串
			nCol++;
		}
		nRow++; //一行数据处理完毕
	}

	G.VerNum=nNum;  //图的顶点数
	if(graphType==UDG || graphType==UDN)
		G.ArcNum=edgeNum / 2;  //无向图或网的边数等于统计的数字除2
	else
		G.ArcNum=edgeNum;

	G.gKind=graphType;  //图的类型

	fclose(pFile); //关闭文件
	return true;
}

//***************************3 文件创建图****************************//
//* 函数功能：从文本文件创建邻接矩阵表示的图                        *//
//* 入口参数  char fileName[]，文件名                               *//
//* 出口参数：Graph &G，即创建的图                                  *//
//* 返 回 值：bool，true创建成功；false创建失败                     *//
//* 函 数 名：CreateGraphUDFromFile(char fileName[], Graph &G)      *//
//* 备注：本函数使用的数据文件格式以边（顶点对）为基本数据          *//
//*******************************************************************//
int graph::CreateGraphFromFile(char fileName[], Graph &G) {
	FILE* pFile;			//定义顺序表的文件指针
	char str[1000];			//存放读出一行文本的字符串
	char strTemp[10];		//判断是否注释行

	int i=0,j=0;
	int edgeNum=0;			//边的数量

	eInfoType eWeight;		//边的信息，常为边的权值
	GraphKind graphType;	//图类型枚举变量

	pFile=fopen(fileName,"r");
	if(!pFile) {
		printf("错误：文件%s打开失败。\n",fileName);
		return false;
	}

	while(fgets(str,1000,pFile)!=NULL) { //跳过空行和注释行
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		if(strstr(strTemp,"//")!=NULL)  //跳过注释行
			continue;
		else	 //非注释行、非空行，跳出循环
			break;
	}

	//循环结束，str中应该已经是文件标识，判断文件格式
	if(strstr(str,"Graph")==NULL) {
		printf("错误：打开的文件格式错误！\n");
		fclose(pFile); //关闭文件
		return false;
	}

	//读取图的类型，跳过空行及注释行
	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;
		else  //非空行，也非注释行，即图的类型标识
			break;

	}

	//设置图的类型
	if(strstr(str,"UDG"))
		graphType=UDG;  //无向图
	else if(strstr(str,"UDN"))
		graphType=UDN;  //无向网
	else if(strstr(str,"DG"))
		graphType=DG;   //有向图
	else if(strstr(str,"DN"))
		graphType=DN;   //有向网
	else {
		printf("错误：读取图的类型标记失败！\n");
		fclose(pFile); //关闭文件
		return false;
	}


	//读取顶点元素，到str。跳过空行
	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;
		else  //非空行，也非注释行，即图的顶点元素行
			break;
	}

	//顶点数据放入图的顶点数组
	char* token=strtok(str," ");
	int nNum=0;
	while(token!=NULL) {
		G.VerList[nNum+1].data=*token;
		G.VerList[nNum+1].firstEdge=NULL;
		//p=NULL;
		//eR=G.VerList[i].firstEdge;
		token = strtok( NULL, " ");
		nNum++;
	}

	//循环读取边（顶点对）数据
	int nRow=1;  //矩阵行下标
	int nCol=1;  //矩阵列下标
	EdgeNode* eR;  //边链表尾指针
	EdgeNode* p;

	elementType Nf,Ns; //边或弧的2个相邻顶点
	while(fgets(str,1000,pFile)!=NULL) {
		//删除字符串左边空格
		strLTrim(str);
		if (str[0]=='\n')  //空行，继续读取下一行
			continue;

		strncpy(strTemp,str,2);
		if(strstr(strTemp,"//")!=NULL)  //注释行，跳过，继续读取下一行
			continue;

		//nCol=0;  //列号设为0，一行重新开始
		char* token=strtok(str," ");  //以空格为分隔符，分割一行数据，写入邻接矩阵

		if(token==NULL) { //分割为空串，失败退出
			printf("错误：读取图的边数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}
		Nf=*token;  //获取边的第一个顶点

		token = strtok( NULL, " ");  //读取下一个子串，即第二个顶点
		if(token==NULL) { //分割为空串，失败退出
			printf("错误：读取图的边数据失败！\n");
			fclose(pFile); //关闭文件
			return false;
		}

		Ns=*token;  //获取边的第二个顶点
		//从第一个顶点获取行号
		for(nRow=1; nRow<=nNum; nRow++) {
			if(G.VerList[nRow].data==Nf)  //从顶点列表找到第一个顶点的编号
				break;
		}
		//从第二个顶点获取列号
		for(nCol=1; nCol<=nNum; nCol++) {
			if(G.VerList[nCol].data==Ns)  //从顶点列表找到第二个顶点的编号
				break;
		}

		//如果为网，读取权值
		if(graphType==UDN || graphType==DN) {
			token = strtok( NULL, " ");  //读取下一个子串，即边的附加信息，常为边的权重
			if(token==NULL) { //分割为空串，失败退出
				printf("错误：读取图的边数据失败！\n");
				fclose(pFile); //关闭文件
				return false;
			}
			eWeight=atoi(token);  //取得边的附加信息
		}


		eR=G.VerList[nRow].firstEdge;
		while(eR!=NULL && eR->next!=NULL) {
			eR=eR->next;  //后移边链表指针，直至尾节点
		}

		p=new EdgeNode;  //申请一个边链表结点
		p->adjVer=nCol;   //顶点的编号，从1开始
		if(graphType==UDN || graphType==DN) //边的附加信息，对有权图保存权值，无权图为1
			p->eInfo=eWeight;
		else
			p->eInfo=1;
		p->next=NULL;

		if(G.VerList[nRow].firstEdge==NULL) {
			G.VerList[nRow].firstEdge=p;
			eR=p;
		} else {
			eR->next=p;
			eR=p;  //新的尾指针
		}

		edgeNum++;   //边数加1
	}



	G.VerNum=nNum;  //图的顶点数
	if(graphType==UDG || graphType==UDN)
		G.ArcNum=edgeNum / 2;  //无向图或网的边数等于统计的数字除2
	else
		G.ArcNum=edgeNum;

	G.gKind=graphType;  //图的类型

	fclose(pFile); //关闭文件
	return true;
}

//销毁图
void graph::DestroyGraph(Graph &G) {
	EdgeNode *p,*u;
	int vID;
	for(vID=1; vID<=G.VerNum; vID++) { //循环删除每个顶点的边链表
		p=G.VerList[vID].firstEdge;
		G.VerList[vID].firstEdge=NULL;
		while(p) { //循环删除当前顶点所有的关联边
			u=p->next;  //u指向下一个边结点
			delete(p);  //删除当前边结点
			p=u;
		}
	}
	p=NULL;
	u=NULL;
	G.VerNum=-1;  //编辑图已经销毁
}

/*以上内容复制的是老师文件*/
/*以下内容为我自己实现*/
// 对无向图进行BFS遍历，输出BFS序列
void graph::bfs(Graph &G) {
	int front;   // 队头下标
	int rear;    // 队尾下标
	int now;   // 当前出队访问的顶点
	int queue[maxvertexnum + 1];  // 顺序队列
	bool visited[maxvertexnum + 1];  // 访问标记数组
	EdgeNode *p;     // 边链表指针

	// 判断无向网
	if(G.gKind != UDG && G.gKind != UDN) {
		cout << "该图不是无向图，不能进行BFS遍历。" << endl;
		return;
	}

	// 初始化访问标记
	for(int i = 1; i <= G.VerNum; i++) {
		visited[i] = false;
	}

	cout << "BFS序列为：";
	// 如果图不连通，则从每个未访问顶点重新开始BFS
	for(int i = 1; i <= G.VerNum; i++) {
		if(!visited[i]) {
			front = 0;
			rear = 0;

			// 起始顶点入队
			rear++;
			queue[rear] = i;
			visited[i] = true;

			// 队列不空时继续遍历
			while(front != rear) {
				// 队头顶点出队
				front++;
				now = queue[front];
				// 输出当前顶点
				cout << G.VerList[now].data << " ";
				// 扫描当前顶点的所有邻接点
				p = G.VerList[now].firstEdge;
				while(p != NULL) {
					// 如果邻接点没有访问过，则入队
					if(!visited[p->adjVer]) {
						rear++;
						queue[rear] = p->adjVer;
						visited[p->adjVer] = true;
					}
					// 指向下一条边
					p = p->next;
				}
			}
		}
	}
	cout << endl;
}
```

**文件：`main.cpp`**

```cpp
#include <iostream>
#include <cstdlib>
#include "grasp.h"

using namespace std;

/*
第四题：完成BFS算法，输出BFS序列。
测试数据：
	第一组：newgrasp.grp
	第二组：udTree11.grp
	第三组：udg8.grp
*/

int main() {
	graph gtool;
	Graph G;
	char fileName1[] = "newgrasp.grp";
	char fileName2[] = "udTree11.grp";
	char fileName3[] = "udg8.grp";
	int i;

	cout << "第一组数据：newgrasp.grp" << endl;
	if(gtool.CreateGraphFromFile(fileName1, G)) {
		cout << "图中顶点为：";
		for(i = 1; i <= G.VerNum; i++) {
			cout << G.VerList[i].data << " ";
		}
		cout << endl;
		gtool.bfs(G);
		gtool.DestroyGraph(G);
	}
	cout << endl;

	cout << "第二组数据：udTree11.grp" << endl;

	if(gtool.CreateGraphFromFile(fileName2, G)) {
		cout << "图中顶点为：";
		for(i = 1; i <= G.VerNum; i++) {
			cout << G.VerList[i].data << " ";
		}
		cout << endl;
		gtool.bfs(G);
		gtool.DestroyGraph(G);
	}
	cout << endl;

	cout << "第三组数据：udg8.grp" << endl;
	if(gtool.CreateGraphFromFile(fileName3, G)) {
		cout << "图中顶点为：";
		for(i = 1; i <= G.VerNum; i++) {
			cout << G.VerList[i].data << " ";
		}
		cout << endl;
		gtool.bfs(G);
		gtool.DestroyGraph(G);
	}
	cout << endl;

	system("pause");
	return 0;
}
```

### 实验题目 5：自定义迷宫并使用图算法寻找入口到出口的最短路径

**文件：`maze.h`**

```cpp
#ifndef MAZE_H
#define MAZE_H

#include <iostream>
#include <fstream>
using namespace std;

const int mazesize = 8;

// 迷宫类：使用二维数组存储一个8*8迷宫
class maze {
public:
	maze();       
	bool readfile(char fileName[]);  // 从文件读取迷宫数据、起点和终点
	void BFS();     // 生成并输出最短路径

private:
	int migong[mazesize][mazesize];  // 迷宫数组，0表示可走，1表示墙
	int startX, startY;  // 起点坐标从1开始
	int endX, endY;      // 终点坐标从1开始
};

#endif
```

**文件：`maze.cpp`**

```cpp
#include "maze.h"

//构造函数
maze::maze() {
	int i, j;

	for(i = 0; i < mazesize; i++) {
		for(j = 0; j < mazesize; j++) {
			migong[i][j] = 1;
		}
	}

	startX = 1;
	startY = 1;
	endX = mazesize;
	endY = mazesize;
}

// 从文件读取8*8迷宫数据、起点和终点坐标
bool maze::readfile(char fileName[]) {
	ifstream fin;
	int i, j;

	fin.open(fileName);

	if(!fin) {
		cout << "文件 " << fileName << " 打开失败。" << endl;
		return false;
	}

	// 读取8*8迷宫，0表示可走，1表示墙
	for(i = 0; i < mazesize; i++) {
		for(j = 0; j < mazesize; j++) {
			if(!(fin >> migong[i][j])) {
				cout << "迷宫数据读取失败。" << endl;
				fin.close();
				return false;
			}
		}
	}

	// 读取起点坐标
	if(!(fin >> startX >> startY)) {
		cout << "起点坐标读取失败。" << endl;
		fin.close();
		return false;
	}

	// 读取终点坐标
	if(!(fin >> endX >> endY)) {
		cout << "终点坐标读取失败。" << endl;
		fin.close();
		return false;
	}

	fin.close();

	// 判断起点坐标是否合法
	if(startX < 1 || startX > mazesize || startY < 1 || startY > mazesize) {
		cout << "起点坐标越界。" << endl;
		return false;
	}

	// 判断终点坐标是否合法
	if(endX < 1 || endX > mazesize || endY < 1 || endY > mazesize) {
		cout << "终点坐标越界。" << endl;
		return false;
	}

	// 判断起点和终点是否为墙
	if(migong[startX - 1][startY - 1] == 1) {
		cout << "起点是墙，无法寻找路径。" << endl;
		return false;
	}

	if(migong[endX - 1][endY - 1] == 1) {
		cout << "终点是墙，无法寻找路径。" << endl;
		return false;
	}

	cout << "文件 " << fileName << " 读取成功。" << endl;
	return true;
}

// 迷宫求最短路径：使用BFS
// 广度优先，第一次到达终点就是最短
void maze::BFS() {
	int visited[mazesize][mazesize];    // 访问标记数组
	int preX[mazesize][mazesize];   // 前驱横坐标
	int preY[mazesize][mazesize];   // 前驱纵坐标
	int queueX[mazesize * mazesize + 1];  // 队列，保存横坐标
	int queueY[mazesize * mazesize + 1];  // 队列，保存纵坐标
	int pathX[mazesize * mazesize + 1]; // 保存路径横坐标
	int pathY[mazesize * mazesize + 1]; // 保存路径纵坐标
	int dirX[4] = {-1, 1, 0, 0};  // 上、下、左、右四个方向横坐标变化
	int dirY[4] = {0, 0, -1, 1};  // 上、下、左、右四个方向纵坐标变化
	int front = 0;    // 队头
	int rear = 0;     // 队尾
	int nowX, nowY;     // 当前出队位置
	int nextX, nextY;   // 下一位置
	int found = 0;   // 是否找到终点
	int pathLen = 0;     // 路径长度

	// 初始化
	for(int i = 0; i < mazesize; i++) {
		for(int j = 0; j < mazesize; j++) {
			visited[i][j] = 0;
			preX[i][j] = -1;
			preY[i][j] = -1;
		}
	}

	// 起点入队
	rear++;
	// 文件中坐标从1开始，数组下标从0开始，所以减1
	queueX[rear] = startX - 1;
	queueY[rear] = startY - 1;
	visited[startX - 1][startY - 1] = 1;

	// 广度优先搜索最短路径
	while(front != rear) {
		front++;
		nowX = queueX[front];
		nowY = queueY[front];

		// 如果已经到达终点，则结束搜索
		if(nowX == endX - 1 && nowY == endY - 1) {
			found = 1;
			break;
		}

		// 向四个方向扩展
		for(int k = 0; k < 4; k++) {
			nextX = nowX + dirX[k];
			nextY = nowY + dirY[k];

			// 新位置必须在迷宫内部、可走并且没访问过
			if(nextX >= 0 && nextX < mazesize &&
			        nextY >= 0 && nextY < mazesize &&
			        migong[nextX][nextY] == 0 &&
			        visited[nextX][nextY] == 0) {
				rear++;
				queueX[rear] = nextX;
				queueY[rear] = nextY;
				visited[nextX][nextY] = 1;

				// 记录当前位置是从哪个位置走过来的，便于最后回溯路径
				preX[nextX][nextY] = nowX;
				preY[nextX][nextY] = nowY;
			}
		}
	}

	// 如果没找到终点，则说明不存在路径
	if(found == 0) {
		cout << "入口到出口之间不存在路径。" << endl;
		return;
	}

	// 从终点开始，根据前驱信息倒推回起点
	int tx, ty;      // 回溯路径时的临时坐标
	int px, py;      // 前驱点坐标
	// 文件中坐标从1开始，数组下标从0开始，所以减1（这就是终点） 
	tx = endX - 1;
	ty = endY - 1;

	while(tx != -1 && ty != -1) {
		pathLen++;
		pathX[pathLen] = tx;
		pathY[pathLen] = ty;

		if(tx == startX - 1 && ty == startY - 1) {
			break;
		}
		//一直找当前位置记录的前驱 
		px = preX[tx][ty];
		py = preY[tx][ty];
		tx = px;
		ty = py;
	}

	// 倒序输出，即从起点到终点
	cout << "最短路径长度为：" << pathLen - 1 << endl;
	cout << "最短路径为：" << endl;
	for(int i = pathLen; i >= 1; i--) {
		cout << "(" << pathX[i] + 1 << "," << pathY[i] + 1 << ")";
		if(i != 1) {
			cout << " -> ";
		}
	}
	cout << endl;
}
```

**文件：`main.cpp`**

```cpp
#include <iostream>
#include <cstdlib>
#include "maze.h"

using namespace std;

/*
扩展实验：
（1）用户自定义迷宫地图（可设计和实现可视化界面），
指定入口和出口，采用图相关算法寻找一条出入口之间最短路径；
*/

int main() {
	maze m1;
	maze m2;
	char fileName1[] = "maze_test1.txt";
	char fileName2[] = "maze_test2.txt";

	cout << "第一组迷宫测试数据" << endl;
	if(m1.readfile(fileName1)) {
		m1.BFS();
	}
	cout << endl;

	cout << "第二组迷宫测试数据" << endl;
	if(m2.readfile(fileName2)) {
		m2.BFS();
	}

	system("pause");
	return 0;
}
```

# 程序设计艺术与方法学

## 第1次实验

### 实验题目 1：使用 vector 与 list 完成常用容器操作

```cpp
#include <iostream>
#include <vector>
#include <list>
#include <algorithm>
#include <cstdlib>
#include <ctime>
#include <limits>
using namespace std;

// 输出 vector 中的所有元素
void print_vector(const vector<int> &v) {
	vector<int>::const_iterator it;
	if (v.empty()) {
		cout << "vector 现在为空" << endl;
		return;
	}
	for (it = v.begin(); it != v.end(); ++it) {
		cout << *it << " ";
	}
	cout << endl;
}

// 输出 list 中的所有元素
void print_list(const list<int> &l) {
	list<int>::const_iterator it;
	if (l.empty()) {
		cout << "list 现在为空" << endl;
		return;
	}
	for (it = l.begin(); it != l.end(); ++it) {
		cout << *it << " ";
	}
	cout << endl;
}

int main() {
	int i;
	int find_value;

	srand(2026);//种子 

	cout << "一、vector 的使用演示" << endl;
	vector<int> v;
	for (i = 0; i < 10; ++i) {
		v.push_back(rand() % 100);
	}
	cout << "1. 插入 10 个随机数后：" << endl;
	print_vector(v);

	int head_value = rand() % 100;
	v.insert(v.begin(), head_value);
	cout << "2. 在 vector 头部插入随机数 " << head_value << " 后：" << endl;
	print_vector(v);

	find_value = rand() % 100;
	cout << "3. 使用 find 查找随机数 " << find_value << "：" << endl;
	vector<int>::iterator vit = find(v.begin(), v.end(), find_value);
	if (vit != v.end()) {
		cout << "找到该数，位置下标为：" << (vit - v.begin()) << endl;
	} else {
		cout << "没有找到，将该数插入 vector 尾部。" << endl;
		v.push_back(find_value);
	}
	print_vector(v);

	sort(v.begin(), v.end());
	cout << "4. 使用 sort 升序排序后：" << endl;
	print_vector(v);

	if (!v.empty()) {
		v.pop_back();
	}
	cout << "5. 删除 vector 尾部元素后：" << endl;
	print_vector(v);

	v.clear();
	cout << "6. 清空 vector 后：" << endl;
	print_vector(v);

	cout << endl << "二、list 的使用演示" << endl;
	list<int> l;
	for (i = 0; i < 10; ++i) {
		l.push_back(rand() % 100);
	}
	cout << "1. 插入 10 个随机数后：" << endl;
	print_list(l);

	head_value = rand() % 100;
	l.push_front(head_value);
	cout << "2. 在 list 头部插入随机数 " << head_value << " 后：" << endl;
	print_list(l);

	find_value = rand() % 100;
	cout << "3. 使用 find 查找随机数 " << find_value << "：" << endl;
	list<int>::iterator lit = find(l.begin(), l.end(), find_value);
	if (lit != l.end()) {
		cout << "找到该数。" << endl;
	} else {
		cout << "没有找到，将该数插入 list 尾部。" << endl;
		l.push_back(find_value);
	}
	print_list(l);

	l.sort();
	cout << "4. 使用 list 自带 sort 升序排序后：" << endl;
	print_list(l);

	if (!l.empty()) {
		l.pop_back();
	}
	cout << "5. 删除 list 尾部元素后：" << endl;
	print_list(l);

	l.clear();
	cout << "6. 清空 list 后：" << endl;
	print_list(l);

	system("pause");
	return 0;
}
```

### 实验题目 2：使用 STL 算法完成 vector 的排序与查找

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <cstdlib>
#include <limits>
using namespace std;

// 比较函数
bool greater_int(int a, int b) {
	return a > b;
}

// 输出vector中的元素
void print_vector(const vector<int> &v) {
	vector<int>::const_iterator it;
	for (it = v.begin(); it != v.end(); ++it) {
		cout << *it << " ";
	}
	cout << endl;
}

int main() {
	vector<int> a;
	int i;
	int find_value;

	srand(2026);
	for (i = 0; i < 10; ++i) {
		a.push_back(rand() % 100);
	}

	cout << "原始 vector 中的 10 个随机数为：" << endl;
	print_vector(a);

	sort(a.begin(), a.end());
	cout << "使用 sort 升序排序后：" << endl;
	print_vector(a);

	sort(a.begin(), a.end(), greater_int);
	cout << "使用自定义比较函数降序排序后：" << endl;
	print_vector(a);

	cout << "请输入要查找的整数：";
	if (!(cin >> find_value)) {
		cout << "未输入有效整数，程序默认查找第一个元素。" << endl;
		cin.clear();
		find_value = a.empty() ? 0 : a[0];
	}

	vector<int>::iterator p = find(a.begin(), a.end(), find_value);
	if (p != a.end()) {
		cout << "find 找到 " << find_value << "，它在当前 vector 中的下标为：" << (p - a.begin()) << endl;
	} else {
		cout << "find 没有找到 " << find_value << "。" << endl;
	}

	vector<int>::iterator min_p = min_element(a.begin(), a.end());
	vector<int>::iterator max_p = max_element(a.begin(), a.end());
	if (min_p != a.end() && max_p != a.end()) {
		cout << "容器中的最小值为：" << *min_p << endl;
		cout << "容器中的最大值为：" << *max_p << endl;
	}

	system("pause");
	return 0;
}
```

## 第2次实验

### 实验题目 1：使用 BFS 求迷宫最短路径

```cpp
#include <iostream>
#include <queue>
#include <vector>
#include <utility>
#include <algorithm>
#include <limits>
#include <cstdlib>
using namespace std;

const int ROW = 4;
const int COL = 6;

//1 表示路，0 表示墙。
int maze[ROW][COL] = {
	{1, 1, 0, 0, 0, 0},
	{0, 1, 1, 1, 0, 0},
	{1, 1, 0, 1, 0, 0},
	{0, 0, 0, 1, 0, 0}
};

// 方向数组
int dx[4] = {0, 1, 0, -1};
int dy[4] = {1, 0, -1, 0};

struct Node {
	int x;
	int y;
};

bool bfs(Node start, Node finish, vector<Node> &path) {
	int visited[ROW][COL] = {0};
	Node pre[ROW][COL];
	queue<Node> q;
	int i;

	// 前驱数组先全部初始化为 (-1,-1)，表示该格子暂时没有前驱。
	for (i = 0; i < ROW; ++i) {
		int j;
		for (j = 0; j < COL; ++j) {
			pre[i][j].x = -1;
			pre[i][j].y = -1;
		}
	}

	visited[start.x][start.y] = 1;
	q.push(start);

	while (!q.empty()) {
		Node now = q.front();
		q.pop();

		// BFS 第一次取出终点时，得到的就是从起点到终点的最短路径。
		if (now.x == finish.x && now.y == finish.y) {
			// 从终点开始不断根据 pre 数组向前找，直到回到起点。
			Node cur = finish;
			while (cur.x != -1 && cur.y != -1) {
				path.push_back(cur);
				Node last = pre[cur.x][cur.y];
				cur = last;
			}
			// 回溯
			reverse(path.begin(), path.end());
			return true;
		}

		// 枚举当前格子的四个相邻方向。
		for (i = 0; i < 4; ++i) {
			int nx = now.x + dx[i];
			int ny = now.y + dy[i];

			// 新坐标必须在迷宫范围内、可以通过、并且之前没有访问过。
			if (nx >= 0 && nx < ROW && ny >= 0 && ny < COL && maze[nx][ny] == 1 && !visited[nx][ny]) {
				visited[nx][ny] = 1;// 入队标记
				pre[nx][ny] = now;	// 记录前驱
				// 构造新结点并加入队列，等待后续继续扩展。
				Node next;
				next.x = nx;
				next.y = ny;
				q.push(next);
			}
		}
	}
	// 队空说明不存在可行路径。
	return false;
}

int main() {
	Node start;
	Node finish;
	vector<Node> path;
	int i;

	//设置起点终点
	start.x = 0;
	start.y = 0;
	finish.x = 3;
	finish.y = 3;

	cout << "迷宫矩阵如下，1 表示可走，0 表示墙：" << endl;
	for (i = 0; i < ROW; ++i) {
		int j;
		for (j = 0; j < COL; ++j) {
			cout << maze[i][j] << " ";
		}
		cout << endl;
	}

	// 调用 BFS
	if (bfs(start, finish, path)) {
		cout << "从起点 (1,1) 到终点 (4,4) 的 BFS 最短路径为：" << endl;
		for (i = 0; i < (int)path.size(); ++i) {
			cout << "(" << path[i].x + 1 << "," << path[i].y + 1 << ")";
			if (i + 1 < (int)path.size()) {
				cout << " -> ";
			}
		}
		cout << endl;
		cout << "路径长度为：" << (int)path.size() - 1 << endl;
	} else {
		cout << "没有找到从起点到终点的路径。" << endl;
	}

	system("pause");
	return 0;
}
```

### 实验题目 2：N 皇后问题

```cpp
#include <iostream>
#include <vector>
#include <limits>
#include <cstdlib>
using namespace std;

const int MAX_N = 20;
int n;

// 表示第 row 行皇后放在第几列。
int queen_pos[MAX_N];

// used_col[col] 表示第 col 列是否已经放过皇后。
int used_col[MAX_N];

// 主对角线是否被占用。
int used_diag1[2 * MAX_N];

// 副对角线是否被占用。
int used_diag2[2 * MAX_N];

// 统计所有合法摆放方案的数量。
long long solution_count = 0;

// 输出当前的一种皇后摆放方案。
void print_solution() {
	int i;
	cout << "第 " << solution_count << " 种：";
	for (i = 0; i < n; ++i) {
		cout << "(" << i + 1 << "," << queen_pos[i] + 1 << ")";
		if (i + 1 < n) {
			cout << " ";
		}
	}
	cout << endl;
}

// dfs(row) 表示准备在第 row 行放置皇后。
void dfs(int row) {
	int col;

	// 如果 row == n，说明 0 到 n-1 行已经全部放置完成，得到一种合法方案。
	if (row == n) {
		++solution_count;
		if (n <= 10) {
			print_solution();
		}
		return;
	}

	// 当前行依次尝试每一列。
	for (col = 0; col < n; ++col) {
		int d1 = row + col;
		int d2 = row - col + n;

		// 若列、主对角线、副对角线都没有皇后，当前位置才可以放置。
		if (!used_col[col] && !used_diag1[d1] && !used_diag2[d2]) {
			// 做选择：把皇后放在 (row,col)，并修改三个占用标记。
			queen_pos[row] = col;
			used_col[col] = 1;
			used_diag1[d1] = 1;
			used_diag2[d2] = 1;

			// 继续搜索下一行。
			dfs(row + 1);

			// 撤销选择：回溯到上一层，让当前行可以尝试其他列。
			used_col[col] = 0;
			used_diag1[d1] = 0;
			used_diag2[d2] = 0;
			queen_pos[row] = -1;
		}
	}
}

int main() {
	int i;
	cout << "请输入皇后数量 N【输入 8 即为八皇后问题】：";
	if (!(cin >> n)) {
		cout << "输入错误，程序默认使用 N=8。" << endl;
		cin.clear();
		n = 8;
	}
	if (n <= 0 || n > MAX_N) {
		cout << "N 超出范围，程序默认使用 N=8。" << endl;
		n = 8;
	}

	// 初始化皇后位置 
	for (i = 0; i < MAX_N; ++i) {
		queen_pos[i] = -1;
		used_col[i] = 0;
	}

	// 初始化对角线标记。
	for (i = 0; i < 2 * MAX_N; ++i) {
		used_diag1[i] = 0;
		used_diag2[i] = 0;
	}

	cout << "开始使用回溯搜索求解 " << n << " 皇后问题。" << endl;
	if (n > 10) {
		cout << "N 较大时只统计方案总数，不逐个输出方案。" << endl;
	}

	dfs(0);
	cout << n << " 皇后问题的方案总数为：" << solution_count << endl;

	system("pause");
	return 0;
}
```

### 实验题目 3：骑士周游问题

```cpp
#include <iostream>
#include <algorithm>
#include <vector>
#include <limits>
#include <cstdlib>
using namespace std;

const int SIZE = 8;

// 0 表示该格子还没有访问。
int board[SIZE][SIZE];

// 骑士的 8 种“日”字形走法。
int dx[8] = {-2, -2, -1, -1, 1, 1, 2, 2};
int dy[8] = {-1, 1, -2, 2, -2, 2, -1, 1};

// 表示当前一步可以走到的候选格子。
struct Candidate {
	int x;
	int y;
	// degree 表示从该候选格子出发还可以继续走的格子数量。
	int degree;
};

// 判断坐标是否棋盘范围内。
bool in_board(int x, int y) {
	return x >= 0 && x < SIZE && y >= 0 && y < SIZE;
}

// 统计从(x,y)出发下一步还能走到多少个未访问格子。
int count_next_degree(int x, int y) {
	int cnt = 0;
	int i;
	for (i = 0; i < 8; ++i) {
		int nx = x + dx[i];
		int ny = y + dy[i];

		// 只统计仍在棋盘内且没有访问过的位置。
		if (in_board(nx, ny) && board[nx][ny] == 0) {
			++cnt;
		}
	}
	return cnt;
}

// Warnsdorff 启发式思想：优先尝试后续出路更少的格子
bool cmp_candidate(const Candidate &a, const Candidate &b) {
	return a.degree < b.degree;
}

bool dfs(int x, int y, int step) {
	int i;

	// 已经访问完 64 个格子，说明找到了一条完整游历路径。
	if (step == SIZE * SIZE) {
		return true;
	}

	// 保存当前格子的所有合法下一步。
	vector<Candidate> cand;
	for (i = 0; i < 8; ++i) {
		int nx = x + dx[i];
		int ny = y + dy[i];

		if (in_board(nx, ny) && board[nx][ny] == 0) {
			Candidate c;
			c.x = nx;
			c.y = ny;
			c.degree = count_next_degree(nx, ny);
			cand.push_back(c);
		}
	}

	sort(cand.begin(), cand.end(), cmp_candidate);// 按后续出路数量从小到大排序，减少后面被堵死的概率。

	// 依次尝试每个候选点。
	for (i = 0; i < (int)cand.size(); ++i) {
		// 做选择：标记下一格的访问步数。
		board[cand[i].x][cand[i].y] = step + 1;

		// 如果下一层能成功，则直接返回 true。
		if (dfs(cand[i].x, cand[i].y, step + 1)) {
			return true;
		}

		// 如果当前候选点走不通，就撤销标记，回溯后尝试下一个候选点。
		board[cand[i].x][cand[i].y] = 0;
	}

	// 所有候选点都失败，说明当前路径不可行。
	return false;
}

// 输出棋盘中每个格子的访问步数。
void print_board() {
	int i, j;
	cout << "骑士游历路径矩阵如下，数字表示第几步到达该格：" << endl;
	for (i = 0; i < SIZE; ++i) {
		for (j = 0; j < SIZE; ++j) {
			if (board[i][j] < 10) {
				cout << " ";
			}
			cout << board[i][j] << " ";
		}
		cout << endl;
	}
}

int main() {
	int sx, sy;
	int i, j;
	cout << "请输入骑士起点行号和列号，范围均为 1 到 8：";
	if (!(cin >> sx >> sy)) {
		cout << "输入错误，程序默认从 (1,1) 开始。" << endl;
		cin.clear();
		sx = 1;
		sy = 1;
	}
	if (sx < 1 || sx > 8 || sy < 1 || sy > 8) {
		cout << "输入超出范围，程序默认从 (1,1) 开始。" << endl;
		sx = 1;
		sy = 1;
	}

	// 初始化棋盘
	for (i = 0; i < SIZE; ++i) {
		for (j = 0; j < SIZE; ++j) {
			board[i][j] = 0;
		}
	}

	// 起点作为第一步访问的位置。
	board[sx - 1][sy - 1] = 1;
	cout << "开始使用深度优先搜索和 Warnsdorff 规则求解。" << endl;

	// 从起点开始搜索剩余 63 个格子。
	if (dfs(sx - 1, sy - 1, 1)) {
		print_board();
	} else {
		cout << "没有找到符合要求的路径。" << endl;
	}

	system("pause");
	return 0;
}
```

### 实验题目 4：量水问题的状态搜索

```cpp
#include <iostream>
#include <queue>
#include <vector>
#include <string>
#include <algorithm>
#include <limits>
#include <cstdlib>
using namespace std;

// 表示当前 A、B 两个容器中的水量。
struct State {
	int a;
	int b;
};

// 保存一个状态是否访问过
struct Record {
	int visited;
	int pre_a;
	int pre_b;
	string operation;
};

// 求最大公约数
int gcd_int(int a, int b) {
	while (b != 0) {
		int t = a % b;
		a = b;
		b = t;
	}
	return a;
}

// 如果新状态没有访问过，就记录前驱和操作，并把它加入 BFS 队列。
void add_state(queue<State> &q, vector<vector<Record> > &rec, int na, int nb, int pa, int pb, const string &op) {
	if (!rec[na][nb].visited) {
		// 标记新状态已经被发现。
		rec[na][nb].visited = 1;

		// 保存从哪个状态转移而来，便于最后倒推步骤。
		rec[na][nb].pre_a = pa;
		rec[na][nb].pre_b = pb;
		rec[na][nb].operation = op;

		// 把新状态压入队列，后续继续扩展它的六种操作。
		State s;
		s.a = na;
		s.b = nb;
		q.push(s);
	}
}

int main() {
	int cap_a, cap_b, target;
	cout << "请输入两个容器容量和目标水量 L，例如 3 5 4：";
	if (!(cin >> cap_a >> cap_b >> target)) {
		cout << "输入错误。" << endl;
		system("pause");
		return 0;
	}

	if (cap_a <= 0 || cap_b <= 0 || target < 0 || (target > cap_a && target > cap_b)) {
		cout << "No Solution" << endl;
		system("pause");
		return 0;
	}

	// 若 target 不能被两个容量的最大公约数整除，则不可能倒出该水量。
	if (target != 0 && target % gcd_int(cap_a, cap_b) != 0) {
		cout << "No Solution" << endl;
		system("pause");
		return 0;
	}

	vector<vector<Record> > rec(cap_a + 1, vector<Record>(cap_b + 1));
	queue<State> q;

	// 初始化
	State start;
	start.a = 0;
	start.b = 0;
	rec[0][0].visited = 1;
	rec[0][0].pre_a = -1;
	rec[0][0].pre_b = -1;
	q.push(start);

	// finish 用来保存第一次找到的目标状态。
	State finish;
	finish.a = -1;
	finish.b = -1;

	// BFS 按操作次数从少到多扩展状态。
	while (!q.empty()) {
		State cur = q.front();
		q.pop();

		// 只要任意一个容器中水量等于目标，就找到了最少步数方案。
		if (cur.a == target || cur.b == target) {
			finish = cur;
			break;
		}

		add_state(q, rec, cap_a, cur.b, cur.a, cur.b, "装满 A 容器");// 1. 装满 A 容器

		add_state(q, rec, cur.a, cap_b, cur.a, cur.b, "装满 B 容器"); // 2. 装满 B 容器

		add_state(q, rec, 0, cur.b, cur.a, cur.b, "倒空 A 容器"); // 3. 倒空 A 容器。

		add_state(q, rec, cur.a, 0, cur.a, cur.b, "倒空 B 容器");  // 4. 倒空 B 容器。

		// 5. A 向 B 倒水，倒水量取“当前 A 中水量”和“B 剩余容量”的较小值。
		int pour = min(cur.a, cap_b - cur.b);
		add_state(q, rec, cur.a - pour, cur.b + pour, cur.a, cur.b, "将 A 中的水倒入 B，直到 A 空或 B 满");

		// 6. B 向 A 倒水，倒水量取“当前 B 中水量”和“A 剩余容量”的较小值。
		pour = min(cur.b, cap_a - cur.a);
		add_state(q, rec, cur.a + pour, cur.b - pour, cur.a, cur.b, "将 B 中的水倒入 A，直到 B 空或 A 满");
	}

	if (finish.a == -1) {
		cout << "No Solution" << endl;
	} else {
		vector<State> states;
		vector<string> ops;
		State cur = finish;

		// 从终点状态不断找前驱
		while (cur.a != -1 && cur.b != -1) {
			states.push_back(cur);
			ops.push_back(rec[cur.a][cur.b].operation);
			State pre;
			pre.a = rec[cur.a][cur.b].pre_a;
			pre.b = rec[cur.a][cur.b].pre_b;
			cur = pre;
		}

		// 反转后得到从初始状态到目标状态的正确顺序。
		reverse(states.begin(), states.end());
		reverse(ops.begin(), ops.end());

		cout << "找到装出 " << target << " 升水的步骤：" << endl;
		cout << "初始状态：(A=0, B=0)" << endl;
		int i;
		for (i = 1; i < (int)states.size(); ++i) {
			cout << i << ". " << ops[i] << "，得到状态：(A=" << states[i].a << ", B=" << states[i].b << ")" << endl;
		}
	}

	system("pause");
	return 0;
}
```

## 第3次实验

### 实验题目 1：使用 Jarvis 步进法求凸包

```cpp
#include <iostream>
#include <vector>
#include <cmath>
#include <algorithm>
#include <iomanip>
#include <limits>
#include <cstdlib>
using namespace std;

const double EPS = 1e-9;

struct Point {
	double x;
	double y;
};

// cross(a,b,c) 计算向量 ab 与 ac 的叉积。
double cross(Point a, Point b, Point c) {
	return (b.x - a.x) * (c.y - a.y) - (b.y - a.y) * (c.x - a.x);
}

// 计算两点距离平方
double dist2(Point a, Point b) {
	double dx = a.x - b.x;
	double dy = a.y - b.y;
	return dx * dx + dy * dy;
}

// 判断两个浮点坐标点是否可以认为相同。
bool same_point(Point a, Point b) {
	return fabs(a.x - b.x) < EPS && fabs(a.y - b.y) < EPS;
}

// 使用 Jarvis 步进法寻找凸包，思想是从一个边界点开始不断“包住”所有点。
vector<Point> jarvis(vector<Point> p) {
	vector<Point> hull;
	int n = (int)p.size();
	int start = 0;
	int i;

	// 不足 3 个点无法形成真正的凸多边形，直接返回原点集。
	if (n < 3) {
		return p;
	}

	// 选择 y 最小的点作为起点；若 y 相同，选择 x 更小的点，保证起点一定在凸包上。
	for (i = 1; i < n; ++i) {
		if (p[i].y < p[start].y || (fabs(p[i].y - p[start].y) < EPS && p[i].x < p[start].x)) {
			start = i;
		}
	}

	int cur = start;
	do {
		hull.push_back(p[cur]);// 当前点已经确定是凸包上的一个顶点。
		int next = (cur + 1) % n;// 先随便选择一个不是当前点的点作为下一点候选。

		// 扫描所有点，找出相对于当前点最外侧的那个点。
		for (i = 0; i < n; ++i) {
			if (i == cur) {
				continue;
			}
			double c = cross(p[cur], p[next], p[i]);
			// c < 0 表示 p[i] 比当前 next 更靠外侧；
			// c == 0 时取更远的点，避免凸包边只走到中间点。
			if (c < -EPS || (fabs(c) < EPS && dist2(p[cur], p[i]) > dist2(p[cur], p[next]))) {
				next = i;
			}
		}

		// 移动到下一凸包顶点。
		cur = next;
	} while (cur != start);

	return hull;
}

int main() {
	int n;
	int i;
	vector<Point> points;
	cout << "请输入点的个数：";
	if (!(cin >> n) || n <= 0) {
		cout << "输入错误。" << endl;
		system("pause");
		return 0;
	}

	cout << "请依次输入每个点的 x 和 y 坐标：" << endl;
	for (i = 0; i < n; ++i) {
		Point t;
		cin >> t.x >> t.y;
		points.push_back(t);
	}

	// 调用 Jarvis 算法求凸包。
	vector<Point> hull = jarvis(points);
	cout << fixed << setprecision(2);
	cout << "凸包顶点按逆时针方向输出如下：" << endl;
	for (i = 0; i < (int)hull.size(); ++i) {
		cout << "(" << hull[i].x << ", " << hull[i].y << ")" << endl;
	}

	system("pause");
	return 0;
}
```

### 实验题目 2：判断两条线段是否相交

```cpp
#include <iostream>
#include <vector>
#include <cmath>
#include <iomanip>
#include <limits>
#include <cstdlib>
using namespace std;

const double EPS = 1e-9;

struct Point {
	double x;
	double y;
};

// 计算向量 ab 与 ac 的叉积
double cross(Point a, Point b, Point c) {
	return (b.x - a.x) * (c.y - a.y) - (b.y - a.y) * (c.x - a.x);
}

// 判断两个点是否重合
bool same_point(Point a, Point b) {
	return fabs(a.x - b.x) < EPS && fabs(a.y - b.y) < EPS;
}

// 在 p、a、b 共线的前提附近，判断 p 是否落在线段 ab 的矩形范围内。
bool on_segment(Point p, Point a, Point b) {
	return fabs(cross(a, b, p)) < EPS &&
	       p.x >= min(a.x, b.x) - EPS && p.x <= max(a.x, b.x) + EPS &&
	       p.y >= min(a.y, b.y) - EPS && p.y <= max(a.y, b.y) + EPS;
}

// 判断线段 ab 与线段 cd 是否相交。
bool segments_intersect(Point a, Point b, Point c, Point d) {
	// c1、c2 判断 c、d 在线段 ab 的哪一侧；c3、c4 判断 a、b 在线段 cd 的哪一侧。
	double c1 = cross(a, b, c);
	double c2 = cross(a, b, d);
	double c3 = cross(c, d, a);
	double c4 = cross(c, d, b);

	// 一般相交：两条线段的端点分别位于另一条线段的两侧。
	if (((c1 > EPS && c2 < -EPS) || (c1 < -EPS && c2 > EPS)) &&
	        ((c3 > EPS && c4 < -EPS) || (c3 < -EPS && c4 > EPS))) {
		return true;
	}

	// 特殊相交：某个端点恰好落在另一条线段上。
	if (fabs(c1) < EPS && on_segment(c, a, b)) return true;
	if (fabs(c2) < EPS && on_segment(d, a, b)) return true;
	if (fabs(c3) < EPS && on_segment(a, c, d)) return true;
	if (fabs(c4) < EPS && on_segment(b, c, d)) return true;
	return false;
}

// 检查点序列是否能构成简单多边形。
bool is_polygon(const vector<Point> &p) {
	int n = (int)p.size();
	int i, j;

	// 顶点数少于 3 一定不能构成多边形。
	if (n < 3) {
		return false;
	}

	// 相邻两个顶点不能重合，否则边长为 0。
	for (i = 0; i < n; ++i) {
		if (same_point(p[i], p[(i + 1) % n])) {
			return false;
		}
	}

	// 任意两条非相邻边不能相交，否则是自交图形，不是简单多边形。
	for (i = 0; i < n; ++i) {
		Point a1 = p[i];
		Point a2 = p[(i + 1) % n];
		for (j = i + 1; j < n; ++j) {
			// 相邻边共享端点，这是多边形的正常连接，不能按非法相交处理。
			if (j == i || (i + 1) % n == j || (j + 1) % n == i) {
				continue;
			}
			Point b1 = p[j];
			Point b2 = p[(j + 1) % n];
			if (segments_intersect(a1, a2, b1, b2)) {
				return false;
			}
		}
	}
	return true;
}

// 使用鞋带公式计算简单多边形面积。
double polygon_area(const vector<Point> &p) {
	double sum = 0.0;
	int n = (int)p.size();
	int i;

	// 累加 x_i*y_{i+1}-x_{i+1}*y_i，最后取绝对值再除以 2。
	for (i = 0; i < n; ++i) {
		int j = (i + 1) % n;
		sum += p[i].x * p[j].y - p[j].x * p[i].y;
	}
	return fabs(sum) / 2.0;
}

int main() {
	int n;
	int case_no = 1;
	cout << "请输入多边形顶点个数 n，输入 0 结束：" << endl;
	while (cin >> n && n != 0) {
		vector<Point> p;
		int i;

		// 按题目给定顺序读入多边形顶点。
		for (i = 0; i < n; ++i) {
			Point t;
			cin >> t.x >> t.y;
			p.push_back(t);
		}

		if (case_no > 1) {
			cout << endl;
		}
		cout << "Figure " << case_no << ": ";

		// 先判断合法性，再计算面积
		if (!is_polygon(p) || polygon_area(p) < EPS) {
			cout << "Impossible" << endl;
		} else {
			cout << fixed << setprecision(2) << polygon_area(p) << endl;
		}
		++case_no;
		cout << "请输入多边形顶点个数 n，输入 0 结束：" << endl;
	}

	system("pause");
	return 0;
}
```

### 实验题目 3：分类判断两条线段的几何关系

```cpp
#include <iostream>
#include <cmath>
#include <limits>
#include <cstdlib>
using namespace std;

const double EPS = 1e-9;

struct Point {
	double x;
	double y;
};

// 叉积用于判断 c 在有向线段 ab 的左侧、右侧还是线上。
double cross(Point a, Point b, Point c) {
	return (b.x - a.x) * (c.y - a.y) - (b.y - a.y) * (c.x - a.x);
}

// 判断点 p 是否在线段 ab 上：既要共线，也要坐标落在线段端点范围内。
bool on_segment(Point p, Point a, Point b) {
	return fabs(cross(a, b, p)) < EPS &&
	       p.x >= min(a.x, b.x) - EPS && p.x <= max(a.x, b.x) + EPS &&
	       p.y >= min(a.y, b.y) - EPS && p.y <= max(a.y, b.y) + EPS;
}

// 把浮点数转换为符号
int sign(double x) {
	if (x > EPS) return 1;
	if (x < -EPS) return -1;
	return 0;
}

// 分类判断线段 ab 与线段 cd 的关系。
void judge(Point a, Point b, Point c, Point d) {
	// 计算四个叉积，分别表示端点在另一条线段两侧的情况。
	double c1 = cross(a, b, c);
	double c2 = cross(a, b, d);
	double c3 = cross(c, d, a);
	double c4 = cross(c, d, b);

	// 转换成 -1、0、1 后，更容易判断是否异号。
	int s1 = sign(c1);
	int s2 = sign(c2);
	int s3 = sign(c3);
	int s4 = sign(c4);

	// 严格相交
	if (s1 * s2 < 0 && s3 * s4 < 0) {
		cout << "判断结果：两条线段严格相交。" << endl;
		return;
	}

	// 端点相交或共线重合：至少有一个叉积为 0，并且对应点落在线段上。
	if ((s1 == 0 && on_segment(c, a, b)) ||
	        (s2 == 0 && on_segment(d, a, b)) ||
	        (s3 == 0 && on_segment(a, c, d)) ||
	        (s4 == 0 && on_segment(b, c, d))) {
		// 四个叉积都为 0，说明两条线段在同一条直线上，需要按共线重合处理。
		if (s1 == 0 && s2 == 0 && s3 == 0 && s4 == 0) {
			cout << "判断结果：两条线段共线，并且存在端点重合或部分重合。" << endl;
		} else {
			cout << "判断结果：两条线段在端点处相交。" << endl;
		}
		return;
	}

	// 以上条件都不满足，说明两条线段没有公共点。
	cout << "判断结果：两条线段不相交。" << endl;
}

int main() {
	Point a, b, c, d;
	cout << "请输入第一条线段两个端点 x1 y1 x2 y2：";
	if (!(cin >> a.x >> a.y >> b.x >> b.y)) {
		cout << "输入错误。" << endl;
		system("pause");
		return 0;
	}
	cout << "请输入第二条线段两个端点 x3 y3 x4 y4：";
	if (!(cin >> c.x >> c.y >> d.x >> d.y)) {
		cout << "输入错误。" << endl;
		system("pause");
		return 0;
	}

	// 调用判断函数输出线段关系。
	judge(a, b, c, d);

	system("pause");
	return 0;
}
```

### 实验题目 4：墙与门问题：构造可视图并求最短路径

```cpp
#include <iostream>
#include <vector>
#include <cmath>
#include <iomanip>
#include <limits>
#include <cstdlib>
using namespace std;

const double EPS = 1e-9;
const double INF = 1e100;

struct Point {
	double x;
	double y;
};

// Wall 表示一面竖直墙，x 为墙的横坐标，y是两个门洞的端点。
struct Wall {
	double x;
	double y[4];
};

// 计算两点之间的欧氏距离，作为可视图边权。
double distance_point(Point a, Point b) {
	double dx = a.x - b.x;
	double dy = a.y - b.y;
	return sqrt(dx * dx + dy * dy);
}

// 判断两个一维区间内部是否有重叠。
bool overlap_interval(double l1, double r1, double l2, double r2) {
	double l = max(l1, l2);
	double r = min(r1, r2);
	return l < r - EPS;
}

// 判断线段 ab 是否穿过墙体中从 low 到 high 的一段。
bool cross_wall_segment(Point a, Point b, double wall_x, double low, double high) {
	double minx = min(a.x, b.x);
	double maxx = max(a.x, b.x);

	// 路径恰好竖直时，单独判断它是否与墙在同一条竖线上。
	if (fabs(a.x - b.x) < EPS) {
		if (fabs(a.x - wall_x) > EPS) {
			return false;
		}
		// 若竖直路径和墙体内部有重叠，则说明穿墙，不可见。
		return overlap_interval(min(a.y, b.y), max(a.y, b.y), low, high);
	}

	// 如果墙的 x 坐标不在路径横坐标范围内，则这条路径不可能穿过该墙。
	if (wall_x < minx - EPS || wall_x > maxx + EPS) {
		return false;
	}

	// 求路径与墙所在竖直直线 x=wall_x 的交点纵坐标。
	double y = a.y + (b.y - a.y) * (wall_x - a.x) / (b.x - a.x);

	// 交点落在墙体开区间内部，说明这条直线路径穿墙。
	if (y > low + EPS && y < high - EPS) {
		return true;
	}
	return false;
}

// 若两点连线不穿过任何实际墙体，则两点之间可以直接连边。
bool visible(Point a, Point b, const vector<Wall> &walls) {
	int i;
	for (i = 0; i < (int)walls.size(); ++i) {
		const Wall &w = walls[i];

		// 每面竖墙有两个门洞，所以真正的墙体分成三段。
		if (cross_wall_segment(a, b, w.x, 0.0, w.y[0])) return false;
		if (cross_wall_segment(a, b, w.x, w.y[1], w.y[2])) return false;
		if (cross_wall_segment(a, b, w.x, w.y[3], 10.0)) return false;
	}
	return true;
}

// 在可视图上使用 Dijkstra 算法求起点到终点的最短路。
void dijkstra(const vector<Point> &points, const vector<Wall> &walls) {
	int n = (int)points.size();
	vector<vector<double> > g(n, vector<double>(n, INF));
	vector<double> dist(n, INF);
	vector<int> used(n, 0);
	int i, j;

	// 枚举任意两点，若两点可见，就建立一条无向边，边权为直线距离。
	for (i = 0; i < n; ++i) {
		for (j = i + 1; j < n; ++j) {
			if (visible(points[i], points[j], walls)) {
				g[i][j] = g[j][i] = distance_point(points[i], points[j]);
			}
		}
	}

	// 0 号点是起点，1 号点是终点。
	dist[0] = 0.0;
	for (i = 0; i < n; ++i) {
		int u = -1;

		// 找出当前未确定最短路的点中 dist 最小的一个。
		for (j = 0; j < n; ++j) {
			if (!used[j] && (u == -1 || dist[j] < dist[u])) {
				u = j;
			}
		}

		// 如果找不到可达点，说明剩余点都不可达。
		if (u == -1 || dist[u] >= INF / 2) {
			break;
		}

		// 确定 u 的最短距离。
		used[u] = 1;

		// 用 u 作为中转点，尝试更新其他点的距离。
		for (j = 0; j < n; ++j) {
			if (!used[j] && dist[j] > dist[u] + g[u][j]) {
				dist[j] = dist[u] + g[u][j];
			}
		}
	}

	cout << fixed << setprecision(2);
	cout << "从 (0,5) 到 (10,5) 的最短路长度为：" << dist[1] << endl;
}

int main() {
	int wall_count;
	int i, j;
	cout << "请输入墙的个数，范围 0 到 18：";
	if (!(cin >> wall_count) || wall_count < 0 || wall_count > 18) {
		cout << "输入错误。" << endl;
		system("pause");
		return 0;
	}

	vector<Wall> walls;
	vector<Point> points;
	Point start;
	Point finish;

	// 房间入口和出口固定为 (0,5) 与 (10,5)。
	start.x = 0.0;
	start.y = 5.0;
	finish.x = 10.0;
	finish.y = 5.0;
	points.push_back(start);
	points.push_back(finish);

	cout << "每面墙输入：x y1 y2 y3 y4，其中 [y1,y2] 和 [y3,y4] 是两个门。" << endl;
	for (i = 0; i < wall_count; ++i) {
		Wall w;
		cin >> w.x >> w.y[0] >> w.y[1] >> w.y[2] >> w.y[3];
		walls.push_back(w);

		for (j = 0; j < 4; ++j) {
			Point p;
			p.x = w.x;
			p.y = w.y[j];
			points.push_back(p);
		}
	}
	
	dijkstra(points, walls);

	system("pause");
	return 0;
}
```

## 第4次实验

### 实验题目 1：最长公共子序列（LCS）

```cpp
#include <iostream>
#include <vector>
#include <string>
#include <algorithm>
#include <limits>
#include <cstdlib>
using namespace std;

int main() {
	string a, b;
	cout << "请输入第一个字符串 X：";
	cin >> a;
	cout << "请输入第二个字符串 Y：";
	cin >> b;

	int n = (int)a.size();
	int m = (int)b.size();

	// dp[i][j] 表示 a 的前 i 个字符与 b 的前 j 个字符的 LCS 长度。
	vector<vector<int> > dp(n + 1, vector<int>(m + 1, 0));
	int i, j;

	// 从短前缀逐步扩展到完整字符串。
	for (i = 1; i <= n; ++i) {
		for (j = 1; j <= m; ++j) {
			if (a[i - 1] == b[j - 1]) {
				dp[i][j] = dp[i - 1][j - 1] + 1;
			} else {
				dp[i][j] = max(dp[i - 1][j], dp[i][j - 1]);
			}
		}
	}

	string ans;
	i = n;
	j = m;

	// 从 dp 表右下角反向寻找一条具体的最长公共子序列。
	while (i > 0 && j > 0) {
		if (a[i - 1] == b[j - 1]) {
			// 字符相同，说明它属于当前恢复出的公共子序列。
			ans.push_back(a[i - 1]);
			--i;
			--j;
		} else if (dp[i - 1][j] >= dp[i][j - 1]) {
			// 上方值更大或相等，说明可以舍弃 a 的当前字符。
			--i;
		} else {
			// 左方值更大，说明可以舍弃 b 的当前字符。
			--j;
		}
	}

	// 回溯时反转。
	reverse(ans.begin(), ans.end());

	cout << "最长公共子序列长度为：" << dp[n][m] << endl;
	cout << "最长公共子序列为：" << ans << endl;

	system("pause");
	return 0;
}
```

### 实验题目 2：编辑距离及具体编辑操作恢复

```cpp
#include <iostream>
#include <vector>
#include <string>
#include <algorithm>
#include <limits>
#include <sstream>
#include <cstdlib>
using namespace std;

string int_to_string(int x) {
	stringstream ss;
	ss << x;
	return ss.str();
}

struct Operation {
	string text;
};

int main() {
	string a, b;
	cout << "请输入原字符串 a：";
	cin >> a;
	cout << "请输入目标字符串 b：";
	cin >> b;

	int n = (int)a.size();
	int m = (int)b.size();

	// dp[i][j] 表示 a 的前 i 个字符变为 b 的前 j 个字符所需的最少操作数。
	vector<vector<int> > dp(n + 1, vector<int>(m + 1, 0));
	int i, j;

	// 初始化第一列：把 a 的前 i 个字符变成空串，只能删除 i 次。
	for (i = 0; i <= n; ++i) {
		dp[i][0] = i;
	}

	// 初始化第一行：把空串变成 b 的前 j 个字符，只能插入 j 次。
	for (j = 0; j <= m; ++j) {
		dp[0][j] = j;
	}

	// 逐格填写 DP 表。
	for (i = 1; i <= n; ++i) {
		for (j = 1; j <= m; ++j) {
			if (a[i - 1] == b[j - 1]) {
				// 最后一个字符相同，不需要新增操作。
				dp[i][j] = dp[i - 1][j - 1];
			} else {
				// 删除 a[i-1]、插入 b[j-1]、替换 a[i-1] 三种操作取最小值。
				int del_cost = dp[i - 1][j] + 1;
				int ins_cost = dp[i][j - 1] + 1;
				int rep_cost = dp[i - 1][j - 1] + 1;
				dp[i][j] = min(del_cost, min(ins_cost, rep_cost));
			}
		}
	}

	vector<Operation> ops;
	i = n;
	j = m;

	// 从 dp[n][m] 反向回溯到 dp[0][0]，恢复一种最优操作序列。
	while (i > 0 || j > 0) {
		Operation op;
		if (i > 0 && j > 0 && a[i - 1] == b[j - 1] && dp[i][j] == dp[i - 1][j - 1]) {
			// 字符相同且来自左上角，说明这个字符不需要修改。
			--i;
			--j;
		} else if (i > 0 && j > 0 && dp[i][j] == dp[i - 1][j - 1] + 1) {
			// 来自左上角加 1，表示执行替换操作。
			op.text = "将原串第 " + int_to_string(i) + " 个字符 '" + string(1, a[i - 1]) + "' 替换为 '" + string(1, b[j - 1]) + "'";
			ops.push_back(op);
			--i;
			--j;
		} else if (i > 0 && dp[i][j] == dp[i - 1][j] + 1) {
			// 来自上方加 1，表示删除 a 的当前字符。
			op.text = "删除原串第 " + int_to_string(i) + " 个字符 '" + string(1, a[i - 1]) + "'";
			ops.push_back(op);
			--i;
		} else {
			// 来自左方加 1，表示在当前位置前插入 b 的当前字符。
			op.text = "在原串第 " + int_to_string(i + 1) + " 个位置前插入字符 '" + string(1, b[j - 1]) + "'";
			ops.push_back(op);
			--j;
		}
	}

	// 回溯得到的操作是倒序，需要反转后再输出。
	reverse(ops.begin(), ops.end());

	cout << "最少变换次数为：" << dp[n][m] << endl;
	cout << "一种可行的变换步骤如下：" << endl;
	if (ops.empty()) {
		cout << "两个字符串相同，不需要操作。" << endl;
	} else {
		for (i = 0; i < (int)ops.size(); ++i) {
			cout << i + 1 << ". " << ops[i].text << endl;
		}
	}

	system("pause");
	return 0;
}
```

### 实验题目 3：最大子矩阵和

```cpp
#include <iostream>
#include <vector>
#include <limits>
#include <cstdlib>
using namespace std;

struct Answer {
	int sum;
	int top;
	int bottom;
	int left;
	int right;
};

int main() {
	int n, m;
	cout << "请输入矩阵行数和列数：";
	if (!(cin >> n >> m) || n <= 0 || m <= 0) {
		cout << "输入错误。" << endl;
		system("pause");
		return 0;
	}

	vector<vector<int> > a(n, vector<int>(m));
	int i, j;
	cout << "请输入矩阵元素：" << endl;
	for (i = 0; i < n; ++i) {
		for (j = 0; j < m; ++j) {
			cin >> a[i][j];
		}
	}

	// ans 保存目前找到的最大和以及对应子矩阵边界。
	Answer ans;
	ans.sum = -2147483647;
	ans.top = ans.bottom = ans.left = ans.right = 0;

	// 枚举子矩阵的上边界 top。
	int top;
	for (top = 0; top < n; ++top) {

		vector<int> col_sum(m, 0);

		// 枚举子矩阵的下边界 bottom。
		int bottom;
		for (bottom = top; bottom < n; ++bottom) {
			// 每次 bottom 下移一行，就把这一行累加到 col_sum 中。
			for (j = 0; j < m; ++j) {
				col_sum[j] += a[bottom][j];
			}

			// 当前上下边界固定后，问题变成在 col_sum 中找最大连续子段和。
			int current_sum = col_sum[0];
			int current_left = 0;

			// 先用第 0 列更新一次答案，避免全负数矩阵出错。
			if (current_sum > ans.sum) {
				ans.sum = current_sum;
				ans.top = top;
				ans.bottom = bottom;
				ans.left = 0;
				ans.right = 0;
			}

			// Kadane 算法
			for (j = 1; j < m; ++j) {
				if (current_sum < 0) {
					// 前面的和已经为负，不如从当前列重新开始。
					current_sum = col_sum[j];
					current_left = j;
				} else {
					// 前面的和非负，继续把当前列加入子段。
					current_sum += col_sum[j];
				}

				// 如果当前子段和更大，就更新最大答案及四个边界。
				if (current_sum > ans.sum) {
					ans.sum = current_sum;
					ans.top = top;
					ans.bottom = bottom;
					ans.left = current_left;
					ans.right = j;
				}
			}
		}
	}

	cout << "所有子矩阵中的最大和为：" << ans.sum << endl;
	cout << "对应子矩阵位置为：第 " << ans.top + 1 << " 行到第 " << ans.bottom + 1
	     << " 行，第 " << ans.left + 1 << " 列到第 " << ans.right + 1 << " 列。" << endl;

	system("pause");
	return 0;
}
```
