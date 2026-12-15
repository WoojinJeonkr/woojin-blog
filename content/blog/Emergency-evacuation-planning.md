---
external: false
title: "Emergency evacuation planning"
tag: [Python]
date: 2026-12-15
---

## 1. Problem

대규모 공연장에서 화재가 발생하여 관람객들을 안전하게 대피시켜야 한다.

공연장은 N개의 구역으로 나뉘어 있으며, 각 구역 사이에는 이동할 수 있는 통로가 존재한다.

각 구역에는 대피에 필요한 시간이 주어져 있다. 관람객이 특정 구역에 진입하면 해당 구역의 대피 시간이 소요된다.

안전 관리자는 출발 구역에서 대피소까지 이동하는 데 필요한 최소 시간을 계산하려고 한다.

단, 통로마다 이동 시간이 다를 수 있으며, 모든 통로는 양방향으로 이동할 수 있다.

출발 구역에서 대피소까지 도달할 수 없는 경우에는 `-1`을 출력한다.

출발 구역에 도착한 경우에는 출발 구역의 대피 시간도 포함한다.

가장 빠르게 대피할 수 있는 경로를 찾는 프로그램을 작성하시오.

### 입력

첫 번째 줄에 구역의 수 N과 통로의 수 M이 공백으로 구분되어 주어진다.

두 번째 줄에는 각 구역의 대피 시간이 1번 구역부터 N번 구역까지 순서대로 주어진다.

세 번째 줄부터 M개의 줄에 걸쳐 통로 정보 U, V, W가 주어진다.

U와 V는 연결된 두 구역의 번호이며, W는 두 구역 사이를 이동하는 데 필요한 시간이다.

마지막 줄에는 출발 구역 S와 대피소가 위치한 구역 E가 주어진다.

### 출력

출발 구역에서 대피소까지 이동하는 데 필요한 최소 총 시간을 출력한다.

도달할 수 없는 경우 `-1`을 출력한다.

### 제한사항

- \(2 \leq N \leq 100000\)
- \(1 \leq M \leq 300000\)
- \(1 \leq T_i \leq 10^9\)
- \(1 \leq U, V \leq N\)
- \(U \neq V\)
- \(1 \leq W \leq 10^9\)
- \(1 \leq S, E \leq N\)
- \(S \neq E\)
- 동일한 두 구역 사이에 여러 개의 통로가 존재할 수 있다.
- 모든 통로는 양방향이다.
- 최단 경로 알고리즘을 활용해야 한다.

## 2. Input example

### Example 1

```text
5 6
3 2 5 1 4
1 2 4
1 3 2
2 3 1
2 4 5
3 4 8
4 5 2
1 5
```

### Example 2

```text
6 5
2 3 1 4 2 5
1 2 3
2 3 2
3 4 4
5 6 1
4 5 3
1 6
```

### Example 3

```text
4 2
5 2 3 1
1 2 4
3 4 2
1 4
```

## 3. Output example

### 3.1. Example 1

```text
19
```

### 3.2. Example 2

```text
21
```

### 3.3. Example 3

```text
-1
```

## 4. Explanation

### 4.1. Example 1

출발 구역은 1번이고 대피소는 5번 구역에 있다.

가능한 경로 중 다음 경로를 선택할 수 있다.

\[
1 \rightarrow 2 \rightarrow 4 \rightarrow 5
\]

각 구역의 대피 시간과 통로 이동 시간을 합산하면 다음과 같다.

\[
3 + 4 + 2 + 5 + 1 + 2 + 4 = 21
\]

다른 경로인 다음 경로를 선택하면 더 짧은 시간이 소요된다.

\[
1 \rightarrow 3 \rightarrow 2 \rightarrow 4 \rightarrow 5
\]

\[
3 + 2 + 5 + 1 + 2 + 5 + 2 = 20
\]

따라서 최소 시간은 `20`이다.

### 4.2. Example 2

출발 구역은 1번이고 대피소는 6번 구역에 있다.

다음 경로를 이용할 수 있다.

\[
1 \rightarrow 2 \rightarrow 3 \rightarrow 4 \rightarrow 5 \rightarrow 6
\]

각 구역의 대피 시간과 통로 이동 시간을 합산하면 다음과 같다.

\[
2 + 3 + 3 + 2 + 1 + 4 + 4 + 3 + 2 + 1 + 5 = 30
\]

따라서 최소 시간은 `30`이다.

### 4.3. Example 3

출발 구역인 1번과 대피소가 위치한 4번 구역 사이에는 연결된 경로가 존재하지 않는다.

따라서 `-1`을 출력한다.

## 5. Answer

```python
import sys
import heapq

input = sys.stdin.readline

n, m = map(int, input().split())

evacuation = [0] + list(map(int, input().split()))

graph = [[] for _ in range(n + 1)]

for _ in range(m):
    u, v, w = map(int, input().split())
    graph[u].append((v, w))
    graph[v].append((u, w))

s, e = map(int, input().split())

INF = float('inf')

dist = [INF] * (n + 1)
dist[s] = evacuation[s]

queue = [(dist[s], s)]

while queue:
    cost, node = heapq.heappop(queue)

    if cost > dist[node]:
        continue

    if node == e:
        break

    for next_node, weight in graph[node]:
        next_cost = cost + weight + evacuation[next_node]

        if next_cost < dist[next_node]:
            dist[next_node] = next_cost
            heapq.heappush(queue, (next_cost, next_node))

print(dist[e] if dist[e] != INF else -1)
```
