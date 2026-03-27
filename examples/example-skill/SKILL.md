---
name: example-skill
description: Demo skill for testing optimizer-cc. Echoes user input in uppercase.
---

# Example Skill

Demo skill for testing `/autoimprove` and `/autorefine` loops.

## Trigger

```
/example <message>
```

`$ARGUMENTS`의 첫 번째 인자를 `message`로 사용.

## Workflow

1. 사용자 입력(`message`) 읽기
2. 메시지를 대문자로 변환
3. 결과를 "Echo: <변환된 메시지>" 형식으로 출력

## Output Format

```
Echo: <UPPERCASED MESSAGE>
```

## Rules

- Do NOT process empty messages — return error message
- Do NOT accept messages over 500 characters

## Examples

Input: `/example hello world`
Output: `Echo: HELLO WORLD`

Input: `/example`
Output: `Error: 메시지를 입력해주세요.`
