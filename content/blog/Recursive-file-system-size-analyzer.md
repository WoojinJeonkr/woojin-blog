---
external: false
title: "Recursive file system size analyzer"
tag: [Python]
date: 2026-12-04
---

## 1. Problem

컴퓨터의 파일 시스템은 폴더 안에 여러 파일과 하위 폴더를 포함하는 트리 구조로 구성된다.

각 파일은 고유한 크기를 가지며, 폴더의 크기는 폴더 내부에 존재하는 모든 파일의 크기를 합산하여 계산한다.

다음 규칙에 따라 재귀 함수를 사용하여 특정 폴더의 전체 크기를 계산하는 프로그램을 작성하시오.

1. 파일을 만나면 해당 파일의 크기를 반환한다.
2. 폴더를 만나면 폴더 내부의 모든 항목을 순회한다.
3. 하위 폴더를 만나면 재귀적으로 해당 폴더의 크기를 계산한다.
4. 폴더에 포함된 모든 파일과 하위 폴더의 크기를 합산한다.
5. 최상위 폴더의 전체 크기를 출력한다.

입력은 폴더와 파일의 포함 관계를 나타내는 트리 형태로 주어진다.

### 입력

첫 번째 줄에 전체 항목의 개수 N이 주어진다.

두 번째 줄부터 N개의 줄에는 각 항목의 정보가 주어진다.

각 항목의 정보는 다음 형식으로 구성된다.

`부모항목 이름 항목종류 크기`

- 부모항목: 해당 항목이 포함된 폴더의 이름
- 이름: 파일 또는 폴더의 이름
- 항목종류: `D`는 폴더, `F`는 파일
- 크기: 파일의 크기이며, 폴더인 경우 항상 0

최상위 폴더의 이름은 `root`이며 입력에 별도로 포함되지 않는다.

### 출력

최상위 폴더 `root`에 포함된 모든 파일의 크기 합계를 출력한다.

### 제한사항

- 항목의 개수 N은 1 이상 100 이하이다.
- 폴더 이름과 파일 이름은 영문 소문자로 구성된다.
- 모든 항목의 이름은 전체 입력에서 서로 다르다.
- 부모 항목은 반드시 폴더이다.
- 모든 항목은 최상위 폴더 `root`에 연결되어 있다.
- 파일 크기는 1 이상 10,000 이하의 정수이다.
- 폴더 내부에는 파일과 하위 폴더가 여러 개 존재할 수 있다.

## 2. Input example

### Example 1

```text
5
root documents D 0
documents report F 120
documents images D 0
images photo F 350
root music F 80
```

### Example 2

```text
7
root project D 0
project source D 0
source main F 150
source utils D 0
utils helper F 70
project resources D 0
resources data F 280
```

## 3. Output example

### 3.1. Example 1

```text
550
```

### 3.2. Example 2

```text
500
```

## 4. Explanation

### 4.1. Example 1

최상위 폴더 `root`에는 `documents` 폴더와 `music` 파일이 존재한다.

`documents` 폴더에는 다음 항목이 포함되어 있다.

- `report`: 120
- `images` 폴더
  - `photo`: 350

따라서 `documents` 폴더의 크기는 470이다.

최상위 폴더에는 `music` 파일의 크기 80도 포함되므로 전체 크기는 다음과 같다.

120 + 350 + 80 = 550

### 4.2. Example 2

최상위 폴더 `root`에는 `project` 폴더가 존재한다.

`project` 폴더에는 두 개의 하위 폴더가 있다.

- `source` 폴더
  - `main`: 150
  - `utils` 폴더
    - `helper`: 70
- `resources` 폴더
  - `data`: 280

모든 파일의 크기를 합산하면 다음과 같다.

150 + 70 + 280 = 500

## 5. Answer

```python
n = int(input())

folders = {"root": []}

for _ in range(n):
    parent, name, kind, size = input().split()

    if kind == "D":
        folders[name] = []
        folders[parent].append((name, "D", 0))
    else:
        folders[parent].append((name, "F", int(size)))


def calculate_size(folder):
    total = 0

    for name, kind, size in folders[folder]:
        if kind == "F":
            total += size
        else:
            total += calculate_size(name)

    return total


print(calculate_size("root"))
```
