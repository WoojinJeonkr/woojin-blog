---
external: false
title: "Recursive maze path finder"
tag: [Python]
date: 2026-12-01
---

## 1. Problem

미로에서 출발 지점부터 도착 지점까지 이동할 수 있는 경로가 존재하는지 확인하는 프로그램을 작성하시오.

미로는 정사각형 격자로 구성되어 있으며 각 칸은 다음과 같은 의미를 가진다.

- `0`: 이동할 수 있는 통로
- `1`: 이동할 수 없는 벽
- `2`: 출발 지점
- `3`: 도착 지점

상하좌우 네 방향으로만 이동할 수 있으며, 대각선 이동은 허용하지 않는다.

출발 지점에서 시작하여 재귀 함수로 주변 칸을 탐색한다.

탐색 규칙은 다음과 같다.

1. 현재 위치가 미로의 범위를 벗어나면 탐색을 종료한다.
2. 현재 위치가 벽이거나 이미 방문한 위치라면 탐색을 종료한다.
3. 현재 위치가 도착 지점이라면 경로를 찾은 것으로 처리한다.
4. 위 조건에 해당하지 않으면 현재 위치를 방문 처리한다.
5. 상하좌우 네 방향을 재귀적으로 탐색한다.
6. 네 방향 중 하나라도 도착 지점에 도달하면 경로가 존재하는 것으로 판단한다.

출발 지점에서 도착 지점까지 이동할 수 있는지 확인하고, 이동 가능한 경우 재귀 탐색 과정에서 방문한 통로의 개수도 출력하시오.

방문한 통로의 개수에는 출발 지점과 도착 지점은 포함하지 않는다.

### 입력

첫 번째 줄에 미로의 크기 N이 주어진다.

다음 N개의 줄에는 미로의 각 행이 공백으로 구분되어 주어진다.

### 출력

첫 번째 줄에는 경로가 존재하면 `YES`, 존재하지 않으면 `NO`를 출력한다.

두 번째 줄에는 경로가 존재할 경우 탐색 과정에서 방문한 일반 통로의 개수를 출력한다.

경로가 존재하지 않으면 `0`을 출력한다.

### 제한사항

- 미로의 크기 N은 2 이상 10 이하의 정수이다.
- 미로에는 출발 지점과 도착 지점이 각각 하나씩 존재한다.
- 미로의 각 칸은 0, 1, 2, 3 중 하나이다.
- 출발 지점과 도착 지점은 벽으로 둘러싸여 있지 않을 수 있다.
- 방문 여부는 별도의 배열을 사용하여 관리한다.

## 2. Input example

### Example 1

```text
5
2 0 1 0 0
1 0 1 0 1
1 0 0 0 1
1 1 1 0 1
1 1 1 0 3
```

### Example 2

```text
5
2 0 1 0 0
1 0 1 0 1
1 0 1 0 1
1 0 1 0 1
1 1 1 0 3
```

## 3. Output example

### 3.1. Example 1

```text
YES
7
```

### 3.2. Example 2

```text
NO
0
```

## 4. Explanation

### 4.1. Example 1

출발 지점은 `(0, 0)`이고 도착 지점은 `(4, 4)`이다.

다음과 같은 경로로 이동할 수 있다.

```text
(0, 0)
   |
(0, 1)
   |
(1, 1)
   |
(2, 1) - (2, 2) - (2, 3)
                       |
                     (3, 3)
                       |
                     (4, 3)
                       |
                     (4, 4)
```

일반 통로인 `0`을 총 7개 방문한 후 도착 지점에 도달한다.

따라서 결과는 `YES`이며 방문한 통로의 개수는 7이다.

### 4.2. Example 2

출발 지점에서 오른쪽으로 이동할 수 있지만, 이후 진행 방향이 벽으로 막혀 있다.

다른 방향으로 우회할 수 있는 경로도 존재하지 않으므로 도착 지점에 도달할 수 없다.

따라서 결과는 `NO`이며 방문한 통로의 개수는 0이다.

## 5. Answer

```python
n = int(input())

maze = []
visited = [[False] * n for _ in range(n)]

start = None
end = None

for row in range(n):
    line = list(map(int, input().split()))
    maze.append(line)

    for col in range(n):
        if line[col] == 2:
            start = (row, col)
        elif line[col] == 3:
            end = (row, col)

directions = [
    (-1, 0),
    (1, 0),
    (0, -1),
    (0, 1)
]

path_count = 0


def find_path(row, col):
    global path_count

    if not (0 <= row < n and 0 <= col < n):
        return False

    if maze[row][col] == 1 or visited[row][col]:
        return False

    if maze[row][col] == 3:
        return True

    visited[row][col] = True

    if maze[row][col] == 0:
        path_count += 1

    for dr, dc in directions:
        next_row = row + dr
        next_col = col + dc

        if find_path(next_row, next_col):
            return True

    return False


found = find_path(start[0], start[1])

if found:
    results = ["YES", str(path_count)]
else:
    results = ["NO", "0"]

print("\n".join(results))
```
