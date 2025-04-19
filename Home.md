# 6주차 내용정리 
## 포인터 
- 포인터: 메모리 주소를 저장하는 변수 
- 일반 변수 : 값 저장 포인터: 값이 저장된 주소 저장 
- **주소-> 변수[*]**, **변수->주소(&)**

```c
int = 10;      // 일반 변수 
int *k =  &n;  // 포인터 변수, 변수 a의 주소를 저장 

printf("%d %d\n", n, *k);
```

### 포인터 기본 문법 
포인터 선언 
- 포인터 선언이란?
- 어떤 타입의 값을 가리킬 포인터를 만들겠다고 알려주는것
기본형 
```
c

<자료형>*<포인터 이름>;
```
- 자료형 : 포인터가 가리키는 데이터의 타입 ex) int, charm float등 
- *: 포인터라는 걸 표시 
- 포인터 이름: 변수 이름
 
```c
int *p;   // int형 데이터를 가리키는 포인터 
char *p   // char형 데이터를 가리키는 포인터 
float *p  // float형 데이터를 가리키는 포인터 
```

주소 연산자 &(앰퍼샌드)
- 변수 앞에 붙이면 그 변수의 메모리 주소를 가져오는 연산자 
- **&a = a의 "주소" 를 의미** 
- %p = 포인터(주소)를 출력할 때 쓰는 형식 지정자 
```c
int a = 5; 
int *p = &a;   //a의 주소를 p에 저장 
```
간접 참조 연산자 (*)
- 애스테리크(포인트 연산자) 
- 용도
1. 포인터 변수 선언할 때 
2. 포인터가 가리키는 값에 접근할 때 
```c
*p = 20; // p가 가리키는 주소에 있는 값을 20으로 설정
```

이중포인터(Pointer to Pointer) 
- 포인터를 가리키는 포인터도 가능 
```c
int n = 10;
int *p = &a;
int **pp = &p;

printf("%d\n", **pp); //10 출력 
```

# 코드
## 기본 코드 
```c
#include <stdio.h> 
int main() 
{
         int n =10;

         print ("data : %d\n" , n ); 
}
```
## 코드 1..(1) 
```c
#include <stdio.h>
int Increment(int k)
{
	return 11;
}
int main() {

	int n = 10;  // main 함수 안에서 n을 10으로 초기화 

	printf("data : %d\n", n); // printf로 n의 값을 출력-> 10이 출력 
	n = Increment(n); //++n;  // 이 코드를 실행시, Increment함수에 n(10)을 넘겨줌
	printf("data : %d\n", n); // Increment함수는 입력값 k와는 상관없이 무조건 11을 반환함-> 11 출력
}
```

### 결과
```c
data : 10
data : 11
```

### 설명 
중요한 포인트 부분 
- **Increment(int k)함수는 k를 사용하지 않고, 무조건 11을 반환함** 
- //++n; 이 부분은 주석 처리돼 있어서 실행을 안함 
- 만약 ++n;을 썼다면 n이 11이 됐겠지만 지금은 Increment(n)으로 처리함 

## 코드1..(2)
```c
#include <stdio.h>
int Increment(int k)
{
	return k+1;
}
int main() {

	int n = 10;

	printf("data : %d\n", n);
	n = Increment(n); //++n;
	printf("data : %d\n", n);
	n = Increment(n); //++n;
	printf("data : %d\n", n);
	n = Increment(n); //++n;
	printf("data : %d\n", n);
}
```

### 결과 
```c
data : 10
data : 11
data : 12
data : 13
```
 
### 설명 
- Increment (int K) 함수는 입력받은 값 K에 1을 더해서 반환함 
- n은 처음에 10으로 시작 
- n = Increment(n); 을 호출하면, n은 1씩 증가함 
- 그때마다 printf로 현재 값을 출력함
- 결과적으로 printf로 현재 값을 출력함 
- n = Increment(n); 이 부분은  ++n; 과 거의 같은 의미임

### 코드 2..(1) 
```c
#include <stdio.h>
void PrintA() {
	printf("PrintA()\n");
}
void PrintB() {
	printf("PrintB()\n");
}
void PrintC() {
	printf("PrintC()\n");
}
int main() {
	PrintA();
	PrintC();
	PrintB();
}
```

### 결과 
```c
PrintA()
PrintC()
PrintB()
```
### 설명 
- 함수 호출
- main()함수 실행-> Printf()함수 호출 출력-> PrintC()함수-> PrintB() 호출 
- 출력 순서는 호출 순서를 따라감 

### 추가 설명 
- void: **리턴값이 없다**는 뜻임 
- Printf: 화면에 문자열을 출력해주는 함수 
- 함수들은 따로따로 정의되어 있고, main()함수에서 원하는 순서로 불러씀 
-PrintA(), PrintB(), PrintC() 각각 독립적인 함수 

## 코드 2..(2) 
```c 
#include <stdio.h>
void PrintA() {
	printf("PrintA()\n");
}
void PrintB() {
	PrintA();
	printf("PrintB()\n");
}
void PrintC() {
	PrintB();
	printf("PrintC()\n");
}
int main() {
	PrintA();
	PrintB();
	PrintC();
}
```

### 결과 
```c
PrintA()
PrintA()
PrintB()
PrintA()
PrintB()
PrintC()
```

### 설명
- main()함수 시작-> 다음 순서로 함수들이 호출됨 
- 순서
1. PrintA() 호출-> PrintA() 출력: PrintA 

2. PrintB()호출
- Printf(" PrintB()\n"-> Printb()출력: PrintB()

3. PrintC()호출 
- Printf("PrintC()\n"); -> PrintC()출력: PrintC()


## 코드 3..(1)
```c
#include <stdio.h>
int main() {
	int n = 10;
	int k = n;

	n = 100;

	printf("%d %d\n", n, k);
	//return 0;
	
}
```

### 결과 
```c
100 10
```

### 설명 
1. n = 10;
- n은 10이 됨 
2. K =n;
- k에 n값을 복사 
- 이 시점에서도 k=10임 
3. n =100; 
- n의 값을 100으로 바꿈
- K는 그대로 10임 (값을 복사했을 뿐, 연결된 것이 아님 
4. printf("%d %d\n", n, k);
- n과 k를 출력


## 코드 3..(2) 
```c
#include <stdio.h>
int main() {
	int n = 10;
	int* k = &n;

	n = 100;

	printf("%d %d\n", n, *k);
	printf("%d %d\n", &n, k);
	//return 0;

}
```

### 결과 
```c
100 100
45087348 45087348
```

### 설명 
1. n = 10;
- n에 10이 저장됨 
2. int* k= &n; 
- k는 포인터임
- k에는 n의 주소가 저장됨(즉, k는 n을 가리킴)
3. n=100;
- n의 값을 100으로 변경
- 그런데 k는 여전히 n의 주소를 가리키고 있음-> *k는 여전히 n의 주소를 가리키고 있음
- *k를 통해서도 n의 바뀐 값(100) 을 읽을 수 있음 
4. Printf("%d %d\n", n, *k);
- n은 100
- *k는 포인터 k가 가리키는 곳의 값=> 100
- -> 출력: 100 100

