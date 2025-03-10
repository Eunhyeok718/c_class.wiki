C 언어는 기초부터 심화까지 다양한 문법 요소가 있는데, 가장 중요한 문법들을 간략히 정리해볼게요.

### 1. **변수 선언과 데이터 타입**
   - C 언어에서는 변수를 사용하기 전에 반드시 선언해야 합니다.
   - 기본적인 데이터 타입:
     - `int` : 정수형
     - `float` : 실수형 (소수점)
     - `double` : 더 큰 범위의 실수형
     - `char` : 문자형
     - `void` : 반환값이 없거나 데이터가 없는 경우

   ```c
   int a = 10;
   float b = 3.14;
   char c = 'A';
   ```

### 2. **입력과 출력**
   - `printf()` : 출력 함수
   - `scanf()` : 입력 함수

   ```c
   int num;
   printf("Enter a number: ");
   scanf("%d", &num);
   printf("You entered: %d\n", num);
   ```

### 3. **조건문 (if, else if, else)**
   - 조건에 따라 다른 코드를 실행할 수 있게 해줍니다.

   ```c
   if (a > b) {
       printf("a is greater than b\n");
   } else if (a < b) {
       printf("a is less than b\n");
   } else {
       printf("a is equal to b\n");
   }
   ```

### 4. **반복문 (for, while, do-while)**
   - 특정 조건을 만족할 때까지 반복하는 기능

   ```c
   // for loop 예시
   for (int i = 0; i < 5; i++) {
       printf("i = %d\n", i);
   }

   // while loop 예시
   int j = 0;
   while (j < 5) {
       printf("j = %d\n", j);
       j++;
   }

   // do-while loop 예시
   int k = 0;
   do {
       printf("k = %d\n", k);
       k++;
   } while (k < 5);
   ```

### 5. **함수 (Function)**
   - C 언어에서 함수는 코드를 재사용할 수 있게 해주며, 프로그램을 구조적으로 만듭니다.
   
   ```c
   int add(int x, int y) {
       return x + y;
   }

   int main() {
       int result = add(5, 10);
       printf("Result: %d\n", result);
       return 0;
   }
   ```

### 6. **배열 (Array)**
   - 동일한 데이터 타입을 연속된 메모리 공간에 저장하는 자료구조입니다.

   ```c
   int arr[5] = {1, 2, 3, 4, 5};
   printf("arr[0]: %d\n", arr[0]);
   ```

### 7. **포인터 (Pointer)**
   - 메모리 주소를 저장하는 변수로, 매우 중요한 개념입니다.
   
   ```c
   int a = 10;
   int *ptr = &a; // a의 주소를 ptr에 저장
   printf("Value of a: %d\n", *ptr); // ptr이 가리키는 값 (a의 값)
   ```

### 8. **구조체 (Structure)**
   - 서로 다른 데이터 타입을 하나의 단위로 묶는 자료구조입니다.

   ```c
   struct Person {
       char name[20];
       int age;
   };

   struct Person p1 = {"John", 25};
   printf("Name: %s, Age: %d\n", p1.name, p1.age);
   ```

### 9. **메모리 할당 (malloc, free)**
   - 동적으로 메모리를 할당하고 해제하는 함수입니다.

   ```c
   int *arr = (int *)malloc(sizeof(int) * 5); // 메모리 할당
   if (arr == NULL) {
       printf("Memory allocation failed!\n");
       return 1;
   }
   // 메모리 해제
   free(arr);
   ```

### 10. **파일 입출력**
   - C 언어에서 파일을 열고, 읽고, 쓸 수 있습니다.

   ```c
   FILE *file = fopen("example.txt", "w"); // 파일 열기
   if (file == NULL) {
       printf("File could not be opened!\n");
       return 1;
   }
   fprintf(file, "Hello, World!\n"); // 파일에 쓰기
   fclose(file); // 파일 닫기
   ```

### 11. **헤더 파일 (Header Files)**
   - `#include` 디렉티브로 표준 라이브러리나 사용자 정의 헤더 파일을 포함시킬 수 있습니다.

   ```c
   #include <stdio.h>
   #include <stdlib.h>
   ```

### 12. **매크로 (Macro)**
   - `#define`을 사용하여 매크로를 정의하고 코드에서 사용할 수 있습니다.

   ```c
   #define PI 3.14159
   printf("PI: %f\n", PI);
   ```

이 외에도 C 언어에는 다양한 기능들이 있지만, 위의 문법들은 기본적으로 C 언어를 배우는데 꼭 알아야 할 핵심적인 부분들입니다.