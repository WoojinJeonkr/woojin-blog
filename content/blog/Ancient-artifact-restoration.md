---
external: false
title: "Ancient artifact restoration"
tag: [Python]
date: 2026-12-19
---

## 1. Problem

고고학 연구소에서는 오래된 유적지에서 발견된 여러 유물의 복원 작업을 진행하고 있다.

각 유물은 고유한 번호를 가지고 있으며, 복원 작업에는 일정한 비용이 필요하다.

일부 유물은 다른 유물의 복원이 완료되어야만 복원할 수 있다. 예를 들어 유물 A의 복원이 완료되어야 유물 B의 복원을 시작할 수 있다.

복원 작업 사이의 선행 관계는 방향성을 가진다.

연구소에서는 모든 유물을 복원하기 위해 필요한 최소 총비용을 계산하려고 한다.

단, 하나의 유물을 복원하기 위해 여러 유물의 복원이 먼저 완료되어야 할 수도 있다.

복원 작업의 선행 관계에 순환이 존재한다면 모든 유물을 정상적으로 복원할 수 없으므로 `-1`을 출력한다.

모든 유물을 복원하는 데 필요한 최소 총비용을 계산하는 프로그램을 작성하시오.

### 입력

첫 번째 줄에 유물의 수 N과 선행 관계의 수 M이 공백으로 구분되어 주어진다.

두 번째 줄에는 1번 유물부터 N번 유물까지 순서대로 각 유물의 복원 비용이 주어진다.

세 번째 줄부터 M개의 줄에 걸쳐 두 정수 A와 B가 주어진다.

이는 유물 A의 복원이 완료되어야 유물 B의 복원을 시작할 수 있다는 의미이다.

### 출력

모든 유물을 복원하는 데 필요한 최소 총비용을 출력한다.

선행 관계에 순환이 존재하여 모든 유물을 복원할 수 없다면 `-1`을 출력한다.

### 제한사항

- \(1 \leq N \leq 200000\)
- \(0 \leq M \leq 300000\)
- \(1 \leq C_i \leq 10^9\)
- \(1 \leq A, B \leq N\)
- \(A \neq B\)
- 동일한 선행 관계는 중복으로 주어지지 않는다.
- 복원 비용은 유물마다 독립적으로 발생한다.
- 모든 유물은 반드시 한 번씩 복원해야 한다.
- 위상 정렬 알고리즘을 활용하여 해결해야 한다.

## 2. Input example

### Example 1

```text
5 4
10 20 15 30 25
1 3
2 3
3 4
3 5
```

### Example 2

```text
6 5
8 12 10 7 15 20
1 3
2 3
3 4
4 5
5 6
```

### Example 3

```text
4 4
10 20 30 40
1 2
2 3
3 1
3 4
```

## 3. Output example

### 3.1. Example 1

```text
100
```

### 3.2. Example 2

```text
72
```

### 3.3. Example 3

```text
-1
```

## 4. Explanation

### 4.1. Example 1

유물의 복원 순서는 다음과 같은 선행 관계를 가진다.

- 1번과 2번 유물은 먼저 복원할 수 있다.
- 1번과 2번 유물이 모두 복원되면 3번 유물을 복원할 수 있다.
- 3번 유물이 복원되면 4번과 5번 유물을 복원할 수 있다.

모든 유물의 복원 비용을 합산하면 다음과 같다.

\[
10 + 20 + 15 + 30 + 25 = 100
\]

따라서 `100`을 출력한다.

### 4.2. Example 2

유물의 선행 관계는 다음과 같다.

\[
1, 2 \rightarrow 3 \rightarrow 4 \rightarrow 5 \rightarrow 6
\]

1번과 2번 유물은 먼저 복원할 수 있으며, 이후 나머지 유물을 순서대로 복원할 수 있다.

총 복원 비용은 다음과 같다.

\[
8 + 12 + 10 + 7 + 15 + 20 = 72
\]

따라서 `72`를 출력한다.

### 4.3. Example 3

다음과 같은 선행 관계가 존재한다.

\[
1 \rightarrow 2 \rightarrow 3 \rightarrow 1
\]

1번, 2번, 3번 유물이 서로를 순환적으로 요구하고 있으므로 정상적인 복원 순서를 만들 수 없다.

따라서 `-1`을 출력한다.

## 5. Answer

```python
from collections import deque
import sys

input = sys.stdin.readline

n, m = map(int, input().split())

costs = list(map(int, input().split()))

graph = [[] for _ in range(n)]
indegree = [0] * n

for _ in range(m):
    a, b = map(int, input().split())

    a -= 1
    b -= 1

    graph[a].append(b)
    indegree[b] += 1

queue = deque()

for i in range(n):
    if indegree[i] == 0:
        queue.append(i)

total_cost = 0
processed = 0

while queue:
    node = queue.popleft()

    total_cost += costs[node]
    processed += 1

    for next_node in graph[node]:
        indegree[next_node] -= 1

        if indegree[next_node] == 0:
            queue.append(next_node)

if processed == n:
    print(total_cost)
else:
    print(-1)
```
