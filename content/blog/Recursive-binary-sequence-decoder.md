---
external: false
title: "Recursive binary sequence decoder"
tag: [Python]
date: 2026-12-06
---

## 1. Problem

압축된 이진 문자열을 재귀적으로 해석하여 원래 문자열을 복원하는 프로그램을 작성하시오.

압축 문자열은 다음 두 가지 형태로 구성된다.

- `0` 또는 `1`: 해당 문자를 그대로 출력한다.
- `(문자열)N`: 괄호 안의 문자열을 N번 반복한다.

괄호 안에는 다시 압축된 문자열이 포함될 수 있다.

예를 들어 다음과 같은 압축 문자열이 주어진다.

```text
(10)3
```

괄호 안의 `10`을 3번 반복하므로 결과는 다음과 같다.

```text
101010
```

또 다른 예시는 다음과 같다.

```text
(1(01)2)2
```

괄호 안의 `(01)2`는 `0101`로 복원된다.

따라서 바깥쪽 문자열은 `10101`이 되고, 이를 2번 반복하면 다음과 같다.

```text
1010110101
```

재귀 함수를 사용하여 압축 문자열을 원래 문자열로 복원하고, 복원된 문자열의 길이와 1의 개수를 출력하시오.

### 입력

한 줄에 압축된 이진 문자열이 주어진다.

### 출력

첫 번째 줄에는 복원된 이진 문자열을 출력한다.

두 번째 줄에는 복원된 문자열의 길이를 출력한다.

세 번째 줄에는 복원된 문자열에서 `1`의 개수를 출력한다.

### 제한사항

- 입력 문자열의 길이는 1 이상 100 이하이다.
- 문자열에는 `0`, `1`, `(`, `)`, `2`부터 `9`까지의 숫자만 포함된다.
- 반복 횟수는 2 이상 9 이하이다.
- 괄호는 올바르게 짝지어져 있다.
- 반복 횟수는 반드시 닫는 괄호 바로 뒤에 위치한다.
- 복원된 문자열의 길이는 100,000 이하이다.
- `eval()` 함수는 사용할 수 없다.

## 2. Input example

### Example 1

```text
(10)3
```

### Example 2

```text
(1(01)2)2
```

## 3. Output example

### 3.1. Example 1

```text
101010
6
3
```

### 3.2. Example 2

```text
1010110101
10
6
```

## 4. Explanation

### 4.1. Example 1

압축 문자열은 `(10)3`이다.

괄호 안의 `10`을 복원한 다음 3번 반복한다.

- 첫 번째 반복: `10`
- 두 번째 반복: `10`
- 세 번째 반복: `10`

최종 문자열은 `101010`이다.

- 문자열 길이: 6
- `1`의 개수: 3

### 4.2. Example 2

압축 문자열은 `(1(01)2)2`이다.

먼저 내부 괄호부터 복원한다.

- `(01)2` → `0101`
- `1(01)2` → `10101`
- `(1(01)2)2` → `1010110101`

최종 결과는 다음과 같다.

- 문자열 길이: 10
- `1`의 개수: 6

## 5. Answer

```python
compressed = input().strip()
position = 0


def decode():
    global position

    result = []

    while position < len(compressed):
        char = compressed[position]

        if char == ")":
            position += 1
            return "".join(result)

        if char == "(":
            position += 1

            inner = decode()
            repeat = int(compressed[position])
            position += 1

            result.append(inner * repeat)

        else:
            result.append(char)
            position += 1

    return "".join(result)


decoded = decode()

results = [
    decoded,
    str(len(decoded)),
    str(decoded.count("1"))
]

print("\n".join(results))
```
