---
external: false
title: "Recursive fractal pattern generator"
tag: [Python]
date: 2026-12-02
---

## 1. Problem

종이를 정사각형 영역으로 나누고 특정 규칙에 따라 가운데 영역을 비워 프랙탈 패턴을 생성하는 프로그램을 작성하시오.

처음에는 모든 칸이 채워진 \(3^N \times 3^N\) 크기의 정사각형이 주어진다.

다음 규칙을 재귀적으로 적용한다.

1. 현재 정사각형 영역의 한 변의 길이를 3으로 나눈다.
2. 현재 영역을 가로와 세로 각각 3등분하여 총 9개의 작은 정사각형으로 나눈다.
3. 가운데에 위치한 정사각형 영역을 비운다.
4. 나머지 8개 영역에 동일한 규칙을 재귀적으로 적용한다.
5. 현재 영역의 한 변의 길이가 1이면 재귀를 종료한다.

채워진 영역은 `*`, 비워진 영역은 공백으로 표현한다.

재귀 함수를 사용하여 최종 패턴을 출력하시오.

### 입력

자연수 N이 한 줄에 주어진다.

### 출력

생성된 프랙탈 패턴을 출력한다.

### 제한사항

- N은 1 이상 4 이하의 정수이다.
- 전체 정사각형의 한 변의 길이는 \(3^N\)이다.
- 비워진 영역은 공백 한 칸으로 표현한다.
- 각 행의 끝에 있는 공백은 출력하지 않아도 된다.

## 2. Input example

### Example 1

```text
1
```

### Example 2

```text
2
```

## 3. Output example

### 3.1. Example 1

```text
***
* *
***
```

### 3.2. Example 2

```text
*********
* ** ** *
*********
***   ***
* *   * *
***   ***
*********
* ** ** *
*********
```

## 4. Explanation

### 4.1. Example 1

N이 1이면 한 변의 길이는 3이다.

3 × 3 영역을 9개로 나누고 가운데 칸을 비운다.

따라서 다음과 같은 패턴이 생성된다.

```text
***
* *
***
```

### 4.2. Example 2

N이 2이면 한 변의 길이는 9이다.

먼저 9 × 9 영역을 3 × 3 크기의 영역 9개로 나눈다.

가운데에 해당하는 3 × 3 영역 전체를 비운다.

나머지 8개 영역에는 다시 N이 1일 때와 동일한 규칙을 적용한다.

그 결과 가운데가 비어 있는 9 × 9 프랙탈 패턴이 생성된다.

## 5. Answer

```python
n = int(input())

size = 3 ** n
pattern = [["*"] * size for _ in range(size)]


def make_pattern(row, col, length):
    if length == 1:
        return

    next_length = length // 3

    for r in range(row + next_length, row + next_length * 2):
        for c in range(col + next_length, col + next_length * 2):
            pattern[r][c] = " "

    for dr in range(3):
        for dc in range(3):
            if dr == 1 and dc == 1:
                continue

            make_pattern(
                row + dr * next_length,
                col + dc * next_length,
                next_length
            )


make_pattern(0, 0, size)

results = []

for row in pattern:
    results.append("".join(row).rstrip())

print("\n".join(results))
```
