---
external: false
title: "Forest ecosystem analysis"
tag: [Python]
date: 2026-12-22
---

## 1. Problem

생태 연구소에서는 넓은 숲에 서식하는 나무들의 분포를 분석하고 있다.

숲은 N개의 구역으로 나뉘어 있으며, 각 구역에는 하나의 나무가 존재한다.

연구원은 나무 사이의 생태적 연결 관계를 조사하기 위해 일부 구역을 연결하는 관측 경로를 설치하였다.

관측 경로는 양방향으로 이동할 수 있으며, 각 경로에는 설치 비용이 존재한다.

연구소에서는 모든 구역을 서로 연결하여 전체 숲을 관측할 수 있도록 만들려고 한다.

단, 전체 설치 비용을 최소화해야 하며, 이미 설치된 관측 경로는 그대로 유지해야 한다.

모든 구역을 연결하는 데 필요한 최소 추가 설치 비용을 구하는 프로그램을 작성하시오.

이미 모든 구역이 연결되어 있다면 `0`을 출력한다.

기존 경로만으로 모든 구역을 연결할 수 없다면 새로운 경로를 추가하여 연결해야 한다.

### 입력

첫 번째 줄에 숲의 구역 수 N과 이미 설치된 관측 경로의 수 M이 공백으로 구분되어 주어진다.

두 번째 줄부터 M개의 줄에 걸쳐 기존 관측 경로의 정보 U, V, W가 주어진다.

U와 V는 연결된 두 구역의 번호이며, W는 해당 경로의 설치 비용이다.

그다음 줄에 새롭게 설치할 수 있는 후보 경로의 수 K가 주어진다.

이후 K개의 줄에 걸쳐 후보 경로의 정보 U, V, W가 주어진다.

### 출력

모든 구역을 연결하기 위해 추가로 필요한 최소 설치 비용을 출력한다.

모든 후보 경로를 사용하더라도 전체 구역을 연결할 수 없다면 `-1`을 출력한다.

### 제한사항

- \(2 \leq N \leq 100000\)
- \(0 \leq M \leq 200000\)
- \(0 \leq K \leq 200000\)
- \(1 \leq U, V \leq N\)
- \(U \neq V\)
- \(1 \leq W \leq 10^9\)
- 기존 관측 경로는 제거할 수 없다.
- 후보 경로는 필요한 경우에만 추가할 수 있다.
- 동일한 두 구역 사이에 여러 경로가 존재할 수 있다.
- 최소 신장 트리 알고리즘을 활용해야 한다.

## 2. Input example

### Example 1

```text
5 2
1 2 3
3 4 5
5
2 3 4
2 4 8
4 5 2
1 5 10
3 5 6
```

### Example 2

```text
4 3
1 2 10
2 3 20
3 4 30
3
1 3 5
2 4 8
1 4 12
```

### Example 3

```text
5 1
1 2 3
2
3 4 5
4 5 7
```

## 3. Output example

### 3.1. Example 1

```text
12
```

### 3.2. Example 2

```text
0
```

### 3.3. Example 3

```text
12
```

## 4. Explanation

### 4.1. Example 1

현재 설치된 경로는 다음과 같다.

- 1번 구역과 2번 구역: 비용 3
- 3번 구역과 4번 구역: 비용 5

현재 두 개의 연결 요소가 존재한다.

후보 경로 중 다음 경로를 선택한다.

- 2번 구역과 3번 구역: 비용 4
- 4번 구역과 5번 구역: 비용 2

두 경로를 추가하면 모든 구역이 연결된다.

추가 비용은 다음과 같다.

\[
4 + 2 = 6
\]

따라서 정답은 `6`이다.

### 4.2. Example 2

기존 관측 경로만으로 이미 모든 구역이 연결되어 있다.

따라서 새로운 경로를 설치할 필요가 없으므로 `0`을 출력한다.

### 4.3. Example 3

기존 경로로 연결된 구역은 1번과 2번뿐이다.

후보 경로를 모두 사용하더라도 3번, 4번, 5번 구역을 하나의 연결 요소로 만들 수는 있지만 기존 연결 요소와 연결할 방법이 없다.

따라서 전체 구역을 연결할 수 없으므로 `-1`을 출력한다.

## 5. Answer

```python
import sys

input = sys.stdin.readline

n, m = map(int, input().split())

parent = list(range(n + 1))
rank = [0] * (n + 1)

def find(x):
    if parent[x] != x:
        parent[x] = find(parent[x])
    return parent[x]

def union(a, b):
    a = find(a)
    b = find(b)

    if a == b:
        return False

    if rank[a] < rank[b]:
        a, b = b, a

    parent[b] = a

    if rank[a] == rank[b]:
        rank[a] += 1

    return True

for _ in range(m):
    u, v, w = map(int, input().split())
    union(u, v)

k = int(input())

edges = []

for _ in range(k):
    u, v, w = map(int, input().split())
    edges.append((w, u, v))

edges.sort()

total_cost = 0
components = n

for w, u, v in edges:
    if union(u, v):
        total_cost += w
        components -= 1

        if components == 1:
            break

print(total_cost if components == 1 else -1)
```
