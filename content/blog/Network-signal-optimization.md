---
external: false
title: "Network signal optimization"
tag: [Python]
date: 2026-12-12
---

## 1. Problem

여러 개의 네트워크 장비가 연결된 통신망이 주어진다.

각 장비는 고유한 번호를 가지고 있으며, 일부 장비 사이에는 양방향 통신 연결이 존재한다.

두 장비 사이에 직접 연결이 존재하지 않더라도 다른 장비들을 거쳐 통신할 수 있다면 두 장비는 서로 연결된 것으로 간주한다.

네트워크 관리자는 통신망의 안정성을 확인하기 위해 모든 장비가 서로 통신할 수 있는지 확인하려고 한다.

단, 통신망에 새로운 연결을 추가할 수 있는 횟수는 최대 한 번이다.

하나의 연결을 추가하여 모든 장비가 서로 통신할 수 있도록 만들 수 있다면 `YES`를 출력하고, 그렇지 않다면 `NO`를 출력하시오.

### 입력

첫 번째 줄에 네트워크 장비의 수 N과 기존 연결의 수 M이 공백으로 구분되어 주어진다.

두 번째 줄부터 M개의 줄에 걸쳐 연결된 두 장비의 번호 U와 V가 주어진다.

장비의 번호는 1부터 N까지이다.

### 출력

하나의 연결을 추가하여 모든 장비가 서로 연결될 수 있다면 `YES`를 출력한다.

그렇지 않다면 `NO`를 출력한다.

### 제한사항

- \(2 \leq N \leq 200000\)
- \(0 \leq M \leq 300000\)
- \(1 \leq U, V \leq N\)
- \(U \neq V\)
- 동일한 연결이 여러 번 주어지지 않는다.
- 연결은 양방향이다.
- 새로운 연결은 기존에 연결되지 않은 두 장비 사이에 추가해야 한다.
- 그래프 탐색 알고리즘을 이용하여 해결해야 한다.

## 2. Input example

### Example 1

```text
5 3
1 2
2 3
4 5
```

### Example 2

```text
5 2
1 2
3 4
```

### Example 3

```text
4 3
1 2
2 3
3 4
```

## 3. Output example

### 3.1. Example 1

```text
YES
```

### 3.2. Example 2

```text
NO
```

### 3.3. Example 3

```text
YES
```

## 4. Explanation

### 4.1. Example 1

현재 네트워크는 다음과 같이 두 개의 연결 요소로 나뉘어 있다.

- 첫 번째 연결 요소: 1, 2, 3
- 두 번째 연결 요소: 4, 5

두 연결 요소에 속한 장비 하나씩을 선택하여 새로운 연결을 추가하면 모든 장비가 서로 통신할 수 있다.

따라서 `YES`를 출력한다.

### 4.2. Example 2

현재 네트워크는 다음 세 개의 연결 요소로 나뉘어 있다.

- 첫 번째 연결 요소: 1, 2
- 두 번째 연결 요소: 3, 4
- 세 번째 연결 요소: 5

연결 요소가 세 개이므로 하나의 연결만 추가해서는 모든 장비를 연결할 수 없다.

따라서 `NO`를 출력한다.

### 4.3. Example 3

모든 장비가 이미 하나의 연결 요소에 속해 있다.

새로운 연결을 추가하지 않아도 모든 장비가 서로 통신할 수 있으므로 `YES`를 출력한다.

## 5. Answer

```python
import sys

input = sys.stdin.readline

n, m = map(int, input().split())

graph = [[] for _ in range(n + 1)]

for _ in range(m):
    u, v = map(int, input().split())
    graph[u].append(v)
    graph[v].append(u)

visited = [False] * (n + 1)
components = 0

def dfs(node):
    visited[node] = True

    for next_node in graph[node]:
        if not visited[next_node]:
            dfs(next_node)

for node in range(1, n + 1):
    if not visited[node]:
        components += 1
        dfs(node)

print("YES" if components <= 2 else "NO")
```
