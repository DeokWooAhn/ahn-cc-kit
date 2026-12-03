# ahn-cc-kit

**모바일 앱 프로젝트를 위한** Claude Code 플러그인 마켓플레이스. 플러그인 하나는 문제 하나만 다룹니다.

열 중 셋은 Android·Gradle을 전제하고, `maestro-e2e`는 Android와 iOS를, `ui-contract`와 `ui-polish`는
Compose·SwiftUI·Flutter를 함께 다룹니다. `git-guard`와 `explain-diff`, `agent-orchestrator`, `context-pack`은 플랫폼과 무관합니다 — Android와 상관없는 규칙을 Android 플러그인에 넣지 않으려고 일부러 떼어 놓았습니다.

| 플러그인 | 전제 | 이런 저장소에서 |
| --- | --- | --- |
| `android-review` | Android · **Compose** | View 시스템(XML·ViewBinding) 항목은 없습니다 |
| `android-guard` | Android · Gradle | Gradle 프로젝트가 아니면 걸릴 일이 거의 없습니다 |
| `android-audit` | Android · Gradle | Gradle이 아니면 추적 파일만 보고 나머지는 건너뜁니다 |
| `git-guard` | **없음** | 어느 언어·플랫폼이든 동작합니다 |
| `maestro-e2e` | Android · iOS · Maestro CLI | Android는 Compose, iOS는 SwiftUI(시뮬레이터) 기준입니다. CI 템플릿은 GitHub Actions의 Android용입니다 |
| `explain-diff` | **없음** | 어느 언어·플랫폼이든 동작합니다. PR을 대상으로 하려면 `gh`가 있으면 편합니다 |
| `agent-orchestrator` | **없음** | 넘길 상대(`codex` 같은 다른 에이전트)와, 결과를 판정할 테스트·빌드·린트가 있으면 동작합니다 |
| `context-pack` | **없음** | 에이전트 지침과 문서 구조를 설계하거나 정리할 프로젝트. 파일 생성기는 Python 3.9 이상 |
| `ui-contract` | **모바일 UI** | Compose·SwiftUI·Flutter 기준입니다. 디자인 MCP가 없으면 사람이 준 값으로 동작합니다 |
| `ui-polish` | **모바일 UI** | 화면을 띄워 보려면 기기나 시뮬레이터가 필요합니다. 없으면 건너뜁니다 |

iOS 프로젝트에서 `android-guard`를 켜 두면 조용히 있을 뿐 `.p12`나 provisioning profile을
지켜주지는 않습니다.

플러그인 열 개 외에 `orchestrator/`가 있습니다. 마켓플레이스에 올리지 않는 파이썬 런타임이고,
`agent-orchestrator`가 문서로 정한 왕복을 기계가 돌립니다 — [아래](#오케스트레이터-런타임)에 있습니다.

**<https://deokwooahn.github.io/ahn-cc-kit/>** — 어떤 명령이 막히고 통과하는지 136건을
표로 볼 수 있습니다. 그 표는 훅 테스트에서 생성되므로 실제 동작과 어긋나지 않습니다.

## 설치

```bash
claude plugin marketplace add DeokWooAhn/ahn-cc-kit
```

```bash
claude plugin install android-review@ahn-cc-kit
```

```bash
claude plugin install android-guard@ahn-cc-kit
```

```bash
claude plugin install git-guard@ahn-cc-kit
```

```bash
claude plugin install android-audit@ahn-cc-kit
```

```bash
claude plugin install maestro-e2e@ahn-cc-kit
```

```bash
claude plugin install explain-diff@ahn-cc-kit
```

```bash
claude plugin install agent-orchestrator@ahn-cc-kit
```

```bash
claude plugin install context-pack@ahn-cc-kit
```

```bash
claude plugin install ui-contract@ahn-cc-kit
```

```bash
claude plugin install ui-polish@ahn-cc-kit
```

## 플러그인

| 플러그인 | 내용 | 상태 |
| --- | --- | --- |
| `android-review` | Compose 기반 Android/Kotlin 리뷰 기준. 범용 리뷰에 Android 판단을 보탬 | stable |
| `android-guard` | Gradle·서명·Manifest 사고 방지 훅 (차단 4 + 경고 2) | stable |
| `git-guard` | 보호 브랜치·force push·파괴적 git 차단 (차단 3) | stable |
| `android-audit` | 이미 들어와 있는 시크릿·설정 문제 감사 | stable |
| `maestro-e2e` | Maestro E2E 도입 절차와 Flow 작성·실행 규칙, 화면 작업 뒤 실행 알림 훅 | draft |
| `explain-diff` | 코드 변경을 배경·직관·코드·퀴즈로 푸는 HTML 설명 페이지 | draft |
| `agent-orchestrator` | 계획·구현·리뷰를 다른 에이전트와 세션에 나누는 왕복 절차와 범위 검증 | review |
| `context-pack` | 루트 지침·스킬·결정 기록으로 자리를 나누는 설계, 그 위의 작업별 다섯 문서 | draft |
| `ui-contract` | 디자인 수치를 계약 파일로 고정하고 그 계약대로 구현·검증 | draft |
| `ui-polish` | AI가 만든 티가 나는 화면 다듬기. unslop을 모바일·한국어에 맞게 보정 | draft |

### context-pack

**"이 프로젝트 문서 구조 잡아줘"**, **"AGENTS.md 만들어줘"** 또는 `/context-pack:setup`으로 설계합니다.
기존 지침·스킬·결정 기록과 **이 저장소를 읽는 도구**를 조사해 배치를 정하고 루트 지침의 절을 채웁니다.
어떤 작업이든 걸리는 규칙만 루트에 두고, 특정 작업의 절차는 스킬로, 코드에 남지 않는 판단은
결정 기록으로, 작업 스타일은 개인 파일로 내립니다. 이미 자리가 나뉘어 있으면 갈아엎지 않고
빠진 절만 알립니다.

그 위에 작업별 맥락을 얹습니다. 변경 요청에서 AI가 `task.md`·`files.md`·`rules.md`·`tests.md`·`done.md`를
내용까지 작성하고 그 기준으로 구현·검증합니다. 사소한 변경은 채팅으로 축약하고 질문에는 팩을 만들지 않습니다.

기존 계획을 정본으로 재사용하며 오케스트레이터·Maestro·리뷰·guard의 역할을 복제하지 않습니다.
지침 기반 자동화이므로 차단 훅이나 CI 관문을 대신하지 않습니다. 자세한 내용은
[plugins/context-pack/README.md](plugins/context-pack/README.md)에 있습니다.
### android-review

변경분에 Kotlin·Compose·Gradle·Manifest가 들어 있을 때 불립니다. 정확성 → 회귀 위험 → 범위 이탈 →
보안 → 테스트 누락 순으로 보고, 스타일 지적에는 노력을 쓰지 않습니다.

**범용 코드 리뷰를 대체하지 않습니다.** Claude Code의 `/code-review`는 리뷰어를 여러 개 띄워
교차 검증하지만 Android 맥락을 모르고, 이 스킬은 그 반대입니다. 변경분에 Kotlin이 없으면 불리지 않습니다.
프로젝트 전용 리뷰 기준이 있으면 그것이 먼저입니다.

`skills/review/references/review-rubric.md`에 영역별 체크리스트가 있습니다.
Kotlin, Coroutine, ViewModel, Compose, Compose 성능, 자원 수명, Hilt, Network/Data,
Gradle, Manifest, 테스트.

**UI는 Compose 기준입니다.** XML 레이아웃·ViewBinding을 전제한 항목은 담지 않았습니다.

### android-guard

Android/Gradle 훅 6개. 서명 자격 증명 접근·wrapper 변조·Gradle 캐시 삭제를 막고,
서명 없는 release 빌드와 Manifest 노출 변경을 알립니다. 훅마다 `ANDROID_GUARD_DISABLE_*`로
개별로 끌 수 있습니다. 판정 기준과 한계는
[plugins/android-guard/README.md](plugins/android-guard/README.md)에 있습니다.

`bash`와 `jq`가 필요합니다.

```bash
python3 plugins/android-guard/hooks/test_hooks.py
```

### git-guard

보호 브랜치로 직접 push, `--force` push(`--force-with-lease`는 통과), `reset --hard`·
`clean -fd`·`branch -D` 같은 되돌리기 어려운 git 명령을 막습니다. 좁은 범위 작업
(`git restore <파일>`, `git clean -nd`)은 통과시킵니다. 판정 기준과 파싱 한계는
[plugins/git-guard/README.md](plugins/git-guard/README.md)에 있습니다.

```bash
python3 plugins/git-guard/hooks/test_hooks.py
```

### maestro-e2e

Android·iOS 앱에 Maestro E2E를 도입할 때("마에스트로 도입해줘")와 Flow를 만들고 돌리고 리뷰할 때
("smoke 테스트 만들어줘", "마에스트로 돌려줘") 불립니다. Flow를 만들기 전에 그 프로젝트의 `APP_ID`와 이미 붙은 id를 찾아
씁니다. 실패는 Flow·앱·환경 중 무엇 때문인지 판정합니다. 두 플랫폼에 같은 id를 붙여 Flow 하나로 양쪽을 돌립니다. 도입은 4단계로 나눠 단계마다 PR을 냅니다. 테스트 id와 테스트 모드 → Flow와 MCP →
CI smoke → 릴리스 관문 순서입니다.
화면 코드를 바꾼 작업은 Maestro 결과(JUnit 리포트나 건너뛴 이유)가 있어야 Stop 훅이 마치게 두고, 새 화면이면 Flow를
만들지 묻게 합니다. "돌렸습니다"라는 보고가 아니라 Maestro가 만든 파일로 확인합니다. 한쪽 플랫폼 Flow만 운영하는
저장소는 그 사실을 `.maestro/`에 한 번 적어 커밋하면 그 플랫폼은 더 요구하지 않습니다. 팀 공통 관문은 PR마다 CI에서 도는 `smoke`입니다.

실제로 CI를 멈추게 했던 원인을 피하는 템플릿(공통 실행 subflow, 에뮬레이터 안정화 스크립트, CI job)이
들어 있습니다. 정규식 id, 권한 기본값 때문의 APK 전송 멈춤, 데이터 삭제 직후 재실행 레이스 같은 것들입니다.
GitLab CI와 iOS CI는 문서만 있고 검증하지 않았습니다. 자세한 내용은
[plugins/maestro-e2e/README.md](plugins/maestro-e2e/README.md)에 있습니다.

### explain-diff

코드 변경을 이해하도록 돕는 설명 페이지를 만들 때("이 PR 설명해줘", "이 브랜치에서 뭐가 바뀐 건지 풀어줘") 불립니다.
`android-review`가 변경이 맞는지 판정한다면, 이 스킬은 읽는 사람이 변경을 이해했는지를 돕고 코드를 바꾸지 않습니다.
배경(처음 보는 사람용은 접힘) → 직관(예시 데이터와 그림) → 코드(이해하기 쉬운 순서로 묶음) → 퀴즈 5문항 순서의
HTML 한 장을 저장소 밖(`~/explain-diff/`, `EXPLAIN_DIFF_DIR`)에 날짜로 시작하는 이름으로 저장합니다. 비공개 페이지를
게시하는 도구가 세션에 있으면 비공개 링크도 줍니다. 자세한 내용은
[plugins/explain-diff/README.md](plugins/explain-diff/README.md)에 있습니다.

### agent-orchestrator

계획·구현·리뷰를 서로 다른 에이전트와 세션에 나눠 맡깁니다. 자기가 쓴 것을 자기가 검사하면 통과시키기 때문입니다.

구현자는 대화 맥락 없이 계획 파일만 읽고 일하고, `scope-guard.sh`가 계획이 허용한 파일만 바뀌었는지
내용 해시로 확인합니다. 교차 리뷰 브리프에서는 구현자의 결론을 뺍니다 — 결론을 주면 "맞습니다"가 돌아옵니다.

산출물은 `.orchestrate/`에 두고 `.git/info/exclude`로 뺍니다. **팀 저장소 파일을 하나도 고치지 않습니다.**

절차를 손으로 따라도 되고, 이 저장소의 [`orch` 런타임](#오케스트레이터-런타임)에 맡겨도 됩니다.
둘은 같은 참조 문서를 읽습니다. 자세한 내용은
[plugins/agent-orchestrator/README.md](plugins/agent-orchestrator/README.md)에 있습니다.

### ui-contract

**"이 피그마 화면 구현해줘"** 또는 `/ui-contract:extract`로 시작합니다. 디자인 소스에서 수치를 뽑아
`layout-contract.json`·`design-tokens.json`·`component-map.md`·`ambiguity-report.md`를 만듭니다.
**이 단계에서는 코드를 쓰지 않습니다** — 수치가 틀리면 그 위에 올린 구현은 계속 흔들립니다.

사람이 애매한 항목에 답한 뒤 **"계약대로 구현해줘"**로 넘어갑니다. 구현은 계약에 없는 숫자를 쓰지 않고,
매핑되지 않은 컴포넌트를 만나면 멈춥니다. 검증은 pixel perfect가 아니라 **계약 일치**로 봅니다 —
폰트 렌더링 차이는 허용하고, 크기·굵기·줄 수는 허용하지 않습니다.

**스크린샷뿐이면 계약 파일을 만들지 않습니다.** 추측에 계약의 형식을 입히면 나중에 읽는 사람이
측정값과 추측을 구별할 수 없기 때문입니다. 그때는 추측이라고 알리고 디자인 데이터를 요청합니다.

작업 범위와 완료 보고는 `context-pack`이, 구현·리뷰 세션을 갈라 돌리는 것은 `agent-orchestrator`가
정본입니다. 자세한 내용은 [plugins/ui-contract/README.md](plugins/ui-contract/README.md)에 있습니다.

### ui-polish

**"디자인 다듬어줘"**, **"AI가 만든 티 나"** 또는 `/ui-polish:polish`로 시작합니다.
진단 → 방향 다섯 줄 → 아홉 단계 → 검수 순으로 가고, **방향을 쓴 뒤 멈춰 답을 기다립니다.**

[unslop](https://github.com/heydamir/unslop)(CC BY 4.0)을 모바일과 한국어 화면에 맞게 고쳐 쓴 것입니다.
원본은 웹 대상이라 스냅샷 스크립트·정적 HTML 재구성·스토리 영상이 모바일에서 돌아가지 않고
토큰 값도 CSS 기준입니다. 판단 기준은 그대로 쓰고 **확인 방법과 값만** 바꿉니다.

한국어 보정이 따로 있습니다. 제목 굵기를 700에서 500으로 낮추면 영문에서는 단정해지지만
**한글에서는 위계가 사라질 수 있습니다.** 금액 열의 고정폭 숫자, 어절 단위 줄바꿈,
조사가 붙는 동적 문구도 여기서 다룹니다.

새 화면 파일이 생기면 훅이 한 줄로 **묻습니다.** 막지 않고 고치지도 않습니다 —
괜찮은 화면을 달라 보이게 바꾸는 것은 개선이 아니기 때문입니다. 자세한 내용은
[plugins/ui-polish/README.md](plugins/ui-polish/README.md)에 있습니다.

## 오케스트레이터 런타임

`orchestrator/`는 **플러그인이 아닙니다.** `agent-orchestrator`가 문서로 정한 왕복 절차를
기계가 돌리는 파이썬 패키지라 마켓플레이스에 올리지 않습니다. 절차 문서는 플러그인에 한 벌만
두고 런타임이 그것을 읽습니다 — 두 벌로 갈라 두면 따로 낡습니다.

의존성 없이 표준 라이브러리만 쓰고 Python 3.12 이상이 필요합니다. `orch` 명령이 깔립니다.

```bash
pip install ./orchestrator
```

```bash
orch init 20261203-작업이름 --task "무엇을 한다"
orch run       # 계획을 세우고 승인 자리에서 멈춥니다
orch approve   # 사람이 계획을 읽고 승인합니다
orch run       # 구현·범위 검사·리뷰를 거쳐 다시 멈춥니다
orch verify    # 계획의 검증 명령을 돌립니다
```

**사람이 순서를 틀릴 자리를 없앱니다.** 상태 저장, 역할별 제한 시간과 무활동 감지,
넘기기 직전 스냅샷, 범위 검사, 호출 후 git 검사를 런타임이 맡습니다. 막히면 실패를
공급자·환경·에이전트로 갈라 다음에 할 일을 알려 주고, `orch resume`이 그 자리에서 다시 시작합니다.
재시도에만 추론 강도를 올리고, `orch stats`가 호출 장부를 모아 어느 역할이 얼마를 쓰는지 셉니다.

**승인은 대신 누르지 않습니다.** 계획과 리뷰는 사람이 읽고, 자율 모드에서도 그 자리에 섭니다.

호출 후 git 검사가 따로 있는 이유는 `git-guard`·`android-guard`가 Claude Code의 훅이라
**Claude가 돌리는 명령만** 보기 때문입니다. `codex exec`로 넘긴 뒤 그쪽이 하는 일은 그 훅을
거치지 않습니다. 자세한 내용은 [orchestrator/README.md](orchestrator/README.md)에 있습니다.

```bash
cd orchestrator && PYTHONPATH=src:tests python3 -m unittest discover -s tests -t tests
```

## 원하는 프로젝트에서만 켜기

설치할 때 **범위를 고르면 됩니다.** 기본값인 user 범위로 넣으면 그 머신의 모든 프로젝트에
훅이 붙습니다. 안드로이드가 아닌 저장소에서도 매 도구 호출마다 돌게 됩니다.

| 범위 | 적용 | 기록되는 곳 |
| --- | --- | --- |
| user | 모든 프로젝트 | `~/.claude/` |
| project | 이 저장소 + 협업자 전체 | 저장소의 `.claude/settings.json` |
| local | 이 저장소, 나만 | 저장소의 `.claude/settings.local.json` |

`/plugin install`은 설치할 때 이 셋 중 하나를 묻습니다. 셸에서 바로 지정할 수도 있습니다.

```bash
claude plugin install android-guard@ahn-cc-kit --scope project
```

혼자 쓸 저장소라면 `--scope local`을 씁니다. 이미 user 범위로 깔았다면 특정 저장소에서
끄는 대신, 지우고 원하는 범위로 다시 설치하는 편이 깔끔합니다.

```bash
claude plugin uninstall android-guard@ahn-cc-kit
```

### 팀에 자동으로 붙이기

저장소의 `.claude/settings.json`에 마켓플레이스를 적어 두면, 팀원이 그 폴더를 신뢰한 뒤부터는
마켓플레이스가 프롬프트 없이 등록됩니다.

```json
{
  "extraKnownMarketplaces": {
    "ahn-cc-kit": {
      "source": { "source": "github", "repo": "DeokWooAhn/ahn-cc-kit" }
    }
  },
  "enabledPlugins": {
    "android-guard@ahn-cc-kit": true,
    "git-guard@ahn-cc-kit": true
  }
}
```

다만 **등록과 설치는 다릅니다.** GitHub처럼 외부 소스에서 오는 플러그인은 팀원이
`claude plugin install`을 한 번 실행해야 실제로 로드됩니다. 그전까지 Claude Code는
설치되지 않았다고 표시하고 실행할 명령을 알려 줍니다.

## 필요한 것

훅 플러그인(`android-guard`, `git-guard`)은 `bash`와 `jq`가 필요합니다. `git-guard`는 `git`도 씁니다.
`maestro-e2e`는 [Maestro CLI](https://maestro.dev)를 씁니다. iOS까지 돌리려면 Xcode가 필요합니다.

**`jq`가 없으면 훅이 아무것도 막지 못합니다.** 입력 파싱이 전부 빈 값이 되어, 입력이 깨졌을 때
통과시키는 경로를 그대로 타기 때문입니다. 그래서 두 플러그인 모두 세션 시작 때 한 번 확인하고
없으면 알려 줍니다. 이 확인은 `*_DISABLE_DEPS_CHECK=1`로 끌 수 있습니다.

`maestro-e2e`와 `ui-polish`의 훅은 `jq` 없이 돕니다. 막지 않고 알리기만 하는 훅이라
파싱이 비어도 조용해질 뿐이어서, 세션 시작 확인도 두지 않았습니다.

`orch` 런타임은 Python 3.12 이상을 씁니다. 그 밖의 의존성은 없습니다.

### android-audit

훅은 에이전트의 행동만 봅니다. 훅을 설치하기 전에 들어간 것, 사람이 직접 넣은 것,
`git add .`로 딸려 들어간 것은 아무도 보지 않습니다. 이 플러그인이 그 빈틈을 메웁니다.

```bash
android-audit            # 발견 없으면 0, 있으면 1 — CI 에 그대로 걸 수 있습니다
```

**값을 출력하지 않고 위치만 보고하며, 고치지 않습니다.** 커밋된 시크릿은 파일을 지워도
히스토리에 남으므로 "정리했다"는 결과가 가장 위험합니다. 자세한 내용은
[plugins/android-audit/README.md](plugins/android-audit/README.md)에 있습니다.

```bash
python3 plugins/android-audit/tests/test_audit.py
```

## 훅 플러그인을 고칠 때

훅 테스트는 **`/bin/bash`로 돌립니다.** macOS 기본 셸은 아직 bash 3.2이고, 3.2는 `set -u`
아래에서 빈 배열의 `"${a[@]}"`를 unbound variable로 봅니다. PATH의 최신 bash로만 돌리면
이 계열 버그가 통과해 버립니다. 빈 배열을 펼 때는 `${a[@]+"${a[@]}"}` 가드를 쓰거나,
`${#a[@]}`로 세고 인덱스로 접근합니다.

**긴 입력에서 `${var//패턴/}`을 쓰지 않습니다.** bash 3.2는 이 치환이 입력 길이에 대해 제곱 이상으로 느려서,
`${NEW//[[:space:]]/}`로 빈 내용을 확인하던 훅이 4000줄짜리 파일 하나에 몇 분씩 걸렸습니다. 훅 제한 시간을 넘기면
판정이 조용히 빠집니다. 빈 내용 확인은 `[[ "$NEW" == *[![:space:]]* ]]`처럼 glob으로 합니다. 줄마다
`$(...)` 서브셸을 띄우는 것도 피합니다. 테스트 하네스가 판정을 켠 채로 큰 입력을 넣어 3초 안에 끝나는지 봅니다.

## 로컬 개발

설치하지 않고 바로 로드합니다.

```bash
claude --plugin-dir ./plugins
```

수정 후에는 재시작 없이 반영합니다.

```
/reload-plugins
```

문서 사이트는 `docs/`에 있습니다. GitHub Pages가 `main`의 `/docs`를 그대로 서빙하므로
빌드 과정이 없습니다. 훅의 판정을 바꿨으면 표를 다시 생성합니다.

```bash
python3 scripts/gen-cases.py
```

로컬에서 보려면 정적 서버를 띄웁니다. `cases.json`을 `fetch`로 읽기 때문에 파일을 직접 열면
안 됩니다.

```bash
python3 -m http.server 4173 --directory docs
```

배포 전 검증합니다. 커뮤니티 마켓플레이스 심사와 같은 검사입니다.

```bash
claude plugin validate ./plugins/android-review
```

매니페스트와 문서 숫자가 서로 맞는지 봅니다. 마켓플레이스 목록과 `plugins/` 폴더, 두 곳에 적는 버전,
README의 사례 수를 확인합니다.

```bash
python3 scripts/check-manifests.py
```

### CI

`.github/workflows/ci.yml`이 PR과 `main` 푸시마다 돌립니다.

- **훅·감사·생성기 검사**를 Ubuntu와 macOS에서 돌립니다 — `git-guard`, `android-guard`,
  `android-audit`, `maestro-e2e`, `ui-polish`, `context-pack`. macOS의 `/bin/bash` 3.2에서만
  드러나는 버그가 있어 둘 다 봅니다.
- **오케스트레이터 런타임 테스트**를 Python 3.12로, 역시 양쪽 OS에서 돌립니다. 범위 검사와
  git 검사가 git 동작에 기대고, 그 동작이 플랫폼마다 조금씩 다르기 때문입니다.
- **매니페스트 검사**(`scripts/check-manifests.py`).
- **사례 표를 다시 만들고 차이가 없는지** 봅니다. 훅을 고치고 `gen-cases.py`를 돌리지 않으면 여기서 걸립니다.
  감사 샘플은 `--lang ko`로 고정해서 러너의 로케일과 상관없이 같은 결과가 나옵니다.
- **`claude plugin validate`**를 마켓플레이스와 플러그인마다 돌립니다. 로그인 없이 동작하고, CLI 버전은
  워크플로의 `CLAUDE_CODE_VERSION`으로 고정합니다.

## 라이선스

MIT. 파생 구성 요소의 출처는 [CREDITS.md](CREDITS.md)에 기록합니다.
