---
external: false
title: "Digital clock time zone converter"
tag: [Python]
date: 2026-11-29
---

## 1. Problem

서로 다른 시간대에 있는 두 지역의 현재 시각을 비교하는 프로그램을 작성하시오.

기준 지역의 시각과 UTC 기준 시간 차이를 입력받고, 변환할 지역의 UTC 기준 시간 차이를 입력받아 변환된 시각을 계산한다.

시간 변환 규칙은 다음과 같다.

1. 기준 지역의 시각을 분 단위로 변환한다.
2. 기준 지역의 UTC 시간 차이를 빼서 UTC 기준 시각을 계산한다.
3. 변환할 지역의 UTC 시간 차이를 더한다.
4. 계산 결과가 하루의 범위를 벗어나면 날짜 변경을 반영한다.

변환된 시각과 기준 시각 대비 날짜 차이를 출력하시오.

날짜 차이는 다음과 같이 표현한다.

- `-1`: 기준 시각보다 하루 전
- `0`: 기준 시각과 같은 날짜
- `1`: 기준 시각보다 하루 후

### 입력

첫 번째 줄에 기준 지역의 시각이 시와 분으로 주어진다.

두 번째 줄에 기준 지역의 UTC 시간 차이가 주어진다.

세 번째 줄에 변환할 지역의 UTC 시간 차이가 주어진다.

### 출력

첫 번째 줄에는 변환된 시각을 `HH:MM` 형식으로 출력한다.

두 번째 줄에는 기준 날짜와 비교한 날짜 차이를 출력한다.

### 제한사항

- 시는 0 이상 23 이하의 정수이다.
- 분은 0 이상 59 이하의 정수이다.
- UTC 시간 차이는 -12 이상 14 이하의 정수이다.
- UTC 시간 차이는 정수 단위로 주어진다.

## 2. Input example

### Example 1

```text
9 30
9
0
```

### Example 2

```text
23 45
0
9
```

## 3. Output example

### 3.1. Example 1

```text
00:30
0
```

### 3.2. Example 2

```text
08:45
1
```

## 4. Explanation

### 4.1. Example 1

기준 지역의 시각은 09시 30분이고 UTC 시간 차이는 +9시간이다.

- 기준 시각을 분으로 변환하면 570분이다.
- UTC 기준 시각은 570 - 540 = 30분이다.
- 변환할 지역은 UTC+0이므로 30분을 그대로 사용한다.

따라서 변환된 시각은 00:30이며 날짜는 변경되지 않는다.

### 4.2. Example 2

기준 지역의 시각은 23시 45분이고 UTC 시간 차이는 0시간이다.

- 기준 시각을 분으로 변환하면 1,425분이다.
- UTC 기준 시각은 1,425분이다.
- 변환할 지역은 UTC+9이므로 540분을 더한다.
- 결과는 1,965분이다.

1,965분은 하루인 1,440분보다 크므로 하루를 넘긴다.

따라서 변환된 시각은 08:45이며 날짜 차이는 1이다.

## 5. Answer

```python
hour, minute = map(int, input().split())
base_offset = int(input())
target_offset = int(input())

base_minutes = hour * 60 + minute
utc_minutes = base_minutes - base_offset * 60
target_minutes = utc_minutes + target_offset * 60

day_difference = target_minutes // 1440
converted_minutes = target_minutes % 1440

converted_hour = converted_minutes // 60
converted_minute = converted_minutes % 60

results = [
    f"{converted_hour:02d}:{converted_minute:02d}",
    str(day_difference)
]

print("\n".join(results))
```
