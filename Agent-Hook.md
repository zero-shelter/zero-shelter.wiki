# Agent Hook

`zero-shelter hook`은 현재 프로젝트의 미해결 dependency Finding을 코딩 에이전트의 context에 전달합니다.

## 실행

```bash
echo '{"cwd":"/path/to/project"}' | npx zero-shelter hook

# payload 대신 명시적으로 경로를 지정할 수도 있음
npx zero-shelter hook --cwd /path/to/project --baseline .zero-shelter/baseline.json
```

입력 JSON의 `cwd`를 기준으로 프로젝트를 검사합니다. `cwd`가 없거나 JSON이
아니면 hook 프로세스의 현재 디렉터리를 사용합니다. `--cwd`와 `--baseline`은
입력 payload보다 우선하는 명시적 설정입니다.

## Claude Code 설정

```json
{
  "hooks": {
    "UserPromptSubmit": [
      { "hooks": [{ "type": "command", "command": "npx zero-shelter hook" }] }
    ]
  }
}
```

## 출력

| 상황 | 동작 |
|---|---|
| 미해결 Finding 있음 | 우선순위 높은 최대 5개와 가능한 조치 명령을 `hookSpecificOutput`으로 전달 |
| baseline에 모두 승인됨 | 아무것도 출력하지 않음 |
| scanner 없음·baseline 오류·payload 오류 | 조용히 종료 |
| 모든 실행 경로 | exit code `0` |

예시 context:

```text
zero-shelter: this project has 9 unaddressed dependency finding(s). Highest priority first:
- critical minimist (GHSA-XXXX, fixed in 1.2.8)
Do not introduce versions that reintroduce these. Run `npx zero-shelter judge --explain` for the reasoning behind the order.
```

## 의도적으로 하지 않는 것

| 하지 않는 것 | 이유 |
|---|---|
| prompt 차단 | dependency judge가 사용자의 질문 허용 여부를 결정하지 않음 |
| prompt 재작성 | hook은 context를 추가할 뿐 prompt를 바꾸지 않음 |
| hook 실패 전파 | 개발 세션을 보안 출력 때문에 중단하지 않음 |
| 자연어 위험 의도 판정 | 현재 v1 범위는 dependency judgment임 |

> Hook은 보안 판단을 에이전트에게 알려주는 보조 장치입니다. SAST, secret scanning, prompt intent detection은 현재 범위가 아닙니다.

Hook은 prompt 내용을 읽거나 위험도를 판정하지 않습니다. `UserPromptSubmit`에
판정 결과를 context로 추가할 뿐이며, 사용자가 입력한 prompt를 차단하거나
재작성할 수 없습니다.
