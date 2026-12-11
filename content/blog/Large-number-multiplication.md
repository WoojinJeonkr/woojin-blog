---
external: false
title: "Large number multiplication"
tag: [Python]
date: 2026-12-11
---

## 1. Problem

두 개의 매우 큰 양의 정수가 주어졌을 때, 두 수의 곱을 계산하는 프로그램을 작성하시오.

단, 일반적인 곱셈 연산자 `*`를 사용하지 않고 **분할 정복 알고리즘**을 이용해야 한다.

두 정수를 각각 절반으로 나누어 다음과 같이 표현할 수 있다.

\[
A = a \times 10^m + b
\]

\[
B = c \times 10^m + d
\]

이때 다음 식을 이용하면 네 번의 곱셈 대신 세 번의 곱셈으로 결과를 계산할 수 있다.

\[
AC+BD
\]

\[
(A+B)(C+D)-AC-BD
\]

위 식을 활용하여 두 수의 곱을 계산하시오.

입력으로 주어진 숫자의 길이가 1자리인 경우에는 직접 곱셈을 수행한다.

### 입력

첫 번째 줄에 첫 번째 양의 정수 A가 주어진다.

두 번째 줄에 두 번째 양의 정수 B가 주어진다.

두 정수의 길이는 서로 다를 수 있다.

### 출력

두 정수 A와 B의 곱을 출력한다.

### 제한사항

- \(1 \leq A, B < 10^{1000}\)
- 입력되는 정수는 0으로 시작하지 않는다.
- 정수의 곱셈 연산자 `*`를 사용하여 두 입력값의 곱을 직접 계산할 수 없다.
- 분할 정복을 이용하여 곱셈을 수행해야 한다.

## 2. Input example

### Example 1

```text
1234
5678
```

### Example 2

```text
987654321
123456789
```

## 3. Output example

### 3.1. Example 1

```text
7006652
```

### 3.2. Example 2

```text
121932631112635269
```

## 4. Explanation

### 4.1. Example 1

두 정수 1234와 5678을 각각 두 부분으로 나눈다.

\[
1234 = 12 \times 100 + 34
\]

\[
5678 = 56 \times 100 + 78
\]

다음 세 가지 곱셈을 계산한다.

\[
z_0 = 34 \times 78 = 2652
\]

\[
z_2 = 12 \times 56 = 672
\]

\[
z_1 = (12+34)(56+78)-z_2-z_0
\]

\[
z_1 = 46 \times 134 - 672 - 2652 = 2840
\]

최종 결과는 다음과 같다.

\[
672 \times 10000 + 2840 \times 100 + 2652
= 7006652
\]

### 4.2. Example 2

두 정수를 반복적으로 나누어 작은 부분으로 만든 다음, 각 부분의 곱을 계산한다.

부분 곱을 결합하면 다음 결과를 얻는다.

\[
987654321 \times 123456789
= 121932631112635269
\]

## 5. Answer

```python
def multiply(a, b):
    if a < 10 or b < 10:
        return a * b

    n = max(len(str(a)), len(str(b)))
    m = n // 2

    power = 10 ** m

    a_high, a_low = divmod(a, power)
    b_high, b_low = divmod(b, power)

    z0 = multiply(a_low, b_low)
    z2 = multiply(a_high, b_high)
    z1 = multiply(a_high + a_low, b_high + b_low) - z2 - z0

    return z2 * (power ** 2) + z1 * power + z0


a = int(input())
b = int(input())

print(multiply(a, b))
```
