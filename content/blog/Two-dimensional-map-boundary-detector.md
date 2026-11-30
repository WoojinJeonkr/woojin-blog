---
external: false
title: "Two dimensional map boundary detector"
tag: [Python]
date: 2026-11-30
---

## 1. Problem

게임 맵의 특정 영역이 외부와 얼마나 맞닿아 있는지 계산하는 프로그램을 작성하시오.

맵은 가로와 세로가 같은 크기의 정사각형 격자로 구성되어 있다.

각 칸은 다음 두 가지 상태 중 하나를 가진다.

- `1`: 육지
- `0`: 바다

육지 칸의 상하좌우에 바다 또는 맵의 바깥쪽이 존재하면 해당 방향을 경계로 계산한다.

대각선 방향은 경계 계산에 포함하지 않는다.

맵의 크기와 각 칸의 상태를 입력받아 전체 육지의 개수와 육지가 바다 또는 맵 바깥쪽과 맞닿아 있는 경계의 총길이를 계산하시오.

### 입력

첫 번째 줄에 맵의 크기 N이 주어진다.

다음 N개의 줄에는 각 행의 상태가 공백으로 구분되어 주어진다.

### 출력

첫 번째 줄에는 전체 육지 칸의 개수를 출력한다.

두 번째 줄에는 육지의 전체 경계 길이를 출력한다.

### 제한사항

- 맵의 크기 N은 1 이상 10 이하의 정수이다.
- 각 칸의 값은 0 또는 1이다.
- 맵 바깥쪽은 모두 바다로 취급한다.

## 2. Input example

### Example 1

```text
3
0 1 0
1 1 0
0 0 0
```

### Example 2

```text
4
1 1 0 0
1 1 0 1
0 0 1 1
0 0 0 0
```

## 3. Output example

### 3.1. Example 1

```text
3
8
```

### 3.2. Example 2

```text
7
16
```

## 4. Explanation

### 4.1. Example 1

육지는 총 3칸이다.

각 육지 칸의 상하좌우를 확인하면 다음과 같다.

- 첫 번째 행의 두 번째 칸: 경계 3개
- 두 번째 행의 첫 번째 칸: 경계 3개
- 두 번째 행의 두 번째 칸: 경계 2개

따라서 전체 경계 길이는 3 + 3 + 2 = 8이다.

### 4.2. Example 2

육지는 총 7칸이다.

각 육지 칸에서 상하좌우 방향을 확인하고, 바다 또는 맵 바깥쪽과 맞닿은 방향을 모두 더하면 경계 길이는 16이다.

## 5. Answer

```python
n = int(input())

grid = []

for _ in range(n):
    grid.append(list(map(int, input().split())))

directions = [
    (-1, 0),
    (1, 0),
    (0, -1),
    (0, 1)
]

land_count = 0
boundary_length = 0

for row in range(n):
    for col in range(n):
        if grid[row][col] == 1:
            land_count += 1

            for dr, dc in directions:
                nr = row + dr
                nc = col + dc

                if not (0 <= nr < n and 0 <= nc < n):
                    boundary_length += 1
                elif grid[nr][nc] == 0:
                    boundary_length += 1

results = [
    str(land_count),
    str(boundary_length)
]

print("\n".join(results))
```
