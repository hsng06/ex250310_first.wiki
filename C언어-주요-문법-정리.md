C 언어의 주요 문법

1. 기본 문법

① 주석 (Comments)

// 한 줄 주석
/* 여러 줄
   주석 */



⸻

② 변수와 자료형 (Variables & Data Types)

int a = 10;       // 정수형 변수
float b = 3.14;   // 실수형 변수
char c = 'A';     // 문자형 변수
double d = 3.1415; // 배정밀도 실수형 변수

	•	기본 자료형: int, float, char, double
	•	부호 지정: signed(기본값), unsigned
	•	크기 지정: short, long

⸻

③ 입출력 (Input & Output)

#include <stdio.h>

int main() {
    int num;
    printf("숫자를 입력하세요: ");
    scanf("%d", &num);  // 입력
    printf("입력한 숫자: %d\n", num);  // 출력
    return 0;
}

	•	printf(): 출력
	•	scanf(): 입력

⸻

2. 연산자 (Operators)

① 산술 연산자

int a = 10, b = 3;
int sum = a + b;   // 덧셈
int sub = a - b;   // 뺄셈
int mul = a * b;   // 곱셈
int div = a / b;   // 나눗셈 (몫)
int mod = a % b;   // 나머지

② 관계 연산자

a == b  // 같음
a != b  // 다름
a > b   // 큼
a < b   // 작음
a >= b  // 크거나 같음
a <= b  // 작거나 같음

③ 논리 연산자

(a > 5) && (b < 10)  // AND 연산
(a > 5) || (b < 10)  // OR 연산
!(a == b)           // NOT 연산

④ 증감 연산자

a++;  // a = a + 1
a--;  // a = a - 1



⸻

3. 제어문 (Control Statements)

① 조건문 (if, else if, else)

if (a > 0) {
    printf("a는 양수입니다.\n");
} else if (a == 0) {
    printf("a는 0입니다.\n");
} else {
    printf("a는 음수입니다.\n");
}

② switch문

switch(a) {
    case 1:
        printf("a는 1입니다.\n");
        break;
    case 2:
        printf("a는 2입니다.\n");
        break;
    default:
        printf("a는 1도 2도 아닙니다.\n");
}



⸻

③ 반복문 (for, while, do-while)

// for문
for(int i = 0; i < 5; i++) {
    printf("i: %d\n", i);
}

// while문
int i = 0;
while(i < 5) {
    printf("i: %d\n", i);
    i++;
}

// do-while문
int i = 0;
do {
    printf("i: %d\n", i);
    i++;
} while(i < 5);



⸻

4. 배열과 문자열 (Arrays & Strings)

① 배열

int arr[5] = {1, 2, 3, 4, 5};
printf("%d\n", arr[0]);  // 1 출력

② 문자열 (char 배열)

char str[] = "Hello";
printf("%s\n", str);  // Hello 출력



⸻

5. 함수 (Functions)

#include <stdio.h>

// 함수 선언
int add(int a, int b);

int main() {
    int sum = add(3, 5);
    printf("합: %d\n", sum);
    return 0;
}

// 함수 정의
int add(int a, int b) {
    return a + b;
}



⸻

6. 포인터 (Pointers)

int a = 10;
int *p = &a;  // a의 주소를 저장하는 포인터

printf("%p\n", p);  // 포인터 값(주소) 출력
printf("%d\n", *p); // 포인터를 이용한 값 접근



⸻

7. 구조체 (Structures)

struct Student {
    char name[20];
    int age;
};

int main() {
    struct Student s1 = {"Kim", 20};
    printf("이름: %s, 나이: %d\n", s1.name, s1.age);
    return 0;
}



⸻

8. 동적 메모리 할당 (Dynamic Memory Allocation)

#include <stdio.h>
#include <stdlib.h>

int main() {
    int *p = (int*)malloc(sizeof(int) * 5); // 정수 5개 동적 할당
    if (p == NULL) {
        printf("메모리 할당 실패\n");
        return 1;
    }

    for (int i = 0; i < 5; i++) {
        p[i] = i + 1;
        printf("%d ", p[i]);
    }

    free(p); // 메모리 해제
    return 0;
}


⸻
