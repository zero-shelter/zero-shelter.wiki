# Agent Hook

`zero-shelter hook` passes the current project's unresolved dependency findings
into a coding agent's context.

When an npm `package-lock.json` is available, its action commands use the same
reachability check as the human report. The hook does not hand an agent a
command that leaves a vulnerable copy behind; it names the blocking dependents
and points to `package.json` `overrides` instead.

The same surface stays accurate for other lockfiles: pnpm receives `pnpm add`
and `pnpm.overrides`, while yarn receives `yarn add` and `resolutions`. The
hook withholds a `clears N` count for those managers because only npm's
`package-lock.json` currently provides the copy-level range reader.

## Running it

```bash
echo '{"cwd":"/path/to/project"}' | npx zero-shelter hook

# the path can also be given explicitly instead of a payload
npx zero-shelter hook --cwd /path/to/project --baseline .zero-shelter/baseline.json
```

The project it inspects comes from `cwd` in the input JSON. If there is no `cwd`,
or the input is not JSON, it uses the hook process's current directory. `--cwd`
and `--baseline` are explicit settings and take precedence over the input
payload.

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

## Output

| Situation | Behaviour |
|---|---|
| Unresolved findings exist | Passes up to 5 of the highest-priority ones, along with any fix command that is available, as `hookSpecificOutput` |
| More findings or commands exist | States the total and how many were not shown |
| A direct fix cannot reach every copy | Omits the misleading `npm i` command and explains the blocking dependent/range |
| All approved in the baseline | Prints nothing |
| No scanner, baseline error, payload error | Exits quietly |
| Every execution path | exit code `0` |

Example context:

```text
zero-shelter: this project has 9 unaddressed dependency finding(s) (4 more not shown). Highest priority first:
- critical minimist (GHSA-XXXX, fixed in 1.2.8)
Fixable now:
$ npm i minimist@1.2.8   # clears 2
Do not introduce versions that reintroduce these. Run `npx zero-shelter judge --explain` for the reasoning behind the order.
```

## What it deliberately does not do

| Not done | Why |
|---|---|
| Block a prompt | A dependency judge does not decide whether a user's question is allowed |
| Rewrite a prompt | The hook adds context, it does not change the prompt |
| Propagate hook failures | A development session should not stop because of security output |
| Judge risky intent in natural language | The current v1 scope is dependency judgment |

> The hook is a supporting piece that tells the agent what the security verdict
> was. SAST, secret scanning and prompt intent detection are out of scope for now.

The hook does not read prompt content or judge how risky it is. It only adds the
verdict to `UserPromptSubmit` as context, and it cannot block or rewrite the
prompt the user typed.

<details>
<summary>한국어</summary>

# Agent Hook

`zero-shelter hook`은 현재 프로젝트의 미해결 dependency Finding을 코딩 에이전트의 context에 전달합니다.

npm `package-lock.json`이 있으면 사람이 보는 report와 같은 도달성 확인을 거친
조치 명령을 전달합니다. 취약한 copy를 남기는 `npm i` 명령은 전달하지 않고,
어떤 dependent와 range가 막는지와 `package.json` `overrides` 경로를 안내합니다.

다른 lockfile에서도 같은 원칙을 지킵니다. pnpm에는 `pnpm add`와
`pnpm.overrides`, yarn에는 `yarn add`와 `resolutions`를 사용합니다. 현재
copy 단위 range reader가 있는 것은 npm의 `package-lock.json`뿐이라 다른
manager에서는 `clears N` count를 표시하지 않습니다.

## 실행

```bash
echo '{"cwd":"/path/to/project"}' | npx zero-shelter hook

# payload 대신 명시적으로 경로를 지정할 수도 있음
npx zero-shelter hook --cwd /path/to/project --baseline .zero-shelter/baseline.json
```

입력 JSON의 `cwd`를 기준으로 프로젝트를 검사합니다. `cwd`가 없거나 JSON이
아니면 hook 프로세스의 현재 디렉터리를 사용합니다. `--cwd`와 `--baseline`을
주면 입력 payload보다 이 값을 먼저 씁니다.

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
| 더 많은 Finding·조치 명령 있음 | 전체 개수와 표시하지 않은 개수를 함께 알림 |
| 하나의 조치가 모든 copy에 도달하지 못함 | 오해를 부르는 `npm i` 명령은 빼고 blocker dependent/range를 설명 |
| baseline에 모두 승인됨 | 아무것도 출력하지 않음 |
| scanner 없음·baseline 오류·payload 오류 | 조용히 종료 |
| 모든 실행 경로 | exit code `0` |

예시 context:

```text
zero-shelter: this project has 9 unaddressed dependency finding(s) (4 more not shown). Highest priority first:
- critical minimist (GHSA-XXXX, fixed in 1.2.8)
Fixable now:
$ npm i minimist@1.2.8   # clears 2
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

</details>
