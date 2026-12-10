---
external: false
title: "Sudoku solution validator"
tag: [Python]
date: 2026-12-10
---

## 1. Problem

스도쿠 퍼즐의 완성 여부를 검사하고, 빈칸이 남아 있다면 숫자를 채워 완성할 수 있는지 확인하는 프로그램을 작성하시오.

스도쿠는 9 × 9 크기의 격자로 구성되며, 다음 세 가지 규칙을 만족해야 한다.

1. 각 가로줄에는 1부터 9까지의 숫자가 중복 없이 한 번씩 등장해야 한다.
2. 각 세로줄에는 1부터 9까지의 숫자가 중복 없이 한 번씩 등장해야 한다.
3. 3 × 3 크기의 작은 영역에도 1부터 9까지의 숫자가 중복 없이 한 번씩 등장해야 한다.

격자에서 숫자 0은 아직 채워지지 않은 빈칸을 의미한다.

빈칸을 채울 때는 다음 규칙을 따른다.

1. 가장 먼저 발견한 빈칸을 선택한다.
2. 해당 칸의 가로줄, 세로줄, 3 × 3 영역에 이미 존재하는 숫자를 확인한다.
3. 사용할 수 있는 숫자를 1부터 9까지 순서대로 시도한다.
4. 숫자를 배치한 뒤 다음 빈칸을 탐색한다.
5. 더 이상 배치할 수 있는 숫자가 없다면 이전 단계로 돌아가 다른 숫자를 시도한다.
6. 모든 빈칸이 채워지면 퍼즐을 완성한 것으로 판단한다.

위 과정을 재귀 함수와 백트래킹 기법으로 구현하시오.

### 입력

9개의 줄에 각각 9개의 정수가 공백으로 구분되어 주어진다.

각 정수는 0 이상 9 이하이다.

### 출력

퍼즐을 완성할 수 있다면 완성된 9 × 9 스도쿠를 출력한다.

완성할 수 없다면 `NO SOLUTION`을 출력한다.

### 제한사항

- 스도쿠 격자는 항상 9 × 9 크기이다.
- 숫자는 0부터 9까지의 정수이다.
- 입력된 숫자 사이에 이미 중복이 존재하는 경우 완성할 수 없는 퍼즐로 판단한다.
- 완성 가능한 해답이 여러 개라면 탐색 순서상 가장 먼저 발견한 해답을 출력한다.
- `eval()` 함수는 사용할 수 없다.

## 2. Input example

### Example 1

```text
5 3 0 0 7 0 0 0 0
6 0 0 1 9 5 0 0 0
0 9 8 0 0 0 0 6 0
8 0 0 0 6 0 0 0 3
4 0 0 8 0 3 0 0 1
7 0 0 0 2 0 0 0 6
0 6 0 0 0 0 2 8 0
0 0 0 4 1 9 0 0 5
0 0 0 0 8 0 0 7 9
```

### Example 2

```text
5 5 0 0 7 0 0 0 0
6 0 0 1 9 5 0 0 0
0 9 8 0 0 0 0 6 0
8 0 0 0 6 0 0 0 3
4 0 0 8 0 3 0 0 1
7 0 0 0 2 0 0 0 6
0 6 0 0 0 0 2 8 0
0 0 0 4 1 9 0 0 5
0 0 0 0 8 0 0 7 9
```

## 3. Output example

### 3.1. Example 1

```text
5 3 4 6 7 8 9 1 2
6 7 2 1 9 5 3 4 8
1 9 8 3 4 2 5 6 7
8 5 9 7 6 1 4 2 3
4 2 6 8 5 3 7 9 1
7 1 3 9 2 4 8 5 6
9 6 1 5 3 7 2 8 4
2 8 7 4 1 9 6 3 5
3 4 5 2 8 6 1 7 9
```

### 3.2. Example 2

```text
NO SOLUTION
```

## 4. Explanation

### 4.1. Example 1

입력된 스도쿠에는 빈칸이 존재하지만, 기존 숫자들은 스도쿠의 규칙을 위반하지 않는다.

빈칸마다 가로줄, 세로줄, 3 × 3 영역을 검사하여 사용할 수 있는 숫자를 선택한다.

잘못된 숫자를 선택한 경우 이전 단계로 돌아가 다른 숫자를 시도한다.

모든 빈칸을 채우면 다음과 같은 완성된 스도쿠를 얻는다.

```text
5 3 4 6 7 8 9 1 2
6 7 2 1 9 5 3 4 8
1 9 8 3 4 2 5 6 7
8 5 9 7 6 1 4 2 3
4 2 6 8 5 3 7 9 1
7 1 3 9 2 4 8 5 6
9 6 1 5 3 7 2 8 4
2 8 7 4 1 9 6 3 5
3 4 5 2 8 6 1 7 9
```

### 4.2. Example 2

첫 번째 행에 숫자 5가 두 번 등장한다.

스도쿠의 가로줄에는 같은 숫자가 중복될 수 없으므로 입력된 상태부터 규칙을 위반한다.

따라서 퍼즐을 완성할 수 없으며 `NO SOLUTION`을 출력한다.

## 5. Answer

```python
board = [
    list(map(int, input().split()))
    for _ in range(9)
]


def is_valid(row, col, number):
    # 가로줄 검사
    for c in range(9):
        if board[row][c] == number:
            return False

    # 세로줄 검사
    for r in range(9):
        if board[r][col] == number:
            return False

    # 3x3 영역 검사
    start_row = (row // 3) * 3
    start_col = (col // 3) * 3

    for r in range(start_row, start_row + 3):
        for c in range(start_col, start_col + 3):
            if board[r][c] == number:
                return False

    return True


def solve():
    for row in range(9):
        for col in range(9):
            if board[row][col] == 0:
                for number in range(1, 10):
                    if is_valid(row, col, number):
                        board[row][col] = number

                        if solve():
                            return True

                        # 실패하면 이전 상태로 복구
                        board[row][col] = 0

                return False

    return True


def validate_initial_board():
    for row in range(9):
        for col in range(9):
            number = board[row][col]

            if number == 0:
                continue

            board[row][col] = 0
            valid = is_valid(row, col, number)
            board[row][col] = number

            if not valid:
                return False

    return True


if validate_initial_board() and solve():
    results = [
        " ".join(map(str, row))
        for row in board
    ]
else:
    results = ["NO SOLUTION"]

print("\n".join(results))
```
