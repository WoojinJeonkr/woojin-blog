---
external: false
title: "Underground water exploration"
tag: [Python]
date: 2026-12-23
---

## 1. Problem

한 연구팀은 지하수의 흐름을 분석하기 위해 지하 공간을 격자로 표현하였다.

각 격자 칸에는 지하수의 수위가 정수로 기록되어 있으며, 연구팀은 특정 구간의 평균 수위를 빠르게 계산하려고 한다.

연구팀은 다음 두 가지 작업을 수행한다.

1. **수위 변경**: 특정 위치의 수위를 새로운 값으로 변경한다.
2. **구간 분석**: 지정한 구간에 포함된 모든 격자의 수위 합계를 구한다.

격자의 개수와 작업의 수가 많기 때문에 매번 구간 전체를 탐색하는 방식은 비효율적이다.

수위 변경과 구간 합계 계산을 효율적으로 처리하는 프로그램을 작성하시오.

### 입력

첫째 줄에 격자의 개수 \(N\)과 작업의 개수 \(Q\)가 주어진다.

둘째 줄에 각 격자의 초기 수위가 순서대로 주어진다.

다음 \(Q\)개의 줄에는 작업이 주어진다.

- `1 i x`: i번째 격자의 수위를 x로 변경한다.
- `2 l r`: l번째부터 r번째까지 격자의 수위 합계를 출력한다.

### 출력

`2 l r` 작업이 주어질 때마다 해당 구간의 수위 합계를 한 줄에 하나씩 출력한다.

### 제한사항

- \(1 \leq N \leq 200,000\)
- \(1 \leq Q \leq 200,000\)
- \(1 \leq i,l,r \leq N\)
- \(l \leq r\)
- \(-10^9 \leq x \leq 10^9\)
- 모든 수위는 정수이다.

## 2. Input example

### Example 1

```text
5 5
3 7 2 9 4
2 1 3
1 2 10
2 1 3
1 5 -2
2 3 5
```

## 3. Output example

```text
12
15
9
```

## 4. Explanation

초기 수위는 다음과 같다.

```text
[3, 7, 2, 9, 4]
```

첫 번째 작업 `2 1 3`은 1번부터 3번까지의 합계를 계산한다.

\[
3+7+2=12
\]

두 번째 작업 `1 2 10`은 2번 격자의 수위를 10으로 변경한다.

```text
[3, 10, 2, 9, 4]
```

세 번째 작업 `2 1 3`의 결과는 다음과 같다.

\[
3+10+2=15
\]

네 번째 작업 `1 5 -2`를 수행하면 배열은 다음과 같이 변경된다.

```text
[3, 10, 2, 9, -2]
```

마지막 작업 `2 3 5`의 결과는 다음과 같다.

\[
2+9+(-2)=9
\]

따라서 출력 결과는 `12`, `15`, `9`이다.

## 5. Answer

```python
import sys

input = sys.stdin.readline

n, q = map(int, input().split())
arr = [0] + list(map(int, input().split()))

tree = [0] * (n + 1)

def update(index, diff):
    while index <= n:
        tree[index] += diff
        index += index & -index

def prefix_sum(index):
    result = 0

    while index > 0:
        result += tree[index]
        index -= index & -index

    return result

for i in range(1, n + 1):
    update(i, arr[i])

answer = []

for _ in range(q):
    command, a, b = map(int, input().split())

    if command == 1:
        diff = b - arr[a]
        arr[a] = b
        update(a, diff)

    else:
        result = prefix_sum(b) - prefix_sum(a - 1)
        answer.append(str(result))

print("\n".join(answer))
```
