---
external: false
title: "Subway route planning"
tag: [Python]
date: 2026-12-13
---

## 1. Problem

도시의 지하철 노선도가 주어졌을 때, 출발역에서 도착역까지 이동하는 데 필요한 최소 환승 횟수를 구하는 프로그램을 작성하시오.

각 지하철역은 여러 노선에 포함될 수 있으며, 같은 노선에 속한 역들은 서로 연결되어 있다.

지하철 노선은 순환선이 아닐 수 있으며, 각 노선에 포함된 역들은 입력된 순서대로 양방향 이동이 가능하다.

출발역에서 도착역까지 이동할 수 없는 경우에는 `-1`을 출력한다.

단, 이동 거리가 아니라 **환승 횟수**를 최소화해야 한다.

출발역에서 도착역까지 같은 노선을 이용하여 이동하는 경우 환승 횟수는 0회이다.

### 입력

첫 번째 줄에 지하철역의 수 N과 지하철 노선의 수 M이 공백으로 구분되어 주어진다.

두 번째 줄부터 M개의 줄에 걸쳐 각 노선에 포함된 역의 정보가 주어진다.

각 노선의 첫 번째 숫자 K는 해당 노선에 포함된 역의 수이며, 이후 K개의 숫자는 역 번호를 나타낸다.

마지막 줄에는 출발역 S와 도착역 E가 주어진다.

### 출력

출발역에서 도착역까지 이동하는 데 필요한 최소 환승 횟수를 출력한다.

이동할 수 없는 경우 `-1`을 출력한다.

### 제한사항

- \(2 \leq N \leq 100000\)
- \(1 \leq M \leq 1000\)
- \(2 \leq K \leq 1000\)
- \(1 \leq S, E \leq N\)
- \(S \neq E\)
- 각 노선에는 동일한 역이 중복해서 등장하지 않는다.
- 하나의 역은 여러 노선에 포함될 수 있다.
- 같은 노선에 포함된 모든 역 사이에는 양방향 이동이 가능하다.
- 환승 횟수를 최소화하기 위해 너비 우선 탐색(BFS)을 활용해야 한다.

## 2. Input example

### Example 1

```text
8 3
3 1 2 3
4 3 4 5 6
3 6 7 8
1 8
```

### Example 2

```text
7 3
3 1 2 3
3 3 4 5
2 6 7
1 5
```

### Example 3

```text
6 2
3 1 2 3
3 4 5 6
1 6
```

## 3. Output example

### 3.1. Example 1

```text
2
```

### 3.2. Example 2

```text
-1
```

### 3.3. Example 3

```text
0
```

## 4. Explanation

### 4.1. Example 1

출발역은 1번 역이고 도착역은 8번 역이다.

다음과 같은 경로로 이동할 수 있다.

- 1번 역에서 3번 역까지 첫 번째 노선을 이용한다.
- 3번 역에서 두 번째 노선으로 환승한다.
- 6번 역에서 세 번째 노선으로 환승한다.
- 8번 역에 도착한다.

총 두 번 환승하므로 `2`를 출력한다.

### 4.2. Example 2

출발역은 1번 역이고 도착역은 5번 역이다.

1번 역과 5번 역은 연결되어 있지만, 도착역과 연결된 노선에 도달할 수 없다.

따라서 `-1`을 출력한다.

### 4.3. Example 3

출발역은 1번 역이고 도착역은 6번 역이다.

두 역은 서로 다른 노선에 속해 있지만, 두 노선 사이에 환승할 수 있는 역이 존재하지 않는다.

따라서 `-1`을 출력한다.

## 5. Answer

```python
from collections import deque
import sys

input = sys.stdin.readline

n, m = map(int, input().split())

routes = []
station_routes = [[] for _ in range(n + 1)]

for route_id in range(m):
    data = list(map(int, input().split()))
    stations = data[1:]

    routes.append(stations)

    for station in stations:
        station_routes[station].append(route_id)

s, e = map(int, input().split())

queue = deque()
visited = [False] * m

for route_id in station_routes[s]:
    queue.append((route_id, 0))
    visited[route_id] = True

answer = -1

while queue:
    route_id, transfers = queue.popleft()

    if e in routes[route_id]:
        answer = transfers
        break

    for station in routes[route_id]:
        for next_route in station_routes[station]:
            if not visited[next_route]:
                visited[next_route] = True
                queue.append((next_route, transfers + 1))

print(answer)
```
