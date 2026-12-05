---
external: false
title: "Recursive island exploration"
tag: [Python]
date: 2026-12-05
---

## 1. Problem

해저 탐사 로봇이 촬영한 지형 지도를 분석하여 서로 연결된 섬의 개수를 계산하는 프로그램을 작성하시오.

지도는 정사각형 격자로 구성되며 각 칸은 다음과 같은 상태를 가진다.

- `0`: 바다
- `1`: 육지

육지는 상하좌우 방향으로 연결되어 있을 때 같은 섬으로 취급한다. 대각선 방향으로만 연결된 육지는 서로 다른 섬이다.

다음 규칙에 따라 재귀 함수로 섬을 탐색한다.

1. 아직 방문하지 않은 육지를 발견하면 새로운 섬을 발견한 것이다.
2. 해당 육지를 방문 처리한다.
3. 상하좌우에 연결된 육지를 재귀적으로 탐색한다.
4. 연결된 모든 육지를 방문할 때까지 탐색을 반복한다.
5. 모든 칸을 확인할 때까지 위 과정을 반복한다.

전체 섬의 개수와 가장 큰 섬에 포함된 육지 칸의 개수를 출력하시오.

### 입력

첫 번째 줄에 지도의 크기 N과 M이 공백으로 구분되어 주어진다.

다음 N개의 줄에는 지도의 각 행이 주어진다. 각 행은 공백 없이 `0`과 `1`로 구성된 문자열이다.

### 출력

첫 번째 줄에는 전체 섬의 개수를 출력한다.

두 번째 줄에는 가장 큰 섬의 육지 칸 개수를 출력한다.

섬이 하나도 없다면 가장 큰 섬의 크기는 0으로 출력한다.

### 제한사항

- N과 M은 각각 1 이상 20 이하의 정수이다.
- 지도에는 `0`과 `1`만 존재한다.
- 육지는 상하좌우 방향으로만 연결된 것으로 판단한다.
- 재귀 함수를 사용하여 연결된 육지를 탐색해야 한다.

## 2. Input example

### Example 1

```text
5 6
110000
110100
001000
000011
000011
```

### Example 2

```text
6 6
100001
010010
001100
000000
110000
110100
```

## 3. Output example

### 3.1. Example 1

```text
3
4
```

### 3.2. Example 2

```text
5
4
```

## 4. Explanation

### 4.1. Example 1

지도에는 총 3개의 섬이 존재한다.

- 첫 번째 섬: 왼쪽 위에 위치한 2 × 2 육지 영역으로 4칸이다.
- 두 번째 섬: 위쪽 중앙에 위치한 육지 영역으로 2칸이다.
- 세 번째 섬: 오른쪽 아래에 위치한 2 × 2 육지 영역으로 4칸이다.

따라서 섬의 개수는 3개이며, 가장 큰 섬의 크기는 4칸이다.

### 4.2. Example 2

지도에는 서로 연결되지 않은 섬이 총 5개 존재한다.

각 섬의 크기는 다음과 같다.

- 첫 번째 섬: 1칸
- 두 번째 섬: 1칸
- 세 번째 섬: 3칸
- 네 번째 섬: 4칸
- 다섯 번째 섬: 2칸

따라서 섬의 개수는 5개이며, 가장 큰 섬의 크기는 4칸이다.

## 5. Answer

```python
n, m = map(int, input().split())

grid = [list(map(int, input().strip())) for _ in range(n)]
visited = [[False] * m for _ in range(n)]

directions = [
    (-1, 0),
    (1, 0),
    (0, -1),
    (0, 1)
]


def explore(row, col):
    if not (0 <= row < n and 0 <= col < m):
        return 0

    if grid[row][col] == 0 or visited[row][col]:
        return 0

    visited[row][col] = True
    size = 1

    for dr, dc in directions:
        next_row = row + dr
        next_col = col + dc
        size += explore(next_row, next_col)

    return size


island_count = 0
largest_island = 0

for row in range(n):
    for col in range(m):
        if grid[row][col] == 1 and not visited[row][col]:
            island_count += 1
            island_size = explore(row, col)
            largest_island = max(largest_island, island_size)

results = [
    str(island_count),
    str(largest_island)
]

print("\n".join(results))
```
