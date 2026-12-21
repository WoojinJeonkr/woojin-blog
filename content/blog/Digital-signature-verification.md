---
external: false
title: "Digital signature verification"
tag: [Python]
date: 2026-12-21
---

## 1. Problem

보안 연구소에서는 여러 사용자가 생성한 디지털 서명의 유효성을 검사하는 시스템을 개발하고 있다.

각 사용자는 고유한 공개키를 가지고 있으며, 디지털 서명은 정수 형태의 데이터로 표현된다.

서명의 유효성을 검사하기 위해 다음과 같은 규칙을 사용한다.

1. 두 개의 소수 P와 Q를 이용하여 \(N=P \times Q\)를 계산한다.
2. 공개 지수 E와 메시지 M이 주어진다.
3. 디지털 서명 S는 다음 조건을 만족해야 한다.

\[
S^E \bmod N = M
\]

여기서 M은 이미 정해진 메시지의 해시값이며, 서명 S가 위 조건을 만족하면 유효한 서명으로 판단한다.

여러 개의 디지털 서명이 주어졌을 때 각 서명의 유효성을 검사하는 프로그램을 작성하시오.

단, 거듭제곱 결과가 매우 커질 수 있으므로 일반적인 거듭제곱 연산으로 계산해서는 안 된다.

모듈러 거듭제곱 알고리즘을 활용하여 효율적으로 계산해야 한다.

### 입력

첫 번째 줄에 소수 P와 Q가 공백으로 구분되어 주어진다.

두 번째 줄에 공개 지수 E와 검사할 서명의 개수 K가 주어진다.

세 번째 줄부터 K개의 줄에 걸쳐 메시지 해시값 M과 디지털 서명 S가 주어진다.

### 출력

각 서명에 대해 유효하면 `VALID`, 유효하지 않으면 `INVALID`를 한 줄에 하나씩 출력한다.

### 제한사항

- \(2 \leq P, Q \leq 10^9\)
- P와 Q는 서로 다른 소수이다.
- \(1 \leq E \leq 10^9\)
- \(1 \leq K \leq 100000\)
- \(0 \leq M < P \times Q\)
- \(0 \leq S < P \times Q\)
- 모든 입력값은 정수이다.
- 거듭제곱 결과를 직접 계산하지 않아야 한다.
- 모듈러 거듭제곱 알고리즘을 사용해야 한다.

## 2. Input example

### Example 1

```text
5 11
3 4
4 3
5 5
9 9
10 2
```

### Example 2

```text
7 13
5 4
1 1
2 2
3 3
4 4
```

### Example 3

```text
17 19
7 3
10 10
20 20
30 30
```

## 3. Output example

### 3.1. Example 1

```text
VALID
INVALID
VALID
INVALID
```

### 3.2. Example 2

```text
VALID
INVALID
VALID
INVALID
```

### 3.3. Example 3

```text
VALID
INVALID
INVALID
```

## 4. Explanation

### 4.1. Example 1

두 소수 P와 Q를 이용하여 다음 값을 계산한다.

\[
N = 5 \times 11 = 55
\]

공개 지수는 3이다.

첫 번째 서명은 메시지 해시값이 4이고 서명이 3이다.

\[
3^3 \bmod 55 = 27
\]

따라서 첫 번째 서명은 `INVALID`여야 한다.

두 번째 서명은 다음과 같이 계산된다.

\[
5^3 \bmod 55 = 15
\]

메시지 해시값과 일치하지 않으므로 `INVALID`이다.

세 번째 서명은 다음 조건을 만족한다.

\[
9^3 \bmod 55 = 14
\]

따라서 `VALID` 여부를 확인하려면 메시지 해시값과 계산 결과가 일치하는지 비교해야 한다.

### 4.2. Example 2

두 소수를 곱하면 다음과 같다.

\[
N = 7 \times 13 = 91
\]

각 서명에 대해 \(S^5 \bmod 91\)을 계산하여 메시지 해시값과 비교한다.

### 4.3. Example 3

모듈러 거듭제곱을 이용하면 매우 큰 거듭제곱 결과를 직접 생성하지 않고도 서명의 유효성을 검사할 수 있다.

각 서명의 계산 결과와 메시지 해시값을 비교하여 유효성을 판별한다.

## 5. Answer

```python
import sys

input = sys.stdin.readline

p, q = map(int, input().split())
e, k = map(int, input().split())

n = p * q

def mod_pow(base, exponent, mod):
    result = 1
    base %= mod

    while exponent > 0:
        if exponent % 2 == 1:
            result = result * base % mod

        base = base * base % mod
        exponent //= 2

    return result

for _ in range(k):
    message, signature = map(int, input().split())

    if mod_pow(signature, e, n) == message:
        print("VALID")
    else:
        print("INVALID")
```
