---
external: false
title: "Ancient language translation"
tag: [Python]
date: 2026-12-24
---

## 1. Problem

고대 문명에서 사용하던 언어는 현재 일부 문자만 해독된 상태이다.

고고학자들은 해독된 문자를 이용하여 고대 문서에 포함된 특정 단어를 찾아내려고 한다.

고대 문서와 찾으려는 단어가 주어졌을 때, 문서에서 해당 단어가 등장하는 모든 위치를 찾아야 한다.

단어는 문서의 연속된 구간에 나타나야 하며, 대소문자는 구분한다.

문서의 길이가 매우 길기 때문에 모든 위치에서 단어를 직접 비교하는 방식은 비효율적이다.

고대 문서와 찾으려는 단어를 분석하여 단어가 등장하는 위치를 모두 출력하는 프로그램을 작성하시오.

### 입력

첫째 줄에 공백이 없는 문자열 \(S\)가 주어진다.

둘째 줄에 공백이 없는 문자열 \(P\)가 주어진다.

### 출력

첫째 줄에 문자열 \(S\)에서 문자열 \(P\)가 등장하는 횟수를 출력한다.

둘째 줄에는 문자열 \(P\)가 등장하는 시작 위치를 오름차순으로 출력한다.

위치는 1부터 시작한다.

문자열 \(P\)가 등장하지 않는다면 첫째 줄에 `0`을 출력하고 둘째 줄에는 아무것도 출력하지 않는다.

### 제한사항

- \(1 \leq |S| \leq 1,000,000\)
- \(1 \leq |P| \leq 100,000\)
- 문자열은 영문 대소문자와 숫자로만 구성된다.
- 문자열 \(P\)가 겹치는 위치에 여러 번 등장할 수 있다.

## 2. Input example

### Example 1

```text
ABABABACABA
ABA
```

## 3. Output example

```text
4
1 3 5 9
```

## 4. Explanation

문자열 `ABABABACABA`에서 `ABA`가 등장하는 위치를 확인한다.

- 1번째 위치: `ABA`
- 3번째 위치: `ABA`
- 5번째 위치: `ABA`
- 9번째 위치: `ABA`

문자열이 겹쳐서 등장하는 경우도 각각의 출현으로 계산한다.

따라서 총 4회 등장하며 시작 위치는 `1 3 5 9`이다.

## 5. Answer

```python
import sys

input = sys.stdin.readline

s = input().strip()
p = input().strip()

n = len(s)
m = len(p)

failure = [0] * m

j = 0

for i in range(1, m):
    while j > 0 and p[i] != p[j]:
        j = failure[j - 1]

    if p[i] == p[j]:
        j += 1
        failure[i] = j

positions = []
j = 0

for i in range(n):
    while j > 0 and s[i] != p[j]:
        j = failure[j - 1]

    if s[i] == p[j]:
        j += 1

    if j == m:
        positions.append(i - m + 2)
        j = failure[j - 1]

print(len(positions))
print(*positions)
```
