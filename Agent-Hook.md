# Agent Hook

`zero-shelter hook` passes outstanding dependency findings and available remediation guidance to a coding agent's context. It does not decide whether a prompt is allowed, rewrite it, or guarantee what an agent will do.

See the [hook guide](https://github.com/zero-shelter/zero-shelter/blob/main/docs/AGENT-HOOK.md) for the current contract and [plugin skills](https://github.com/zero-shelter/zero-shelter/tree/main/skills) for setup and review workflows.

## Running it

```sh
echo '{"cwd":"/path/to/project"}' | npx zero-shelter hook
npx zero-shelter hook --cwd /path/to/project --baseline .zero-shelter/baseline.json
```

The `cwd` in the input JSON selects the project. Missing or invalid JSON falls back to the process directory. Explicit `--cwd` and `--baseline` options take precedence where applicable.

## Claude Code configuration

```json
{
  "hooks": {
    "UserPromptSubmit": [
      { "hooks": [{ "type": "command", "command": "npx zero-shelter hook" }] }
    ]
  }
}
```

## Results and limits

| Situation | Result |
|---|---|
| Outstanding findings | Up to five high-priority findings and available guidance in `hookSpecificOutput`. |
| Additional findings or commands | Counts indicate how much was omitted. |
| All findings accepted, no findings, or an error | No context is printed. |
| Any hook invocation | Exit code `0`; the hook does not block the prompt. |

An empty hook response is not a successful security check. Run `judge` to investigate errors or inspect scanner coverage.

Commands follow the package manager. npm lockfile context can identify installed copies and parent version constraints. pnpm and yarn use their own commands and forced-version syntax; unverified `clears N` counts are withheld. Review overrides and resolutions before applying them because a forced version can break the parent package.

Review an agent's changes and rerun `judge`. Do not use baseline acceptance as a substitute for remediation. The tool covers dependency findings, not source-code analysis, secret scanning, or prompt intent.

## 한국어

`zero-shelter hook`은 검토할 의존성 항목과 가능한 조치 안내를 코딩 에이전트에 전달합니다. 프롬프트를 차단하거나 다시 쓰지 않으며, 에이전트의 행동을 보장하지 않습니다.

입력 JSON의 `cwd`로 프로젝트를 지정합니다. JSON이 없거나 잘못되면 프로세스의 현재 디렉터리를 사용하며, 명시한 `--cwd`와 `--baseline` 옵션을 우선 적용합니다. 위 예시로 실행하거나 편집기의 hook 설정에 연결할 수 있습니다.

우선순위가 높은 항목을 최대 5개 전달하고, 생략한 항목이나 명령이 있으면 건수를 표시합니다. 전달할 항목이 없거나 오류가 나면 출력 없이 종료합니다. 항상 종료 코드 `0`을 사용하므로 빈 응답을 보안 검사 통과로 해석하지 않습니다. 문제가 있으면 `judge`로 확인합니다.

명령과 강제 버전 설정은 패키지 관리자에 맞춥니다. 간접 의존성의 버전을 강제하기 전에는 상위 패키지와의 호환성을 검토합니다. 에이전트의 변경도 검토한 뒤 `judge`를 다시 실행하며, 수정 대신 baseline에 수용해 결과를 없애지 않습니다.
