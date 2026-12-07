---
external: false
title: "Recursive number partition optimizer"
tag: [Python]
date: 2026-12-07
---

## 1. Problem

자연수 N을 여러 개의 양의 정수로 분할하는 방법 중에서 각 숫자의 합이 N이 되는 경우를 탐색하는 프로그램을 작성하시오.

단, 분할에 사용되는 숫자는 중복될 수 없으며, 숫자의 순서만 다른 경우는 같은 분할로 취급한다.

예를 들어 5를 분할하는 방법은 다음과 같다.

- 5
- 4 + 1
- 3 + 2

`1 + 4`와 `4 + 1`은 같은 분할이므로 한 번만 계산한다.

재귀 함수를 사용하여 다음 조건을 만족하는 분할을 모두 구하시오.

1. 분할에 사용하는 숫자는 1 이상의 정수이다.
2. 같은 숫자를 여러 번 사용할 수 있다.
3. 숫자는 오름차순으로 선택한다.
4. 선택한 숫자의 합이 N이 되면 하나의 분할로 인정한다.
5. 합이 N을 초과하면 해당 탐색을 종료한다.

모든 분할 방법을 출력하고, 전체 분할 개수를 계산하시오.

### 입력

첫 번째 줄에 분할할 자연수 N이 주어진다.

### 출력

첫 번째 줄에는 전체 분할 개수를 출력한다.

두 번째 줄부터는 각 분할 방법을 오름차순으로 출력한다.

각 분할에서 숫자는 `+` 기호로 구분한다.

분할 방법은 첫 번째 숫자가 작은 순서대로 출력한다. 첫 번째 숫자가 같다면 두 번째 숫자를 비교하는 방식으로 사전순 정렬한다.

### 제한사항

- N은 1 이상 20 이하의 정수이다.
- 분할에 사용되는 숫자는 1 이상 N 이하이다.
- 동일한 분할은 중복 출력하지 않는다.
- 재귀 함수를 사용하여 분할 방법을 탐색해야 한다.

## 2. Input example

### Example 1

```text
5
```

### Example 2

```text
6
```

## 3. Output example

### 3.1. Example 1

```text
7
1+1+1+1+1
1+1+1+2
1+1+3
1+2+2
1+4
2+3
5
```

### 3.2. Example 2

```text
11
1+1+1+1+1+1
1+1+1+1+2
1+1+1+3
1+1+2+2
1+1+4
1+2+3
1+5
2+2+2
2+4
3+3
6
```

## 4. Explanation

### 4.1. Example 1

N이 5일 때 만들 수 있는 분할 방법은 총 7개이다.

각 분할은 다음과 같다.

- 1+1+1+1+1
- 1+1+1+2
- 1+1+3
- 1+2+2
- 1+4
- 2+3
- 5

재귀 함수는 현재 선택한 숫자보다 작지 않은 숫자만 다음 숫자로 선택한다.

따라서 `1+4`와 `4+1`처럼 순서만 다른 중복 결과가 발생하지 않는다.

### 4.2. Example 2

N이 6일 때 만들 수 있는 분할 방법은 총 11개이다.

예를 들어 다음과 같은 분할이 가능하다.

- 1+1+4
- 1+2+3
- 2+2+2
- 3+3
- 6

모든 숫자는 오름차순으로 선택되므로 동일한 분할이 중복되지 않는다.

## 5. Answer

```python
n = int(input())

partitions = []


def divide(remaining, minimum, selected):
    if remaining == 0:
        partitions.append("+".join(map(str, selected)))
        return

    for number in range(minimum, remaining + 1):
        selected.append(number)

        divide(
            remaining - number,
            number,
            selected
        )

        selected.pop()


divide(n, 1, [])

results = [str(len(partitions))]
results.extend(partitions)

print("\n".join(results))
```
